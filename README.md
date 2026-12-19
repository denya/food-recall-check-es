# food-recall-check

![¿Lo que compras está en alerta alimentaria? Tu asistente de IA lo revisa cada semana por ti](assets/preview.png)

A food-recall check for your AI assistant. It reads the official food-safety alerts in **Spain** (AESAN) and **Catalonia** (ACSA), plus EU RASFF notifications that concern Spain, and compares them with what you actually buy. Then it tells you, in your language:

- ⚠️ **BOUGHT**: you bought a recalled product, or it is in an order on the way. Do not eat it, check the lot and date, return it.
- **CLOSE**: same brand with a different product, or a similar product from a store you use. One-line caution and a safe alternative.
- ✅ **CLEAN**: nothing you bought is affected in this window.

**Español:** una comprobación de alertas alimentarias para tu asistente de IA. Lee las alertas oficiales de AESAN y ACSA y las compara con lo que compras (tickets, correos, historial de pedidos o una lista). Si has comprado algo retirado, te avisa claramente; si es un producto parecido, te lo dice en una línea; si no hay nada, te dice que está limpio. Funciona con Grok Bot, Claude, ChatGPT y otros asistentes que admiten el formato Agent Skills.

Real example: on 16 December 2026 AESAN published alert [2026_90 (Ref. ES2026/747)](https://www.aesan.gob.es/alertas/2026_90) about toxic *Abrus precatorius* seeds found in pâtés from several brands. The skill would flag the exact recalled products as BOUGHT and a different product of the same brand as CLOSE.

## What's inside

The skill follows the open [Agent Skills](https://agentskills.io/specification) format:

~~~
food-recall-check/
├── SKILL.md              # instructions for the assistant
└── references/
    ├── sources.md        # official URLs, how to read them, ES/CA keywords
    └── matching.md       # matching rules, worked example, report templates (ES/CA/EN)
~~~

## Install

Download the zip from the [latest release](https://github.com/denya/food-recall-check-es/releases/latest) or clone this repo.

### Grok Bot

Ask your Grok Bot:

> Install the skill from https://github.com/denya/food-recall-check-es and create a recurring routine (for example weekly at a time that suits me, Europe/Madrid) that runs the food recall check and tells me the result. I also want to be able to ask for an on-demand check with "check food alerts".

### Claude (claude.ai and Claude Desktop)

1. Download \`food-recall-check.zip\`.
2. Make sure **Settings > Capabilities > Code execution and file creation** is on.
3. Open **Plugins** in the sidebar (or go to claude.ai/plugins), click **Add > Upload plugin**, and upload the zip. In the older layout: **Customize > Skills > + > Create skill > Upload a skill**.
4. Ask Claude: "Run the food recall check", and ask it to repeat on a schedule that suits you if your plan supports scheduled tasks.

### Claude Code

~~~bash
git clone https://github.com/denya/food-recall-check-es.git
mkdir -p ~/.claude/skills
cp -r food-recall-check-es/food-recall-check ~/.claude/skills/
~~~

Then type \`/food-recall-check\` or ask "check food alerts against my receipts".

### ChatGPT

- **Business, Enterprise, Edu** (native Skills, if enabled by your admin): **Plugins > Skills > Create > Upload from your computer**, and upload the \`SKILL.md\` or the zip.
- **Any plan**: create a Project (for example "Food alerts"), open **Project settings**, and paste the contents of \`SKILL.md\`. You can also upload the two files in \`references/\` to the project.
- **Recurring run**: open **Scheduled** in the sidebar, choose **New task**, and write: "Every week at 10:00 (Europe/Madrid), run the food recall check from the food-recall-check skill against my receipts and orders and tell me the result." Or just ask ChatGPT in a chat to create that task. Scheduled tasks do not run inside custom GPTs, and a task created in a project cannot access files stored in that project, so tell the task where your receipts are.
- **Codex**: copy the folder to \`~/.agents/skills/food-recall-check\`.

### Any other agent

Copy \`food-recall-check/SKILL.md\` (and \`references/\`) into the agent's skills folder, or paste \`SKILL.md\` into its instructions.

## Give it your purchases

The skill works with whatever you have: receipt emails, photos or CSVs of receipts, supermarket order history, or a list you keep. If there is nothing, it asks you once what you usually buy and where, and remembers it.

## Privacy

The skill only reads public alert pages and your own purchase data. It does not send messages or contact stores.

## Disclaimer

This is an automatic check based on public alerts. It is not a substitute for official guidance. Always follow the official alert and the store's instructions. If someone ate a recalled product and feels unwell, contact a doctor or call 112.

## License

[MIT](LICENSE)
