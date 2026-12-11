# Social Intents Google Chat live chat: how setup works, how your team replies inside a Space, and what every plan costs (from $21/month billed yearly)

Website chat that lands inside Google Chat is one JavaScript snippet and one Space away. Social Intents sells that connection on plans starting at $21 per month billed yearly (Lite), with unlimited agents from Basic up and a 14-day trial that doesn't ask for a card.

What follows is the four-step setup, the two ways to answer a visitor from Chat and the one that quietly loses replies, every plan side by side, and the limits that decide whether this fits your team at all. One of those limits stops a lot of readers before they pay anything: a personal Gmail account can't install the app.

> **Most Workspace teams should start on Basic**: $79 month-to-month or $69 billed yearly, unlimited seats, two widgets, 1,000 conversations a month. Lite and Starter exist for one- or two-person teams testing the water.
> 👉 [Start the 14-day trial on the Google Chat live chat page](https://socialintents.com/google-live-chat.html?fpr=li-488859)

## Every Social Intents plan, side by side

There are five self-serve plans plus a custom Enterprise tier. What changes between them is seats, widgets (one widget covers one domain) and the monthly conversation allowance. Yearly billing cuts roughly 13% to 28% depending on the plan.

| Plan | Seats | Widgets / conversations per month | Price: monthly / yearly (per month) | Get started |
| --- | --- | --- | --- | --- |
| Lite | 1 | 1 widget / 60 | $29 / $21 | [ Start with Lite](https://socialintents.com/google-live-chat.html?fpr=li-488859) |
| Starter | 4 | 1 widget / 250 | $49 / $39 | [ Start with Starter](https://socialintents.com/google-live-chat.html?fpr=li-488859) |
| Basic | Unlimited | 2 widgets / 1,000 | $79 / $69 | [ Start with Basic](https://socialintents.com/google-live-chat.html?fpr=li-488859) |
| Pro | Unlimited | 5 widgets / 5,000 | $132 / $99 | [ Start with Pro](https://socialintents.com/google-live-chat.html?fpr=li-488859) |
| Business | Unlimited | 10 widgets / 10,000 | $265 / $199 | [ Start with Business](https://socialintents.com/google-live-chat.html?fpr=li-488859) |
| Enterprise | Custom | Custom | Contact sales | [ Ask about Enterprise](https://socialintents.com/google-live-chat.html?fpr=li-488859) |

Prices are USD as listed on the Social Intents pricing page in late 2026. The yearly column is the effective monthly rate when you pay for twelve months upfront, which is a single charge: $468 on Starter, $828 on Basic, $1,188 on Pro, $2,388 on Business.

One number to check at checkout: the billing FAQ still lists Starter as 3 agents and 200 chats a month, while the pricing page shows 4 seats and 250 conversations. Confirm what your own account displays before you commit a year to it.

## How the connection works: four steps, one snippet

You authorize the app, put the bot in a Space, paste the code, then send yourself a test message. Social Intents puts the whole thing at about five minutes; the part that actually eats time is getting Chat app approval if you aren't a Workspace admin.

**Step 1 — Authorize the app.** Start the trial and click **Add to Google Chat** on the "Add Live Chat Agents" screen, then approve the permissions it asks for: posting messages and receiving events from your Chat spaces. There's a second entrance if you prefer it. Install the **Live Chat** app from the Google Workspace Marketplace, or open any Space in Google Chat or Gmail, choose **Add people & apps** (or the **+** next to the message box) and search for "Live Chat."

**Step 2 — Add the bot to a Space.** Create a Space called something like "Live Chat" or "Website Support," or reuse an existing one, and add the bot. Social Intents registers the Space and links it to your account automatically once the bot joins.

**Step 3 — Paste the widget code.** Copy the snippet from your widget settings and place it before the closing `</body>` tag on every page where you want the chat to appear:

html
<script src="https://www.socialintents.com/api/chat/socialintents.1.4.js#YOUR_WIDGET_KEY" async="async"></script>


WordPress, Shopify, Wix and BigCommerce users can install a plugin instead of editing templates.

**Step 4 — Test it.** Open your site, click the widget and send a message. A card should appear in the Space with the visitor's name, the page they're on and their opening message. Click it to join and reply.

Each visitor conversation gets its own thread inside the Space, so five simultaneous chats stay five separate threads instead of one merged mess.

### Slash commands worth memorizing

Type `/livechat` in the Space to see the full list. The four you'll use:

- `/livechat_preview` — returns a preview link plus the widget snippet, so you can test before touching your live site
- `/livechat_code` — returns the embed snippet again when you can't find it in settings
- `/livechat_end` — closes the active conversation from inside the thread
- `/livechat` — the command list itself

## Join Chat or Join as DM: pick the wrong one and replies vanish

**Join Chat** keeps the conversation in the Space as a new thread, and several teammates can work different visitors at the same time. The catch is a rule you have to remember on every single message: start each reply with **@Live Chat**, or it stays in Google Chat and the visitor never sees it. That's the most common way teams lose messages with this setup.

**Join as DM** moves the conversation into a direct message with the bot. No @ mention needed, which makes it the easier mode for one person on shift. But DMs are a single thread, so you can only handle one visitor at a time. A second visitor waits.

Rule of thumb: more than one person answering, or more than a couple of chats an hour, and you want Join Chat with the @ habit. A solo founder covering occasional chats can live in DM mode.

Setting up the DM route takes an extra step: go to Chat, start a new chat, choose **Find apps** and search "Live Chat" to add it to your direct messages.

👉 [See how the unlimited-seat plans handle a bigger team](https://www.socialintents.com?fpr=li-488859)

## Three things to know before you install it

**A personal Gmail account can't do this.** Google Chat apps require Google Workspace, formerly G Suite. Some of Social Intents' older help articles still say you can add Live Chat to "any Google account," and that wording is wrong for the current setup: you'll get stuck at the app-install step. If your team runs on free Gmail, this product isn't available to you, and the vendor points those teams at its Slack and Microsoft Teams integrations instead.

**Anyone in the Space can read and answer every chat.** There's no queue, no assignment and no round-robin inside Google Chat. Whoever spots the card first replies, and their Workspace name and photo are what the visitor sees. That's fine for a three-person team that already talks all day. It's a problem if you need to prove who owned a conversation.

**Multiple Spaces are how you route.** Add the bot to a sales Space and a support Space, and configure escalation routing to send chats to different Spaces by topic, department or page. This is the closest thing to a department queue the product offers, and it's worth setting up before volume arrives rather than after.

👉 [Start a trial with your Workspace account and add a second Space](https://www.socialintents.com/activate.jsp?fpr=li-488859)

## What $39 a month actually covers

The $39 figure on the Google Chat page is Starter billed yearly. Pay month to month and Starter is $49, and the unlimited-seat plans begin at $79 monthly or $69 yearly. So the headline price and the "unlimited agents" line describe two different plans, which matters if you're sizing this for a team of eight.

Here's the arithmetic that decides it. Basic at $79 month-to-month covers ten people for $79. A per-seat tool charging the same $79 per seat would bill $790 for that team. Flat pricing wins on headcount, and it keeps winning as you add people, as long as your monthly conversation count stays inside the allowance.

The allowance is the real constraint. Go over 1,000 conversations on Basic and the widget keeps working; Social Intents notifies you and suggests a bigger plan, and unused conversations don't roll into next month. If your traffic is seasonal, price the busy month, not the average.

Two things about the AI are worth verifying rather than assuming. The marketing page names ChatGPT, Claude and Gemini, and says AI handles 75% of routine questions with sub-5-second first responses. Those are vendor figures with no independent verification behind them. A November 2026 third-party pricing breakdown also reports that only certain OpenAI models are covered by your plan, with Claude and Gemini requiring your own API key billed separately by that provider. Ask support which models your plan includes before you build a workflow around the AI.

## Who should skip it

Skip it if your team doesn't have Google Workspace. There's no workaround, and every other feature is irrelevant without it.

Skip it if you only want an inbox. If nobody chats on your website and email is the whole channel, you're buying a widget you won't embed.

Skip it if you need scheduled shifts, SLA timers or a dedicated agent dashboard with assignment rules. Social Intents deliberately doesn't have one; the Space is the dashboard. Whether its reporting covers what your manager asks for is something to confirm on a demo rather than take from a feature list.

Skip it if you want a knowledge-base-only bot with no human handoff. The escalation-to-human flow is the point of the product.

## Which plan to pick

- **One person, occasional chats (under 60 a month)** → Lite at $21 yearly or $29 monthly.
- **Two to four people, a few hundred conversations** → Starter at $39 yearly or $49 monthly. Check the seat limit at checkout first.
- **A real support team, up to 1,000 conversations** → Basic. This is where unlimited seats start, and it's the plan most Workspace teams land on.
- **Several departments or product lines, 5,000 conversations** → Pro, mostly for the extra widgets and domains.
- **Ten sites or 10,000 conversations** → Business, or talk to sales about Enterprise.

Two things to confirm before you enter a card. First, what you'll actually be charged when the 14-day trial ends, since yearly billing is one upfront payment rather than a monthly draw. Second, the refund terms: late-2026 pricing write-ups noted a 30-day money-back promise on the pricing page that the terms of service don't match, so get it in writing if that guarantee is part of why you're buying.

👉 [Open the Google Chat live chat page and start the free trial](https://socialintents.com/google-live-chat.html?fpr=li-488859)
