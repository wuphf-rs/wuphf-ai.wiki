# wuphf wiki

wuphf bridges your chats between platforms. A typical setup mirrors every
WhatsApp and Instagram chat into its own topic of a Telegram forum group, so
you can read and answer all of them from Telegram. Replies, edits, deletes,
reactions, media, stickers, pins and mutes cross both ways.

It is built as **one logical message with many copies**: the Rust core knows
which platform messages are the same message. That is what makes replies,
edits and deletes land on the right copy, and what stops a bridged message
from echoing back forever.

```mermaid
flowchart LR
    wa[WhatsApp] <--> cwa[WhatsApp connector]
    ig[Instagram] <--> cig[Instagram connector]
    cwa <--> core["wuphf core<br/>routing · identity · storage"]
    cig <--> core
    core <--> ctg[Telegram connector]
    ctg <--> tg["Telegram forum group<br/>one topic per chat"]
```

Connectors are thin pipes, one per account. The core decides everything.

## Pages

| Page | What it covers |
|------|----------------|
| [Getting started](Getting-Started) | From a fresh checkout to a running bridge, step by step. |
| [Concepts](Concepts) | Messages and copies, conversations, rules, the owner, notices. |
| [Components](Components) | Every binary: what it does, what it supports, what it needs. |
| [Configuration](Configuration) | The full guide: every config file, tokens, rules, runtime settings. |
| [Operations](Operations) | Installing on a server, updates, backups, logs and owner notices. |
| [Troubleshooting](Troubleshooting) | Symptoms and their fixes. |
| [Development](Development) | The code layout, tests, and adding a connector or a feature. |

## Longer documents

- [Architecture](https://github.com/wuphf-rs/wuphf-ai/blob/main/docs/architecture.md): the identity, routing and storage model.
- [Connector protocol](https://github.com/wuphf-rs/wuphf-ai/blob/main/docs/connector-protocol.md): the gRPC contract every
  connector speaks.
- [Docker](https://github.com/wuphf-rs/wuphf-ai/blob/main/deploy/docker/README.md): the image, compose, data
  directories, first logins.
- [systemd deployment](https://github.com/wuphf-rs/wuphf-ai/blob/main/deploy/systemd/README.md): units, layout, first
  logins.
- [Releases](https://github.com/wuphf-rs/wuphf-ai/blob/main/release/README.md): making a release and the signing key.
- Per part: [Telegram](https://github.com/wuphf-rs/wuphf-ai/blob/main/connectors/telegram/README.md),
  [WhatsApp](https://github.com/wuphf-rs/wuphf-ai/blob/main/connectors/whatsapp/README.md),
  [Instagram](https://github.com/wuphf-rs/wuphf-ai/blob/main/connectors/instagram/README.md),
  [mediaconv](https://github.com/wuphf-rs/wuphf-ai/blob/main/providers/mediaconv/README.md),
  [wuphf-misc](https://github.com/wuphf-rs/wuphf-ai/blob/main/misc/README.md).
- The [README](https://github.com/wuphf-rs/wuphf-ai/blob/main/README.md), and the [plans](https://github.com/wuphf-rs/wuphf-ai/blob/main/plans/README.md) behind
  each feature.
