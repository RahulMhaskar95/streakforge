# Streakforge

A browser-only dashboard for tracking daily commit streaks across GitHub projects, with AI-suggested daily upgrades.

## Features
- Daily streak status and 14-day commit heatmap in your local time
- AI code review and small tasks (`gpt-4o-mini`)
- JSON export and import

## Run
Open `index.html` in a modern browser. No build step or server.

## Required Pre-requisites 
- Proper Api Key of Ai tool for ai suggestions 
- github repolink of your project
## Setup
In **API Keys & Settings**, add:
- OpenAI API key, for suggestions (usage is billed by OpenAI)
- GitHub token, optional, for higher rate limits or private repos
- GitHub username, optional, to count only your commits

## Privacy
Keys and data are stored in your browser’s `localStorage`. An AI review sends your project details, README excerpt, top-level file names and recent commit messages to OpenAI.

## License
MIT
