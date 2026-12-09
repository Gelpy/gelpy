---
sidebar_position: 3
title: Notifications
description: The push notifications, emails, and SMS that Gelpy sends, and how people turn push on or off.
---

# Notifications

Gelpy tells people things in four ways: a push notification in the Android app, a notice in the app's bell, an email, and an SMS code. The technical side of push is in [Push notifications](../architecture/push.md).

:::note Status

Push is in production since 2026-11-08: in the Android app and in the admin console. The sign-up invitation email and the complaints book emails are in production since 2026-11-15. The notices about Gelps (push, email, and the bell) shipped with the marketplace in release 0.6.0 (2026-11-28). The planned changes are at the end of this page.

:::

## Who can do what

| Action | Gelpie or Gelper | Team |
|--------|------------------|------|
| Turn "Novedades de Gelpy" or the Gelp notices on or off | Yes, on Android | — |
| Receive a push | With the type on, on an Android device signed in to Gelpy | — |
| Receive account emails | Yes | — |
| Preview and send a push from the console | — | Yes |
| Read the history and refresh the delivery statuses | — | Yes |

## Push in the app

- There are two types of push:
  - "Novedades de Gelpy", news about Gelpy. It is promotional, so it is opt-in and starts off.
  - Notices about Gelps (`booking.updates`): a Gelp requested, confirmed, rejected, or cancelled. They are transactional, so they start on, and the person can turn them off. Their text never carries an address, a phone, an email, or the note of the Gelp.
- The switches are in Perfil, under Notificaciones.
- Android asks for the notifications permission when it is needed: on the onboarding step of Android 13 or newer, and when the person turns the switch on.
- Push works in the Android app only. The web version of the app has no notifications row. Push in the browser and on iOS are out of scope.
- "Cerrar sesión" also stops push to that device.

```mermaid
sequenceDiagram
  participant P as Person
  participant A as Android app
  participant G as Gelpy
  P->>A: Turns on Novedades de Gelpy
  A->>P: Android asks for the permission, if it can still ask
  P->>A: Allows it
  A->>G: Saves the choice
  A->>G: Registers this device
  A-->>P: The switch shows the saved value
```

## Sending from the console

- The team sends a push to one person, found by the exact email of the account, or to all Gelpies, all Gelpers, or both.
- Only people with the type on and an active device receive it. A person with two phones gets it on both.
- A send has a title, a short text, and the app screen that opens on tap.
- Before sending, the console shows how many people and devices it reaches. The push goes out only after the team member confirms.
- A console send is always a push, never an email.
- The history shows each send. Delivery statuses move from sent to delivered or failed when the history is read or when the team presses "Actualizar estados" (update statuses).

## The bell

The app's bell keeps the notices about the person's Gelps, with a count of the unread ones. The notices hold no free text or personal data. See [Bookings](../marketplace/bookings.md).

## Emails and SMS

- **Account emails**, never marketing: the confirmation link, the notice to the owner of an email that already has an account (only while sign-up is open), the sign-up invitation, password recovery, and the account-deletion acknowledgement and record. They follow the Gelpy brand, and a token in a link never reaches a server log.
- **Complaints book emails:** the copy of a claim, and the team's answer. See [Complaints book](./complaints-book.md).
- **Gelp emails:** each Gelp event, with the approved text, the day, and a button to the app, with no personal data or id in the link.
- **SMS:** only the code that verifies a phone.

## What the person sees when something fails

| Situation | What the person sees | What to do |
|-----------|----------------------|------------|
| The Android permission is blocked | The switch is locked, with a button to open the phone's settings | Allow notifications in the phone's settings |
| The switch cannot save | The switch goes back, with a message to check the connection | Try again with a connection |
| Using the web app | No notifications row | Use the Android app |

## Planned

- A send repeated by mistake goes out only once.
- Push in the receiver's language.

## Related pages

- [What works in production](./overview.md)
- [Push notifications](../architecture/push.md)
- [Admin console](./console.md)
