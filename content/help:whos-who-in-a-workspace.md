---
title: "Understand members vs. guests: roles & access in a workspace"
emoji: null
description: "Learn the difference between members, restricted members, guests, temporary members, and admins in a Notion workspace, and what each role can access."
url: "https://www.notion.com/help/whos-who-in-a-workspace"
key: "help:whos-who-in-a-workspace"
coverImage: null
category: "Sharing & permissions"
categoryKey: "category:sharing-and-collaboration"
---

A Notion workspace can include members, restricted members, guests, temporary members, and admins. Each role has a different level of access. These are the roles:

* Members

* Restricted members

* Guests

* Temporary members

* Workspace owners

* (Enterprise Plan only) Membership admins

* (Enterprise Plan only) Organization owners

Here's what each one can do.

## Members

Members are people in your company or organization, as identified by email domain, or people who need broader access to your workspace.

On paid plans, each member uses a paid seat. You can replace one member with another within your existing seats without changing your bill.

Members can't upgrade the workspace's plan themselves, but they can ask a workspace owner to do it. [Learn how to request an upgrade →](https://www.notion.com/help/upgrade-or-downgrade-your-plan)

## Restricted members

Restricted members share many capabilities with regular workspace members. They can create private pages, use Notion AI (respecting restricted members’ permissions), log in with SSO, be added to permission groups, and more. They can also ask a workspace owner to upgrade the workspace's plan. **They also affect your billing in the same way as adding a workspace member.**

There are a few ways that restricted members are different from regular workspace members, including:

* They need to be added to specific teamspaces and pages to be able to access them, including default teamspaces.

* They can’t create teamspaces.

* They can only share pages with members who have been added to the same teamspaces and pages as them.

* They can only @-mention members with whom they share access to a page or teamspace.

* They won't see `Connect` in `Settings`, and they can't use Connect to link other apps to Notion.

* They won't see agents in the workspace. They can't create Custom Agents, use them, or be given access to them.

* A workspace owner can turn off their ability to create new private pages. When it's turned off, they can't start new top-level private pages, but any private pages they already have stay available, and they can still work in the teamspaces and pages they've been added to.

You can find controls related to restricted members in `Settings`. Learn more: [Workspace security](https://www.notion.com/help/workspace-settings#workspace-security)

### Restricted members in teamspaces

The teamspace member role encapsulates both members and restricted members. This means that a restricted member can’t have a lower level of access than a regular member.

If you want to assign a lower level of access to restricted members in a teamspace, you’ll need to use permission groups or individual permissions. To do this:

1. Create a new IDP or permission group that includes all **workspace members** that should be part of the teamspace. For example, you could call it “Teamspace A members”.

2. Change the teamspace member’s access level to the level that you want to assign to **restricted members**.

3. Add the permission group (for example, “Teamspace A members”) to the teamspace, and give it the access level you’d like.

**How to give a restricted member teamspace access**

Restricted members only see a teamspace after someone adds them to it. There are two ways to do that:

1. Add them to the teamspace one at a time. Next to the teamspace name in your sidebar, click `•••` → `Add members`, then search for the restricted member and add them.

2. Add them through a permission group (recommended for more than a few people). Put the restricted members in a permission group, then add that group to the teamspace. New people you add to the group later get access automatically. [Learn how to create and manage groups →](https://www.notion.com/help/manage-who-can-create-database-syncs)

## Guests

Guests are individuals **external to your company or organization** who you invite into your workspace on a page-by-page basis. For example, guests could be:

* People who have a different organization email domain.

* Clients who you want to provide feedback on your work.

* Friends, family, or mentors that you want to have contribute to or review your work.

People who use your company's email address need to be members, not guests, even if you share a single page with them. Choose the `Restricted member` role when someone needs access to only part of your workspace.

Guests are for people outside your company. If a coworker on your company domain still has guest access, add them as a member. Learn how in [manage members & guests →](https://www.notion.com/help/add-members-admins-guests-and-groups)

### Guests vs. members

Guests share many capabilities with members, except:

* They can't be given workspace-wide access. They must be invited to individual pages in order to view them and their sub-pages.

* They can't be added to groups of members.

* They can't adjust workspace settings or billing information.

* They can't add new members to your workspace.

* They can't add new connections to your workspace.

Once a guest has requested to join your workspace as a member, they’ll be able to create private pages in your workspace.

## Temporary members

Temporary members are approved Notion Marketplace consultants who have been granted time-limited access to your workspace by an admin. They have the same access as regular members until their expiration date. Once that date passes, they lose access automatically.

* Temporary members don’t use a paid seat.

* Access expires automatically on the date set by an admin (up to one year).

* Admins can extend or remove access at any time.

* Only workspace admins can add temporary members.

To learn how to add a temporary member, see [Add a temporary member](https://www.notion.com/help/add-members-admins-guests-and-groups#add-a-temporary-member).

## Workspace owners

Workspace owners are admins who can manage workspace settings, delete a workspace, and manage other workspace owners, admins, members, and guests. Every workspace has at least one owner. Members can be turned into workspace owners.

Workspace owners also review upgrade requests from members and restricted members. Only an owner can approve a request and pay for the upgrade.

## Membership admins

Membership admin is a role that exists only in the Enterprise Plan. Membership admins can add or remove members from workspaces or groups, but they don’t have the ability to change workspace settings. Members in an Enterprise Plan can be turned into membership admins.

## Organization owners

If your organization has multiple workspaces in Notion, those workspaces can be brought together as one organization. Organization owners are able to view and manage all of their workspaces and members in one central place and apply settings across the board. Learn more about organization owners and [organization level controls](https://www.notion.com/help/organization-level-controls).

Organization owners can also hand off specific admin work to members without making them full organization owners. They can use a ready-made admin role or build a custom one with just the access level they choose. [Learn more in Manage your Enterprise workspace →](https://www.notion.com/help/enterprise-admins)

## Change a user's role

To change a member or guest’s role in a workspace, a workspace owner or a membership admin can:

1. Go to `Settings` → `People` or `Members` (depending on the plan).

2. Go to the `Members` tab or the `Guests` tab.

3. Open the dropdown next to the member’s role or the guest’s pages.

4. Depending on your plan, choose a role: `Workspace owner`, `Membership admin`, `Member`, or `Restricted member`.

If you’re looking to make someone an organization owner, you need to be an organization owner yourself. You’ll need to do the following:

1. Open your workspace switcher and select `Manage organization`.

2. In your organization settings, select the `People` tab → `Manage members`.

3. Select `•••` next to a member’s name → `Make organization owner`.

## Remove a user

To remove a member or guest from a workspace, a workspace owner or a membership admin can:

1. Go to `Settings` → `People` or `Members` (depending on the plan).

2. Go to the `Members` tab or the `Guests` tab.

3. Depending on the plan and who you’re trying to remove:

   * Open the dropdown for a member’s role or access level, then select `Remove from workspace`.

   * Open the dropdown for a guest’s pages or select `•••` next to a guest, then select `Remove` or `Remove from workspace`.

**Note:**

* When you remove a member from a workspace, that person will instantly lose access to the workspace, and pages from the `Private` section of their left sidebar will be hidden from view. If you invite that member back to the workspace, their private pages will be unhidden. When you add that member back using the same account, their private pages are unhidden automatically. There is no time limit for this.

* If the person rejoins within 30 days, a workspace owner can also restore the pages that were shared with them, their group membership, and their teamspace membership. <!-- -->See [Transfer content from a deprovisioned user →](https://www.notion.com/help/transfer-content-deprovisioned-user)

**Learn more**

* [Manage members & guests](https://www.notion.com/help/add-members-admins-guests-and-groups)

* [Notion pricing](https://www.notion.com/pricing)


## FAQs

### How can I decide whether to add an external user as a guest or a restricted member?

You can add someone as a guest if:

* They aren’t part of your company or organization.

* You don’t need to manage them through SCIM or permission groups.

* They only need access to a very specific list of pages.

You can add someone as a restricted member if:

* They need a broader level of access to your workspace, like the ability to interact with all pages in a teamspace.

* You want them to be able to use AI features in your workspace, with Notion AI respecting the restricted member’s permissions.
