# The Work view

**Everything a task needs you to do, in one place** - the day it is for, how far along it is, its instructions, the Knowledge procedures it follows, its checklists and the forms it needs, with one **Complete** button.

*Asked for in [#190](https://github.com/edmozley/freeitsm/issues/190): "open the task and complete that work in one place". Design: [Task work view - design](Task-Work-View-Design).*

---

## Where it is

| Task window | The Work view is |
|---|---|
| Large window, **tabs** layout | the **Work** tab - and a task with work in it **opens on it** |
| Large window, **two columns** | the top of the wide column |
| Side panel | a section in line |

It appears when at least one of **Checklists on tasks**, **Forms on tasks** or **Procedures on tasks** is switched on (Tasks → Settings → Checklists). A task with none of them looks exactly as before.

**Open here** on the Work tab decides whether tasks with work in them open on that tab. It is your own preference; untick it and tasks open on Details as usual.

---

## What it shows

- **The day it is for** - for an occurrence of a repeating task, the date it was created for.
- **Progress** - *3 of 5 done*, counting every checklist step and every **required** form.
- **Complete** - moves the task to your first closed status, asking the same questions as the status box: who else is on it, and whether required work is still outstanding. Once it is done, the head says so.
- **Instructions** - the task's description, read-only (tabs layout; in the other layouts it is already on screen).
- **Procedures** - Knowledge articles, read in place (below).
- **Checklists** - as before, and each step now shows its **description** from the checklist template.
- **Forms** - as in [Forms on tasks](Forms-on-Tasks), and **Fill** now opens the form **in place**, inside the Work view. *Open in a new tab* is still there if you want more room. Saving or submitting updates the task at once.

---

## Procedures

With **Procedures on tasks** switched on, a task can reference **Knowledge articles** as its procedure: type in *Add a Knowledge article as a procedure…* and choose one. Each is shown in place, with its version and an **Open** link to Knowledge.

- **Knowledge's own access applies.** You can only add an article you can read. Someone who may not read it sees *A procedure you do not have access to* - not its title, not its text.
- **Repeating tasks:** every new occurrence follows the same procedures.
- **The text is kept.** When an occurrence is completed (or skipped), each article's title and text **as they stood at that moment** are kept with it, and the procedure says *Completed against version 4*. Editing the article afterwards never changes what an earlier occurrence was done against. This matters because an ordinary save in Knowledge changes an article in place - only *save as a new version* keeps the old text - so a version number alone could not promise the words.
- The same text is stored **once**, however many occurrences were done against it.

### In the evidence report

Each occurrence lists its procedures and the version it was completed against. A **Procedures used** section at the end shows each kept text once, with a short fingerprint (sha256) - to anyone who can read Knowledge; to anyone else, it says the text is kept but not shown. The attachments and comments CSV lists each procedure with that fingerprint.

---

## Related

- [Forms on tasks](Forms-on-Tasks) · [Repeating task evidence](Repeating-Task-Evidence) · [Checklists and SOPs](Checklists-and-SOPs)
- [Task work view - design (#190)](Task-Work-View-Design) · [Developer guide](Task-Forms-Developer-Guide)
