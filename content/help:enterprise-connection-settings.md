---
title: "Enterprise connection settings"
emoji: null
description: "Enterprise connection settings empower workspace owners with granular control. Manage member access, approve connections, and streamline your Notion workspace's integration ecosystem — all from one centralized dashboard."
url: "https://www.notion.com/help/enterprise-connection-settings"
key: "help:enterprise-connection-settings"
coverImage: null
category: "Administer your workspace"
categoryKey: "category:enterprise-admin"
---

**Note:** This feature is only available to users on the Enterprise Plan. Domain verification is not required to enable this feature.

Workspace owners on the Enterprise Plan have access to additional settings for managing connections within the workspace.

## Restrict members from installing connections

1. If you’re a workspace owner, go to `Settings` → `Connections.`

2. Select the `Manage `tab.

3. Click the dropdown next to **Limit which connections members can install&#x20;**&#x74;o access options:

* `No restrictions`: All workspace members can install any connection in the workspace.

* `Approved & recommended`: Workspace members can install approved connections and connections recommended by Notion.

* `Approved only`: Workspace members can only install connections pre-approved by a workspace owner. If a workspace owner installs an integration that isn't already on the approved list, it'll automatically be added to the approved list afterwards.

These settings are separate from any limit the developer set on their own connection. A developer can build a connection that only certain workspaces are allowed to install. For someone in your workspace to install a connection, both have to allow it. Your workspace has to be on the developer's list, and your approval settings have to allow the connection.

![Integration - Enterprise menu](https://images.ctfassets.net/spoqsaf9291f/5hClC5SVCaqs0It9asEcEr/59d3a712c45bd39b71a2d4a45c8368be/Integration_-_Enterprise_menu.png)

### Auto-approve connections built by Notion

* If `From approved list` is selected, workspace owners will see an additional option to auto-approve connections that are built by Notion. [See the full list of these connections here →](https://www.notion.com/integrations/all?collection=made-by-notion)

![Integration - Auto-approve](https://images.ctfassets.net/spoqsaf9291f/gyWbkRiuR2zBqjRU6ArGb/2ad5adfa347fee5bab390f991dcac8dd/Integration_-_Auto-approve.png)

### Approved connections list

1. Click the `+ Add approved connection` button to approve additional connections for members in your workspace.

   **Note:&#x20;**&#x42;efore you can approve a connection for the rest of your workspace, you or another admin will have to install it first! Only connections already installed in the workspace will show up in the `+ Approved connection` dropdown.

   Instructions for installing connections are specified [below](https://www.notion.com/help/add-and-manage-connections-with-the-api#install-public-integrations-from-developers).

2. Under the `Approved connections` heading, workspace owners will see a full list of connections that have been approved and installed in the workspace.

3. To the right of each connection's name, the name(s) of the users who have installed the connection in the workspace are listed.

4. Click the `•••` menu to:

   * Filter by user.

   * Revoke specific users' access to a connection.

   * Disconnect all users.

   * Remove the connection from the approved list.

![Integration - Options](https://images.ctfassets.net/spoqsaf9291f/501dZyRoaYclqaXOwQVV1u/269b881a7bbcb1f56bcfd8a43b069b7e/Integration_-_Options.png)

### View members with connections

In the `Manage` tab, select any connection to see which workspace members have it installed. You can disconnect individual members or all members at once.

## Choose who can create connections and tokens

Workspace owners can choose who's allowed to create internal connections and personal access tokens.

1. Go to `Settings` → `Connections`.

2. Select the `Manage` tab.

3. Find the setting for who can create internal connections and open the dropdown.

4. Choose one:

   * **Any member**: All workspace members can create connections and tokens.

   * **Workspace owners only**: Only workspace owners can create them.

   * **Workspace owners and selected groups**: Workspace owners and members of the groups you pick can create them.

5. If you pick **Workspace owners and selected groups**, choose the groups that should have access.

**Note**: This setting also controls who can be added as an owner of a connection. Existing workspaces start with Workspace owners only until an owner changes it.

## Set connection tokens to expire and rotate

To meet security rules that call for regular credential rotation, you can set an internal connection's API token to expire and have Notion rotate it on a schedule. This limits how long a token stays valid if it's ever exposed. Owners get a notice before a token expires, and if an owner can't be reached, workspace admins get it instead. Learn how to [set token expiration and rotation →](https://www.notion.com/help/create-integrations-with-the-notion-api)

## Disable webhook actions in a workspace

Workspace owners on an Enterprise Plan can also disable the `Send webhook` action for your entire workspace. Learn more about webhook actions [here →](https://www.notion.com/help/webhook-actions)

To turn off webhook actions for your workspace:

1. Go to `Settings` in your sidebar.

2. Open the `Connections` tab.

3. Toggle off `Allow webhooks in automations`.

Once you’ve turned this feature off, members of your workspace won’t be able to select `Send webhook` as an action for any automations they set up.
