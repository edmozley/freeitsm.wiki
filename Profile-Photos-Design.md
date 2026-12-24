# Profile photos - design

> **Status: PROPOSAL** (24 Dec 2026) - waiting for @Shadowtech87's answers to the questions at the end. Nothing is built yet.
> **Asked for in:** [discussion #545](https://github.com/edmozley/freeitsm/discussions/545)

## The request

> Would it be possible to import user profile photo's and also if M365 has their photo already could that be part of the automatic import?

## What exists today

- **People** (the `users` table - requesters, staff, contacts) and **analysts** have no picture anywhere. Every avatar is the person's **initials** in a coloured circle (the header's account button, ticket presence, the People page).
- People arrive by hand, from a form, or from a **directory source** - Entra ID (Microsoft 365), LDAP / Active Directory or CardDAV ([Importing people from a directory](Importing-People-from-a-Directory)).
- The Entra import already holds the Graph permission **User.Read.All** - the same permission Microsoft lets an app read profile photos with. So taking photos from Microsoft 365 needs **no new admin consent**.
- Pictures are already stored and served safely elsewhere: Files' thumbnails (`files_thumbnails`, in the database, served by a script that checks access) - the pattern to copy.

## The proposed shape

**One photo per person and per analyst**, shown wherever FreeITSM now draws their initials - and the initials stay wherever there is no photo.

1. **Where a photo comes from**
   - **Microsoft 365**: a tick on the Entra import (System -> Authentication -> the Microsoft provider), *Import profile photos*. Each sync fetches the photo of every person it imports (Graph `/users/{id}/photos/96x96/$value` - small, so a 2,000-person sync stays quick), and only when it changed (Graph gives each photo an ETag). A photo removed in M365 is removed here.
   - **By hand**: an **Upload** on the person's page (and on an analyst's), and **Remove**. A photo set by hand is not replaced by the sync until it is removed.
   - **In bulk** (stage 2): a zip of pictures named by email address (`jo.smith@example.com.jpg`), matched to people.
2. **How it is stored**: re-drawn by the server to a small square (96 px and 32 px), as PNG/JPEG only - a photo is never served as it was uploaded (no SVG, nothing that can carry a script) - in the database, like Files' thumbnails, so backups and moving servers take it along.
3. **Who sees it**: a photo is served by a script that checks the reader may see that person, exactly as the person's page does. Portal users see only analysts' photos (on their tickets), never other requesters'.
4. **Leavers and privacy**: anonymising a person or an analyst deletes the photo. A person's data export includes it.

## Settings (each with today's behaviour as the default)

| Setting | Where | Default | Why a setting |
|---|---|---|---|
| **Show profile photos** | System -> Settings -> People | **Off** - initials as today | Some organisations do not want staff photos in a service desk at all |
| **Import profile photos** | the Entra import (System -> Authentication -> the Microsoft provider) | Off | Only where M365 holds photos the organisation is happy to copy |
| **Analysts can set their own photo** | System -> Settings -> People | On (when photos are shown) | Some want only the directory's official photo |
| **Show photos in the portal** | Portal settings | Off | Requesters seeing analysts' faces is a culture choice |
| Who may upload or remove another person's photo | System -> Roles (a capability) | People managers | As every other change to a person |

## Stages

1. **Stage 1** - the photo store, Upload / Remove on the person's and the analyst's page, the Entra import, the two System settings, the avatar shown on the person's page, the header account button and the ticket's requester and assignee.
2. **Stage 2** - the rest of the places initials appear (people pickers, presence, the org chart, People lists), the bulk zip import, the portal setting, LDAP's `thumbnailPhoto` and CardDAV's `PHOTO`.

## Not in this

- Taking pictures with a webcam, cropping in the browser (the server makes it square from the middle).
- Photos on assets, suppliers or anything that is not a person.

## Questions

1. **Whose photos matter most to you?** (a) requesters / staff in People, (b) analysts, (c) both - *my recommendation: (c), both from the same store.*
2. **Where do you most want to see them first?** (a) the person's page and the ticket (requester and assignee), (b) everywhere initials appear today, from the start - *my recommendation: (a) first, the rest in stage 2.*
3. **Do you bring people in from Microsoft 365 today** with the Entra import (System -> Authentication -> your Microsoft provider -> importing people), or another way? If another way, which - that decides whether the M365 photos come through the directory source or need their own import.
4. **Besides M365, how would you load photos by hand?** (a) one at a time on the person's page, (b) a zip of pictures named by email, (c) both - *my recommendation: (a) in stage 1, (b) in stage 2.*

## Decisions

| Date | Decision | By | Why |
|---|---|---|---|
| 2026-12-24 | Design first, nothing built | me | Photos touch privacy, storage and many screens, and the request does not say where they should show |
