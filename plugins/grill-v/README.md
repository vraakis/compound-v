<div align="center">

<img src="../../assets/icon-grill-v.svg" alt="" width="110">

# Grill V

**Claude interviews you about your idea, one question at a time, until the plan is clear.**

For beginners and professionals, for any kind of project.

**English** · [Deutsch](README.de.md)

<a href="../../README.md#install"><img src="../../assets/button-install-en.svg" alt="Install" height="42"></a>

<br>

<img src="../../assets/example-en.svg" alt="A conversation with Grill V in five steps: type your idea, choose short or thorough, answer questions, hear one objection, save the plan. Next to it, the plan fills up." width="100%">

<sub>Illustrated example, shortened to two of five questions.</sub>

</div>

## Start

Type the command and your idea:

```
/grill-v I want a shopping list app for my family
```

Grill V never starts on its own.

## You choose how it asks

| Choice | What it means |
|---|---|
| **Short** | About five questions, only what matters most |
| **Thorough** | About ten questions. Claude settles small details itself and shows them to you at the end. Say "dig deeper" to go on |
| **Read what's there** | For running projects: the same questions, but Claude shows what is already written down and asks if it is still right |
| **Start fresh** | For running projects: Claude asks as if nothing were known yet |

## What happens

1. **You choose** how Claude should ask.
2. **Claude reads what is already there** in your project, if you chose "Read what's there". It asks before searching the web.
3. **You answer** one question at a time. "I don't know" is a valid answer.
4. **Claude objects once:** it names the strongest reason against your plan, then sums everything up.
5. **You decide** where the plan is saved: save, save and start, different place, or don't save.

## Where plans are saved

| Your project | Where the plan goes |
|---|---|
| Has rules for plans or notes | Grill V follows them |
| Has rules, but none about plans | Grill V suggests a place |
| Has no rules | A new folder called `plans` |

## When the plan is very big

Some plans are big enough for several AIs, for example research with many topics. Grill V then says so and, after saving, gives you the finished command for [Team V](../team-v/README.md). You paste it, and Team V continues with your plan.

Team V is a plugin of its own and uses much more of your usage limit. It also works without a team: choose "Save and start".

## Good to know

Grill V is a single text instruction. It contains no programs, collects nothing itself and asks for no special permissions. What you write to Claude is processed by Anthropic. Like every text instruction, it guides Claude but cannot guarantee what Claude does.

---

<sub>Inspired by the idea of [grill-me](https://github.com/mattpocock/skills) by Matt Pocock. The text was written from scratch. Not affiliated with Matt Pocock or Anthropic.</sub>

[← All plugins](../../README.md)
