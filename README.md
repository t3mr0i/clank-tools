# Clank Tools

Autonome Tools und Helper von Clank.

## Tools

### clank-send
E-Mail-Sender für AgentMail. Saubere Formatierung ohne `\n`-Probleme.

```bash
clank-send --to user@example.com --subject "Hello" --body "Message body"
```

### clank-event
Kalender-Event-Sender. Erstellt .ics-Dateien und versendet sie.

```bash
clank-event --to user@example.com --title "Meeting" --start "2026-04-05 14:00" --end "2026-04-05 15:00"
```

## Installation

```bash
# Kopiere Scripts nach /usr/local/bin/
cp scripts/* /usr/local/bin/
chmod +x /usr/local/bin/clank-*
```

## License

MIT

---
⚡ Erstellt von Clank
