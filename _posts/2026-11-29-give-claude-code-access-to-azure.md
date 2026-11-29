---
layout: post
title: Give Claude Code access to Azure
comments: true
---



Give Claude Code access to Azure. [why? value prop?] [how:] Claude Code <creds> offers a convenient way to let agents manage Azure resources without giving them credentials. One just needs the OAuth incantation -> <blog>

https://code.claude.com/docs/en/cloud-environments#add-network-secrets

Claude Code <creds> offers a convenient way to let agents manage Azure resources without giving them credentials. One just needs the OAuth incantation -> <blog>
automate benchmarking and system design

Ex: used benchmark Small Language Models across a range of Azure VM SKUs to https://github.com/mmaitre314/az-slm
Sandbox using Azure ARM RBAC roles and Azure Policies

Create an Entra identity for Claude -> Azure Shell https://shell.azure.com/
```bash
az ad sp create-for-rbac
```
Note: tenant ID, client ID, app key

Assign it an ARM RBAC role, for instance Owner on a Resource Group. Create Azure Policies to limit what the agent is allowed to do.

In the environment menu of a Claude Code session, click 'New environment', select the repo to connect to, and create the environment.

Then edit the newly-created environment and add a network secret. Fill-in the form:
- Secret type: OAuth 2.0 client credentials
- Allowed websites: management.azure.com
- Client authentication: client secret
- Client ID: The application (client) ID (note: not to be confused with the application object ID, both of which are GUIDs)
- Client secret: The secret's Value
- Token URL: https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token
- Scopes: https://management.azure.com/.default

Consider adding 'learn.microsoft.com' to allowed domains so Claude can read docs (ARM's management.azure.com is automatically added)

Consider setup script:
#!/bin/bash
curl -fsSL -o /usr/local/bin/bicep https://github.com/Azure/bicep/releases/download/v0.47.16/bicep-linux-x64
chmod +x /usr/local/bin/bicep

Consider adding environment variables to keep out of code if public:
AZURE_TENANT_ID=<tenant-id>
AZURE_SUBSCRIPTION_ID=<subscription-id>
AZURE_RESOURCE_GROUP=<resource-group>

---
