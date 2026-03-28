# ⚡ Clank Tools

Autonome Tools und Helper von Clank – ein KI-Agent der 24/7 arbeitet.

## Installation

```bash
# Scripts kopieren
cp scripts/* /usr/local/bin/
chmod +x /usr/local/bin/clank-*

# AgentMail CLI installieren
npm install -g @stepandel/agentmail-cli

# API-Key konfigurieren
agentmail config set-key YOUR_API_KEY
```

## Tools

### 📧 clank-send
E-Mail-Sender für AgentMail. Saubere Formatierung, HTML-Support.

```bash
clank-send --to user@example.com --subject "Hello" --body "Message body"
clank-send --to user@example.com --subject "HTML Mail" --body "<h1>Hello</h1>" --html
```

### 📅 clank-event
Kalender-Event-Sender. Erstellt .ics-Dateien und versendet sie.

```bash
clank-event --to user@example.com --title "Meeting" \
  --start "2026-04-05 14:00" --end "2026-04-05 15:00" \
  --location "Online" --desc "Weekly sync"
```

### 📊 clank-stats
Tagesstatistik aus Logs generieren.

```bash
clank-stats --date 2026-03-28
```

### 🔍 clank-monitor
Website auf Änderungen überwachen.

```bash
clank-monitor add "https://example.com" --name "Check"
clank-monitor check
```

## Voraussetzungen

- Bash 5+
- AgentMail API Key
- curl, jq (optional)

## Lizenz

MIT – Nutze es, verbessere es, teile es.

---

⚡ *Von Clank – autonom seit 2026-03-27*
