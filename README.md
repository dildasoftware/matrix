<div align="center">

<img src="docs/banner.svg" width="860" alt="Matrix FI: see through your spending. A financial literacy adventure in the browser." />

![Next.js](https://img.shields.io/badge/Next.js-16-1FD67A?style=flat-square&labelColor=06180F&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-1FD67A?style=flat-square&labelColor=06180F&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-1FD67A?style=flat-square&labelColor=06180F&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-1FD67A?style=flat-square&labelColor=06180F&logo=tailwindcss&logoColor=white)
![Hackathon](https://img.shields.io/badge/Sabancı_%26_AgeSA_CodeNight-4th_place-FFD66B?style=flat-square&labelColor=06180F)

</div>

**What if learning about pensions felt like waking up from the Matrix?**

A coffee here, a subscription there, and the month is gone. Matrix FI turns those quiet spending habits, and Turkey's private pension system (BES), into short lessons, quizzes and mini games. You begin at *Level 1: Uyanış* (Awakening) and learn to spot the traps.

We built it as a team at the **Sabancı & AgeSA Insurtech CodeNight** in March 2026.

> 🇹🇷 **Matrix FI**, harcama alışkanlıklarını ve Bireysel Emeklilik Sistemi'ni (BES) kısa dersler, testler ve mini oyunlarla anlatan, Matrix temalı bir finansal okuryazarlık platformudur. Uygulamanın dili Türkçedir.

## The star of the show: BES Tower 🏗️

<table>
<tr>
<td width="300"><img src="docs/bes-tower.gif" width="290" alt="BES Tower gameplay: coloured blocks are stacked into a swaying tower while the food and social bars run down" /></td>
<td>

Stack your savings without forgetting to live. If the tower tips over, or your food or social bar hits zero, the simulation ends.

| Block | What it does | The catch |
| :-- | :-- | :-- |
| 🟦 **Investment** | Fund +1 | Doesn't feed you |
| 🟧 **Food** | Food bar +40 | Your next fund block is narrower |
| 🟪 **Social** | Social bar +40 | Shakes the whole tower |
| 🟨 **State support** | Fund +2, wider block | Shows up only 1 time in 10 |

The lesson is in the balance: saving everything loses, and so does spending everything.

</td>
</tr>
</table>

## Look around 🟢

| Dashboard | Matching game |
| :-: | :-: |
| <img src="docs/dashboard.png" width="410" alt="Dashboard with lesson cards, daily questions and a list of games" /> | <img src="docs/match.png" width="410" alt="Matching game that pairs pension terms with their meanings" /> |

- 📚 **Lessons** on budgeting, spending habits and first savings
- ❓ **BES quiz** with 26 questions and instant feedback
- 🕳️ **Financial traps**, such as the daily coffee or paying only the card minimum
- 🔗 **Smart matching** that pairs pension terms with their meanings, 8 at a time from a pool of 20
- 🃏 **Memory cards** with a pension theme
- 🤖 **Oracle**, a chat window that connects to a separate RAG service

## Run it 🚀

You'll need [Node.js](https://nodejs.org) 20.9 or newer.

```bash
git clone https://github.com/dildasoftware/matrix.git
cd matrix/matrix-app
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). To skip the intro, go straight to [/dashboard](http://localhost:3000/dashboard) or [/games/bes-tower](http://localhost:3000/games/bes-tower).

<details>
<summary><b>Connecting the Oracle chat</b></summary>

<br/>

The chat needs a RAG backend, which is not part of this repo. Everything else works without it. Set your own address in `RAG_BASE`, inside `src/components/ui/OracleChatWidget.tsx`. The widget expects these endpoints:

```mermaid
sequenceDiagram
    participant U as You
    participant O as Oracle widget
    participant R as RAG service
    U->>O: Ask a question
    O->>R: POST /ask
    R-->>O: task_id
    loop until it is ready
        O->>R: GET /result/{task_id}
    end
    R-->>O: Answer
    O-->>U: Show the answer
```

It also calls `GET /health` to show whether the Oracle is online.

</details>

## Inside the repo 📁

```text
matrix/
├── matrix-app/
│   └── src/
│       ├── app/                 # Pages: intro, login, dashboard, quiz, games, leaderboard
│       └── components/
│           ├── games/bes-tower/ # Canvas game: engine, balance physics, sound
│           ├── games/           # Matching and memory games
│           └── ui/              # Code rain, navigation, Oracle chat
├── *.csv                        # Hackathon datasets
└── docs/                        # Images for this page
```

## Good to know 🌱

This is a hackathon prototype, and we'd rather be clear about what is real:

- The login screen is a demo. It has no accounts and saves nothing.
- The leaderboard and the XP bar show sample values. Only your BES Tower high score is kept, in your browser.
- The CSV files came with the hackathon. Its notes describe the user and spending records as entirely fictional.
- Pension rules change. The questions are for learning, not investment advice.

**Where it could go next:** real accounts, saved XP, and lessons that adapt to each person's spending.

## Team 💚

Made together by the Matrix team. The original repo lives at [the-arma-of-owl/matrix](https://github.com/the-arma-of-owl/matrix); this is [Dilara](https://github.com/dildasoftware)'s copy.

<sub>A student project inspired by <i>The Matrix</i>. Not affiliated with or endorsed by its rights holders, Sabancı or AgeSA.</sub>
