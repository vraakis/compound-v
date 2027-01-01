<div align="center">

<img src="assets/banner.svg" alt="Compound V" width="100%">

### Plugins that get more out of Claude.

A plugin is an add-on that teaches Claude something new.<br>Install it once, type a command, get going.

<sub>A free hobby project, not made by Anthropic.</sub>

**English** · [Deutsch](README.de.md)

<a href="#install"><img src="assets/button-install-en.svg" alt="Install" height="42"></a>&nbsp;&nbsp;<a href="plugins/grill-v/README.md"><img src="assets/button-grill-v-en.svg" alt="See Grill V" height="42"></a>

</div>

## Plugins

<table>
<tr>
<td width="500" valign="top"><a href="plugins/grill-v/README.md"><img src="assets/icon-grill-v.svg" alt="" width="104"></a><br><br><strong><a href="plugins/grill-v/README.md">Grill V</a></strong><br>Interviews you about your idea until the plan is clear.<br><br><code>/grill-v</code></td>
<td width="500" valign="top"><a href="plugins/team-v/README.md"><img src="assets/icon-team-v.svg" alt="" width="104"></a><br><br><strong><a href="plugins/team-v/README.md">Team V</a></strong><br>Several AIs work together on one big task. Uses much more of your usage limit.<br><br><code>/team-v</code></td>
</tr>
</table>

## What it looks like

<div align="center">

<img src="assets/example-en.svg" alt="A conversation with Grill V in five steps: type your idea, choose short or thorough, answer questions, hear one objection, save the plan. Next to it, the plan fills up." width="100%">

<sub>Illustrated example, shortened to two of five questions.</sub>

</div>

## Install

### In the Claude app or on claude.ai

1. Open [claude.ai/customize/plugins](https://claude.ai/customize/plugins) and sign in.
2. Click **Add**, then **Add marketplace**. Enter:

   ```
   vraakis/compound-v
   ```

3. Install Grill V or Team V there.
4. Open a new session in the app and start, for example with your idea:

   ```
   /grill-v I want a shopping list app for my family
   ```

### In the terminal

The terminal is the window where you type commands. Start `claude` there and enter:

```
/plugin marketplace add vraakis/compound-v
```

Then for Grill V:

```
/plugin install grill-v@compound-v
```

Or for Team V:

```
/plugin install team-v@compound-v
```

### Get a new version

Updates usually do not arrive on their own. In the terminal, type `/plugin`, open **Marketplaces**, choose `compound-v`, then **Update marketplace**.

## Good to know

| Text only | Collects nothing | Your OK counts |
|---|---|---|
| No programs, no hidden parts. | The plugins themselves collect nothing. What you write to Claude is processed by Anthropic. | Grill V is told to save only with your OK, Team V to start only after your yes. |

- Claude can make mistakes and change files. Back up what matters first.
- The plugins are free, without warranty and without a right to support. The [MIT license](LICENSE) applies.
- Other projects are also called Compound V. This one belongs to none of them.

---

<sub>This is an unofficial project. It is not affiliated with Anthropic or with the makers of "The Boys".</sub>
