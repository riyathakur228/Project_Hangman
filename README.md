# project_hangman — Hangman Game in C

**Course:** FOCP-1 (C Programming)  
**Project Name:** project_hangman  
**Language:** C  
**Platform:** Windows / Linux (any C compiler)  
**Team Name:** PNEUMONOULTRAMICROSCOPICSILICOVOLCANOCONIOSIS  
**Section:** F

---

## Team Members

| Member | Roll Number | Role |
|---|---|---|
| Sarthak Jakhar | 26CSU246 | Developer |
| RIYA | 26CSU228 | Developer |

Full project documentation is in [docs/Project_Documentation.md](docs/Project_Documentation.md).

---

## Project Description

This project is a **Hangman game written in C**. A secret word is chosen randomly from a built-in library of 50 words. The player has two ways to play:

1. **Guess the letter** — enter one letter at a time. Correct letters are revealed in the word.
2. **Guess the word** — enter a whole word. Every matching letter is revealed, and the word is solved when all letters are found.

The player gets **7 attempts**. Each wrong guess adds one part to the hanging man. The game ends with **U WON!** if the word is completed, or **GAME OVER!** if all 7 attempts are used.

---

## Features (Details)

- **Two game modes** — letter guessing and word guessing, selected from a menu at the start.
- **Random word selection** — one word is picked from 50 words using `rand()` and `srand(time(NULL))`.
- **Animated hangman grid** — a 7×7 character grid that grows one body part per wrong guess (head → body → arms → legs).
- **Attempt counter** — after every wrong guess, the remaining attempts are displayed.
- **Hidden word display** — the secret word starts as underscores (`_____`) and correct letters are revealed in their positions.
- **Letter matching logic** — both letter and word modes compare using `tolower()`, so uppercase and lowercase guesses both work.
- **Word mode hint system** — a guessed word reveals every letter that matches the hidden word, even if the full word is not correct.
- **Win and lose messages** — `U WON!` on success and `GAME OVER!` after 7 wrong guesses.
- **Invalid choice handling** — entering anything other than `1` or `2` prints `invalid choice` and exits without starting the game.
- **Safe input length** — the word buffer is large enough for the longest word and input is limited with `%19s` to avoid overflow.

---

## C Concepts Used

| Concept | Where it is used |
|---|---|
| Arrays (1D) | `hangman[7][7]` grid, `display[]`, `gword[]`, list of words |
| 2D character arrays | Drawing the hangman frame row by row |
| Strings and string functions | `strlen()`, `strcmp()` for word comparison and win checking |
| Pointers | `char *fword`, pointer notation `*(fword + i)` instead of `fword[i]` |
| Functions | `grid()`, `library()`, `gtype()`, `logic_letter()`, `logic_word()`, `main()` |
| Loops | `for` loops for letters/grid, `while` loop for the game rounds |
| Conditional statements | `if`, `else if`, `else`, `switch` for menu and guesses |
| Character handling | `tolower()`, `toupper()` from `ctype.h` for case-insensitive matching |
| Random numbers | `rand()`, `srand(time(NULL))` from `stdlib.h` and `time.h` |
| Standard I/O | `printf()`, `scanf()` from `stdio.h` |
| Return values | Functions return `1` for correct and `0` for wrong guesses |

---

## How to Compile and Run

### Using GCC (command line)

**Windows (MinGW):**
```bash
gcc main.c game.c -o hangman.exe
hangman.exe
```

**Linux / macOS:**
```bash
gcc main.c game.c -o hangman
./hangman
```

### Using an IDE

1. Open `main_array.c` in Code::Blocks, Dev-C++, VS Code, or any C IDE.
2. Build / Compile the project (`Ctrl + F9` in Code::Blocks).
3. Run the executable (`F9` in Code::Blocks).

---

## How to Play

1. Run the program.
2. Choose the game type:
   - Enter **1** to guess letters one at a time.
   - Enter **2** to guess the whole word.
   - Any other number prints `invalid choice` and closes the game.
3. The hidden word is shown as underscores, for example `_____`.
4. **Letter mode:** type one letter and press Enter. If it is in the word, it appears in the correct position.
5. **Word mode:** type a full word and press Enter. Matching letters are revealed. If at least one letter matches, the guess is correct and no attempt is lost.
6. A wrong guess adds one part to the hangman and reduces the remaining attempts by 1.
7. Finish the word before 7 wrong guesses to win. If the hangman is completed, the game shows `GAME OVER!`.

---

## Repository Structure

```text
HANGMAN/
├── README.md
├── main.c
├── game.c
├── screenshots/
│   ├── 01-menu.png
│   ├── 02-letter-mode.png
│   ├── 03-word-mode.png
│   ├── 04-win.png
│   └── 05-game-over.png
└── docs/
    └── Project_Documentation.md
```

---

## Screenshots

Add your screenshots inside the `screenshots/` folder and replace the placeholder paths below with your actual image file names.

### Main menu — choosing game type
![Menu screen](screenshots/01-menu.png)

### Letter guessing mode
![Letter mode](screenshots/02-letter-mode.png)

### Word guessing mode
![Word mode](screenshots/03-word-mode.png)

### Winning the game
![Win screen](screenshots/04-win.png)

### Game over after 7 wrong guesses
![Game over screen](screenshots/05-game-over.png)
