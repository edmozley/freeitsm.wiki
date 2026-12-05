# Knowledge Assistant

The assistant reads the tickets your service desk has already closed and tells you what your knowledge base is missing. Then it writes the first draft.

It lives at **Knowledge → Assistant**, and there is a second way in from a solved ticket (see [From a ticket](#from-a-ticket) below).

---

## The problem it solves

Every service desk answers the same questions over and over without writing them down. Not through laziness — because no single ticket ever feels big enough to be worth an article. You fix the shared mailbox for the eleventh time, close it, and move on, and nobody ever stands back and notices it was the eleventh time.

The assistant is the thing that stands back.

> *I read 340 closed tickets from the last 90 days. Your knowledge base is missing six things.*

Each of the six is a question your desk has genuinely answered several times, with nothing in the knowledge base that covers it:

> **Cannot open shared mailbox in Outlook** — asked 14 times · 3 May – 22 July

You can expand any of them and see the fourteen tickets, so you are never asked to take the assistant's word for it.

---

## Why it is allowed to say no

This is the most important thing to understand about the feature, and the reason it is built the way it is.

A ticket that reads *"reset the user's password and asked them to log in again"* is **not an article**. It records an action. It says nothing about why the account locked, how that was worked out, or what anyone should do next time.

An assistant that cheerfully turned that into an article would fill your knowledge base with padding. That is worse than an empty knowledge base: people search it, find something useless, and learn that searching is a waste of time. Deflection goes *backwards*.

So the assistant's first job is to **refuse**. It reads the ticket and decides whether there is an article in it at all. It is looking for at least two of:

- what actually caused the problem, not just what was done about it
- how the cause was identified — the diagnostic step, the error, the log line
- the specific fix, in enough detail that somebody else could repeat it
- how to confirm it worked, or how to stop it happening again

If it cannot find them, it says so, plainly.

### A refusal is not a dead end

When it refuses, it asks you two to four **specific questions about that ticket** — not a generic form:

> There is not enough here to write from. The ticket describes the resolution but not the cause or how it was diagnosed.
>
> - What was the exact error message in the backup job log?
> - How was it determined that the backup target was out of disk space?
> - What was the capacity before and after archiving?
> - Were other options considered before archiving to tape?

Answer what you can in the boxes, press **Try again**, and it writes the article from your answers. It treats them as authoritative — you were there and it was not — even where they contradict its reading of the thread.

This is the part that makes the feature work in practice. The analyst who wrote one line will happily type three sentences into a box. Thirty seconds, and now there genuinely is an article.

---

## What it drafts from

When a group of tickets is written up, the assistant always drafts from the **most detailed ticket in the group**, never the newest.

That split is deliberate and it is the whole design:

- the **thin** tickets prove the question is worth answering — that is what the count is
- **one good** ticket supplies the answer

So the eleven two-line "shared mailbox not working" tickets are what earns the article, and the one where somebody actually explained the permissions fix is what it is written from.

## What comes out

Articles are structured as **symptom → cause → resolution → how to check it worked**, with any section the tickets cannot support left out rather than padded.

Names, email addresses, phone numbers, job titles, individual machine names, IP addresses, ticket references and company names are **stripped**. Knowledge articles get published to a portal your customers can read, so the draft is written for that from the start. Product names, error messages, version numbers and file paths are kept — those are the entire point.

## Nothing is published automatically

Every draft is saved to your knowledge base **unpublished**.

- It appears in your article list with a **Draft** badge, so it is easy to find and finish.
- It is **not** visible on the self-service portal, in the web chat widget, or to the AI answers — every one of those requires a published article.
- You read it, edit it, and publish it when you are happy.

Once you publish, that gap stops being reported.

---

## The three states

| State | What it means |
|-------|---------------|
| **To write** | A recurring question with no article. The assistant is suggesting you write one. |
| **Written** | You drafted an article from it. Links straight to the article, and says if it is still a draft. |
| **Not needed** | You decided this does not want an article. |

**Not needed** is a real decision, not a snooze. Plenty of recurring questions genuinely should not become articles — a weekly report request, a door that needs a facilities visit. Once marked, it stays gone even as more tickets pile into it. **Bring back** undoes it if you change your mind.

---

## From a ticket

You do not have to wait for the assistant to notice. Finish a ticket and a **Write up** button appears in the ticket's action bar.

It runs exactly the same judgement, refusal and questions — so most of the time on a routine ticket it will tell you there is nothing to write, which is the correct answer. Use it when you have just solved something genuinely awkward and it is fresh in your head.

The button only appears when:

- the ticket is in a **closed** status — writing up a problem nobody has finished solving produces a half-true article
- you have access to the **Knowledge** module — it saves an article, so a tickets-only analyst never sees it

---

## From web chats *(after 5.19.0)*

When a web chat is handed to a person and they answer, that answer is knowledge the AI did not have. Turn on **Settings -> AI -> Assistant -> Suggest articles from web chats a person answered** and the Assistant gets a **From web chats** tab:

- every chat a person had to answer - once its ticket is closed or resolved (or, if you choose, as soon as a person has answered) - in the companies and departments you can see;
- **Write** runs the same engine as *From a ticket* on the chat's ticket: it says when there is no article there, asks you questions when the answer is thin, and is told never to include anything about the person who asked;
- **Improve** is for when an article *nearly* answered the chat - see [Improving an article from a chat](#improving-an-article-from-a-chat) below;
- **Not needed** sets a chat aside; **Restore** brings it back. Written chats move to *Written up*, pointing at their draft.

![From web chats in the Assistant](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/chat-learn-tab.png)

**Before a draft from a chat is saved, FreeITSM checks it** - in code, whatever the AI wrote - for the visitor's own name and email address, and for anything that looks like an email address, a phone number or an IP address. If it finds one it says what, and saves only if you confirm it is fine (a support mailbox, say). The draft is saved **unpublished**; you review and publish it. The next visitor with the same question then gets the answer from the AI.

### Improving an article from a chat

Often the knowledge base *nearly* had the answer - the article on the VPN exists, it just does not say what to do when the client says "authentication failed". A second article would split the answer in two; **Improve** adds it to the one that is there.

1. **Improve** on a chat lists the articles closest to what the visitor asked - only ones you can read. With search embeddings set up (Settings -> AI) each shows how close it is, from the same search web chat itself uses; without them they are ranked by the words they share with the question.

   ![Choosing the article to improve](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/chat-improve-pick.png)

2. **Improve** on one of them: the AI reads the chat and the article and proposes a revised version using the person's answer - or says there is nothing to add (the person did something *for* the visitor, like resetting their account; it was only about this one person; the article already says it; or it is about something else, when **Write** is the better choice). Then **Not needed** sets the chat aside, or **Back** lets you choose another article.
3. The current article and the proposal sit side by side, with a line saying what changed. The proposal is yours to edit - title and text - before you save.

   ![The article now, and the proposed version](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/chat-improve-before-after.png)

4. **Save** keeps the current text as a version, so it can be compared and restored under **Versions** like any other - nothing is lost. **A published article changes straight away**: that is the point of improving one, and why you read it first.

The same privacy check runs before saving; if the article changed since the AI read it (someone else saved it meanwhile), Save refuses and asks you to run Improve again, so their change is not overwritten. A chat from a confidential ticket is not sent to the AI unless Tickets -> Settings allows it.

### Seeing it work

Once an article has come from a chat, the tab counts the web chats it has **since answered without a person**:

![Hand-offs saved, on the From web chats tab](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/chat-learn-saved.png)

- the total sits above the list on every view; on **Written up**, each chat shows how many its article has answered since;
- a chat counts when that article was the **closest one** to the visitor's question (web chat's own search), it happened **after** the article came from here, nobody asked for, was offered or joined as a person, and it has been quiet for half an hour;
- it needs **search embeddings** (Settings -> AI) - without them web chat is given every article, so no single one can take the credit - and it counts from when *Suggest articles from web chats* was switched on.

It is a fair estimate, not proof: a visitor who got a good answer and a visitor who gave up both leave quietly. Read it as "these articles are being found and are not ending in a hand-off".

See [the design](Learn-From-Web-Chats-Design).

## Settings

**Knowledge → Settings → AI**, under *Assistant*.

| Setting | Default | What it does |
|---------|---------|--------------|
| Ask the same question this many times | 3 | How often a question must come round before the assistant mentions it. Lower it on a small desk where anything asked twice is worth writing down; raise it on a busy one. |
| How far back to read | 90 days | Older than this and the answer has usually changed anyway. |
| How close an existing article must be to count as covering a ticket | 0.75 | Higher is stricter, so more tickets count as gaps. |
| How alike two tickets must be to count as the same question | 0.82 | Higher makes tighter groups. Too low and unrelated tickets get lumped together. |

The last two only apply when an embedding model is set up — see below.

### Finding the gaps does not need an AI budget

The assistant runs in one of two modes, and it tells you which:

- **Matching on meaning** — with an embedding model set up (the same one Knowledge uses for search, on Knowledge → Settings → Embeddings: OpenAI, Azure OpenAI or your own server since 5.12.0), it compares what tickets and articles are actually *about*. Better, and it costs a small amount per ticket, once.
- **Matching on wording** — with no key at all, it compares the words in ticket subjects. Cruder, free, and still perfectly capable of telling you that you have answered "printer on the second floor keeps jamming" eleven times.

Only **drafting** needs a language model, and it reuses the Knowledge AI provider and key you have already set up rather than asking for a second one. You can give it its own key if you want its spend on a separate line.

---

## Who can do what

| Action | Needs |
|--------|-------|
| See the findings, draft, dismiss | Knowledge module access |
| Run **Look for gaps** | Knowledge module access + the *Manage embeddings* capability (it spends money) |
| Change the settings above | Knowledge module access + the *AI settings* capability |

Everything is scoped to your **active company**, exactly like the ticket list it is derived from. A recurring question in a company you cannot see is never reported to you.

---

## Before you start

The assistant needs three new database tables. Run **System → Database Verification** once after updating. Until you do, the page loads and simply says it has nothing to show — it will not break the Knowledge module.

---

## See also

- [Learn from web chats - design](Learn-From-Web-Chats-Design)

- [Knowledge Base](Knowledge) — the module itself
- [Knowledge Assistant Developer Guide](Knowledge-Assistant-Developer-Guide) — how it works underneath
- [AI Providers](AI-Providers) — configuring providers, models and keys
