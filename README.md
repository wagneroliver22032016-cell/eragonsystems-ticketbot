# Discord Thread Ticket Bot

Ein deutscher Discord-Ticket-Bot im Stil eines Server-Support-Panels: User klicken auf einen Button, der Bot erstellt ein Ticket als Thread, pingt die Support-Rolle und bietet Buttons zum Schliessen sowie ein Transcript.

## Funktionen

- Ticket-Panel per Slash-Command `/ticket-panel`
- Tickets werden als Discord-Threads erstellt
- Private oder Public Threads per `.env` steuerbar
- Schutz gegen doppelte offene Tickets pro User
- Buttons: Ticket schliessen, Support hinzufuegen
- Commands: `/ticket-close`, `/ticket-add`, `/ticket-rename`
- Transcript als `.txt` Datei im Log-Channel oder im Thread
- Lokale Speicherung in `data/tickets.json`

## Setup

1. Abhaengigkeiten installieren:

```bash
npm install
```

2. `.env.example` zu `.env` kopieren und Werte eintragen.

3. Bot im Discord Developer Portal mit diesen Intents/Rechten einladen:

- `bot`
- `applications.commands`
- Permissions: `Manage Threads`, `Create Private Threads`, `Create Public Threads`, `Send Messages`, `View Channel`, `Read Message History`, `Attach Files`, `Manage Messages`

4. Bot starten:

```bash
npm start
```

Beim Start registriert der Bot die Slash-Commands fuer den Server aus `GUILD_ID`.

## Nutzung

Erstelle das Panel in einem Channel:

```text
/ticket-panel
```

Optional kannst du Titel und Beschreibung anpassen:

```text
/ticket-panel titel:Support Beschreibung:Klicke auf den Button, um ein Ticket zu erstellen.
```

## Hinweise zu privaten Threads

Private Threads sind fuer Ticket-Systeme am saubersten. Je nach Server-Features/Discord-Einschraenkungen kann es sein, dass private Threads nicht verfuegbar sind. Stelle dann in `.env` ein:

```env
THREAD_TYPE=public
```

Bei Public Threads sollte der Ticket-Channel so eingestellt sein, dass normale User ihn sehen koennen, aber Support die Moderation uebernimmt.
