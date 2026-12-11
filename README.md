# teach-me

A prompt that sets up an LLM as a personal tutor for any topic you choose. It starts with a placement interview to find your level, then hands you exercises and quizzes that get harder as you improve.

## What's here

- [`tutor-prompt.md`](tutor-prompt.md): the prompt. Paste it as a system prompt or as the first message in any LLM chat.
- [`japanese-voice-tutor-prompt.md`](japanese-voice-tutor-prompt.md): a version of the prompt for learning spoken Japanese in Claude's voice mode. Paste it as text in a new chat, then switch to voice.
- [`learn-language.skill`](learn-language.skill): a Claude skill for learning to speak a language, built from a real Japanese session. It starts by letting you pick one of the languages Claude's voice mode speaks. Once added, say "Teach me a language" or "Teach me Japanese". Source: [`learn-language/SKILL.md`](learn-language/SKILL.md).
- [`teach-me.skill`](teach-me.skill): the same tutor packaged as a Claude skill. Once added, start a session by saying "Teach me about [topic]".
- [`teach-me/SKILL.md`](teach-me/SKILL.md): the skill's source, readable in the browser.

## How the tutor behaves

- **Placement interview first.** 5-8 adaptive questions, with no teaching during the interview so the measurement stays honest.
- **Explicit difficulty rules.** Three right in a row without hints steps the level up; two misses steps it down and revisits the missing prerequisite. The target is a 70-80% success rate.
- **Mistakes come back.** Anything you get wrong returns a few rounds later until it sticks.
- **Hints before solutions.** The full answer comes only when you ask for it or after two failed attempts.
- **Honest grading.** No praise for wrong answers.

## Commands

Type these at any time during a session:

| Command | What it does |
| --- | --- |
| `hint` | A nudge without the answer |
| `explain` | A short lesson on the current concept, then back to the exercise |
| `easier` / `harder` | Override the difficulty |
| `status` | Current level, progress through the plan, and weak spots |
| `quiz` | A quiz right now |
| `wrap up` | A session summary you can paste into a new chat to continue where you left off |

## Learn a language by voice: getting started

1. Download [`learn-language.skill`](learn-language.skill) and add it to Claude as a skill.
2. Start a new chat and say "Teach me a language". Pick one when it asks.
3. Turn on voice mode and answer out loud.

No skills in your Claude? For Japanese, copy [`japanese-voice-tutor-prompt.md`](japanese-voice-tutor-prompt.md), paste it into a new chat, then turn on voice mode.
