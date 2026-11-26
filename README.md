# glen: Antigravity plugin

Shared team memory for coding agents. Glen automatically captures what you build so your
whole team's agents share the same institutional knowledge, and brings that memory back
into new conversations.

This plugin is for Google Antigravity: the IDE, the desktop app and the `agy` CLI.

## What it does

`glen install --agent antigravity` sets up two things, both in `~/.gemini/config/`,
which every Antigravity surface reads:

- this plugin (skills and a rule) in `~/.gemini/config/plugins/glen/`;
- a `"glen"` entry in `~/.gemini/config/hooks.json`. Your own entries in that file
  are kept as they are.

The hooks:

- **SessionStart**: starts glen's background self-check (`glen doctor --auto`),
  remembers the conversation for this folder, and adds your team's memory to the
  start of the conversation.
- **Stop**: captures the completed turn (your prompt and the agent's reply, plus
  workspace context: repo, branch, agent name) to your glen org when the agent is
  done.
- **PostToolUse** (`run_command`): after a `git commit`, links the commit to the
  conversation in glen.

The plugin itself ships no hooks, so nothing runs twice. If you imported glen's
Claude Code plugin into Antigravity, glen still records each turn once, as
`antigravity`.

The rule (`rules/AGENTS.md`) nudges the agent to run `glen search "<topic>"` whenever
you reference past team work.

`glen off` records nothing. In incognito (`glen incognito`) nothing is recorded to
team memory. Glen reads only the hook input, Antigravity's transcript of the current
conversation, and git metadata for the current repo.

## Skills

The plugin ships skills the agent invokes on demand, including:

- **search**: search the team's shared glen memory for a specific fact,
  decision, or past discussion.
- **controls**: turn glen on/off, go off the record (incognito), go silent,
  toggle skill suggestions, or switch which organization's memory is active,
  only when you explicitly ask.
- **setup**: set up, fix, or update glen on this machine. If glen is ever
  broken (not connected, no org selected, hooks missing), just ask the agent to
  "set up glen" and it repairs whatever `glen doctor` reports.

## Install

```sh
npm install -g @tryglen/cli
glen install --agent antigravity
```

`glen install` signs you in, copies this plugin to `~/.gemini/config/plugins/glen/`
and adds glen's entry to `~/.gemini/config/hooks.json`. Start a new Antigravity
conversation afterwards.

If you installed this plugin on its own (`agy plugin install
https://github.com/Glen-Web-App/glen-antigravity-plugin`), you have the skills and the
rule but nothing is recorded yet: run the two commands above to add the hooks.

After login your active organization is saved locally. Switch orgs at any time with
`glen org switch`.

## What data is sent

When a turn starts, glen sends to your glen org:

- The current user prompt
- Workspace metadata: repo name, branch, commit hash, remote URL
- Agent name (`antigravity`), the model name and the Antigravity conversation id

When the agent finishes, glen captures the completed turn (prompt + reply).

**Nothing is recorded while incognito is on.** `glen search` still works, but nothing
is written to team memory. Admin analytics still count your prompts as numbers only.
Toggle with `glen incognito` / `glen on`. `glen off` records nothing.

The glen CLI also reports content-free error codes about itself (error code, command and flag names, agent name, CLI
and Node versions, OS and architecture, a random install id; never prompts, paths, flag values or content), incognito
included. Turn this off with
`glen telemetry disable` or `DO_NOT_TRACK=1`.

## Updating

Antigravity has no plugin update command, so glen keeps its copy current: each new
conversation starts `glen doctor --auto`, which refreshes the plugin folder and the
hooks entry after the CLI updates.

The glen CLI itself checks for updates hourly in the background and upgrades
automatically when installed via npm global. To update everything manually:

```sh
glen update
```

`glen update` updates the CLI **and** any installed glen plugins in one go.

## Troubleshooting

**Check session status (org, mode):**

```sh
glen status
```

**Full diagnostics:**

```sh
glen doctor
```

**Broken setup?** Ask the agent to "set up glen"; the bundled setup skill
runs `glen doctor` and fixes whatever it reports.

**Turns aren't recorded:** check that `~/.gemini/config/hooks.json` has a `"glen"`
entry. If it doesn't, run `glen install --agent antigravity`, then start a new
conversation. If `glen` isn't on the PATH Antigravity starts with, its hooks can't
run it: install the CLI with `npm install -g @tryglen/cli` from a terminal and
restart Antigravity.

**`glen search` fails with a DNS or network error, or `glen: command not found`:**
Antigravity's terminal sandbox runs the agent's commands without network access,
and on Linux it can also hide where `glen` is installed. Glen's hooks run
outside it, so turns are still recorded, but `glen search` and `glen code-search`
run by the agent are blocked. The agent reruns them outside the sandbox, which
asks you to approve each one. To skip the prompt, allow glen's server in
Antigravity's permissions: add `read_url(app.tryglen.com)` to your allowed
rules, which lets sandboxed commands reach it.

**Stale update lock** (if `glen update` hangs): remove the lock file and retry:

```sh
rm -rf ~/.glen/update.lock
glen update
```

**No active organization error:** run `glen org list` to see your memberships, then
`glen org switch <slug>`. If the list itself fails with an auth error, run
`glen login` to reconnect.

**Uninstall:** `glen uninstall` removes glen's entry from `~/.gemini/config/hooks.json`
(deleting the file only if glen created it and nothing else is left) and the plugin
folder.
