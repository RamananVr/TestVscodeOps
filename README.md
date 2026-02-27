# 🎉 Soc Ops — Social Bingo

> Break the ice at any event with a fun, interactive Bingo game built for in-person mixers!

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-22%2B-green)](https://nodejs.org/)
[![Built with React](https://img.shields.io/badge/Built%20with-React%2019-61DAFB?logo=react)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Styled%20with-Tailwind%20CSS%20v4-38BDF8?logo=tailwind-css)](https://tailwindcss.com/)

---

## 🕹️ What is Soc Ops?

**Soc Ops** is a lightweight social Bingo web app designed for team events, meetups, and parties. Players mingle, find colleagues or strangers who match the prompts on their board, and race to get **5 in a row**!

No accounts. No downloads. Just open the app and start playing.

---

## ✨ Features

- 🎲 **Randomised boards** — every player gets a unique 5×5 Bingo card
- 🆓 **Free Space** — classic centre square to give everyone a head start
- 🎊 **Bingo celebration** — animated modal fires off when a player wins
- 📱 **Mobile-first** — designed for phones so players can carry it around the room
- ⚡ **Zero friction** — no login, no setup, just tap *Start Game* and go

---

## 🚀 Getting Started

### Prerequisites

- [Node.js 22](https://nodejs.org/) or higher

### Run locally

```bash
npm install
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for production

```bash
npm run build
```

The app deploys automatically to **GitHub Pages** on every push to `main`.

---

## 🛠️ Customise the Questions

Edit the prompt list in [`src/data/questions.ts`](src/data/questions.ts) to tailor the game to your audience — use inside jokes, team trivia, conference themes, or anything else!

```ts
export const questions: string[] = [
  "has shipped a feature this sprint",
  "drinks more than 3 coffees a day",
  // add your own…
];
```

👉 **[Follow the Lab Guide](.lab/GUIDE.md)** for a full walkthrough on setting up and customising the game.

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 📄 License

Released under the [MIT License](LICENSE).
