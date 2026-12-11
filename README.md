🇫🇷 [Version française](README.fr.md)

# Tiroirs ("drawers"): giving Claude a memory when you're not a coder

> Not a coder. Honestly, I don't understand half of this stuff. 😅
> But I ask, I test, and I keep what works. Here's my method.
> Please don't ask me to explain. I wouldn't know what to say. ^^ But my AI buddies might.

## Who I am

I started very recently, I have no technical background and I can't code.
I work with Claude Pro and free AIs, which I use to test my own prompts.
I tested this system on Kaggle (AI competitions) and it seems to work.
👉 https://www.kaggle.com/lillosab

I'm French-speaking, so the project names stay in French: *tiroirs* means "drawers".

## The problem

Every new conversation, Claude starts almost from scratch.
And a very long conversation eats your quota faster.

## The solution: 3 small text files

- **The sheet** (`CLAUDE.md`): who you are and your rules. Short, it's read every time.
- **The drawers** (`tiroirs/`): one per project, with only the lessons you've tested. Claude only opens the one it needs.
- **The relay** (`RELAIS.md`): a few lines at the end, "where we are, what's next". The next conversation picks up from there.

You don't have to write them: the skill asks you a few questions and Claude creates them with you.

## My 3 rules

1. Nothing gets changed without my OK.
2. We test before saying it works.
3. We add, we don't erase.

## The proof

- Tested on my PC, in French: in a brand-new conversation, I only type "on reprend" ("let's pick up").
  Claude finds the project, the rule and the exact question where we stopped, without me explaining anything again.
- Tested in English too, the same way: "pick up where we left off" → it found the goal, the rule and the next step.
- With a real beginner: **in progress**. I'll post the result here, good or bad.

## Try it

You need the **Claude** desktop app with the **Code** tab (paid plan, Pro or higher).

1. Download this repository: green **Code** button → **Download ZIP**, then unzip it on your Desktop.
2. Follow the [how-to guide](HOW_TO.md): 15 minutes, 3 steps.

To use it in all your projects: copy the `.claude/skills/tiroirs` folder into
`C:\Users\<your name>\.claude\skills\` (on Mac: `~/.claude/skills/`).

## Trap #1

Always open the conversation **inside the project folder**.
Otherwise Claude finds neither the sheet nor the relay, and starts from scratch. (It got me twice.)

---

*I'm not a coder or anything. If it helps you, or if it breaks, tell me in the **Issues** tab.*
