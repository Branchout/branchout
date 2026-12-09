# branchout

A tool for managing organisations with many repositories in a structured way, commonly called a Projected Monorepo

* consistent naming
* fast updates
* single command line view

## Badges

[![Build Status](https://travis-ci.com/Branchout/branchout.svg?branch=master)](https://travis-ci.com/Branchout/branchout)

## Structure

Project repositories are named group-project-name

When the projects are branched out locally they look like this

group one
- project one
- project two

group two
- project three
- project four

The reason is simple, it gives a consistent structure for developers
* if you name a project badly it ends up in a weird place, and is more likely to be fixed
* when looking for something you have a pattern to follow to find it
* things are grouped so its easy to start in one place especially for new people, which reduces congnitive load

## Getting Started

### Brew

Brew is a handy tool for consistent tooling, it can be run on OSX and Linux

```
brew tap Branchout/homebrew-branchout
brew trust Branchout/homebrew-branchout
brew install branchout
```

Homebrew requires `brew trust` for third-party taps before installs will proceed
without prompting. Trust only taps that you have verified are safe and do not
set `HOMEBREW_NO_REQUIRE_TAP_TRUST=1` which would remove the check for all taps.

### Initialise an existing organisation

To start with an existing project just init it from the git url

```
branchout init https://github.com/Branchout/branchout-reactor.git
cd ~/project/branchout-reactor
branchout status
branchout pull
```

This will create the Branchoutfile and Branchoutprojects if needed

The default branchout name is the name of the root project

You can now add projects
```branchout add <project-name>```

They will show as not cloned until you ```branchout pull```

If you want to clone when you add 
```branchout clone <project-name>```

### Need to trust a certificate or ca bundle

If you have a corporate CA bundle that you need to trust just add it at `<metarepo>/.branchout/cacerts`

branchout-yarn will configure the environment so that yarn can trust certificates in or signed by certificates in cacarts

### Claude Code per projection

`branchout claude` runs Claude Code with a login and state that belong to the projection, so each
branchout can use a different account. Log in once per projection with `/login`.

```
cd ~/projects/<projection>
branchout claude
```

Claude always starts in the projection root, even if you run `branchout claude` from inside a
project, so the root's `.claude/` (settings, skills, agents, commands) and `.mcp.json` are the
shared configuration for everyone. Your personal `~/.claude` is not used.

* `branchout claude where` shows what is being used
* `eval "$(branchout claude env)"` points plain `claude` (or your IDE) at the projection's login and state only; excluding ancestor `CLAUDE.md` files and launching from the root happen only through `branchout claude`, so plain `claude` may still load `~/.claude/CLAUDE.md` and, from a sub-repo, won't see the root `.claude/` config
* `branchout claude <args>` passes arguments to claude; `--` is only needed when the first argument is `env` or `where`

`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` or `CLAUDE_CODE_OAUTH_TOKEN` in your environment override the
projection's login; `branchout claude where` reports which are set. Passing your own `--settings` to
`branchout claude` replaces the injected settings (the last `--settings` wins).

To keep Claude's memory in the projection, versioned and readable by other agents, name one of the
projection's projects in the Branchoutfile:

```bash
BRANCHOUT_CLAUDE_MEMORY=myorg-brain
```

Once that project is cloned, `branchout claude` points Claude's `autoMemoryDirectory` at it; until
then it warns and memory stays in the projection's private claude state.

Shared hooks in the projection's `.claude/settings.json` run for everyone using `branchout claude`,
and its MCP servers are offered to everyone, so review changes to them like code.

## Grokking the code and contributing


### Tooling

Installing the required tools

```
brew install git bats-core shellcheck
```

### Running the tests

The tests are written in bats https://github.com/bats-core/bats-core

Note, the ```sstephenson/bats``` repository is unmaintained, bats-core is what you want.

```
make test
```

### PRs Welcome

Feel free to send some PRs in, with tests
