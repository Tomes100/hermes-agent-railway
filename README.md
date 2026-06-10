# Hermes Agent Railway image

This repository builds a Railway-compatible Hermes Agent Docker image from the latest upstream `NousResearch/hermes-agent` source.

What it changes during the build:

- removes `VOLUME [ "/opt/data" ]` from the upstream Dockerfile because Railway rejects Dockerfile `VOLUME` instructions
- changes the default container command to `hermes gateway run`, so the service starts the Hermes gateway directly on Railway

The workflow runs daily and can also be triggered manually.

## Railway setup

Deploy this image:

```text
ghcr.io/Tomes100/hermes-agent-railway:latest
```

Attach a Railway Volume mounted at:

```text
/opt/data
```

Use Telegram webhook mode variables:

```env
HERMES_HOME=/opt/data
TELEGRAM_BOT_TOKEN=<from BotFather>
TELEGRAM_ALLOWED_USERS=<numeric Telegram user ID>
TELEGRAM_WEBHOOK_URL=https://${{RAILWAY_PUBLIC_DOMAIN}}/telegram
TELEGRAM_WEBHOOK_SECRET=<generate with: openssl rand -hex 32>
```

Also set the model/provider credentials Hermes needs, for example `OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, or your configured provider.

Railway public networking should route to the Hermes Telegram webhook port, normally internal port `8443`.
