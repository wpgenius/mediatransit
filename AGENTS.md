# Instructions for coding agents

Read this before changing anything. What the plugin must do is in
[REQUIREMENTS.md](REQUIREMENTS.md); how to use and set it up is in README.md.

## WordPress skills

Before changing this repo's code, read and follow:

- `.claude/skills/wp-plugin-development/SKILL.md`: WordPress security, hooks and lifecycle.
- `.claude/skills/wp-plugin-directory-guidelines/SKILL.md`: the WordPress.org guidelines and Plugin Check.

## Commands

| Command | What it does |
|---|---|
| `composer install` / `npm ci` | Install the development tools |
| `composer lint` | PHP syntax of every file |
| `composer phpcs` / `composer phpcbf` | WordPress Coding Standards / fix what can be fixed |
| `composer security` | Every security finding (escaping, input, nonces, SQL) |
| `composer phpstan` | Static analysis |
| `npm run lint` / `npm run format` | JS and CSS lint / formatting |
| `bin/presubmit/run.sh` | WordPress.org pre-submission checks (Plugin Check, `WP_DEBUG` runs, name check) |

There is no build step and there are no unit tests. Run lint, PHPCS and PHPStan
before opening a pull request; CI runs them too, plus Plugin Check, the
pre-submission checks and the security sniffs on the lines a change touches.

## Layout

- `mediatransit.php`: plugin header, constants, loads the classes. `uninstall.php`: cleanup.
- `includes/class-mlei-admin.php`: screens, form handlers and AJAX actions.
- `includes/class-mlei-exporter.php`, `class-mlei-csv.php`: the export and the CSV format.
- `includes/class-mlei-importer.php`: imports one item. `class-mlei-jobs.php`: stored import jobs.
- `assets/`: CSS and JS, shipped as written.
- `bin/`: developer scripts. `.github/`: CI, release and deploy workflows.
- `.wordpress-org/`: WordPress.org icon, banner and screenshots, and the Playground demo.
- `.distignore` decides what ships: anything not listed there is in the zip.

## Rules for this repo

- Every change starts with a GitHub issue, one per change, with a type label
  (`enhancement`, `fix`, `security`, `maintenance`).
- Work on a branch and open a pull request that closes the issues (`Closes #N`,
  one line each). It is squash-merged; `main` is protected.
- Releases are automatic: a merge that changes the shipped files makes one. Never
  edit the version, `Stable tag` or the changelog by hand; the changelog comes
  from the closed issues' titles.
- Escape output late, validate and sanitize input, check nonces and capabilities
  on every action, prepare SQL.
- Prefix: `mlei_` / `MLEI_`. The slug and text domain are `mediatransit`. The prefix
  comes from the plugin's earlier name; don't rename it, because stored data uses it.
- Don't include `wp-admin/includes/*` files: the importer runs through
  `admin-ajax.php`, which already loads them.
- Keep `readme.txt` true to the code: reviewers compare the two.
- No credits to an AI tool in commits or pull requests, and never write the
  phrases that skip CI in a pull request title or body.

## Repo standard
This repo follows [WP Repo Standard](https://github.com/wpgenius/wp-repo-standard). In every session, whatever the task, run this once before your final message:

    grep -ohE 'linked-issue@[0-9a-f]+ # v[0-9.]+|plugin version: [0-9.]+' .github/workflows/linked-issue.yml .github/standard-version

If the `linked-issue` version is newer than the `plugin version`, end your message with one line: WP Repo Standard has an update (from the `plugin version` to the `linked-issue` version; these are the standard's versions, not this project's), and `/wp-repo-standard:adopt` takes it, after updating the WP Repo Standard plugin. Never run it without a yes. If they're equal, say nothing.
