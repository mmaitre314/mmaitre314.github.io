---
layout: post
title: Give Claude Code access to Azure
comments: true
---

Coding agents get much more useful when they can act on cloud resources directly: provision infrastructure, run experiments, collect results, and iterate. Tasks like benchmarking and system design can then run end-to-end, for instance benchmarking Small Language Models across a range of Azure VM SKUs. Two questions come up: how to authenticate the agent without handing it credentials, and how to limit what it can do. [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web) answers the first with [network secrets](https://code.claude.com/docs/en/cloud-environments#add-network-secrets): its agent proxy acquires [Microsoft Entra](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra) access tokens and attaches them to requests to [Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview) (ARM), so credentials never enter the agent's sandbox. [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) and [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview) answer the second.

This post covers creating an Entra identity for Claude, sandboxing it, configuring the Claude Code environment, and testing access.

# Entra Identity

Open a Bash session in [Azure Cloud Shell](https://shell.azure.com/), create a Resource Group for Claude, and create a [service principal](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals) with the [Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#contributor) role on it:

{% highlight bash %}
az group create --name <resource-group> --location eastus
az ad sp create-for-rbac --name Claude --role Contributor --scopes /subscriptions/<subscription-id>/resourceGroups/<resource-group>
{% endhighlight %}

In the command output, note the tenant ID (`tenant`), client ID (`appId`), and client secret (`password`). The secret cannot be retrieved later.

# Sandboxing

The role assignment confines Claude to the Resource Group: it can create, modify, and delete resources there, but cannot see anything else in the subscription.

Prefer Contributor over [Owner](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#owner). Both grant full control over the resources in the Resource Group, but Owner also allows granting roles to other identities. Claude could then hand out access to the Resource Group, for instance to a managed identity it creates or to other users in the tenant.

Azure Policy further restricts what Claude can deploy. [Built-in policies](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies) such as 'Allowed locations', 'Allowed resource types', and 'Allowed virtual machine size SKUs' help keep costs in check. Assign them above the Resource Group, at the subscription or [management group](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview) level, so Claude cannot remove them. For instance, run the following in Cloud Shell to limit VM sizes to an allow-list across the subscription (`cccc23c7-8427-4f53-ad12-b6a63eb452b3` is the ID of the 'Allowed virtual machine size SKUs' policy):

{% highlight bash %}
az policy assignment create --name allowed-vm-skus --policy cccc23c7-8427-4f53-ad12-b6a63eb452b3 --scope /subscriptions/<subscription-id> --params '{"listOfAllowedSKUs": {"value": ["Standard_B2s", "Standard_D4s_v5"]}}'
{% endhighlight %}

# Claude Code Environment

In the environment menu of a Claude Code session, select 'New environment', pick the repo to connect to, and create the environment. Then edit the newly-created environment and add a network secret with the following parameters:
- Secret type: OAuth 2.0 client credentials
- Allowed websites: `management.azure.com`
- Client authentication: Client secret
- Client ID: `appId` from the command output (the application/client ID, not to be confused with the application object ID, both of which are GUIDs)
- Client secret: `password` from the command output
- Token URL: `https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token`, with `tenant` from the command output
- Scopes: `https://management.azure.com/.default`

<img src="{{ site.url }}/images/2026-11-29-claude-azure.png" alt="Claude Code network secret" style="width: 500px;"/>

The agent proxy runs the [OAuth 2.0 client credentials flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow) against Entra and adds the resulting access token to requests to `management.azure.com` after they leave the session's VM. Neither the client secret nor the tokens enter the sandbox. Hosts with network secrets are reachable regardless of the environment's network access level, so `management.azure.com` does not need to be added to the allowed domains.

In 'Network access', consider adding `learn.microsoft.com` to the allowed domains so Claude can read the Azure docs.

In 'Setup script', consider installing the [Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) CLI so Claude can author infrastructure as code. Bicep files compile to ARM JSON templates (`bicep build`), which deploy through the ARM REST API without needing the Azure CLI:

{% highlight bash %}
#!/bin/bash
curl -fsSL -o /usr/local/bin/bicep https://github.com/Azure/bicep/releases/download/v0.49.2/bicep-linux-x64
chmod +x /usr/local/bin/bicep
{% endhighlight %}

In 'Environment variables', consider adding the Azure IDs to keep them out of the code. Environment variables are readable by anyone using the environment, which is fine for IDs but not for secrets:

{% highlight text %}
AZURE_TENANT_ID=<tenant-id>
AZURE_SUBSCRIPTION_ID=<subscription-id>
AZURE_RESOURCE_GROUP=<resource-group>
{% endhighlight %}

# Testing

Start a session in the new environment and ask Claude to check its access:

> Which Resource Group(s) do you have access to with which roles?

With no Azure login in the session, Claude calls the [ARM REST API](https://learn.microsoft.com/en-us/rest/api/resources/) directly, leaving the `Authorization` header to the proxy. For instance, listing Resource Groups returns only the sandbox Resource Group:

{% highlight bash %}
curl -s "https://management.azure.com/subscriptions/$AZURE_SUBSCRIPTION_ID/resourcegroups?api-version=2021-04-01"
{% endhighlight %}

Clients that require a token, such as the Azure SDKs, can be given a placeholder, which the proxy overwrites.

# GitHub Repo

A project built with this setup is at [github.com/mmaitre314/az-slm](https://github.com/mmaitre314/az-slm).
