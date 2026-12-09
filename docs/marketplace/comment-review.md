---
sidebar_position: 8.5
title: Comment review
description: The life of a rating comment, from pending to published, withheld, or removed, and the AI review with a person as the fallback, its switch, its queue, and the author's request.
---

# Comment review

Every rating comment is reviewed before anyone sees it. Today a person on the team reviews each one. The AI review adds a first reader: an AI model publishes a comment, withholds it for one of four reasons, or leaves it to a person.

:::note Status

In progress. The person's review is in production. The database contract of the AI review is in staging; its API is in progress, and its switch ships `off`.

:::

## The states of a comment

```mermaid
stateDiagram-v2
  [*] --> pending: The rating is sent with a comment
  pending --> published: AI or a person
  pending --> withheld: AI or a person
  pending --> observed: AI only (it cannot decide, or it fails)
  observed --> published: A person
  observed --> withheld: A person
  withheld --> observed: The author asks once for a person (AI withhold only)
  published --> withheld: A person
  withheld --> published: A person
  withheld --> removed: A person
  removed --> [*]
```

| State | Meaning | Shown |
|-------|---------|-------|
| `pending` | Waits for its first review | No |
| `observed` | Waits for a person: the AI could not decide, or the author asked for a person's review | No |
| `published` | Approved | Yes, to whoever may see the rating |
| `withheld` | Not shown, with a reason from a closed list | No |
| `removed` | Final: the comment is emptied, and the stars are kept | No |

- Only a `published` comment is shown, whoever published it.
- A comment never goes back to `pending`, nothing leaves `removed`, and `removed` comes only from `withheld`.
- The database enforces every step: any other step is refused.

## Who decides: the review source

Each review step records its source:

| Source | Who | Rules |
|--------|-----|-------|
| `human` | A console member with the ratings permissions, named on the row | Any step except into `observed` from `pending` |
| `ai` | The API's AI review | Only out of `pending`, never with a named reviewer, only while the switch is on, and only on a comment written after the switch was turned on |

The database stamps the time of every review step. The API writes one audit event per step, so the history of a comment is in the audit, not on the row.

## The AI review

```mermaid
flowchart TD
  P[Pending comment, written after the switch went on] --> AI[AI model reads the text]
  AI -->|Follows the rules| PUB[published]
  AI -->|Sensitive data, other people's data, an outside contact, insults or threats| W[withheld, with its reason]
  AI -->|Unclear, possibly discriminatory, police or a crime| O[observed: a person decides]
  AI -->|Fails, times out, or answers outside the closed list| O
  W --> N[The author sees a notice in the app]
  N -->|Pedir revisión, once| O
```

### The rules

- **Publish** a comment that follows the rules. A comment is never withheld for being negative: good and bad comments are both shown.
- **Withhold** for one of four reasons, from a closed list: sensitive data (`sensitive_data`), data about other people (`third_party_data`), a contact to continue outside Gelpy (`off_platform_contact`), or insults or threats (`abuse_or_threat`).
- **Observe**, so that a person decides, when the answer is not conclusive (`inconclusive`), when the model asks for a person (`needs_human`), for example for what could be discriminatory or mentions the police or a crime, and when the model cannot be reached or fails (`ai_unavailable`).

The AI reviews the text only. It never changes the stars or the average, and the photos of a rating are still reviewed by a person.

### What the model receives

Only the text of the comment, up to 280 characters, with its stars and whether a Gelpie or a Gelper wrote it. Never an id, a name, the booking, or a district. The model is an AI model from Anthropic, reached through the same relay as the [assisted search](./assisted-search.md). Its answer is one of a closed set of outputs and never repeats the text.

### The switch

- `rating_ai_review` in the platform settings: `off` (every comment waits for a person, as before) or `on`. It is `off` in every environment until the team turns it on in the console.
- When it is turned on, the database stamps `rating_ai_review_on_since`. Only a comment written at or after that moment goes to the AI; an older one keeps the person's review, as the privacy policy promised when it was written.
- The API reads the switch on each run and treats it as `off` when it cannot read it.
- Each change writes the audit event `platform.rating_ai_review_changed`, with the old and the new value.

### The author's request

When the AI withholds a comment, its author sees a notice in the app with the reason, in plain words. From it, the author can ask once for a person's review, with an optional note of 1 to 500 characters:

- The comment moves to `observed` with the reason `author_request`. The AI's reason stays for the person who decides.
- Only a withhold by the AI can be appealed this way, and only once per rating.
- The note is personal data of the author. It is emptied if the comment is removed.
- The author can also write to Gelpy's privacy address, and gets an answer within 10 business days.

## The queue

The console's queue holds the `pending` and `observed` comments, oldest first, by pages. A member with `ratings:read`, `ratings:read_comments`, and `ratings:moderate` decides each observed comment: publish it, or withhold it with a reason. That person can also reverse any decision of the AI, and the step records who and when.

## Related pages

- [Rating](./rating.md)
- [Assisted search](./assisted-search.md)
- [Admin console](../product/console.md)
