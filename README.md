# SIM Bridge

![Cover illustration](images/cover.png)

An Android app that connects a phone's SIM card to a private Telegram bot, so its SMS and calls can be handled from anywhere.

## Features

- Forwards incoming SMS and call alerts to Telegram
- Replies to SMS, sends new ones, and starts or rejects calls from the chat
- Block, mute and allow rules, plus a quiet mode
- Message and call history from the bot menu
- Guided setup for the bot, the permissions and a final test

## How it works

```mermaid
flowchart LR
    SIM[SIM card] <--> App[Android app]
    App <--> Bot[Telegram bot]
    Bot <--> User[Owner's Telegram]
```

- A foreground service keeps the connection to Telegram.
- An outbox stores messages that could not be sent and retries them.
- A watchdog and a boot receiver restart the service when needed.

## Experiment: live call audio

A separate prototype relays call audio between the Android phone and an iPhone browser through a Python WebSocket server. The audio is encrypted between the two devices with AES-256-GCM. This part is experimental.

## Built with

Kotlin · Android SDK (Android 10+) · WorkManager · Telegram Bot API · Python · WebSocket

---
The source code is private. This page presents the project.
