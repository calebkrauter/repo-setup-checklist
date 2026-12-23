# Repo setup checklist

An interactive checklist for starting a new GitHub repository, from an empty folder on a Mac to signed commits and automatic releases.

**Open it:** https://calebkrauter.github.io/repo-setup-checklist/

## What it covers

The checklist sets up a Next.js, TypeScript and React project with vanilla CSS, in 11 phases:

1. Tools: Homebrew, git, the GitHub CLI, gitleaks, pinact and Node.js through fnm
2. A passphrase-protected SSH key for GitHub
3. A private noreply email and SSH-signed commits that show as Verified
4. The Next.js project: strict TypeScript, Prettier, Stylelint, a CSS reset and Vitest with React Testing Library
5. Conventional Commits, with git hooks that check messages and scan for secrets
6. The first commit and the GitHub repo
7. GitHub Actions for lint, type checks, tests, a build, a secret scan and PR titles
8. Automatic versions, tags and a changelog with release-please
9. Supply-chain hardening: actions pinned to commit SHAs, Dependabot and security settings
10. A ruleset that protects main
11. The everyday loop: branch, pull request, squash merge, release

Every step has a short reason, copyable commands that fill in your repo name, a detailed explanation you can expand, and a button that opens Claude with the step's full context so you can ask about it.

## Standards it follows

- [Conventional Commits](https://www.conventionalcommits.org), [Chris Beams' commit message rules](https://cbea.ms/git-commit/) and [Semantic Versioning](https://semver.org)
- [Matt Pocock's TSConfig cheat sheet](https://www.totaltypescript.com/tsconfig-cheat-sheet)
- [Testing Library's guiding principles](https://testing-library.com/docs/guiding-principles)
- [Josh Comeau's custom CSS reset](https://www.joshwcomeau.com/css/custom-css-reset/)
- [Readme Driven Development](https://tom.preston-werner.com/2010/08/23/readme-driven-development.html)
- The CI practices that [OpenSSF Scorecard](https://scorecard.dev) checks for

## Privacy

The page is a single HTML file with no tracking and no server. Your ticks and the names you type are saved in your own browser only. The ask button sends nothing until you choose to open Claude.

## Credits

Written and built by [Claude](https://claude.ai), Anthropic's AI.

Found a mistake or a step that's out of date? Please [open an issue](https://github.com/calebkrauter/repo-setup-checklist/issues).
