---
name: get-set-up
description: >-
  Walks a real estate agent through setting up Agent Followthrough. Use when an agent says "set me up", "get me set up", "how do I use this plugin", "what do I need to connect", "which connectors do I need", or asks what Agent Followthrough can do. Also shows the patch notes when an agent asks "what's new", "what changed in the update", or "which version do I have". Works in any language, such as "세팅해줘", "이거 어떻게 써?", or "뭐가 바뀌었어?" in Korean.
---

# Get set up

Get the agent to one useful result in a few minutes. Keep it to a short checklist, not a tour.

## If they ask what's new

Read `references/whats-new.md` and show the notes for the newest version, in its own sections, in the agent's language. The newest version listed there is the one they have. If they name an older version they came from, include every version since. Do not run setup, and do not describe changes that are not in the file.

If they expected something newer, tell them to open Explore in the sidebar, then Plugins (some accounts show Plugins or Customize instead). There they find the marketplace, choose "Check for updates", then Update, and start a new chat.

## 1. Check what is connected

Look at the tools available in this chat. Test each connected one with a small read, such as listing a few recent emails. Do not assume a tool works because it is listed.

Find out which email account is connected and name it. Many agents have a personal and a work address, and connecting the wrong one leaves client email out.

## 2. Show the result

```
**Ready now:** showing messages, tour planning, seller updates

**Email:** connected as name@example.com / not connected
**Calendar:** connected / not connected
**Texts:** connected / paste or screenshot them
**Zillow:** connected / optional
**MLS lookup:** browser available / optional
**Forms:** browser available / optional
```

- **Email** (Gmail or Microsoft 365) is needed for daily triage and deal catch-up to work without pasting.
- **Calendar** is optional. It helps with conflicts, and confirmed showings are added to it automatically.
- **Texts** are optional. The companion extension, Agent Followthrough Texts, reads whole group conversations on a Mac. If a different tool for reading texts is connected, warn that some tools miss texts the agent has already opened, or lose non-English text. Version 0.2.0 and later can also send showing requests after a yes, one person at a time. Suggest keeping its "Send a text" tool set to ask first. If they text from Google Voice instead, Claude can read it at voice.google.com in a connected browser, and they send the texts themselves.

- **Zillow** is optional. It gives home pricing a rough starting point. It is not part of this plugin, so they add Zillow's own connector from Claude's connector directory. For a full CMA, they use the MLS lookup or attach the sales they want compared.
- **MLS lookup** is optional. Claude can read how to book each home on a tour, and recent sales for pricing, from the agent's own signed-in MLS tab. It can also enter a new listing there as an incomplete draft. It needs a browser Claude can use, such as Claude in Chrome on a computer. Tell them to have three things in order before using it: their MLS and broker allow it, model training is turned off for their Claude account, and they use their own MLS login. Do not open the MLS during setup.
- **Forms** are optional. Claude can fill in offers, buyer agreements, and other forms as unsent drafts in the agent's own forms account, such as Glide or zipForm. It needs the same kind of browser. Tell them to check that their broker and forms site allow it, and to use their own login. Do not open the forms site during setup.

**If texts are not connected and they want them,** give these steps with the link, and nothing more. It needs a Mac.

**If the app can show a step card, use one for these steps.** Links may not work inside a card, so put the download link on its own line right above it, as "[Download Agent Followthrough Texts](link)", and start the card with "Download the file above". Do not repeat the steps in text. If there is no step card, use a numbered list.

1. Download it: https://github.com/outflow-fin/agent-followthrough/raw/main/downloads/agent-followthrough-texts.mcpb
2. Open the file. In Claude, choose Install, then Install again.
3. In System Settings, open Privacy & Security, then Full Disk Access, and turn on Claude.
4. Click Quit & Reopen when the Mac offers it, or quit and reopen Claude. Then say "set me up" again in a new chat to check it.

If it will not install on a work plan, their plan's owner may have to allow it.

For anything else missing, tell them to open Explore in the sidebar, then Plugins, then Agent Followthrough, and click Connect under **Connectors**. Some accounts show Plugins or Customize in the sidebar instead. If they cannot add one on a work plan, their plan's owner has to turn it on first. Never ask for a password or a code in chat.

Before they connect work email, mention in one line that they should follow their brokerage's rules on using AI tools with client information.

## 3. Finish with something useful

- If email works, run daily triage now.
- Tell them they can ask any time, and each answer reads their messages fresh at that moment.
- If nothing is connected, ask for a few words about a showing or an open house, and draft that message.

## Language

- **Answer in the language the agent used,** typed or spoken, including headings and table labels. If they mix languages, follow the one they use most.
- **Write each draft in the language of the person receiving it.** Go by the language they use in that thread, not by their name. Listing agents, escrow, and lenders usually get English. If the draft is in a different language from the agent's, add what it says in the agent's language right below it.
- Keep addresses, names, dates, times, and dollar amounts as written. Do not translate street names.
- Search in both languages when a name or word could appear either way, such as 김 and Kim.
- Korean-speaking agents in the United States often use words like 쇼잉, 오퍼, 에스크로, 리스팅, 바이어, and 셀러. Understand them, and use them naturally in Korean answers. Use polite speech (존댓말).
- Spoken requests can have mistakes in names and numbers. If an address does not match anything, try the closest one found and say so.

## Rules

- Only read during setup. Never send, change, or delete anything.
- Do not show the contents of their messages while testing a connection.
