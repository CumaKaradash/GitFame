# GitFame

## Introduction

GitFame is an AI-powered tool that gives a **brutally honest** analysis of your GitHub profile. Think of it as GitHub Roast Me meets Spotify Wrapped.

The AI analyzes your code quality, your commit messages ("Judging commit messages...") and your coding habits ("Counting console.logs...") and creates viral cards ready to share on social media.

## Features

GitFame's main features are:

  * **AI Analysis:** The AI analyzes your commits, code quality and patterns to create personalized "roasts".
  * **Shareable Cards:** Beautiful, viral-ready cards optimized for Twitter and LinkedIn.
  * **Developer Insights:** Get in-depth insights into your coding patterns, languages and activity with interactive charts.
  * **Achievements:** Unlock badges and achievements based on your GitHub activity and milestones.
  * **Comparison:** Challenge your friends and see how you compare with other developers.
  * **Year in Review (Wrapped):** Get your yearly GitHub summary with stats, highlights and roasts.

## How It Works

The GitFame experience has 3 simple steps:

1.  **Connect GitHub:** Sign in with your GitHub account in seconds.
2.  **Get Roasted:** The AI analyzes your profile and creates your personal roast.
3.  **Share and Show Off:** Download your card and share it with the world.

## Installation

The project is a Next.js app; follow the steps below to run it locally.

### Tech Stack

  * **Frontend Framework:** Next.js
  * **Language:** TypeScript
  * **Styling:** Tailwind CSS and shadcn/ui components
  * **Charts:** Recharts
  * **Animations:** Framer Motion

### Local Development

1.  **Install dependencies:**

    ```bash
    npm install # or yarn install, pnpm install
    ```

2.  **Start the development server:**

    ```bash
    npm run dev
    # or yarn dev, pnpm dev
    ```

3.  The app should now be running at `http://localhost:3000`.

### Commands

The following commands are defined in `package.json`:

  * `npm run dev`: Starts the development server.
  * `npm run build`: Builds the project for production.
  * `npm run start`: Starts the production build.
  * `npm run lint`: Runs ESLint.

## API Documentation

GitFame offers a developer API that you can integrate into your applications.

### Quick Start

```bash
curl -X GET "https://api.gitfame.dev/roast/octocat" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Core Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/api/roast/:username` | Get roast data for a GitHub user. |
| `GET` | `/api/compare/:user1/:user2` | Compare two GitHub users. |
| `GET` | `/api/leaderboard` | Get the top developers. |
