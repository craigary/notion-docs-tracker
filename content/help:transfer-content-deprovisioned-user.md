---
title: "Transfer content from a deprovisioned user"
emoji: null
description: "This article outlines how a workspace owner can transfer content from a member who has been deprovisioned from an Enterprise Plan workspace."
url: "https://www.notion.com/help/transfer-content-deprovisioned-user"
key: "help:transfer-content-deprovisioned-user"
coverImage: null
category: "Administer your workspace"
categoryKey: "category:enterprise-admin"
---

## When can a workspace owner transfer content?

When a user is deleted, deprovisioned, or leaves a workspace, they may leave behind pages they owned. This feature allows a workspace owner of an Enterprise Plan workspace to transfer this content to another, current user so the work isn't lost.

What happens to each page depends on who could see it:

* Pages only that person could see are moved to the recipient. They show up in the recipient's Private section, grouped under a new page called "Transferred pages of {name}."

* Pages they owned but had already shared with other people stay where they are. The recipient gets full access to each one, and a link to it is added to that same "Transferred pages of {name}" page.

Some pages aren't transferred:

* Pages that get their access from a parent page or teamspace, like most teamspace pages.

* Pages in trash.

* Pages the whole workspace already has full access to.

A workspace owner is able to reassign the content of a user who has recently left the workspace if:

* The user is not currently part of the workspace (they have been deprovisioned).

* The user had pages.

* The user’s pages were not already reassigned to another user.

* The user was part of the workspace fewer than 30 days ago.

* The workspace is on an Enterprise Plan subscription.

## Reassign content in Notion settings

1. Go to `Settings` and click the `Members` section.

2. Navigate to the `Recently left` users tab.

3. For the user who has been deprovisioned (the “recently left user”), choose the member who should receive their pages. Each person in the list shows their email next to their name, so you can tell apart two people who share a name.

4. In the confirmation window, select the `Transfer pages` button to continue.

5. Notion adds a new page called "Transferred pages of {name}" to the recipient's Private section. Pages only the departed user could see are moved inside it. Pages they'd already shared with others stay in place, and this page collects a link to each one. The recipient now has full access to all of these pages.

**Note:&#x20;**&#x41; user who has had all their pages reassigned will no longer be visible in the `Recently left` list.

## Reassign content using the Content Transfer API

Enterprise plan workspace owners can use the Content Transfer API to transfer pages from recently removed workspace members to another member. This API requires the same eligibility criteria mentioned [above](https://www.notion.com/help/transfer-content-deprovisioned-user#when-can-a-workspace-owner-transfer-content).

To use this API, Enterprise Plan workspace owners can:

1. [Create a new internal integration](https://www.notion.com/profile/integrations) with the `Transfer content` capability.

   ![hc: content transfer api](https://images.ctfassets.net/spoqsaf9291f/1xgJY9WrwhBD6kf9Uopl7l/0bd3f1489e482ae1cdbafab5143e3f94/content_transfer_api.webp)

2. Use the following API call for transferring content:

>
> `-H 'Authorization: Bearer <token>' \\`
>
> `-H 'Notion-Version: 2022-06-28' \\`
>
> `-H "Content-Type: application/json" \\`
>
> `-d '{ "from_user_id": <from_user_id>,"to_user_id":<to_user_id>}'`

* The `from_user_id` represents the removed user. If you’re using the SCIM webhook, the user\_id is included in the payload.

* The `to_user_id` represents the recipient of the transferred content. You can retrieve this user\_id by querying the Notion Public API using the [list users API endpoint](https://developers.notion.com/reference/get-users) or using the API provided by your Identity Provider. For instance, Okta provides the [listAppUsers API](https://developer.okta.com/docs/api/openapi/okta-management/management/tag/ApplicationUsers/#tag/ApplicationUsers/operation/listApplicationUsers). The [externalID](https://developer.okta.com/docs/api/openapi/okta-management/management/tag/ApplicationUsers/#tag/ApplicationUsers/operation/listApplicationUsers!c=200\&path=externalId\&t=response) of the appUser is the notion user ID.

> `curl '<https://api.notion.com/v1/users>' \\\\`
>
> `-H 'Authorization: Bearer '"$NOTION_API_KEY"'' \\\\`
>
> `-H "Notion-Version: 2022-06-28"`

3\. The API will return a failure response if the validation fails. Validations can fail if the from user is still in the workspace, or the workspace is not on the Enterprise Plan. If the validation passes, the API will return a success response and start processing the transfer. When the transfer is complete, transferred content should appear in the recipient's Notion content. The recipient will also receive an inbox and email notification.

## Restore a user's content and access

When you add a removed member back to the workspace using the same account, they automatically get access to their own private pages again. There's no time limit for this, and a workspace owner doesn't need to do anything extra.

The 30-day window applies only to restoring extra access. If the person rejoins within 30 days, a workspace owner can also restore the pages that were shared with them, their group membership, and their teamspace membership.

To restore that extra access:

1. Go to `Settings` → `People` or `Members` (depending on your plan) and add the member back to your workspace.

2. Once they're added back, select the arrow next to their name in the same settings to restore their shared pages, groups, and teamspaces.

**Note**: Only members can be restored this way. If someone was added back as a guest, or isn't back in the workspace yet, you won't see the restore option next to their name.
