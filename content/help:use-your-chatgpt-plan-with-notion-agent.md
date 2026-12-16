---
title: "Use your ChatGPT plan with Notion Agent"
emoji: null
description: "Connect your ChatGPT Plus, Pro, Business, or Go account to use your plan with Notion Agent."
url: "https://www.notion.com/help/use-your-chatgpt-plan-with-notion-agent"
key: "help:use-your-chatgpt-plan-with-notion-agent"
coverImage: null
category: "Notion AI"
categoryKey: "category:notion-ai"
---

If your workspace is on the Business or Enterprise plan and you have a ChatGPT Plus, Pro, Business, or Go account, you can connect your ChatGPT account to Notion. Once connected, [Notion Agent](https://www.notion.com/help/notion-agent) can use your ChatGPT plan instead of your Notion plan. You’ll use your ChatGPT plan only when you select a specific GPT model. The model picker shows which plan is in use before you send a message.

## Before you start

Each person connects their own ChatGPT account. Before you connect, check that:

* Your Notion workspace has a paid Business or Enterprise plan. Free trials don’t qualify.

* On Enterprise workspaces, owners control whether members can connect their ChatGPT plans. If `Subscription sharing` is off in `Settings` → `Notion AI` → `Controls`, the option to connect ChatGPT won't appear. Ask a workspace owner to turn it on.

* You're a member of the workspace (guests can't use this).

* You have a ChatGPT Plus, Pro, Business, or Go account.

* You’re using [Notion Agent](https://www.notion.com/help/notion-agent). This feature doesn’t work with [Custom Agents](https://www.notion.com/help/custom-agents).

* You're using Notion on the web or the desktop app. You can't connect from the Notion mobile app.

## Connect your ChatGPT account to Notion Agent

Connect your account in `Settings` or from the model picker.

**Connect from Settings**

1. Go to `Settings` → `Notion AI` → `Me`.

2. Under `Your credits`, select `Connect` next to ChatGPT.

3. Sign in to ChatGPT and allow Notion to connect to your account.

4. Return to Notion.

**Connect from the model picker**

1. In Notion Agent, open the model picker.

2. Under `Subscriptions`, select `Connect ChatGPT plan`.

3. Sign in to ChatGPT and allow Notion to connect to your account.

4. Return to Notion.

## How sessions work

After you connect your account, Notion Agent can use either your ChatGPT plan or your workspace’s Notion plan allowance. The model you choose determines which plan gets used. The model picker shows which plan is in use before you send a message.

* **Select a specific GPT model:** use your ChatGPT plan for the session.

* **Select Auto or a non-GPT model:** use your AI credits for the session. [Auto](https://www.notion.com/help/auto) draws on your Standard credits, and picking a non-GPT model yourself draws on your Select credits. Learn more about [Standard and Select credits →](https://www.notion.com/help/standard-select-and-notion-credits-eligible-features)

## If you run out of ChatGPT usage

If you hit the limit of your ChatGPT plan, Notion Agent will ask you to switch to your workspace’s [Notion credits](https://www.notion.com/help/category/notion-credits) to continue the session. When your ChatGPT usage becomes available again, Notion Agent will automatically switch back to your ChatGPT plan.

## Turn off ChatGPT funding or disconnect your account

You can stop using your ChatGPT plan without disconnecting your account, or disconnect your account from Notion entirely.

1. Go to `Settings` → `Notion AI` → `Usage`.

2. Under `Your credits`, find ChatGPT.

3. To stop using ChatGPT funding, turn off `Use your ChatGPT plan`. To remove your ChatGPT account from Notion, select `Disconnect`.

After you turn off ChatGPT funding or disconnect your account, your [Notion Agent](https://www.notion.com/help/notion-agent) usage will run on your Notion plan again.


## FAQs

### Does it work with every model?

No. You'll use your ChatGPT plan only when you select a specific GPT model. If you choose `Auto` or a non-GPT model, the session uses your workspace's Notion plan.


### Does it work with Custom Agents?

No. You can only use your ChatGPT account with [Notion Agent](https://www.notion.com/help/notion-agent).


### Why don't I see the option to connect to ChatGPT?

You'll see the option only when all of these are true:

* Your workspace has a paid Business or Enterprise plan. Free trials don't qualify.

* You're a member of the workspace, not a guest.

* You're using [Notion Agent](https://www.notion.com/help/notion-agent) on the web or desktop app.

* You have a ChatGPT Plus, Pro, Business, or Go account.

* Your workspace doesn't use its own OpenAI API key for Notion AI.

For Enterprise workspaces, a workspace owner must turn on `Subscription sharing` in `Settings` → `Notion AI` → `Controls` before members can connect their ChatGPT plans. If you don't see the option, ask a workspace owner to turn on `Subscription sharing`.


### I'm on a ChatGPT Business plan. Why can't I connect, or why did I hit a limit?

On a ChatGPT Business plan, your plan's admin decides which apps can use the plan and sets usage limits. If you can't connect, ask your admin to allow Notion. If you reach a limit, you can send a request to your admin to raise it.


### Why did my session use my Notion plan instead of my ChatGPT plan?

This can happen if you selected `Auto` or your ChatGPT usage ran out. In either case, [Notion Agent](https://www.notion.com/help/notion-agent) uses your workspace's Notion plan.


### For requests processed using a ChatGPT plan, do Notion’s agreements with its AI subprocessors still apply, or do the personal ChatGPT plan’s terms and data settings apply?

Notion’s agreements with its AI subprocessors still apply, including commitments that customer data is not used for training and applicable no-data-retention terms.


### Are conversations that use a ChatGPT plan saved to or shown in ChatGPT chat history or memory?

No. The ChatGPT connection is used only for billing and usage attribution.


### Does Notion AI’s standard data-retention policy still apply?

Yes. Notion AI’s data-retention policy applies, including no retention for Enterprise and 30-day retention otherwise.


### Can workspace owners see which members have connected a ChatGPT plan?

Workspace owners can use audit logs to see connection and disconnection events. Usage volume is not available.
