---
title: "Audit log"
emoji: null
description: "Audit logs give Enterprise organization owners access to detailed info about security and safety-related activity. This can help identify potential security issues, investigate suspicious behavior, and troubleshoot access."
url: "https://www.notion.com/help/audit-log"
key: "help:audit-log"
coverImage: null
category: "Administer your workspace"
categoryKey: "category:enterprise-admin"
---

Use the audit log to review security-related activity, investigate unexpected behavior, and troubleshoot access. Audit logs show who took an action and when. They also include the IP address when available.

The organization audit log is available to organization owners on the Enterprise Plan. Workspace owners on Enterprise can access their workspace audit log on desktop and web, but not in mobile apps. Workspace events are recorded from the time the workspace upgrades to Enterprise. Earlier workspace events aren’t included.

Events appear in reverse chronological order and may take some time to show up. For a continuous stream of workspace events, use the Custom SIEM connection.

## Access your organization audit log

The organization audit log shows organization events and lets you select individual workspaces.

1. Open the workspace switcher and select `Manage organization`. If needed, select `Set up organization` first.

2. Select `Data & Compliance`.

3. Select `Audit log`.

## Access a workspace audit log

1. Select the workspace name, then select `Settings`.

2. Select `Audit log`.

## Filter your audit log

Use the filters at the top of the audit log to narrow your results:

* **Organization:&#x20;**&#x49;n the organization audit log, choose the entire organization or one workspace. Select `Organization` to see organization events.

* **Date:** Choose a date or date range within the available history, which is retained for up to 365 days.

* **Person&#x20;**&#x6F;r **agent** or **User:** Filter by the user, integration, or agent that took an action. Removed workspace users remain searchable and appear with a `Removed` label. The filter is named `Person or agent` for workspace events and `User` for organization events.

* **Event:** Choose one or more event types. In the organization audit log, selecting `Organization` shows organization events instead of workspace events.

* **Teamspace:** Choose one or more teamspaces. In the organization audit log, select a workspace first. Teamspace filtering covers events recorded on or after August 9, 2026. Earlier results may be incomplete. Events without a teamspace, such as account activity and most workspace-wide settings changes, won’t appear in teamspace-filtered results.

* **Related:** Find events from the same underlying action. Hover over an event and select the magnifying glass. This option appears only for events with related activity metadata.

Actions taken with an admin token appear under the admin bot’s name. Filter by the bot name to find its activity.

## Stream audit log events to your SIEM

Use the `Custom SIEM connection` to send workspace audit log events to a SIEM platform in real time using webhooks. Organization events aren’t included.

1. Open the workspace switcher and select `Settings`.

2. Select `Connections` → `Custom SIEM connection`. If needed, search for the connection or select `See all`.

3. Select `Connect`.

4. Enter the endpoint from your SIEM account in `Webhook URL`. If required, add headers in

   `Webhook Headers`.

5. Select `Connect`. Workspace events are sent to your endpoint as JSON payloads.

**Keep in mind:**

* You can configure one custom SIEM webhook per workspace.

* If delivery fails, Notion retries up to eight times over approximately 34 hours.

* Event payloads include metadata, but not page content.

* The connection supports webhooks, not syslog.

* Organization events aren’t sent to the SIEM. Most admin API activity is recorded as organization events and remains in the Notion audit log.

* Events tied to a teamspace include the teamspace that owns the content for events recorded from August 9, 2026.

## Audit log event types

The sections below describe common page, workspace, Worker, account, teamspace, form, data source, organization, and Custom Agent events. To see all available event types, open the `Event` filter in your audit log.

## Page events

* **Page edited:** A user, an integration, or an external AI tool edited the content of a page.

* **Page properties edited:** A user, an integration, or an external AI tool edited a page's property, like a page title or a database property.

* **Page viewed:** A user viewed a page or an integration or external AI tool read page data.

* **Page created:** A user, an integration, or an external AI tool created a new page or database.

* **Page moved to trash:** A user or an integration moved a page to Trash.

* **Page deleted from trash:** A user deleted a page from Trash.

* **Page permanently deleted:** A page was permanently removed from Trash. This can be done by a user, but it can also be done automatically by Notion after 30 days, or within a custom time frame on Enterprise Plans.

* **Page restored:** A user or an integration restored a formerly deleted page from Trash.

* **Page exported:** A user exported a page.

* **Page moved:** A user, an integration, or an external AI tool moved a page.

* **Page permission updated:** A member or guest’s page permissions were updated.

* **Page shared to web:** A user enabled sharing (or disabled sharing) a page to the web.

* **File uploaded:&#x20;**&#x41; user or an integration uploaded a file.

* **File downloaded:&#x20;**&#x41; user opened or downloaded `file name` from a certain page.

* **Private content transferred:** Pages owned by someone who left the workspace were moved to a current user, or a current user was given access to pages the departed user had shared. Learn more by reading Transfer content from a deprovisioned user.

* **Automation created:** A user created a new automation.

* **Automation edited:** A user edited an automation.

* **Comment added:** A user added a new comment on a page.

* **Comment updated:&#x20;**&#x41; user or an integration edited a comment.

* **Comment deleted:** A user or an integration deleted a comment.

* **Page comments read:** An external AI tool read comments from a page.

* **Suggestion added:** A user suggested an edit in a page.

* **Suggestion accepted:** A user accepted a suggested edit in a page.

* **Suggestion rejected:** A user rejected a suggested edit in a page.

* **Suggestion comment added:** A user added a comment on a suggested edit in a page.

* **Suggestion comment updated:** A user updated a comment on a suggested edit in a page.

* **Suggestion comment deleted:** A user deleted a comment on a suggested edit in a page.

* **Page lock status changed:** A user or an integration locked or unlocked a page.

* **Notetaker audio recording downloaded:** A user downloaded audio recording from a Notion Notetaker block.

* **Notetaker consent confirmed:** A user confirmed recording consent for a Notion Notetaker block.

* **Transcript deleted from transcription block:** A transcript for Notion Notetaker has been permanently deleted based on workspace settings.

## Page event audience

For page events, workspace owners can also view the audience or visibility level of each target page.

To see the audience, hover over the page-related audit log event. The audience captured in the audit log will be one of the following:

* **Private:** Page is not shared with other users.

* **Shared internally:&#x20;**&#x50;age is shared with other members of the workspace only.

* **Shared externally:** page is shared with one or more guests outside of the workspace and/or with an integration bot.

* **Shared to web:** Page is published to the web.

Page event audience will also export as a column in CSV exports.

## Workspace events

* **Member invited:** A workspace owner or Membership admin invited a user to the workspace. The new user's role will be specified as `Workspace owner` if they are invited as a workspace owner, or as `Membership admin` if they are invited as a membership admin.

* **Member joined:** A user has joined the workspace.

* **Member role updated:** A workspace owner has updated a user’s role.

* **Member removed:** A workspace owner or membership admin has removed a user from the workspace.

* **Guest removed:** A guest has been removed from a workspace.

* **Guest invite request created:** A guest invite to a page has been requested for approval by workspace owner.

* **Invite link toggled:** A user either enabled or disabled the invite link.

* **Invite link reset:** A user has reset an invite link.

* **Workspace name changed:** A user updated the workspace’s name.

* **Workspace icon changed:** The workspace icon has been changed.

* **Workspace domain changed:** The domain of a workspace is changed.

* **Page access requests toggled:** A user has enabled or disabled page access requests from non-workspace-members.

* **Public page sharing toggled:** A workspace owner has switched public page sharing on/off.

* **Workspace sidebar editing toggled:** A workspace owner has enabled or disabled the ability for users to change the Workspace sidebar.

* **Disable guests toggled:** A workspace owner has enabled or disabled the ability to add guests to a workspace.

* **Pages to other workspaces toggled:** A workspace owner has either disabled or enabled moving pages to other workspaces.

* **Export toggled:** A workspace owner has disabled or enabled exporting.

* **Workspace content exported:&#x20;**&#x41; user has exported content from a page or the entire workspace.

* **Integration installation toggled:** A workspace owner has disabled or enabled integrations restrictions.

* **Integration added to workspace:** A new integration has been added to a workspace.

* **Integration removed from workspace:** An integration has been removed from a workspace.

* **Integration secret reset:** An integration's secret token has been refreshed.

* **Integration settings updated:** An integration's basic settings, like its name or icon, have been changed.

* **Integration permissions updated:** An integration's capabilities (reading content, inserting a comment, etc.) have been changed.

* **Added allowed email domain:** The user added an allowed email domain to the workspace.

* **Removed allowed email domain:** The user removed an allowed email domain from a workspace.

* **Public home page set:** A workspace owner has changed public home page.

* **Public home page link cleared:** A workspace owner has cleared public home page.

* **SCIM token generated:** A workspace owner generated a SCIM API token.

* **SCIM token revoked:** A workspace owner revoked a SCIM API token.

* **IdP metadata URL updated:** A workspace owner has set or updated the IdP metadata URL. On the Enterprise plan, the event names the SAML configuration that changed.

* **IdP metadata XML updated:** A workspace owner has updated the IdP metadata XML. On the Enterprise plan, the event names the SAML configuration that changed.

* **IDP metadata XML removed:** A workspace owner has removed IdP metadata XML.

* **SAML enable setting toggled:** An owner turned SAML on or off.

* **SAML enforce setting toggled:** An owner turned SAML enforcement on or off.

* **Auto-create accounts on sign-in toggled:** A workspace owner turned automatic account creation on or off. On the Enterprise plan, the event names the SAML configuration it applies to.

* **SAML authorization for workspace:** A user verified workspace access via SAML SSO.

* **Workspace creation setting updated:** A workspace owner has restricted creation of new workspaces by users with the claimed enterprise email domain.

* **Group created:** A new group is created.

* **Group deleted:&#x20;**&#x41; group is deleted.

* **Group renamed:** A group name has been changed.

* **Member added to group:** A workspace owner or membership admin has added a user to a group.

* **Member removed from group:** A workspace owner or membership admin has removed a user from a group.

* **Claimable workspace transfer status change:** The status of ownership transfer on a claimable workspace has changed.

* **Claimable workspace upgrade status change:** The status of a claim and upgrade to Enterprise of a claimable workspace has changed.

* **Claimable workspace deletion status change:** The status of workspace deletion of a claimable workspace has changed.

* **Membership requests toggled:&#x20;**&#x41; user has enabled or disabled new workspace membership requests.

* **Membership request resolved:** A user has resolved a workspace membership request.

* **Audit Log exported:** The user exported the audit log.

* **User Analytics exported:** The user exported the User Analytics table of Workspace Analytics.

* **Content Analytics exported:** The user exported the Content Analytics table of Workspace Analytics.

* **Workspace analytics tracking toggled:** The user enabled or disabled workspace analytics within the workspace.

* **Workers paused:** A workspace admin or Notion admin paused workers for the workspace.

* **Workers resumed:** A workspace admin or Notion admin resumed workers for the workspace.

* **Content search queried:** A workspace owner, an integration, or an external AI tool used the content search functionality to find workspace content.

* **Content search results exported:** A workspace owner has exported the results from a content search query.

* **Notion AI toggled for workspace:** The user has enabled or disabled Notion AI in a workspace.

* **Workspace consolidation started:** A Notion employee has initiated workspace consolidation from this source or to this target workspace.

* **Workspace consolidation completed:** The source or target workspace has finished consolidation.

* **Workspace consolidation failed:** Workspace consolidation has failed for the source or target workspace.

* **All managed users logged out:** An admin has logged out every managed user account.

* **A managed user was logged out by an admin:** An admin has logged out a single managed user account.

* **All managed users’ passwords cleared:** An admin has cleared all managed user accounts' passwords.

* **A managed user’s password was cleared by an admin:&#x20;**&#x41;n admin has cleared a single managed user account's password.

* **Integration added to approved connections:** An integration was added to the workspace’s list of approved connections.

* **Integration removed from approved connections:** An integration was removed from the workspace’s list of approved connections.

* **HIPAA Compliance updated for workspace:** A workspace owner has enabled HIPAA compliance by accepting Notion’s Business Associate Agreement, or disabled HIPAA compliance.

* **Custom emoji created:** A custom emoji was created.

* **Custom emoji updated:** A custom emoji was updated.

* **Custom emoji deleted:** A custom emoji was deleted.

* **Workspace users read:** An integration or external AI tool read user information from the workspace.

* **MCP server connected:** An external AI tool was connected to the workspace.

* **MCP allowlist disabled:** A workspace owner disabled the MCP allowlist.

* **External AI tool name changed:&#x20;**&#x41; user changed the name of an external MCP AI tool.

* **MCP allowlist enabled:** A workspace owner enabled the MCP allowlist.

* **MCP client added to allowlist:** A workspace owner added an external AI tool to the allowlist.

* **Workspace teams read:** An external AI tool read team information from the workspace.

* **MCP client removed from allowlist:** A workspace owner removed an integration or external AI tool from the allowlist.

## Workers events

* **Worker created:** A user created a new worker.

* **Worker renamed:** A user renamed a worker.

* **Worker deleted:** A user deleted a worker.

* **Worker enabled:** A user enabled a worker.

* **Worker disabled:** An admin or workspace owner disabled a worker.

* **Worker deployment succeeded:** A user successfully deployed a worker.

* **Worker deployment failed:&#x20;**&#x41; user’s deployment of a worker failed.

* **Worker run completed:** A run of a worker completed after being triggered manually, by an automation, by a sync, by a webhook, or by a custom agent.

* **Worker run failed:** A run of a worker failed after being triggered manually, by an automation, by a sync, by a webhook, or by a custom agent.

* **Worker secret upserted:** A user created or updated a worker secret.

* **Worker secret deleted:** A user deleted a worker secret.

* **Worker environment pulled:** Configured environment variables were pulled for a worker.

* **Worker access granted:** A user granted someone access to a worker.

* **Worker access role updated:** A user updated someone’s access role for a worker.

* **Worker access revoked:** A user revoked someone’s access to a worker.

## Account events

* **Login:&#x20;**&#x57;hen and from where a user has logged in.

* **Logout:&#x20;**&#x57;hen and from where a user has logged out.

* **Password set:&#x20;**&#x41; user created a password.

* **Password cleared:&#x20;**&#x41; user cleared their password.

* **Password changed:&#x20;**&#x41; user changed their password.

* **MFA SMS toggled:&#x20;**&#x41; user updated their MFA via SMS text messages settings. Learn more[ here](https://www.notion.com/help/two-step-verification)

* **MFA TOTP toggled:** A user updated their MFA via a TOTP (time-sensitive one time passcode) app. Learn more [here](https://www.notion.com/help/two-step-verification)

* **MFA backup code toggled:&#x20;**&#x41; user updated their MFA backup code settings.

* **Email changed:&#x20;**&#x54;he email of a user was changed.

* **Picture changed:&#x20;**&#x54;he profile photo of the user was changed.

* **User deleted:&#x20;**&#x41; specific user account has been deleted.

* **Granted support access:&#x20;**&#x41; user’s account was granted Notion support access.

* **Revoked support access:&#x20;**&#x41; user’s account was revoked Notion support access.

* **Name changed:** A user has updated their account's preferred name.

* **User suspended:&#x20;**&#x41;n admin has suspended a managed user account.

* **User reactivated:** An admin has unsuspended a managed user account.

**Note:&#x20;**&#x49;f you are trying to find a deleted user or a user who has changed their name to a new name, the best way to do this is through an exported audit log.

## Teamspace events

* **Member added to teamspace** A user added another user to the teamspace. Will specify “as Teamspace owner” if user is invited as a teamspace owner.

* **Member removed from teamspace:** A teamspace owner has removed a teamspace member from the teamspace.

* **Group added to teamspace:** A user added a permission group to the teamspace.

* **Group removed from teamspace:** A teamspace owner has removed a permission group from the teamspace.

* **Member joined teamspace:** A user joined an open teamspace.

* **Member left teamspace:** A user left a teamspace.

* **Teamspace created:** A user created the teamspace.

* **Teamspace archived:** A teamspace owner archived a teamspace.

* **Teamspace restored:** A teamspace owner restored a teamspace.

* **Teamspace name changed:** A user updated the teamspace’s name.

* **Teamspace description changed:** The teamspace description has been changed.

* **Teamspace icon changed:** The teamspace icon has been changed.

* **Teamspace privacy type changed:** A teamspace owner has changed the teamspace privacy type.

* **Teamspace default toggled:** A user enabled or disabled a teamspace as a default teamspace.

* **Teamspace creation setting toggled:** A user has enabled or disabled the ability for everyone in the workspace to create a teamspace.

* **Teamspace Members default permission updated:** The default page permissions of teamspace members have been changed.

* **Everyone in workspace default page permission updated:&#x20;**&#x54;he default page permissions of everyone at workspace have been changed.

* **Member teamspace role updated:** A teamspace owner has updated a teamspace member’s role in the teamspace.

* **Custom permissions updated for a member in the teamspace:** A teamspace owner modified access to a teamspace member.

* **Custom permissions updated for a group in the teamspace:** A teamspace owner modified access to a group.

* **Teamspace invite access changed:&#x20;**&#x41; user has updated settings for who can invite teamspace members.

* **Teamspace disable guests toggled:** A teamspace owner has enabled or disabled the ability to add guests to a teamspace.

* **Teamspace export toggled:** A teamspace owner has disabled or enabled exporting for a teamspace.

* **Teamspace public page sharing toggled:** A teamspace owner has switched public page sharing on/off for a teamspace.

* **Teamspace sidebar editing toggled:** A teamspace owner has enabled or disabled the ability for users to change the teamspace sidebar section.

* **Enabled teamspaces:** A user has enabled the teamspaces feature on a workspace.

## Form events

* **Form response created:** A form response was submitted.

* **Form created:** A user created a form.

* **Form edited:** A user updated a form’s content.

* **Form viewed:** A user viewed a form.

* **Form permission updated:&#x20;**&#x41; user updated a form’s permissions.

## Data source events

* **Data source created:** A user, an integration, or an external AI tool created a new data source in a database.

* **Data source moved to trash:** A user or an integration moved a data source to Trash.

* **Data source deleted from trash:** A user deleted a data source from Trash.

* **Data source restored from trash:** A user or an integration restored a formerly deleted data source from Trash.

* **Data source moved:** A user moved a data source from one database to another.

* **Data source page-level access rule updated:** A user added, removed, or changed a page-level access rule for a data source.

* **Data source permanently deleted:** A data source was permanently removed from Trash. This can be done by a user, but it can also be done automatically by Notion after 30 days, or within a custom time frame on Enterprise Plans.

* **Database schema edited:** A user, integration, or external AI tool added, removed, or changed properties in a data source schema.

## Organization events

These events cover your whole organization instead of a single workspace. They only appear in the organization audit log. To view them, open the workspace picker at the top of the organization audit log and choose `Organization`.

Organization events aren't sent to your SIEM through the Custom SIEM connection.

**Organization and membership**

* **Organization created:** An organization was created.

* **Organization name changed:** An organization owner changed the organization's name.

* **Organization owner added:** A user was made an organization owner.

* **Organization owner removed:** A user's organization owner role was removed.

* **Workspace added to organization:** A workspace was added to the organization.

* **Workspace removed from organization:** A workspace was removed from the organization.

* **Organization verified an email domain:** An email domain was verified for the organization.

* **Organization unverified an email domain:** An email domain was removed from the organization's verified domains.

* **Organization’s request to claim a domain had its status updated:** The status of a domain claim changed.

**Security and sign-in**

* **SAML configuration created / deleted:** An organization owner created or deleted a SAML configuration.

* **Toggled enable SAML for all spaces in the organization:** An organization owner turned single sign-on on or off.

* **Toggled enforce SAML for all spaces in the organization:** An organization owner turned SAML enforcement on or off.

* **Auto-create accounts on sign-in toggled:** An organization owner turned automatic account creation on or off.

* **IDP metadata URL updated / IDP metadata XML updated / IDP metadata XML removed:** An organization owner updated or removed IdP metadata.

* **Toggled require SAML authorization for workspace access:** An organization owner changed whether SAML authorization is required to access workspaces.

* **IP allowlist created / updated / deleted:** An organization owner changed which IP addresses can access the organization.

* **IP restrictions toggled:** IP restrictions were turned on or off.

* **IP restriction enforcement mode changed:** The enforcement mode for IP restrictions was changed.

* **Toggled require MFA for guest workspace access:** The extra sign-in step required for guests was changed.

**Managed users**

* **All managed users logged out / A managed user was logged out by an admin:** An admin logged out one managed user, or all managed users at once.

* **All managed users’ passwords cleared / A managed user’s password was cleared by an admin:** An admin cleared the password for one managed user, or all managed users at once.

* **Ability for managed users to edit their profile information updated:** An admin changed whether managed users can edit their own profiles.

* **Ability for managed users to join external workspaces updated:** An admin changed whether managed users can join workspaces outside the organization.

* **Session duration for managed users updated:** An admin set or changed how long managed users stay signed in. Device-specific limits are logged as **Device-scoped session duration for managed users updated**.

* **Workspace creation setting updated:** An admin changed whether managed users can create new workspaces.

* **Default new workspace region updated:** An admin changed the region where new workspaces are created.

**Organization-wide workspace settings**

* Each organization-wide setting has its own event that ends in "toggled for the organization", for example **AI toggled for the organization** or **“Disable export” toggled for the organization**. It’s logged when an organization owner changes a setting that applies to every workspace in the organization.

**AI provider API keys**

* **AI provider credential created / rotated / deleted:** An organization owner added, rotated, or deleted an API key for an AI provider.

**Legal holds**

* **Legal hold created for organization:** A legal hold was created.

* **Legal hold released for organization:** A legal hold was released.

* **Legal hold name updated for organization:** A legal hold was renamed.

* **Legal hold member added / removed:** A member was added to or removed from a legal hold.

* **Legal hold export content created:** The content covered by a legal hold was exported.

* **Legal hold content summary exported:** A summary of a legal hold was exported.

**Bots**

* **Organization token created:** An organization token was created.

* **Organization token updated:** An organization token was changed, including being renamed, having its access changed, or being deleted.

Work done with an admin token is recorded under the matching event above. For example, releasing a hold with the API shows up as **Legal hold released for organization**, and logging someone out shows up as **A managed user was logged out by an admin**. The admin bot is listed as the actor.

**Admin roles**

* **Custom admin role created / updated / deleted:** An organization owner created, changed, or deleted an admin role.

* **Admin role assigned:** An organization owner gave a member an admin role.

* **Admin role revoked:** An organization owner removed a member's admin role.

**Audit log**

* **Organization audit log exported:** A user exported the organization audit log.

## Custom Agent events

The audit log records key Custom Agent configuration and access changes so Enterprise admins and security teams can track who created or modified an agent, what it has access to, and how its settings changed over time. These events are categorized under Workspace events.

**Configuration events:**

* **Agent draft created:&#x20;**&#x41; Custom Agent draft was created in the workspace.

* **Agent updated:** An agent's name, description, or icon was changed.

* **Agent instructions updated:&#x20;**&#x41;n agent's instructions page was edited.

* **Agent model settings updated:** The model selection for an agent was changed.

* **Agent integration added/removed/updated:** A connection was added to, updated, or removed from an agent.

* **Agent Notion access added/removed/updated:** The pages or databases an agent can access were changed.

* **Agent web access updated:** Web access was enabled or disabled for an agent.

* **Agent trigger added/removed/updated:** A trigger was added, removed, or changed on an agent.

* **Agent credit limits updated**: the credit limit for an agent was set, removed, or changed.

* **Agent published:&#x20;**&#x41; Custom Agent was published and made available to workspace members.

**Access events:**

* **Agent permissions updated:&#x20;**&#x53;haring permissions for a Custom Agent were changed.

* **Agent enabled/disabled:** An agent was enabled or disabled.

* **Agent deleted:** A Custom Agent was deleted.

* **Agent restored:** A deleted Custom Agent was restored.

**Run events:**

* **Agent was triggered**: A Custom Agent run was started (by a trigger, schedule, or manually).

* **Run completed**: A Custom Agent run finished successfully.

* **Run failed**: A Custom Agent run did not complete due to an error.

**Page and content events:**

* **Agent created a page / edited a page / deleted a page:** When a Custom Agent creates, edits, or deletes content during a run, these actions are recorded as standard page events in the audit log attributed to the agent. The human who triggered the run is also captured in the event metadata.

**Workspace settings events**

* **Custom agent creation policy updated:** The workspace policy controlling who can create Custom Agents was changed.

* **Default agent credit limit set / removed:** The workspace-wide default credit limit for Custom Agents was set or removed.

* **Group agent creation policy updated:** The Custom Agent creation permissions for a specific member group were changed.

**Note:** Recording what an agent did during a specific run is not included.

## Export your audit log

Export your audit log as a CSV to analyze it or use it in external tools. When the export is ready, you’ll receive an email with a download link.

### Export organization events

1. Open the workspace switcher and select `Manage organization`.

2. Select `Data & Compliance` → `Audit log`.

3. Select `Organization` in the picker.

4. Select `Export` and choose `Last 30 days`, `Last 60 days`, `Last 90 days`, or `Last 1 year`.

Organization exports include all organization events in the selected range. Other filters aren’t applied. To export workspace events, select the workspace and follow the workspace export steps.

### Export workspace events

1. Select the workspace name, then select `Settings` → `Audit log`.

2. Optionally filter by person or agent, event, teamspace, or related events.

3. Select `Export`, then choose `Last 30 days`, `Last 90 days`, `Last 1 year`, or `Custom range`.

4. For a custom range, choose the dates and select `Export custom range`.

5. Review the confirmation and select `Export`. The export includes the current workspace filters.

The export menu determines the date range, not the `Date` filter. Exports can include up to 365 days of history and have a two-hour delay from the live audit log. Export regularly if you need to keep older data.
