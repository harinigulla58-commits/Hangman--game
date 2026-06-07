# 🎯 Hangman Game in Python

## 📖 Project Description

Hangman is a classic word-guessing game where the player attempts to discover a hidden word by guessing one letter at a time.

This project is a simple text-based implementation of the Hangman game using Python. The program randomly selects a word from a predefined list of five words. The player has six chances to make incorrect guesses before the game ends.

The project focuses on fundamental Python programming concepts and is suitable for beginners who want to practice loops, conditions, strings, lists, and the random module.

---

# 🎯 Project Goal

Create a simple text-based Hangman game where:

* A random word is selected from a predefined list.
* The player guesses one letter at a time.
* Correct guesses reveal letters in the hidden word.
* Incorrect guesses reduce the remaining attempts.
* The player wins by guessing the complete word.
* The player loses after six incorrect guesses.

---

# 📌 Objectives

The main objectives of this project are:

* Learn how to use Python's random module.
* Practice working with loops.
* Understand conditional statements.
* Manipulate strings and lists.
* Handle user input and output.
* Build a complete console-based game.

---

# 🛠 Technologies Used

* Python 3
* Random Module
* Console Input/Output

---

# 📚 Python Concepts Used

## 1. Random Module

Used to randomly select a word from the predefined word list.

Example:

```python
import random
word = random.choice(words)
```

---

## 2. While Loop

Keeps the game running until:

* The player wins, or
* The player runs out of attempts

Example:

```python
while attempts > 0:
```

---

## 3. If-Else Statements

Used to determine whether the guessed letter is correct or incorrect.

Example:

```python
if guess in word:
    print("Correct!")
else:
    attempts -= 1
```

---

## 4. Strings

Store the hidden word.

Example:

```python
word = "python"
```

---

## 5. Lists

Used for:

* Word storage
* Tracking guessed letters

Example:

```python
guessed_letters = []
```

---

# 🎮 Game Rules

1. The computer selects a random word.
2. The player guesses one letter at a time.
3. If the letter exists in the word:

   * The letter is revealed.
4. If the letter does not exist:

   * One attempt is deducted.
5. The player has only 6 incorrect guesses.
6. The game ends when:

   * The player guesses the entire word (Win), or
   * Attempts reach 0 (Lose).


# ▶ Sample Execution

Welcome to Hangman!

Word: _ _ _ _ _ _

Guess a letter: p

Correct!

Word: p _ _ _ _ _

Guess a letter: x

Wrong!

Attempts Left: 5

Guess a letter: y

Correct!

Word: p y _ _ _ _

...

Congratulations! You guessed the word!

---

# 🔥 Features

✅ Random word selection

✅ Hidden word display

✅ Letter-by-letter guessing

✅ Tracks guessed letters

✅ Tracks remaining attempts

✅ Win and lose conditions

✅ Beginner-friendly code

✅ Console-based gameplay

---

# 📊 Program Workflow

1. Start the game.
2. Select a random word.
3. Create hidden display using underscores.
4. Set attempts to 6.
5. Ask user for a letter.
6. Check if letter exists.
7. Update display or reduce attempts.
8. Check win condition.
9. Check lose condition.
10. End game.

---

# 🚀 Future Enhancements

The project can be improved by adding:

* Difficulty levels
* Score system
* Multiplayer mode
* Word categories
* Hints
* ASCII art graphics
* Timer-based challenges
* Leaderboard

---

# 🎓 Learning Outcomes

After completing this project, students will understand:

* Random word selection
* User interaction in Python
* Loops and conditions
* String manipulation
* List operations
* Basic game logic
* Problem-solving skills

---

# 👨‍💻 Conclusion

The Hangman Game is an excellent beginner-level Python project that combines multiple programming concepts into a fun and interactive application. It helps learners build confidence in coding while understanding the fundamentals of game development.

🎨 Hangman Diagram (Game Stages)
Attempt 0

 +---+
 |   |
     |
     |
     |
     |
=========

Attempt 1

 +---+
 |   |
 O   |
     |
     |
     |
=========

Attempt 2

 +---+
 |   |
 O   |
 |   |
     |
     |
=========

Attempt 3

 +---+
 |   |
 O   |
/|   |
     |
     |
=========

Attempt 4

 +---+
 |   |
 O   |
/|\  |
     |
     |
=========

Attempt 5

 +---+
 |   |
 O   |
/|\  |
/    |
     |
=========

Attempt 6 (Game Over)

 +---+
 |   |
 O   |
/|\  |
/ \  |
     |
=========

♻️Flow Chart Diagram
+------------------+
|      START       |
+------------------+
          |
          v
+------------------+
| Select Random    |
| Word from List   |
+------------------+
          |
          v
+------------------+
| Set Attempts = 6 |
+------------------+
          |
          v
+------------------+
| Display Hidden   |
| Word (_ _ _ _)   |
+------------------+
          |
          v
+------------------+
| Guess a Letter   |
+------------------+
          |
          v
+------------------+
| Letter in Word?  |
+------------------+
      /      \
    YES       NO
     |         |
     v         v
Reveal      Reduce
Letter      Attempts
     |         |
     +----+----+
          |
          v
+------------------+
| Word Complete?   |
+------------------+
      /      \
    YES       NO
     |         |
     v         v
 YOU WIN   Attempts=0?
               / \
             YES  NO
              |    |
              v    |
          YOU LOSE |
              |    |
              +----+
                   |
                   v
                END
