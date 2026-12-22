# Claude Code mods

A small plugin for [Claude Code](https://code.claude.com/docs) that I use myself.

## context-meter

It shows how full the context window is, above the prompt and in the status line:

```text
Context 42% · 84k / 200k
```

The numbers are the share used, the tokens used and the size of the window. They refresh when a
session starts and after every turn. The code is one file:
[plugins/context-meter/hooks/register.tsx](plugins/context-meter/hooks/register.tsx).

## Install

In a Claude Code session:

```text
/plugin install context-meter --marketplace yousefmfawzy/claude-mods
```

From a terminal, or in the setup script of a cloud environment:

```sh
claude plugin marketplace add yousefmfawzy/claude-mods
claude plugin install context-meter@claude-mods
```

To turn it on for one repository, copy [.claude/settings.json](.claude/settings.json) into it.
