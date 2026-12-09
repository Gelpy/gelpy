---
sidebar_position: 8
title: Rating
description: How both parties rate each other after the closing, when ratings show, and how the team reviews comments.
---

# Rating

After the closing, each party rates the other once: 1 to 5 stars, an optional comment of up to 280 characters, and up to 4 photos of up to 300 KB each.

:::note Status

Built and running in the test environment, not yet released. In production the marketplace is off.

:::

## For users

- Each party sees the other's rating once both have rated, or 14 days after the closing. Rating closes at 14 days.
- A comment shows only after the team's review.
- A Gelper sees a client's average only from 3 ratings on.
- The public profile shows the Gelper's average and the approved comments, newest first, with no client name.
- Clients see their own average in «Tus estrellas como Gelpie».
- Rating photos are seen by the rated person and the team; a Gelper's photos about a client go to the team only. They are never public. The author removes one in one tap: its file is deleted at once and its row within 7 days.

## For developers

### Data

`booking_ratings` holds the author (`client` or `gelper`), the stars, the comment, the review state (pending, published, or withheld), the reviewer, and a flag that leaves a rating out of the average.

### Routes

| Route | What it does |
|-------|--------------|
| `POST /api/v1/bookings/:id/rating` | Rates the other party. A second rating answers 409, and so does a Gelp that is not closed |
| `GET /api/v1/me/ratings/summary` | The person's own average |
| `GET /api/v1/gelpers/:id` | The Gelper's profile, with the rating and the published comments |

### Review in the console

The review needs `ratings:read`, `ratings:read_comments`, and `ratings:moderate`. A team member can:

- Publish or withhold a comment. Withholding needs a reason from a closed list, and a comment is never withheld for being negative.
- Leave a rating out of an average, with a reason.
- Delete a comment and keep its stars.

## Not there yet

- Public replies to a comment.
- Editing or deleting your own rating.

## Related pages

- [QR closing](./qr-closing.md)
- [Directory and photos](./directory-photos.md)
- [Admin console](../product/console.md)
