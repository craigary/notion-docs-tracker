---
title: "Set up auto-connect for Notion MCP"
emoji: null
description: "Learn how to turn on auto-connect for Notion MCP and manage who can use it."
url: "https://www.notion.com/help/set-up-auto-connect-for-notion-mcp"
key: "help:set-up-auto-connect-for-notion-mcp"
coverImage: null
category: "Notion AI"
categoryKey: "category:notion-ai"
---

Auto-connect lets admins connect AI tools like Claude and ChatGPT to Notion for everyone at once.<!-- --> Instead of each person approving the connection themselves, an admin sets it up once for everyone. Notion still checks each person's access and your workspace's admin settings on every request. You can set this up two ways: with your own identity provider, such as Okta, or by trusting Claude or ChatGPT to confirm who's on your team, so any single sign-on provider works.

You may also see auto-connect called enterprise-managed connections or enterprise-managed authorization.

## What to know before you start

* Your workspace needs to be on the <!-- -->Business or Enterprise<!-- --> plan.

* You'll choose one issuer, which is the system that vouches for your members:

  * **Your own identity provider**, such as Okta. Your Notion sign-in must run on that provider.

  * **Claude auto-connect**, which confirms who's on your team. Your Notion sign-in can run on any SAML single sign-on provider.

  * **ChatGPT**, which confirms who's on your team when you turn on enterprise-managed authorization for the Notion plugin. Your Notion sign-in can run on any SAML single sign-on provider.

* For the Claude path <!-- -->or the ChatGPT path<!-- -->, you'll also need SAML single sign-on set up in Notion (any identity provider works) and email domains verified by your Notion organization.

* The AI tool needs to support <!-- -->auto-connect<!-- -->. T<!-- -->oday, Claude and ChatGPT support it.

* To set this up, you'll need a Notion organization owner (or a workspace owner if your workspace isn't part of an organization) and a Claude <!-- -->or a ChatGPT admin<!-- -->. If you set up with Okta, you'll also need an Okta admin.

## How it works

Notion MCP normally asks each person to approve the connection between their app and their Notion account. With <!-- -->auto-connect<!-- -->, that approval step goes away for your team.

There are three ways this can work, depending on the issuer you pick.

**With your own identity provider (such as Okta):**

1. A member signs in to Claude with your company's Okta SSO.

2. When Claude needs Notion, Okta checks the rules your admin set and confirms the connection is allowed.

3. Notion checks that the request really came from Okta, matches the member to their Notion account, and gives Claude the same access to Notion that the member already has. Nothing more.

**With Claude as the issuer:**

1. A member uses Notion in Claude.

2. Claude checks that the person is a current member of your Claude organization using their email address. It doesn't check a sign-in at your identity provider or multi-factor authentication.

3. Notion checks that the member's email domain is verified by your organization, matches them to their Notion account, and gives Claude the same access to Notion the member already has. Nothing more.

**With ChatGPT as the issuer:**

1. A member uses the Notion plugin in ChatGPT.

2. ChatGPT vouches for the member using the email address on their ChatGPT account.

3. Notion checks that the member's email domain is verified by your organization, matches them to their Notion account, and gives ChatGPT the same access to Notion the member already has. Nothing more.

Members won't see a Notion approval screen. Each connection stays active for up to eight hours at a time, and Notion checks your workspace's settings on every request. If you remove someone's access in Okta or remove them from your Claude organization <!-- -->or ChatGPT workspace<!-- -->, they won't be able to start a new connection, but a connection that's already active can keep working until it expires. To stop someone's access right away, disconnect them in Notion.

## Set up auto-connect

First, choose your issuer. If you use Okta to sign in to Notion, follow the Okta steps below. If you'd rather have Claude confirm who's on your team, skip ahead to [set up Claude auto-connect](https://www.notion.com/help/set-up-enterprise-managed-connections-for-notion-mcp#set-up-claude-auto-connect-\(beta\)) below. <!-- -->If you'd rather have ChatGPT confirm who's on your team, skip ahead to set up auto-connect for the Notion plugin in ChatGPT.

Setting up with Okta takes three steps:

* Connect the apps in Okta

* Turn it on in Notion

* Turn on the connector in Claude

ChatGPT works with Okta Cross App Access too. The Notion steps stay the same. In Okta and in ChatGPT, set up ChatGPT in place of Claude.

## Connect the apps in Okta

An Okta admin can follow the steps below to connect Claude and Notion MCP:

1. In the Okta Admin Console, make sure SSO is turned on for both your Claude and Notion apps, and that Cross App Access is available.

2. Add the connection between Claude and Notion MCP, and assign the users or groups it should cover.

3. Note your Okta org's issuer URL (for example `https://acme.okta.com`). You'll enter it in Notion next.

For details, see [Configure Cross App Access](https://help.okta.com/oie/en-us/content/topics/apps/apps-cross-app-access.htm) in Okta's help center.

## Turn it on in Notion

A Notion organization owner (or workspace owner, if you're not using organizations) can follow the steps below to connect your Okta account to your Notion workspace:

1. Go to `Settings` → `Identity` → `Auto-connect`. If SAML is managed by a Notion organization, open the linked organization console.

2. Turn on enterprise-managed connections and confirm your Okta issuer URL. It must match the Okta address that runs your Notion SAML SSO.

3. Choose the one workspace this connection manages, then select `Turn on`.

## Turn on the connector in Claude

A Claude admin can follow the steps below to add Notion as an organization connector:

1. In Claude's admin settings, go to `Connectors` and add the Notion connector (`https://mcp.notion.com/mcp`).

2. Turn on `Enterprise managed authentication` for the connector.

3. Run the connection test. When all checks pass, members can use Notion in Claude right away.

## Set up Claude auto-connect

If you don't use Okta, you can have Claude confirm who's on your team instead. You set this up from Claude, and nothing is copied by hand.

Before you start, you'll need:

* The <!-- -->Business or Enterprise plan<!-- -->.

* SAML single sign-on set up in Notion. Any identity provider works.

  * If your organization has more than one SAML identity provider in Notion,

    `Connect Notion`

    can't pick one and stops with an error. Tell admins to contact Support.

  * An organization with one SAML identity provider can use Claude for one workspace. If that provider already manages another workspace, disconnect it there first.

* Email domains verified by your Notion organization.

* A Claude admin on a Team or Enterprise plan. This can be the same person as the Notion owner.

Setup starts in Claude, where a Claude admin follows these steps:

1. In Claude, go to `Organization settings` → `Connectors` → `Notion` → `Auto-connect`, then select `Set up`.

2. Choose `Claude-issued` as the identity source, then click `Connect Notion`.

3. Approve the connection in Notion. A Notion organization owner (or workspace owner, if you're not using organizations) approves, and one person can do both steps. An organization custom admin with permission to manage enterprise-managed connections can also approve. When you see

   `Trust Claude to connect members?`, pick the workspace this connection will manage, then click `Trust Claude`.

4. Back in Claude, click `Test connection`.

5. When every check passes, click `Continue`, choose who gets the connector, then click `Save`.

6. Members whose email domain is verified by your organization can now use Notion in Claude.

**Who can connect**

Only members whose email domain is verified by your Notion organization can connect, and their Claude email must match their Notion email. If a member can't connect, check that their domain is verified and their Claude and Notion emails match.

**One issuer per workspace**

Each workspace trusts one issuer at a time. To switch, first remove the current setup in Notion's Identity settings, then set up the new one. Each Claude issuer can connect to only one Notion workspace or organization.

You set this up from Claude, not by typing anything into Notion settings. Claude issuers that were pasted in earlier keep working. If `Connect Notion` doesn't work, contact Support.

## Set up auto-connect for the Notion plugin in ChatGPT

You can also have ChatGPT confirm who's on your team. OpenAI calls this managed authorization. It only applies to the Notion plugin in ChatGPT, which a ChatGPT admin can find in `Workspace settings` → `Plugins`.

Before you start, you'll need:

* The Business or Enterprise plan.

* SAML single sign-on set up in Notion. Any identity provider works.

* Email domains verified by your Notion organization.

* A Notion workspace owner (or organization owner) to save the issuer in Notion.

* A ChatGPT admin to turn on the setting in ChatGPT.

A ChatGPT admin starts the setup in ChatGPT:

1. Go to `Workspace settings` → `Plugins` → `Notion`.

2. Under **Managed authorization (Beta)**, select `Set up`.

3. Under **Choose identity source**, select `OpenAI`.

4. Copy the issuer URL. It looks like `https://auth.openai.com/issuers/&lt;id&gt;`.

5. Optional: Enter your Notion workspace ID under **Tenant ID**. If you enter an ID, it must match the workspace you select in Notion. Otherwise, members can't connect.

Next, a Notion workspace owner or organization owner saves the issuer in Notion:

1. In the org console, go to `General` → `Auto-connect`. Or, in workspace settings, go to `Settings` → `Identity` → `Auto-connect`.

2. Turn on **Auto-connect**.

3. Paste the issuer URL you copied from ChatGPT, then select `Turn on`.

Finally, a ChatGPT admin returns to ChatGPT:

1. Select `Run Test`.

2. When every check passes, select `Continue`, choose who gets the connector, then select `Enable` or `Enable and install`.

Members whose email domain is verified by your organization can now use Notion in ChatGPT without approving the connection themselves.

**Who can connect**

Only members whose email domain is verified by your Notion organization can connect, and their ChatGPT email must match their Notion email. If a member can't connect, check that their domain is verified and their ChatGPT and Notion emails match.

**One issuer per workspace**

Each workspace trusts one issuer at a time. To switch, first remove the current setup in Notion's Identity settings, then set up the new one. Members connected through the old issuer lose access right away. Each ChatGPT issuer can connect to only one Notion workspace or organization.

## Manage & monitor access

* **Turn it off any time.** Turn off the connection in `Auto-connect`. Notion blocks any new requests and disconnects members who were connected this way. If you set up with Claude, turn it off in Claude under Auto-connect → `Disable`. To stop trusting Claude completely, also turn it off in Notion. <!-- -->If you set up with ChatGPT, turn off **Managed authentication** for the Notion plugin in ChatGPT. To stop trusting ChatGPT completely, also turn off **Auto-connect** in Notion.

* **Remove one person.** Remove them from the connection in Okta so they can't reconnect. To end an active connection right away, disconnect the member from the *Disconnected members* list in Identity settings (or the MCP client roster). If you set up with Claude, remove the person from your Claude organization so they can't reconnect, then disconnect them in Notion to end access right away. Claude's directory sync removes deleted users, not suspended ones, so make sure the person is deleted from Claude. <!-- -->If you set up with ChatGPT, remove the person from your ChatGPT workspace so they can't reconnect, then disconnect them in Notion to end access right away.

* **Reusing an email address.** Notion matches members by email. Before you give a former member's email address to someone new, remove the former member's Notion account so the new person doesn't pick up their old access.

* **See who's connected.&#x20;**&#x4D;anaged connections appear in your workspace's connected AI apps list, marked with the *IdP-managed* badge.

* **Audit everything.&#x20;**&#x45;ach member's first managed connection is recorded in the [workspace audit log](https://www.notion.com/help/audit-log) and sent to your security monitoring tools if you've set up the audit log event stream.

## Troubleshoot the Claude setup

In Claude, click `Test connection` to check the connection. It runs a few checks, and each one points to what to fix.

| **Check**                     | What to do if it fails                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Eligibility                   | Claude decided this organization or connector can't use Claude as the issuer. Contact Claude support, or set up with Okta if Okta runs your Notion SSO.                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Discover authorization server | Claude couldn't read Notion's sign-in details. Contact Notion support. When the test passes, the authorization server shown should be [https://mcp.notion.com](https://mcp.notion.com/).                                                                                                                                                                                                                                                                                                                                                                                                              |
| Mint ID-JAG                   | Your Claude account has no email address, or you aren't a current member of the Claude organization. Fix the account in Claude and run the test again.                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Exchange for access token     | Notion refused the connection. Notion returns one general error, so check each of these:- Setup finished in Notion and wasn't later replaced by an Okta or ChatGPT setup.- SAML SSO is still set up in Notion.- A Notion account exists with your exact Claude email (aliases and secondary emails don't count).- That email's domain is verified by the same Notion organization that trusts Claude.- You're a member of the workspace, not a guest, and you aren't on the *Disconnected members* list.- If the workspace joined an organization after setup, set it up again from the organization. |
| Probe connector               | Notion issued a token but Notion MCP refused it. If your workspace only allows approved AI apps, add Claude to the list. Otherwise, contact Notion support with the connector name and the time.                                                                                                                                                                                                                                                                                                                                                                                                      |

## Troubleshoot the ChatGPT setup

If members can't use Notion in ChatGPT after setup, check each of these:

* The issuer URL saved in Notion is the one you copied from ChatGPT. It starts with

  `https://auth.openai.com/issuers/`.

* Setup finished in Notion and wasn't later replaced by a Claude or Okta setup.

* SAML single sign-on is still set up in Notion.

* A Notion account exists with the member's exact ChatGPT email. Aliases and secondary emails don't count.

* That email's domain is verified by the same Notion organization that trusts ChatGPT.

* The person is a member of the workspace, not a guest, and isn't on the Disconnected members list.

* If your workspace only allows approved AI apps, ChatGPT is on the list.


## FAQs

### Do members have to do anything?

No. Members just use Notion in Claude or ChatGPT, with no approval screen.


### What happens when someone leaves the company?

Remove them in Okta as usual, and they won't be able to start new connections. A connection that's already active can keep working for up to eight hours, so disconnect the member in Notion if their access needs to stop sooner. If you set up with Claude, remove the person from your Claude organization instead of Okta, then disconnect them in Notion to cut access right away. Claude's directory sync removes deleted users, not suspended ones, so make sure the person is fully deleted from Claude. <!-- -->If you set up with ChatGPT, remove the person from your ChatGPT workspace instead of Okta, then disconnect them in Notion to cut access right away.


### We already use Notion MCP with individual connections. What changes?

Members covered by the managed connection stop seeing approval prompts for Claude <!-- -->or ChatGPT<!-- -->. Individual connections from other AI tools keep working as before.


### Our Notion SSO doesn't run on Okta. Can we use this?

Yes. If you set up with Claude <!-- -->or ChatGPT<!-- --> as the issuer, that tool confirms who's on your team, so your SAML single sign-on can run on any identity provider. If you use the Okta path instead, Okta must be the provider that runs your Notion SAML SSO.


### What can Claude or ChatGPT access?

Claude <!-- -->or ChatGP&#x54;**&#x20;**&#x63;an access what each member can access in Notion. Auto-connect changes how the connection is approved, not what it can access. Your existing Notion MCP admin controls, like the allowed AI apps list, still apply.


### A member can't connect with Claude. What's wrong?

For a member to connect, two things must be true: their email domain must be verified by the same Notion organization that trusts Claude, and their Claude email must match their Notion email. Notion shows a general error that doesn't say which one failed, so check both.

A few other things can also block a member, like having no Notion account with that exact email, being a guest instead of a member, or being on the *Disconnected members* list. For the full list, see the Exchange for access token row in the troubleshooting table.


### A member can't connect with ChatGPT. What's wrong?

For a member to connect, their email domain must be verified by the same Notion organization that trusts ChatGPT, and their ChatGPT email must match their Notion email. Notion shows a general error, so check both.

A member also needs a Notion account with that exact email. They must be a workspace member, not a guest, and they can't be on the Disconnected members list. For the full list, see Troubleshoot the ChatGPT setup above.


### I see "this issuer is already connected to another workspace." What now?

That Claude <!-- -->or ChatGPT<!-- --> issuer is already attached to another Notion workspace or organization. Each Claude <!-- -->or ChatGPT<!-- --> issuer can connect to only one. Contact Support to sort it out.


### Which AI tools are supported?

Claude organization connectors <!-- -->and the Notion plugin in ChatGPT <!-- -->are supported. Support for more AI tools is coming.
