The code reader shows you what a piece of code does: every function, class and variable, where each one is used, and what it's connected to. It's separate from your crawls and doesn't change them.

Open it with **Pages → Read code**, or press **K**. **← Back** (or Esc) takes you back to the page.

The first time, it shows some example code so you can try it. After that it opens the last project you read. That project is kept on this device only, and only if it's under about 1.5 MB of code.

## Open your code

Press **Open code** at the top and choose one:

- **Paste code:** paste it into the box. Add a file name like `app.py` or `main.go` if you can; it helps the reader tell the language. Press **Read it**.
- **Pick files, or a .zip of a project:** pick one or more files (notebooks too), or a `.zip` of a whole project. Folders like `node_modules`, `.git`, `dist`, `build` and `vendor` are skipped, and so are minified files. It reads up to **400 files**.
- **A GitHub link:** paste a link to a whole project (`github.com/owner/project`), a folder in it, or a single file. It reads up to **150 files**. The project must be public. GitHub allows 60 project looks an hour without a login; if it says to slow down, wait a while, or download the project as a `.zip` and open that.
- **The example code:** brings back the example.

## Languages

Everything is worked out on your device, with no internet and no AI. It reads:

JavaScript and TypeScript, Python, Java, C and C++, C#, Go, Rust, Kotlin, Swift, PHP, Ruby, Dart, Scala, Lua, shell scripts, and scripts inside HTML pages.

**Jupyter notebooks** (`.ipynb`) work too: it reads the code cells, with the text cells kept as comments, using Python's rules.

**Close relatives** are read with the rules of the nearest language it knows:

| Files | Read as |
| --- | --- |
| Elixir (`.ex`, `.exs`), Crystal (`.cr`), Rake and gemspec files | Ruby |
| PowerShell (`.ps1`, `.psm1`), fish and ksh scripts | Shell |
| Solidity (`.sol`) | JavaScript |
| Zig (`.zig`) | Rust |
| D (`.d`), Objective-C (`.m`, `.mm`), Arduino (`.ino`), CUDA (`.cu`, `.cuh`) | C/C++ |
| Groovy and Gradle files | Java |
| Python stubs (`.pyi`) | Python |
| Vue, Svelte, Astro, EJS and Handlebars templates | HTML (the scripts inside) |

## What it finds

- Every **function**, **method**, **class or type**, **variable**, **constant**, **property** and **import**.
- **Where each one is** defined, read, changed and called.
- For each function: **what it calls**, **what it reads**, **what it changes**, and **what calls it**.
- **Event handlers**, like a function that runs when a button is clicked.
- **Doc comments** written above a function or class, which it uses in the explanation.

## The three views

The tabs under the title switch between them.

### Map

The same spider web as the [[Web View]]. The project's name is in the middle. Each section of the web is a file (or, for a single file, a kind of thing: functions, classes, variables and so on), and each cell is one part of the code.

- **Tap a part** to open it. It moves to the middle, and around it you see what it calls, what calls it, what it reads, what it changes, and what's inside it. Tap another part to go further.
- **The trail** at the top shows where you've been. Tap any step to go back.
- **Keyboard:** arrow keys move between parts, **Enter** opens one, **Backspace** goes back a step.

### Code

The code itself, with line numbers and colors. There's a tab for each file.

- **Tap any name** to see what it is in the side panel. Every place it's used lights up.

### Explained

Every main part of the code in plain words, with where it's used.

- **Find a function, class or variable** searches the explanations.
- **Save as notes (.md)** saves them all as a Markdown file for a notes app like Obsidian or Notion.

## The side panel

With nothing selected, the side panel shows the project: how many files and lines, which languages, how many of each kind of thing, **Good places to start** (functions that start things off: nothing calls them, but they call others) and **Used the most**.

When you pick a part, it shows:

- **What it is:** its kind, its name, and the file and line (tap it to jump there).
- **The code:** the first lines of it.
- **It calls**, **Called by**, **It changes**, **It reads** and **Inside it**. Tap any of them to open it.
- **Where it's used:** every line that reads it, changes it or calls it. Tap one to jump to that line.
- **← The whole project** goes back to the overview.

## Explain it with an AI

If you've set up an AI ([[Use Your Own AI]]), each part has an **Explain it with** button (with your AI's name). It sends that part's code to your AI and asks for a short explanation: what it does, what goes in and what comes out, and a warning if it spots a likely bug. Without an AI, the plain-words explanations still work.

## Good to know

- In the browser version, each paste, file pick, `.zip` or GitHub link you read uses one of the 2 uploads per browser. The example code and the guide's Express button don't. The Android app has no limit.
- Your code stays on your device. Only a GitHub link goes to GitHub, and only **Explain it with** sends code to your AI.
- Inside claude.ai the reader can't reach GitHub. Download the project as a `.zip` and open that instead.
- The reader finds names by reading the code, not by running it. In very dynamic code (names built at run time), it can miss a call.

Next: [[Customizing]]
