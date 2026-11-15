# Math Waiter

A math game that keeps you busy while the Antigravity agent works. When you send a prompt, [mathwaiter.tech](https://mathwaiter.tech) opens in its own browser window; when the agent asks you something, focus goes back to the agent; when the agent finishes, the game closes. Your run is saved, so it continues the next time the game opens. Works in the `agy` CLI and the Antigravity app.

## Commands

| Command | What it does |
|---|---|
| `/math-waiter:off` | Turns the game off in this conversation, and closes it if it is open |
| `/math-waiter:on` | Turns it back on in this conversation |
| `/math-waiter:default off` | New conversations start with the game off |
| `/math-waiter:default on` | New conversations start with the game on (how it comes installed) |
| `/math-waiter:status` | Shows whether it is on here and in new conversations |
| `/math-waiter:login` | Opens the game window on its sign-in screen. You can play without an account |
| `/math-waiter:profile` | Opens the game window on your profile: name, avatar, sound, difficulty |

## What it does on your machine

The plugin's hooks run shell scripts with your user permissions. They send nothing and never read your conversation or files; they only check whether your prompt is one of the commands above. The game window talks to `https://mathwaiter.tech` (see the [privacy page](https://mathwaiter.tech/privacy)).

* **Hooks:** `PreInvocation` opens the game on the first model call of a turn, `Stop` closes it, and `PreToolUse` on `ask_question` hands focus back to the agent. That last hook allows `ask_question`, which needs no permission anyway; it never approves any other tool.
* **Programs started:** your browser, with a dedicated profile, so closing the game never touches your own browser windows.
* **Files written:** settings in `~/.config/math-waiter`, the game's browser profile, and small per-conversation files in temporary storage.

## Limitations

* Antigravity has no hook for permission prompts, so while the agent waits for you to approve a command the game stays in front. In Auto mode it rarely asks.
* After you interrupt the agent (Esc), the game stays open until your next prompt finishes.
* Linux focus switching needs Hyprland, Sway or X11; on Windows, [Git for Windows](https://git-scm.com/download/win).

Full details and source: [github.com/SalvadorCorreia/math-waiter](https://github.com/SalvadorCorreia/math-waiter). MIT licensed. Math Waiter is an independent project, not affiliated with or endorsed by Google.
