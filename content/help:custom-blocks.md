---
title: "Create custom blocks in Notion (beta)"
emoji: null
description: "Learn how to build custom blocks, views, and pages in Notion."
url: "https://www.notion.com/help/custom-blocks"
key: "help:custom-blocks"
coverImage: null
category: "Explore developer tools"
categoryKey: "category:developer-platform"
---

* Creating custom blocks is currently in beta.

* [Claude.ai](http://Claude.ai) is not supported.

* ChatGPT works on desktop, but not on the web.

Custom blocks let you build interactive tools, like dashboards and tools for your team’s workflows. They’re powered by code and can connect to live Notion data. People who use a custom block can access only data they already have permission to access.

You can create three types of custom blocks:

* **Custom block:** Add an interactive block to a Notion page.

* **Custom view:** Add a code-powered view as a tab in a database.

* **Custom page:** Create a full-screen page with a custom interface.

## What you can build

Teams use custom blocks to build things like:

* **Org charts** that show your team structure using a people database.

* **Dashboards and charts** with options beyond Notion’s built-in charts.

* **Interfaces** tailored to your team’s workflows.

* **Custom forms** that collect the info you need.

## Before you start

Before you create a custom block, keep these things in mind:

* Custom blocks are available on Business and Enterprise plans, and your workspace needs to have [Workers](https://www.notion.com/help/run-custom-code-with-workers) turned on in order for custom blocks to work.

* You can create and edit custom blocks on Notion for desktop and the web. You can also build them on mobile using Notion AI.

* Who can create and use custom blocks:

  * **Build a new custom block:** To create one using a new [Worker](https://www.notion.com/help/run-custom-code-with-workers), you need permission to create Workers in your workspace.

  * **Add an existing custom block:** You need permission to edit the page and connect to the Worker that powers the block.

  * **View a custom block:** People with access to the page and its connected databases can view the block, including guests. Guests can’t create custom blocks.

Learn more about [custom block permissions](https://developers.notion.com/custom-blocks/guides/security) →

## Add a custom block

1. **Custom block:&#x20;**&#x4F;n any page, type `/custom`, then select the block you want to add.

2. **Custom view:** Open a database, select `Add view`, then choose **Custom view**.

3. **Custom page:** Create a new page from the sidebar or the create menu, then choose **Custom page**.

## Build your custom block

Choose the approach that works best for you to build a custom block:

* **With Notion AI:** Describe what you want, and Notion AI will build the block for you. When it's ready, the reply includes a button to open what you built: `Open block`, `Open page`, or `Open view`.

* **With a coding agent:** Use a coding agent, such as Claude Code or Codex, to build and deploy your block.

* **With code:** Build the block yourself with the `ntn` command-line tool and custom blocks developer kit, then publish it to your workspace.

## Connect your block to your data

A custom block stays connected to your live workspace data. Depending on what it's built to do, a block can:

* Read rows and properties from a connected database.

* Pull in other workspace info, like people and pages.

* Update in real time as your data changes.

People only see data they already have access to. Learn more about permissions for custom blocks in the [developer docs →](https://developers.notion.com/custom-blocks/guides/security#permissions)

## Who can see & change a custom block

To change who can see a block, change who can see the page or database it's on.

Custom blocks run code with access to private workspace data. Only add custom blocks from developers you trust.

## How custom blocks stay secure

* Blocks run in a sandbox separate from the Notion app. They access Notion data using the viewer’s permissions.

* Workspace owners control external network access. Some resources, such as Google Fonts and Notion-hosted media, are exceptions.

* Before a block loads, viewers approve the access it declares. Blocks that don’t access data can load without a prompt.

* On mobile, a block you haven't approved yet shows a `Review access` button on its card.

Learn more about [custom block security](https://developers.notion.com/custom-blocks/guides/security) →

## For IT & workspace owners

If your team uses a browser-isolation or security tool, add `notion-custom.com` to its list of allowed sites so custom blocks load correctly.

## For developers

Want to build your own custom block? Start with the [Custom Blocks overview](https://developers.notion.com/custom-blocks/overview) and the [security guide](https://developers.notion.com/custom-blocks/guides/security) on the Notion Developer Platform.

Learn more about [Notion's Developer Platform](https://www.notion.com/help/category/developer-platform) →


## FAQs

### Which plans include custom blocks?

Custom blocks are available on Business and Enterprise plans, and your workspace needs to have the feature turned on.


### Can I use custom blocks on mobile?

You can view custom blocks on mobile and build them with Notion AI. To edit them directly, use desktop or the web.

In the Notion app for iOS and Android, a custom block shows up as a card with its icon, name, and description. Tap the card to open the block full screen.


### Do custom blocks work with the public API?

The public API works with custom blocks and custom pages. Support for custom views is on the way.


### Can guests use custom blocks?

Guests can view custom blocks, but they can't create or change them.


### Do custom blocks use Notion credits?

Building or editing a custom block with Notion AI uses Notion credits. Using an external AI agent doesn’t use Notion credits, though the agent's own pricing may apply.

Viewing or using a custom block doesn’t use credits. A [Worker](https://www.notion.com/help/understand-pricing-for-workers) deploys the block when you create or update it. Workers are free during the beta.


### Where can I see usage?

For Worker usage, go to `Settings` → `Notion AI` → `Me` → `My Workers`.

For Notion AI usage, workspace owners can go to `Settings` → `Notion AI` → `Usage` → `Workers`.
