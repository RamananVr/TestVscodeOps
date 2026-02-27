# 🎯 Soc Ops — Social Bingo

**Break the ice. Find your people. Get 5 in a row.**

Soc Ops is a fast, mobile-friendly bingo game built for in-person mixers, team offsites, and social events. Each square holds a prompt like *"has lived in another country"* or *"can juggle"* — mingle with the crowd, tap the square when you find a match, and race to complete a row, column, or diagonal!

---

## ✨ Features

- **5×5 bingo board** with randomized prompts every game
- **Free center space** to get you started
- **Win detection** for rows, columns, and diagonals
- **Celebration modal** when you hit BINGO
- **Mobile-first design** — built to be played on your phone
- **Zero accounts, zero backend** — runs entirely in the browser

## 🚀 Quick Start

> **Requires [Node.js 22+](https://nodejs.org/)**

```bash
# Install dependencies
npm install

# Launch the dev server
npm run dev
```

Open the local URL shown in your terminal and start playing.

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 19 |
| Language | TypeScript 5.9 |
| Styling | Tailwind CSS 4 |
| Bundler | Vite 7 |
| Testing | Vitest + Testing Library |

## 🧪 Tests

```bash
npm test
```

## 📦 Build & Deploy

```bash
npm run build
```

Production output lands in `dist/`. Deploys automatically to **GitHub Pages** on push to `main`.

## 🎨 Customization

Swap the prompts in [`src/data/questions.ts`](src/data/questions.ts) to match your event's theme — team trivia, conference icebreakers, holiday parties, you name it.

👉 **[Follow the Lab Guide](.lab/GUIDE.md)** for a step-by-step walkthrough on setting up and personalizing the game.

## 📄 License

[MIT](LICENSE)
