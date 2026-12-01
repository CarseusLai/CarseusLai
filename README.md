## Hi there 👋

<!--
**CarseusLai/CarseusLai** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
## Carseus Lai

**Principal Engineer · Firmware Team Lead** — AI Agent × Audio DSP × Firmware Architecture
Taipei, Taiwan · [Full CV](https://carseuslai.github.io/) · [LinkedIn](https://www.linkedin.com/in/carseuslai/)

I lead a 4-person firmware team building vibration, current and partial-discharge sensors,
and I have spent 8+ years taking audio and sensing products from architecture to mass production.

### What I do best

- **Root-cause debugging** — measure, rule out the wrong causes, fix, then prove it with before / after numbers.
  Example: traced spectral sidebands in a vibration sensor to a read-timing collision; late samples 11% → 0%, sidebands 11.8 dB lower.
- **Embedded architecture** — one shared firmware platform for 4 sensor products:
  one memory layout, an A/B dual-image bootloader, one update protocol over USB / RS485 / UDP.
- **Simulation to hardware** — model it, build it, then check the model against measurement
  (M.S. thesis: NLMS adaptive noise filter on a TI DSP board, published at CSSV 2024).

### AI agent work (2025.12 – now)

- Built a multi-model agent framework from zero: Claude, Codex and Gemini behind one intent router
  with automatic fallback; 47 hooks enforce the rules in code instead of trusting the prompt. 1,780+ commits.
- Pilot at work: AI fixes firmware bug tickets, and each fix must pass a diff gate, 3 Keil builds
  and a bench boot before an engineer reviews it. The AI cannot push code.
- A Telegram bridge to the desktop agent (read-only by default, ~12k lines with tests)
  and a VS Code extension that serves as its control panel.

### About this profile

Most of my repositories are private: they are company firmware or tooling that holds internal data.
The work is described in detail, with measurements, in my [CV](https://carseuslai.github.io/).

**Stack:** C · Python · Nuvoton M480 · STM32 · TI C6748 · FreeRTOS · USB Audio (UAC) · Modbus / RS485 · LE Audio
