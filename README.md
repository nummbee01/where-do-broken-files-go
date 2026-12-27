<div align="center">

# Where Do Broken Files Go?

### ft. 🧀 cheeseOS

A small interactive lab about what happens when you delete a file. 

[Try the live demo](https://nummbee01.github.io/where-do-broken-files-go/)

</div>

<p align="center">
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img src="https://cdn.simpleicons.org/html5/E34F26" alt="HTML5" height="32"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img src="https://cdn.simpleicons.org/css/1572B6" alt="CSS" height="32"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://cdn.simpleicons.org/javascript/F7DF1E" alt="JavaScript" height="32"></a>
  <a href="https://pages.github.com/"><img src="https://cdn.simpleicons.org/githubpages/222222" alt="GitHub Pages" height="32"></a>
</p>

---

## About

**cheeseOS** is a browser-based lab about deleted files. Delete files, empty the Cheese Bin, create hard links, overwrite data, run TRIM, recover files, carve a JPEG, flip bits, and take a quiz.

Everything is in one `index.html` file.

---

## What You'll Explore

| Level | Topic | What you do |
| --- | --- | --- |
| Quick Question | Prediction | Guess what happens after a file leaves the Cheese Bin. |
| Level 1 | 50 Shades of Deletion | Compare HDD and SSD deletion with TRIM. |
| Level 2 | Anatomy of a File | Learn about directory entries, inodes, and data blocks. |
| Level 3 | Desktop Lab | Delete, link, save, recover, and TRIM files. |
| Level 4 | Fragments | See what survives a partial overwrite. |
| Level 5 | Carving | Find JPEG markers in raw bytes. |
| Level 6 | Bit Lab | Flip bits to turn `hello world!` into `HELLO WORLD!`. |
| Level 7 | Myth or Fact? | Answer quiz questions and build a streak. |
| Lab Report | Final Checkpoint | Review XP, mission progress, quiz score, and badges. |

You earn XP and badges as you explore.

---

## Visual Identity

cheeseOS uses a warm paper-and-ink palette with a cheese-yellow accent.

| Token | Value | Used for |
| --- | --- | --- |
| Paper | `#fbf7ed` | Page background |
| Paper light | `#fffdf8` | Cards and panels |
| Ink | `#29251f` | Text and borders |
| Cheese | `#efb82f` | Buttons and highlights |
| Tomato | `#a93e2b` | Warnings and accents |
| Blue | `#286a83` | Focus rings and labels |
| Green | `#386b48` | Success states and notes |

Headings use **Cherry Bomb One**. Body text uses rounded system fonts and justified paragraphs.

---

## How It Works

```mermaid
flowchart LR
    A[index.html] --> B[CSS styling]
    A --> C[Vanilla JavaScript]
    C --> D[Deletion and Fragments scenes]
    C --> E[Desktop Lab simulation]
    C --> F[Carving and Bit Lab]
    C --> G[Quiz, XP, and badges]
    E --> H[Files, names, and 24 disk blocks]
    D --> I[SVG illustrations + controls]
    F --> J[Interactive byte and bit grids]
```

The lab state lives in a few structures:

- `files` - file contents, blocks, color, and recovery state
- `names` - directory entries on the desktop, in the bin, or gone
- `disk` - 24 simulated blocks that can be free, live, ghost, or wiped
- `SCENES` - SVG scenes for the deletion and overwrite sliders

Each action updates the state, then repaints the page. Progress stays in the current tab and resets on refresh.

---

## Technology

- **HTML5**
- **CSS3**
- **Vanilla JavaScript**
- **Google Fonts** - Cherry Bomb One

---

## Running Locally

Open `index.html` in a browser. Or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

---

## Live Demo

**https://nummbee01.github.io/where-do-broken-files-go/**

Deployed with GitHub Pages from `index.html` on `main`.

---

## Repository Layout

```text
where-do-broken-files-go/
├── index.html   # Complete single-file cheeseOS lab
└── README.md    # Project overview
```

---

## Built For

**Hack Club Explorables Challenge 2026-27**

Built by [Binam (@nummbee01)](https://github.com/nummbee01). 
