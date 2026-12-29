<p align="center"><img src="images/cover.png" alt="Illustration of a SIM card connected to a chat" width="720"></p>

<h1 align="center">SIM Bridge</h1>

<p align="center">Leave a phone at home and handle its SMS and calls from Telegram.</p>

<p align="center">
<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white">
<img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white">
<img alt="Telegram Bot API" src="https://img.shields.io/badge/Telegram-Bot_API-26A5E4?logo=telegram&logoColor=white">
</p>

## Overview

People who travel or carry two phones often need a SIM card that is somewhere else, for a bank message or a missed call. SIM Bridge runs on the Android phone that holds the SIM and connects it to the owner's private Telegram bot. No extra server is needed.

## App screens

The app is in Arabic, with a right-to-left layout and light and dark themes.

<table>
<tr>
<th>Home</th><th>Bot commands</th><th>Quiet hours</th><th>Privacy and backup</th>
</tr>
<tr>
<td width="25%" valign="top"><img src="images/home.png" alt="Home screen showing that the service is running, the last message time and the outbox"></td>
<td width="25%" valign="top"><img src="images/commands.png" alt="List of bot commands with short tips"></td>
<td width="25%" valign="top"><img src="images/settings-calls.png" alt="Settings for theme, quiet hours and urgent repeat calls"></td>
<td width="25%" valign="top"><img src="images/settings-privacy.png" alt="Settings for message history, verification codes and backup"></td>
</tr>
</table>

## Features

| Messages | Calls | Control |
|---|---|---|
| Receive SMS in Telegram | Caller name and number | Block, mute and allow lists |
| Reply from the chat | Reject from the chat | Quiet hours with automatic replies |
| Send to any number | Start a call on the phone | Phone, battery and connection status |
| Recent message history | Recent call history | Export and restore settings |

### Details that matter

- **Repeat callers get through.** During quiet hours, a second call within a few minutes is treated as urgent.
- **Verification codes do not linger.** Messages that look like a one-time code can be deleted from the chat after five minutes and kept out of the app's history.
- **Late messages are marked.** After an internet outage, a delayed SMS shows its original time.
- **A clean chat.** Menus update one message instead of filling the conversation.

## Bot commands

| Command | Action |
|---|---|
| `/menu` | Open the main menu |
| `/send` | Send an SMS |
| `/call` | Start a call on the phone |
| `/inbox` | Show recent messages |
| `/calls` | Show recent calls |
| `/quiet` | Set quiet hours |
| `/status` | Check the phone |
| `/cancel` | Cancel the current action |

## How it works

```mermaid
sequenceDiagram
    participant S as SMS sender
    participant A as Android app
    participant Q as Local outbox
    participant T as Telegram
    participant O as Owner
    S->>A: SMS arrives
    A->>Q: Save first
    Q->>T: Send when online
    T->>O: Message with a Reply button
    O->>T: Writes a reply
    T->>A: App receives the reply
    A->>S: Reply sent as SMS
```

## Engineering challenges

**Retrying until Telegram confirms.** Each SMS is saved on the phone before it is sent. It leaves the outbox only after Telegram confirms it, and WorkManager retries when the internet returns.

**Staying alive on Android.** The system can stop background apps. A foreground service does the work, a watchdog checks it about every 15 minutes, and a boot receiver starts it after a restart.

**Seeing calls without replacing the phone app.** The app uses Android's call screening service, so the normal dialer keeps working.

**Accepting only the owner.** Commands from any chat other than the linked one are ignored.

## Setup experience

A four-step wizard in Arabic guides the user:

1. Create a Telegram bot.
2. Link the owner's account.
3. Add a separate bot for calls, if wanted.
4. Grant the Android permissions.

## Privacy

Messages pass through Telegram, and bot chats are not end-to-end encrypted. The app says this on its first screen and is meant only for the owner's own SIM card. Phone numbers are masked in its event log.

## Technology

Kotlin · Android SDK · CallScreeningService · WorkManager · Foreground services · Telegram Bot API

---

<sub>The source code is private. I can walk through it in an interview. Not affiliated with Telegram. © 2026 Ahmed Bakroon. All rights reserved.</sub>
