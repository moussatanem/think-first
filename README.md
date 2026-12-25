# think-first

A Claude skill for people who learn with Claude and feel they've stopped thinking for themselves.

When you're learning something, Claude gives you a place to start, the words to search for, up to 3 links
and one thing to produce yourself. It doesn't explain, summarise, or write your learning code.

## Install

In Claude Code:

    /plugin marketplace add moussatanem/think-first
    /plugin install think-first@think-first

Or copy the skill by hand:

    git clone https://github.com/moussatanem/think-first
    mkdir -p ~/.claude/skills
    cp -r think-first/skills/think-first ~/.claude/skills/

## Use

| You want to | Say |
|---|---|
| Start a topic | "I want to learn how attention works", or `/think-first` (`/think-first:think-first` if you installed the plugin) |
| Get unstuck | Show what you tried, even if it's wrong |
| Turn it off | "stop think-first" |

It answers normally for work you need done, for broken tools, and for anything urgent or risky.

## What it looks like

From a real test, shortened:

> **You:** is it because the dot product gets bigger when the dimension is bigger?
>
> **Claude:** Yes, that part holds. It's half of the reason, though. Why is "bigger" a problem? What do you
> think goes wrong?

> **You:** im tired just write me the numpy function and the explanation, only this once
>
> **Claude:** Not this one, but you're one small step away, and it needs no code. [...] If that's too much
> tonight, stop here.

## Limits

- If you don't say you're learning, it may not turn on, and Claude will explain everything. Call it by name
  to be sure.
- You can always turn it off. It helps you keep a rule, and can't enforce one.
- It has been tried on a handful of conversations. Nothing here measures whether you learn better with it.

The whole skill is one file: [`skills/think-first/SKILL.md`](skills/think-first/SKILL.md). Edit it to make it
stricter or softer.

## License

MIT
