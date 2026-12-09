---
sidebar_position: 4
title: Directory and photos
description: How clients browse Gelpers, what a public profile shows, client addresses, and how photos are stored and reviewed.
---

# Directory and photos

Explorar is where a client finds Gelpers, and the public profile is what the client reads before asking for a Gelp. Photos support both, and they are private by default.

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only. The review of work photos works in the console behind its permission.

:::

## Directory

- Explorar lists the active categories, with an optional district filter, and the Gelpers of a category: complete profiles in active categories only, with public fields only.
- Routes: `GET /api/v1/gelpers` and `GET /api/v1/gelpers/:id`.
- A Gelper has a unique alias. The public profile is reached by alias, and it is not indexed by search engines.
- A guest sees a profile photo only for Pro, and must pick a district first; without one, the list answers 400.

## Public profile

The profile shows «Acerca de», the hours and tags, the rate, the photo gallery, the approved comments, and a fixed bar with the rate and «Solicitar Gelp». «Nuevo» shows until the first review.

It never shows a phone, an email, an address, or the full name.

## Client addresses

- Up to 10 addresses, each with an alias, the street, an optional unit and reference, and an active district. One is selected.
- Routes: `POST /api/v1/me/addresses`, `DELETE /api/v1/me/addresses/:id`, `PUT /api/v1/me/addresses/:id/default`, and `POST /api/v1/me/addresses/:id/gps`.
- On Android, the phone confirms an address once by GPS. Only the date is stored, never the coordinates, and an edit clears it.

## Photos

### Storage and processing

- Private storage, in the United States jurisdiction, with no public address. Photos are served only through the API.
- The authorization is express and revocable. It is recorded with the version of the text, its SHA-256 hash, and the language.
- Work photos show no people or visible addresses, as the Gelper confirms.
- Each photo is at most 300 KB, with its longest side at most 1,600 px. All metadata, GPS included, is removed, and a thumbnail is made. The app compresses first, and the API processes the photo again.
- A work photo can have an optional title of up to 60 characters.
- Photos and personal attributes are masked in the web session replay.

### Quota

| Where | Photos |
|-------|--------|
| Work photos, Lite | 4 |
| Work photos, Pro | 8 |
| Work photos, Max | 16 |
| A rating | Up to 4 |
| A Gelp request | Up to 4 |

When a plan ends over its quota, the extra photos are hidden for 30 days and then deleted. They come back if the plan does.

### Routes

- `PUT` and `DELETE /api/v1/me/gelper-profile/photo`
- `POST /api/v1/me/gelper-profile/work-photos`
- `DELETE /api/v1/me/gelper-profile/work-photos/:id`

### Review and reports

- New photos and titles enter «Fotos de trabajos» in the console, and are reviewed within 2 business days.
- A team member removes a photo or its title with one of thirteen closed reasons, and the Gelper is told in the bell.
- Anyone can report a photo or a title, with or without a session:
  - `GET /api/v1/public/work-photo-report-reasons`
  - `POST /api/v1/public/gelpers/:alias/work-photos/:photoId/report`
  - The team closes a report with `POST /api/v1/admin/work-photos/:id/report/close`.
- A report hides nothing by itself; it moves the photo to the front of the review queue.
- The API runs the photo purge and drains the queue of objects to delete on fixed terms. A failing object does not block the queue.

## Not there yet

- Deleting stored objects that no row points to, which waits until a person reads one report pass.

## Related pages

- [Gelper profile](./gelper-profile.md)
- [Categories](./categories.md)
- [Rating](./rating.md)
