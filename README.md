<div align="center">


# 🎬 AI Video Director — a free skill for Claude Code


**Type one line. Get a shot-by-shot plan with paste-ready prompts for Veo 3.1, Kling, Seedance, Wan, Hailuo and Runway.**


![Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-34d399)
![Claude Code](https://img.shields.io/badge/Claude%20Code-ready-d97757)
![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)
[![Made by Viralio](https://img.shields.io/badge/made%20by-Viralio-0a0a0c)](https://viralio.ro/en/?utm_source=github&utm_medium=readme&utm_campaign=ai-video-director)


</div>


Most AI videos look like AI videos because the prompt is one vague sentence. This skill makes your agent think like a director first: hook, beats, one action and one camera move per clip, named light, a character sheet reused in every shot, dialogue that fits in 8 seconds. Then it writes the prompts.


## What you get


You type:


> make a 20 second horror short about an abandoned lighthouse


The agent answers with:


- a **beat sheet** (hook → build → payoff → loop),
- a **character sheet** you paste into every clip so faces and clothes stay the same,
- **one prompt per clip** in the order video models read best: shot, subject, action, setting, light, camera, lens, grade, audio,
- **continuity notes** (which frame starts the next clip),
- **edit notes** (music, cuts, captions) and a cost estimate.


Full example outputs: [`ai-video-director/examples.md`](ai-video-director/examples.md).


## Install


**Claude Code**


```bash
git clone https://github.com/ViralioAI/ai-video-director-skill
cp -r ai-video-director-skill/ai-video-director ~/.claude/skills/
```


Restart Claude Code. The skill triggers on its own when you ask for an AI video, a Reel, an ad or "a prompt for Veo/Kling/Seedance".


**Claude.ai / Claude desktop:** zip the `ai-video-director` folder and upload it in *Settings → Capabilities → Skills*.


**Other agents:** any agent that reads `SKILL.md` files (the Agent Skills format) can use the folder as is. Or paste `SKILL.md` into your system prompt.


## What it knows


| | |
|---|---|
| Structure | hook in the first 2 s, beats per clip, loop endings for Shorts |
| Prompt order | subject and action first, then setting, light, camera, lens, grade, audio |
| Camera | 11 named moves, one per clip |
| Consistency | reusable character sheets, last-frame → first-frame chaining |
| Dialogue | short quoted lines with a named speaker, sized for 8 s clips |
| Models | what Veo 3.1, Kling, Seedance, Wan, Hailuo and Runway are each good and bad at |
| Safety | no real people, logos or copyrighted characters |


## Generate the clips too (optional)


The prompts work in any generator. If you'd rather not copy them one by one, install the free [Viralio MCP connector](https://github.com/ViralioAI/viralio-mcp): the agent then checks the price of each model, tells you the total in credits, and generates the clips after you say yes. Veo 3.1, Kling, Seedance, Wan and the other big video models are in one place, with free credits on signup and unlimited Veo 3.1 Lite on the Ultra plan.


## More from ViralioAI


- [Awesome Nano Banana 3 Prompts](https://github.com/ViralioAI/Awesome-Nano-Banana-3-Prompts): 99 prompts with the real image each one made
- [Veo 3.1 for ~€0.10 a clip](https://github.com/ViralioAI/Veo3-AI-Video-Generator-Low-Cost)
- [Viralio MCP for Claude](https://github.com/ViralioAI/viralio-mcp)


## Contributing


Better camera vocabulary, a model we don't cover, or an example that came out great? Open a pull request. Keep examples original and free of real people and brands.


## License


MIT. Use it, fork it, ship it in your own agents.

