# Agent Followthrough

Agent Followthrough helps residential real estate agents keep client communication from slipping. Ask in plain language and Claude finds what needs your attention, catches you up on a deal, plans a showing tour, prices a home, or drafts the message you were about to type.

It writes drafts for you to review and send. It acts in only two ways:

- **Texts and showing requests:** after showing you the exact words and who they go to, it can send texts through a connected texting tool, or book a showing in ShowingTime, once you say yes. It can also open a draft in Messages with everything filled in, so you just press Return. Emails are always drafts.
- **Your calendar:** when you check on showings, confirmed ones go on your own calendar. Tell it if you don't want that. It sends invites to other people only after a yes.

## What it does

| Skill | Ask something like |
|---|---|
| Daily triage | "What needs me today?" |
| Deal catch-up | "Catch me up on 123 Maple before my call" |
| Plan showings | "Set up a tour of these five homes for Saturday at 10" |
| Showing messages | "Confirm Saturday at 11 for 123 Maple" |
| Showing schedule | "Any replies on Saturday's showings?" |
| Home pricing | "Help me price 123 Maple before my listing appointment", "What should my buyer offer?", or "Should we drop the price?" |
| Seller updates | "Write the open house recap. 4 groups, one wants to come back" |
| Get set up | "Set me up" |

## Use your own language

Type or speak in the language you prefer, such as Korean, and Claude answers in it. Messages to other people are drafted in the language they use, with the meaning in yours below. For example: "토요일 쇼잉 어떻게 됐어?"

## Getting started

Say "set me up" and Claude checks what is connected and what is missing. Ask any time after that. Each answer reads your messages fresh, and nothing is stored ahead of time.

| Connector | Needed for |
|---|---|
| Gmail or Microsoft 365 | Daily triage and deal catch-up, unless you paste the messages |
| Google Calendar | Optional. Checks for conflicts, and holds your confirmed showings |
| Zillow | Optional, and not included here. Add it from Claude's connector directory for a rough price range |

Tour plans, showing messages, showing schedules from screenshots, and seller updates work right away with nothing connected.

You connect each account yourself from the plugin's Connectors tab. Connect the email address your clients use. On a Team or Enterprise plan, an owner may need to turn the connector on first.

If you have connected a tool that reads your text messages, the skills use that too. This plugin does not include one. The separate [Agent Followthrough Texts](https://github.com/outflow-fin/agent-followthrough/raw/main/downloads/agent-followthrough-texts.mcpb) extension for Mac reads iMessage, SMS, and RCS conversations, and can send one text at a time after your yes. If you text from Google Voice, Claude can read it in a browser it can use, where you are signed in. Otherwise, attach screenshots.

### Add your texts (Mac only)

1. Download [Agent Followthrough Texts](https://github.com/outflow-fin/agent-followthrough/raw/main/downloads/agent-followthrough-texts.mcpb).
2. Double-click the file and choose Install.
3. In System Settings, open Privacy & Security, then Full Disk Access, and turn on Claude. Apple requires you to do this yourself.
4. Quit and reopen Claude.

Nothing is needed on your iPhone. Your Mac has to be awake with Claude open.

## Before using MLS lookup

Claude can use your own signed-in MLS tab for two things: how to book each home on a tour, and recent sales for pricing a home. This needs a browser Claude can use, such as Claude in Chrome on a computer. It looks only at what that tour or that home needs, does not copy access codes, and changes nothing.

**Have these three things in order first:**

1. Your MLS and your broker allow it. MLS rules on AI tools differ, and this plugin cannot check them for you. The same goes for listing records you attach.
2. Model training is turned off for your Claude account.
3. You are signed in with your own MLS login, not someone else's. If you are helping another agent, use yours, and they make any ShowingTime requests from their own account.

Delete the chat when the work is done, since it holds MLS information until you do. Pricing notes saved as a document need deleting separately. If you would rather not use this, tell Claude how to book each home, or attach the sales you want compared.

## What it runs and where your information goes

The plugin is written instructions plus a list of three optional connectors that are also in Claude's own directory. It contains no code, runs no programs, and sends nothing to the author. A connector does nothing until you sign in to it. Claude reads only the email and messages you connect or paste, and the MLS pages described above, and handles them under your own Claude account and plan.

## Limits

- It can miss things. Check anything tied to a contract deadline against the contract itself.
- Home pricing writes private notes for you, not a report for your client. It gives a first price, asks up to five questions that only you can answer, and makes a client CMA only if you ask. It is an opinion for you to review, not an appraisal.
- It never changes anything in the MLS, and never accepts a website's terms for you.
- Sending needs a connected tool that can send texts, such as Agent Followthrough Texts. It can't attach photos or files, such as a business card.
- It does not give legal, tax, or lending advice.
- Its fair housing checks are a second look, not a legal review.
- Check drafts in a language you don't read with someone who does. Contracts and disclosures need your brokerage's own translation process.
- Follow your brokerage's rules on client information and record keeping before connecting client messages to any AI tool.
