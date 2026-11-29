---
layout: post
title: Give Claude Code access to Azure
comments: true
---



Give Claude Code access to Azure. [why? value prop?] [how:] Claude Code <creds> offers a convenient way to let agents manage Azure resources without giving them credentials. One just needs the OAuth incantation -> <blog>

Claude Code <creds> offers a convenient way to let agents manage Azure resources without giving them credentials. One just needs the OAuth incantation -> <blog>
automate benchmarking and system design

Ex: used benchmark Small Language Models across a range of Azure VM SKUs to https://github.com/mmaitre314/az-slm
Sandbox using Azure ARM RBAC roles and Azure Policies

Create an Entra identity for Claude -> Azure Shell https://shell.azure.com/
```bash
az ad sp create-for-rbac
```

In the environment menu of a Claude Code session, click 'New environment'


Name: Azure ARM
Credential type: OAuth 2.0 client credentials.
Allowed websites: management.azure.com
Client ID: The app's Application (client) ID, not its Object ID.
Client secret: The secret's Value, not its Secret ID.
Token URL: https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token
Scopes: https://management.azure.com/.default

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
