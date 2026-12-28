# Streakforge

A browser-only dashboard for tracking daily commit streaks across GitHub projects, with AI-suggested daily upgrades.

## Features
- Daily streak status and 14-day commit heatmap in your local time
- Search projects by name, repository, description, goal, or tech stack and filter by streak status
- Weekly commit totals and active days compared with the previous week
- AI code review and small tasks (`gpt-4o-mini`)
- JSON export and import

## Run
Open `index.html` in a modern browser. No build step or server.

## Setup
In **API Keys & Settings**, add:
- OpenAI API key, for suggestions (usage is billed by OpenAI)
- GitHub token, optional, for higher rate limits or private repos
- GitHub username, optional, to count only your commits

Open `index.html` without any keys to track public repositories. Add each
repository by its GitHub URL. The OpenAI key is only needed for AI suggestions;
the GitHub token is only needed for private repositories or higher API limits.

## Privacy
Keys and data are stored in your browser’s `localStorage`. An AI review sends your project details, README excerpt, top-level file names and recent commit messages to OpenAI.

## License
MIT
