# Grok Bot SME Skills

Reusable [Grok Bot](https://grok.com) skills for small and medium-sized businesses (SMEs, in Dutch: *mkb*). Each skill is a plain `SKILL.md` file with a short frontmatter, so a bot knows when to use it and what to do.

These skills come from running an AI team every day: a chief of staff that briefs the owner, triages mail, tracks promises, and keeps the bot team lean. Everything here is generic. There is no customer data, no personal data, and nothing that sends or publishes on its own. Every skill keeps the human in charge of approvals.

## Skills

| Skill | What it does |
| --- | --- |
| [morning-briefing](skills/morning-briefing/SKILL.md) | Short, decision-ready workday briefing from calendar, mail, and files |
| [mail-triage](skills/mail-triage/SKILL.md) | Sorts mail and tasks into urgent, this week, or park, with reply drafts |
| [follow-up-list](skills/follow-up-list/SKILL.md) | One list of promises, deadlines, and open requests, with nudge drafts |
| [ai-team-7-day-rollout](skills/ai-team-7-day-rollout/SKILL.md) | Intake, bot selection, and a 7-day rollout where every bot must prove itself |
| [monthly-bot-audit](skills/monthly-bot-audit/SKILL.md) | Monthly review of every bot against one success metric: keep, adjust, or park |

## How to add a skill to your Grok Bot

1. Open the skill's `SKILL.md` and copy its full contents, including the frontmatter between the `---` lines.
2. Ask your Grok Bot to save it as a skill, for example: "Save this as a new skill" and paste the text. You can also ask the bot to adapt it first (language, tone, which apps to read).
3. Keep the `name` and `description` fields. The description tells the bot when to use the skill.
4. Test it once by hand ("Run the morning briefing now") before you put it on a schedule.

Tip: these skills work best together. The triage skill feeds the follow-up list, and both feed the morning briefing.

## Folder structure

```text
grok-bot-mkb-skills/
├── LICENSE
├── README.md
└── skills/
    ├── ai-team-7-day-rollout/
    │   └── SKILL.md
    ├── follow-up-list/
    │   └── SKILL.md
    ├── mail-triage/
    │   └── SKILL.md
    ├── monthly-bot-audit/
    │   └── SKILL.md
    └── morning-briefing/
        └── SKILL.md
```

## Contributing

Issues and pull requests are welcome. Keep skills generic: no customer names, personal data, credentials, or internal links.

## Nederlands

Dit is een verzameling herbruikbare skills voor Grok Bot, bedoeld voor het mkb. Elke skill is een los `SKILL.md`-bestand dat je zo in je eigen Grok Bot zet: kopieer de tekst, vraag je bot om hem als skill op te slaan en test hem één keer handmatig.

Wat erin zit:

1. **Ochtendbriefing**: elke werkdag een kort overzicht uit agenda, mail en bestanden, met per punt de bron en de gewenste actie.
2. **Mailtriage**: mail en taken verdelen in urgent, deze week of parkeren, met conceptantwoorden.
3. **Opvolglijst**: één lijst met toezeggingen, deadlines en open verzoeken.
4. **7-daagse uitrol van een AI-team**: intake, keuze van een paar bots en elke dag pas een volgende bot erbij als de vorige aantoonbaar tijd bespaart.
5. **Maandelijkse bot-audit**: elke bot krijgt één succesmetric, met per bot het voorstel houden, aanpassen of parkeren.

Alle skills zijn zo geschreven dat de bot nooit zelf iets verstuurt, publiceert of verwijdert: jij houdt altijd het laatste woord.

---

Built by [NextEnabler](https://nextenabler.com), AI automation and AI teams for SMEs.
