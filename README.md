# GuessThatWord

**GuessThatWord** is an advanced implementation of the popular word-guessing game built on a modern React + TypeScript stack. The project demonstrates frontend best practices including type-safe programming, component-driven architecture and responsive design.

![guess-that-word-image](/public/images/guess-that-word-image.png)

---

[Play the game](https://bobcermak.github.io/guess-that-word/)

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/bobcermak/guess-that-word.git
```

### 2. Go to the project folder

```bash
cd guess-that-word
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the dev server

```bash
npm run dev
```

## ✨ Features

- 🌍 **Two languages** - Czech and English
- 🎊 **Confetti animation** - Celebrations when you win
- 🎯 **Color feedback** - Green/yellow/red
- 📊 **Scoring** - Track your success rate
- ⌨️ **Smart navigation** - Automatic jump between fields
- 🎨 **Dark design** - Modern gradient background

## 🛠️ Tech Stack

- **React 18** + **TypeScript**
- **Vite** - Fast build tool
- **Tailwind CSS** - Styling
- **Canvas Confetti** - Animations

## 🎮 Game Rules

1. **Guess 5-letter words** - You have 6 attempts  
2. **Color hints**:  
   - 🟢 **Green** = Correct letter in the correct spot  
   - 🟡 **Yellow** = Correct letter in the wrong spot  
   - 🔴 **Red** = The letter is not in the word  
3. **Invalid words? They wiggle!**  
   If you type a word that is not in the official list, the input fields gently wiggle - letting you know the system does not accept that word. Try another one!
4. **Pick a language** - Switch between EN/CZ  
5. **Track your score** - Earn points for wins

## 📋 Available Commands

### 🔧 Install dependencies

```bash
npm install
```

### 🚀 Start the dev server

```bash
npm run dev
```

### 📦 Production build

```bash
npm run build
```

### 👁️ Preview the production build

```bash
npm run preview
```

### 🔍 Lint the code (ESLint)

```bash
npm run lint
```
