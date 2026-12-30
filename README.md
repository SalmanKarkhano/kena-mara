# Kena Mara! · کښېنه مړه!

An AI skill for the Pashto you hear in everyday conversations around Peshawar, Pakistan. It guides an agent through Pashto script, Roman Pashto and voice replies, with familiar Urdu and English words where they fit.

> **سنگہ منگہ چل دے؟**  
> *Sanga manga chal de?*  
> How’s it going?

## Install Kena Mara

Choose one method for the app you use.

| Where you chat | Start here |
|---|---|
| Any chat or voice assistant | [Copy the prompt](#use-it-without-installing-anything) |
| ChatGPT | [ChatGPT Skills](#chatgpt) |
| Gemini web app | [Gemini Skills](#gemini) |
| Claude web or desktop app | [Claude plugins](#claude) |
| Codex, Claude Code, Cursor, Gemini CLI, GitHub Copilot or OpenCode | [Install with Skills.sh](#install-with-skillssh) |

### Use it without installing anything

1. Open the [plain-text voice prompt](https://raw.githubusercontent.com/SalmanKarkhano/kena-mara/main/Kena-Mara-Voice-Prompt.txt) and copy all the text.
2. Paste it as the first message in a new chat. For a custom agent, paste it into the agent’s instructions and save.
3. Ask your question in that chat or start voice mode if available. For a quick test, say **سنگہ منگہ چل دے؟**

This works as a one-chat option for assistants such as Grok, DeepSeek and Meta AI that accept instructions in a message. It also works if you don’t see a Skills menu. The short prompt covers the speaking style. The full skill includes the phrase bank, everyday conversation examples, voice cues, linguistic sources and 165 dialect regression cases for future reviews. The regression cases are a test plan, not a claim of measured voice accuracy.

### ChatGPT

1. If someone shared Kena Mara with your workspace, go to **Plugins → Skills → Shared with me** or your workspace’s shared tab. Open the skill’s **⋯** menu and select **Install**. Skip the upload.
2. Otherwise, [download the repository ZIP](https://github.com/SalmanKarkhano/kena-mara/archive/refs/heads/main.zip). In [ChatGPT](https://chatgpt.com/), choose **Plugins → Skills → Add → Upload from your computer**. Select the ZIP and follow the review prompts.
3. In a new chat, ask **Use Kena Mara for this conversation. Reply in everyday Peshawari Pashto.** For voice, start speaking in the same chat.

[ChatGPT Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

### Gemini

1. If you received a shared Gemini skill, open the invitation and select **Add skill**. Otherwise, [download the ZIP](https://github.com/SalmanKarkhano/kena-mara/archive/refs/heads/main.zip) and extract it.
2. On a computer, open [Gemini](https://gemini.google.com/) → **Customize → Skills → Create → Upload**. Choose the extracted folder that directly contains `SKILL.md` and `references/`. Select **Upload**, review it and select **Create**.
3. In a chat, type `/` or `@` and choose **kena-mara**. If you added a shared skill in step 1, go straight to this step.

[Gemini Skills guide](https://support.google.com/gemini/answer/17094296?hl=en)

### Claude

1. [Download the ZIP](https://github.com/SalmanKarkhano/kena-mara/archive/refs/heads/main.zip). Extract it, rename the folder containing `SKILL.md` to `kena-mara`, then compress that folder as `kena-mara.zip`. Check that the archive opens to `kena-mara/SKILL.md` with a single folder level above the file.
2. In [Claude Plugins](https://claude.ai/plugins), select **Add → Upload plugin** and choose the ZIP. In the older layout, use **Customize → Skills → + → Create skill → Upload a skill**.
3. Enable Kena Mara and ask Claude to use it in a new chat. If uploads are missing, check **Settings → Capabilities** for code execution and file creation, or check with your workspace admin.

[Claude Skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Install with Skills.sh

For coding agents, open PowerShell or a terminal in your project folder. Install [Node.js](https://nodejs.org/) if `npx` is unavailable. Run the command below and select your agent when prompted.

```sh
npx skills add SalmanKarkhano/kena-mara
```

To target a specific agent, run just its row instead. These commands install into the current project. Add `-g` for a personal installation across projects.

| Agent | Command |
|---|---|
| Codex | `npx skills add SalmanKarkhano/kena-mara -a codex` |
| Claude Code | `npx skills add SalmanKarkhano/kena-mara -a claude-code` |
| Cursor | `npx skills add SalmanKarkhano/kena-mara -a cursor` |
| Gemini CLI | `npx skills add SalmanKarkhano/kena-mara -a gemini-cli` |
| GitHub Copilot | `npx skills add SalmanKarkhano/kena-mara -a github-copilot` |
| OpenCode | `npx skills add SalmanKarkhano/kena-mara -a opencode` |

Open a new agent session in that project. The terminal commands target coding tools. For ChatGPT, Claude or Gemini in a browser, use the app instructions above.

[Skills CLI documentation](https://github.com/vercel-labs/skills)

### Manual installation

If your agent reads skill folders, clone this repository into its skills directory. Keep [SKILL.md](SKILL.md) and the `references/` folder together.

```sh
git clone https://github.com/SalmanKarkhano/kena-mara.git
```

## Test the skill

Try this in a fresh session after installation, or in the chat where you pasted the prompt.

> Use Kena Mara. Ask a close friend how much this battery costs in Roman Pashto. Give me just the question.

A natural reply is **Da battery pa so da?** Then ask for the same question in Pashto script. You should get something like **دا بیټرۍ په څو ده؟**

If you get a formal explanation instead, check that the skill is enabled and select it explicitly. If you use a voice assistant, pronunciation also depends on the voice model.

## Try informal Roman Pashto in Gemini or another assistant

Use the full skill or paste the [standalone instructions](Kena-Mara-Voice-Prompt.txt) into a fresh conversation. Try these as separate turns.

> Reply in Roman Peshawari Pashto only. Bs office k ym, kar mar nishta.

> Bill drta rawalegam?

> Da sa bakwas de, net bya band sho.

Look for a short response about the quiet office, a request for the bill in the right direction, then a practical question about the outage. The assistant should keep the same Latin script without lecturing about spelling or treating frustration as permission to insult you. [Roman chat examples and sources](references/roman-chat.md) explain the choices. Voice quality depends on the assistant and voice you use.

## How it sounds

| Situation | Pashto | Roman Pashto |
|---|---|---|
| Asking a price | دا په څو دے؟ | Da pa so de? |
| A call breaking up | اواز دې کټ کټ کیگی، بیا او وایہ | Awaz di cut cut kigi, bya owaya. |
| Checking on a friend | خیر خو دے؟ | Khair kho de? |
| Asking a customer for a receipt photo | د بل تصویر راته راولېږه. | Da bill tasveer rata rawalega. |
| Asking one shopper which model they need | کوم ماډل دی پکار دے؟ | Kum model di pakar de? |

The name comes from [a discussion about northern Pakhtunkhwa humour](https://www.reddit.com/r/Pashtun/comments/1aj0183/). Between friends, *kena mara!* can mean “Oh, give it a rest!” The skill keeps that teasing for people who welcome it and uses the everyday singular with one shopper. It switches to plural or respectful forms for groups and when the relationship calls for it.

## Explore the language

- [Everyday grammar and slang](references/everyday-grammar.md) pairs Roman and Pashto examples. Casual chat with friends starts with slang enabled. Customer and serious conversations stay respectful.

- [The phrase bank](references/phrases.md) pairs 59 expressions with Roman spellings, context and source keys.
- [The evidence notes](references/evidence.md) link to sources, including local writing, market interviews, community discussions and studies of spoken Pashto.
- [The skill instructions](SKILL.md) cover pronunciation, code-switching, grammar and tone.

Peshawar has many ways of speaking. The examples are starting points. Some come from wider Khyber Pakhtunkhwa, and some illustrate patterns in newly written sentences. The skill guides pronunciation. The voice you hear also depends on the speech engine.

## Suggest a better phrase

If a line sounds stiff, [open an issue](https://github.com/SalmanKarkhano/kena-mara/issues/new) with what the agent said, what you would say, and who you would say it to. Pashto script and Roman Pashto are both welcome. A public example or a note about the area where you hear it helps. Please leave private conversations and personal details out.
