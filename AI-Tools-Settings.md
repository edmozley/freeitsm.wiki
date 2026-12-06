# 🧰 System → AI tools

*After 6.0.3. Developer notes: [How AI fits together - which tools each door may use](How-AI-Fits-Together#which-tools-each-door-may-use---system--ai-tools). Every tool is listed in the [AI tools dictionary](AI-Tools-Dictionary).*

A **tool** is one ready-made question FreeITSM knows how to answer for an AI - *"what is due today?"*, *"who uses Visio?"*, *"where has request 812 got to?"*. When someone asks [Talk](Talk) a question, or mentions **Warbot** in a [War Room](War-Room) channel, the AI picks the tools that answer it; FreeITSM runs each one as the person asking and sends the answer to the AI provider set up for Talk or Warbot, which writes the reply.

**System → AI tools** chooses which tools Talk and Warbot may use - so you decide what reaches that provider.

> This is not about who may see what. Module access, companies and departments already decide that, for every tool - a tool only ever answers with what the person asking could open on screen. This page is about what leaves your install.

## Choosing the tools

1. Go to **System → AI tools** (administrators only).
2. Every tool is listed, grouped by module, with what it answers and a tick for **Talk** and one for **Warbot**.
3. Untick a tool you do not want answered through the AI provider, or tick one you do, and click **Save**. It applies to the next question - nobody needs to sign out.

**Defaults** puts every tick back to how it starts (nothing is saved until you click Save). Each change is written to the system log with who made it.

## What starts on and what starts off

| | Talk | Warbot |
|---|---|---|
| An ordinary tool (counts, states, dates, names of things) | on | on, if it is safe for a channel |
| A tool marked **Sensitive** - personal details or ticket text (`person_summary`, `starters_upcoming`, `case_status`) | **off** | never offered |
| A tool added by a later release | appears by itself - on, unless it is sensitive | the same |

Before ticking a sensitive tool, check your agreement with the AI provider covers personal data, and whether it keeps or trains on what it is sent.

## Warbot and channels

Warbot answers in a channel, where everyone in it reads the reply, so it only has tools whose answers are safe for a whole room. A tool about one person's own work (*my tasks*, *my approvals*) or one person's details shows **Not for a channel** under Warbot, whatever is ticked. A few tools are the other way round - **Warbot only**, such as searching the channel's own messages.

If you untick a tool for Warbot, Warbot is not offered it, and a typed command for it (such as `/oncall`) says an administrator has switched it off.

## Why MCP is not here

Outside AI apps (Claude Desktop, ChatGPT...) use the same tools through the [MCP server](MCP-Server), but they bring their own AI, and different API keys go to different apps. So what each key may use is ticked **on the key** (System → API), including *Read people's details* and the two ticket-text ticks. Nothing on this page changes what an API key can do.

## Settings

| Setting | Where | Default |
|---|---|---|
| Which tools Talk may use | System → AI tools | every tool except the sensitive ones |
| Which tools Warbot may use | System → AI tools | every channel-safe tool |
