# Kena Mara! · کښېنه مړه!

An AI skill for the Pashto you hear in everyday conversations around Peshawar, Pakistan. It guides an agent through Pashto script, Roman Pashto and voice replies, with familiar Urdu and English words where they fit.

> **څنګه چل دے؟**  
> *Sanga chal de?*  
> How’s it going?

## Install with Skills.sh

Run this command in your terminal and follow the prompts to select your agent.

```sh
npx skills add SalmanKarkhano/kena-mara
```

## Other ways to use Kena Mara

**For a chat or voice assistant**, open [Kena-Mara-Voice-Prompt.txt](Kena-Mara-Voice-Prompt.txt) and paste the text into the assistant’s instructions.

**For an agent that loads skills**, download or clone this repository. Put the whole `kena-mara` folder in the agent’s skills directory with [SKILL.md](SKILL.md) at the top of that folder. Keep the references alongside it. If your agent supports only a single instruction file, give it `SKILL.md` directly.

```sh
git clone https://github.com/SalmanKarkhano/kena-mara.git
```

Try asking the agent to “Use kena-mara and explain a phone backup to my uncle in one sentence” or “Write a Roman Pashto message asking a friend where he is in Peshawar.”

## How it sounds

| Situation | Pashto | Roman Pashto |
|---|---|---|
| Asking a price | دا په څو دے؟ | Da pa so de? |
| A call breaking up | اواز دې کټ کټ کېږي. | Awaz de kat kat kegi. |
| Checking on a friend | خیر خو دے؟ | Khair kho de? |
| Asking a customer for a receipt photo | د بل عکس راته راولېږئ. | Da bill aks rata rawalegai. |

The name comes from [a discussion about northern Pakhtunkhwa humour](https://www.reddit.com/r/Pashtun/comments/1aj0183/). Between friends, *kena mara!* can mean “Oh, give it a rest!” The skill keeps that teasing for people who welcome it and uses respectful wording with customers and elders.

## Explore the language

- [The phrase bank](references/phrases.md) pairs 59 expressions with Roman spellings, context and source keys.
- [The evidence notes](references/evidence.md) link to 31 sources, including local writing, market interviews, community discussions and studies of spoken Pashto.
- [The skill instructions](SKILL.md) cover pronunciation, code-switching, grammar and tone.

Peshawar has many ways of speaking. The examples are starting points. Some come from wider Khyber Pakhtunkhwa, and some illustrate patterns in newly written sentences. The skill guides pronunciation. The voice you hear also depends on the speech engine.

## Suggest a better phrase

If a line sounds stiff, [open an issue](https://github.com/SalmanKarkhano/kena-mara/issues/new) with what the agent said, what you would say, and who you would say it to. Pashto script and Roman Pashto are both welcome. A public example or a note about the area where you hear it helps. Please leave private conversations and personal details out.
