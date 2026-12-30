# agent-workflow

Claude Code plugins that cover the workflow from kickoff to release. One for Node fullstack apps, one for Android apps.

## What this is

A Claude Code plugin marketplace. It hosts two plugins:

| Plugin        | For                                                                                  |
| ------------- | ------------------------------------------------------------------------------------ |
| `kit`         | Node fullstack apps. Pairs with nestjs-react-monorepo-starter                        |
| `android-kit` | Android apps in Kotlin and Compose that keep their data on the phone, with no server |

`kit` is an AI-driven workflow for building Node fullstack apps. It ships standards, workflow skills, and tool-agnostic recipes. NestJS and React today. Express and Next later.

`android-kit` ships the same kind of standards and workflow skills for one stack: Kotlin, Jetpack Compose, Room, DataStore, Koin, Navigation 3 and WorkManager, in two Gradle modules, `:shared` and `:app`. The plugins are separate. Neither uses the other, and an app needs only one of them.

## Install

Run these two commands once per machine:

```
claude plugin marketplace add akinurrahman/agent-workflow
claude plugin install kit@agent-workflow
```

For Android apps, install `android-kit` as well:

```
claude plugin install android-kit@agent-workflow
```

`android-kit` is off by default, so installing it changes nothing in your other projects. Turn it on in each Android app, as below.

### In a Node project

To enable `kit` for everyone who clones a specific project, add this to that project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "agent-workflow": {
      "source": {
        "source": "github",
        "repo": "akinurrahman/agent-workflow"
      }
    }
  },
  "enabledPlugins": {
    "kit@agent-workflow": true
  }
}
```

This snippet only enables `kit` on machines where it is already installed with the two commands above.

### In an Android app

Add this to the app's `.claude/settings.json`. It turns `android-kit` on and `kit` off for that project:

```json
{
  "enabledPlugins": {
    "kit@agent-workflow": false,
    "android-kit@agent-workflow": true
  }
}
```

Then run the skills in the app's folder:

| Command                | Does                                                                  |
| ---------------------- | --------------------------------------------------------------------- |
| `/android-kit:feature` | builds one feature on its own branch, and stops for your approval     |
| `/android-kit:fix`     | fixes one bug, starting with a test that fails                        |
| `/android-kit:verify`  | runs the format check, lint, tests and builds                         |
| `/android-kit:review`  | reviews the branch against the standards                              |
| `/android-kit:pr`      | verifies and reviews the branch, pushes it and opens the pull request |

### Pinning a version

Versions are not pinned yet. Once v1.0.0 is tagged, add a `ref` to the `source` block to pin:

```json
"source": {
  "source": "github",
  "repo": "akinurrahman/agent-workflow",
  "ref": "kit--v1.0.0"
}
```

## Layout

```
agent-workflow/
  .claude-plugin/
    marketplace.json          # marketplace catalog
  plugins/
    kit/
      .claude-plugin/
        plugin.json           # plugin manifest
      skills/                 # invokable as /kit:<skill>
        api-conventions/
        apply-recipe/
        backend-architecture-nestjs/
        feature/
        fix/
        frontend-architecture/
        git-conventions/
        pr/
        review/
        testing-standards/
        verify/
      agents/                 # subagents, named kit:<agent>
      recipes/                # tool-agnostic recipes
    android-kit/
      .claude-plugin/
        plugin.json           # plugin manifest, off by default
      skills/                 # invokable as /android-kit:<skill>
        android-architecture/
        feature/
        fix/
        git-conventions/
        pr/
        review/
        testing-standards/
        verify/
      agents/                 # subagents, named android-kit:<agent>
```

Each recipe is a folder under `plugins/kit/recipes/<name>/` with a `RECIPE.md` and a `reference/` folder next to it. Shared reference goes in `reference/shared/`. Web reference goes in `reference/web/`. Backend reference goes in `reference/api/<backend>/`. `RECIPE.md` follows `plugins/kit/skills/apply-recipe/template.md`. Apply a recipe to a project with `/kit:apply-recipe <name>`.

## Versioning

Until v1.0.0, `plugin.json` has no `version` field, so each install tracks the current commit SHA on the configured branch. `claude plugin update kit@agent-workflow` fetches the latest commit. The same goes for `android-kit@agent-workflow`.

Once v1.0.0 lands, `plugin.json` will set `version`, and users will stay on the cached copy until that string changes. Release tags follow the `kit--v<version>` format. Create one with:

```
claude plugin tag ./plugins/kit --push
```

Each plugin has its own version and its own tags, `android-kit--v<version>` for the second one.

## Trying a change before it is pushed

Load a plugin straight from this folder, for one session. Start it in the app you want to try it on:

```
claude --plugin-dir "<path to this repo>/plugins/android-kit"
```

`android-kit` is off by default, and that holds here too. Turn it on in the app's `.claude/settings.local.json` first. A plugin loaded this way is called `@inline`, not `@agent-workflow`:

```json
{
  "enabledPlugins": {
    "kit@agent-workflow": false,
    "android-kit@inline": true
  }
}
```

## Companion repo

- nestjs-react-monorepo-starter: the starter `kit` pairs with. `android-kit` has none yet.
