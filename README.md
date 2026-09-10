# 🎮 Guess the Random Number Game  

## 📌 Overview  
A **Java-based console game** where players try to guess a randomly generated number within a chosen difficulty level. The game provides hints at certain intervals, deducts points for incorrect attempts, and assigns a player rank based on performance.  

## 🚀 Features  
- **Difficulty Levels**  
  - Easy → Range: 1–100 (Score deduction: 5 per wrong attempt)  
  - Medium → Range: 1–500 (Score deduction: 2.5 per wrong attempt)  
  - Hard → Range: 1–1000 (Score deduction: 1.5 per wrong attempt)  

- **Hints System** (triggered every 5 attempts if the player asks for help):  
  - At 5 attempts → Even/Odd hint  
  - At 10 attempts → Factor hint  
  - At 15 attempts → Unit place hint  
  - At 20 attempts → Range hint  

- **Scoring & Ranking**  
  - Initial score: 100  
  - Deduction based on difficulty level  
  - Final rank categories:  
    - 90–100 → MASTER PLAYER 🏆  
    - 70–89 → EXCELLENT PLAYER 🌟  
    - 50–69 → GOOD PLAYER 👍  
    - 30–49 → AVERAGE PLAYER 🙂  
    - Below 30 → BEGINNER 👶  

## 🛠️ Tech Stack  
- Language: **Java**  
- Input Handling: **Scanner Class**  
- Random Number Generation: **Math.random()**  

## 🎯 How to Play  
1. Clone this repository:  
   ```bash
   git clone https://github.com/your-username/guessrandom.git
