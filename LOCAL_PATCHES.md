# Local patches (luochaoxi)

This repository is the local MuseConnect deployment source, based on upstream znc15/MuseConnect v0.11.0, with all local DingTalk patches merged in. It is saved here so the local version is not lost when upgrading upstream.

## Local patch list

- DingTalk channel enhancements: card template/content, emotion reaction, follow-up messages, media handling, quote-text rendering, preview title.
- Proactive push late-replay (round-reply): replies that arrive after the original round are still delivered to the originating chat.
- Whitelist-off mode for the local deployment.
- Thinking-process display in chat replies.
- Dead-session rebuild: stale Muse sessions are rebuilt instead of failing the turn.
- 2026-12-15 fix: initialize _round_reply at the start of every event-loop iteration in muse/gateway.py (previously only assigned in the foreign-prompt elif branch, causing UnboundLocalError on proactive-push detection); fix watcher.py getattr(message, "round_reply") to getattr(msg, "round_reply") (NameError when proactive push was disabled).

## Not included

Runtime data, .env, cookies/credentials, backups and deployment-specific secrets are intentionally excluded. Copy .env.example to .env and fill in your own values. DINGTALK_CARD_TEMPLATE_ID / DINGTALK_CARD_CONTENT_KEY in docker-compose.yml are blanked and must be set locally.

Upstream: https://github.com/znc15/MuseConnect (v0.11.0)
