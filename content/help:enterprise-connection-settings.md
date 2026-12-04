---
title: "Enterprise connection settings"
emoji: null
description: "Workspace owners can review connections and manage workspace settings in one place. Business and Enterprise owners can see connected members, disconnect individual users, and control who can create certain connections and tokens."
url: "https://www.notion.com/help/enterprise-connection-settings"
key: "help:enterprise-connection-settings"
coverImage: null
category: "Administer your workspace"
categoryKey: "category:enterprise-admin"
---

Enterprise owners can set a workspace access policy and allow or block supported connections. Business workspaces cannot restrict connection access through these controls. Domain verification is not required to use Enterprise connection settings.

## Set a workspace access policy

Workspace owners on Enterprise can choose which connections are available to the workspace. Go to `Settings` → `Connections` → Manage workspace connections and choose a workspace policy:

* `No restrictions by default`: Connections are allowed unless an owner blocks them.

* `Workspace aApproved or Notion verified`: Approved or Notion-verified connections are allowed.

* `Workspace aApproved only`: Only approved connections are allowed.

When you switch to a stricter policy, Notion shows connections in use that would lose access and lets you keep selected connections allowed. Other affected connections may be disconnected. Workspace owners are also subject to blocks.

For supported connections, owners can allow or block a third party app or an individual connection type within an app in the workspace connections list. These explicit choices remain in place if the workspace policy changes. Select `Reset to workspace policy` to remove an override.

When you switch to a stricter policy, Notion asks you to confirm the change and lists connections in use that would lose access.

Workspace policies<!-- --> are separate from any limit the developer set on their own connection. A developer can build a connection that only certain workspaces are allowed to install. For someone in your workspace to install a connection, both have to allow it. Your workspace has to be on the developer's list, and your approval settings have to allow the connection.

![Integration - Enterprise menu](https://images.ctfassets.net/spoqsaf9291f/5hClC5SVCaqs0It9asEcEr/59d3a712c45bd39b71a2d4a45c8368be/Integration_-_Enterprise_menu.png)

![Integration - Auto-approve](https://images.ctfassets.net/spoqsaf9291f/gyWbkRiuR2zBqjRU6ArGb/2ad5adfa347fee5bab390f991dcac8dd/Integration_-_Auto-approve.png)

### Review workspace connections

Go to `Settings` → `Connections` → `Manage workspace connections` → `Workspace connections`. The list brings together connections across types, including integrations, AI connectors, MCP servers and database syncs. You can search, filter and sort the list, expand a provider to see its connection types, or select a connection to open its management page.

The list helps you understand each connection:

* **Access** shows whether a connection is allowed or blocked, not whether it is set up.

* **Policy set by** shows whether the workspace policy or a specific person set its access.

* **Connected members** shows which members are connected.

* **Badges** identify connection types or who built them, such as Built by Notion, Verified, Internal, Private or Custom.

### View and disconnect connected members

Workspace owners can use the `Connected members` column or open a connection's management page to see who is connected. Owners can disconnect individual members from supported connections.

For an internal integration, `All members` indicates workspace-wide token access. It does not mean every member has signed in.

## Choose who can create connections and tokens

Business and Enterprise workspace owners can control who can create internal connections, personal access tokens and custom MCP servers. Go to `Settings` → `Connections` → `Manage workspace connections` and choose the relevant creation permission.

* **Any member**: All workspace members can create connections and tokens.

* **Workspace owners only**: Only workspace owners can create them.

* **Workspace owners and selected groups**: Workspace owners and members of the groups you pick can create them.

Depending on the setting, owners can choose all members, workspace owners only, or workspace owners and selected groups. For internal connections and tokens, the setting also controls who can be added as an owner of a connection.

For custom MCP servers, workspaces that explicitly enabled the previous custom MCP toggle retain all-member creation. New workspaces and those where the toggle was disabled or unset default to workspace owners only. Creation permissions determine who can add a server; workspace access policy separately determines whether it can be used.

## Set connection tokens to expire and rotate

To meet security rules that call for regular credential rotation, you can set an internal connection's API token to expire and have Notion rotate it on a schedule. This limits how long a token stays valid if it's ever exposed. Owners get a notice before a token expires, and if an owner can't be reached, workspace admins get it instead. Learn how to [set token expiration and rotation →](https://www.notion.com/help/create-integrations-with-the-notion-api)

## Share a custom MCP with your workspace

Workspace owners can save a custom MCP server as a workspace connection. It appears in Browse as a tile, and members sign in with their own accounts. Owners can configure an exact URL.

Removing a workspace MCP configuration requires confirmation and disconnects the members using it, which can affect agents. Existing URL approvals remain in the workspace connections list, but new approvals use workspace MCP configurations.

## Connection type limitations

Allow and block controls are available only for supported connection types. AI connectors and workspace MCP configurations don't have allow/block controls in the workspace connections list. Mail, Calendar, Personal Agent messaging channels and the GitHub Agent connector can't be blocked in the current experience.

Blocking a database sync provider pauses its syncs without deleting existing data. After access is restored, members need to resume their syncs.

## Disable webhook actions in a workspace

Workspace owners on an Enterprise Plan can also disable the `Send webhook` action for your entire workspace. Learn more about webhook actions [here →](https://www.notion.com/help/webhook-actions)

To turn off webhook actions for your workspace:

1. Go to `Settings` in your sidebar.

2. Open the `Connections` tab.

3. Toggle off `Allow webhooks in automations`.

Once you’ve turned this feature off, members of your workspace won’t be able to select `Send webhook` as an action for any automations they set up.

## Calendar connection restrictions

Provider-level blocking for Calendar connections is not yet available in workspace connection settings. When available, this control is planned to let Enterprise workspace owners block Google, Outlook or iCloud individually for a workspace.

A workspace-level provider block is intended to stop that provider's calendar data from reaching the workspace, including through Notion Calendar. The block does not disconnect the person's provider account or revoke its authorization. People can continue to connect and use that account in the standalone Notion Calendar app, and allowed providers continue to work in the workspace.

Calendar data already in the workspace, including existing notes and linked events, stays in place but stops refreshing while the provider is blocked. Removing the block is intended to restore access without requiring the person to reconnect.

A workspace block does not prevent someone from connecting the same account to another workspace or using it in Notion Calendar. To prevent your organization from connecting a provider to Notion altogether, manage that restriction with your calendar provider. To disable the Notion Calendar connection for a workspace as a whole, contact Notion support.

This differs from disconnecting your own account in Mail & Calendar settings, which affects your account connection across Notion and Notion Calendar.
