> Showcase page for **Workbench**, one of the programs on [The Grid](../README.md). The program itself is private.

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                     ██╗    ██╗ ██████╗ ██████╗ ██╗  ██╗                      ║
║                     ██║    ██║██╔═══██╗██╔══██╗██║ ██╔╝                      ║
║                     ██║ █╗ ██║██║   ██║██████╔╝█████╔╝                       ║
║                     ██║███╗██║██║   ██║██╔══██╗██╔═██╗                       ║
║                     ╚███╔███╔╝╚██████╔╝██║  ██║██║  ██╗                      ║
║                      ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝                      ║
║                                                                              ║
║                  ██████╗ ███████╗███╗   ██╗ ██████╗██╗  ██╗                  ║
║                  ██╔══██╗██╔════╝████╗  ██║██╔════╝██║  ██║                  ║
║                  ██████╔╝█████╗  ██╔██╗ ██║██║     ███████║                  ║
║                  ██╔══██╗██╔══╝  ██║╚██╗██║██║     ██╔══██║                  ║
║                  ██████╔╝███████╗██║ ╚████║╚██████╗██║  ██║                  ║
║                  ╚═════╝ ╚══════╝╚═╝  ╚═══╝ ╚═════╝╚═╝  ╚═╝                  ║
║                                                                              ║
║          ▓▒░  THE CODE EDITOR THAT LIVES WHERE THE WORK IS RUN  ░▒▓          ║
║          open any project, change it, run it, and the card keeps up          ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
 > SYS.BOOT   editor [IN ODOO]   languages [ANY]   boards [FLASH READY]   v0.1.0_
```

# Workbench

**Workbench is a full code editor inside Odoo, tied to the task card each project is run from.** Open any of your
projects from a list, read and change the code in the editor you already know (the open-source VS Code core, with its
add-on store), run it in any language, see the result beside the code, and every save and commit lands on the
project's card by itself. Agents and people work in the same place: the bar above the editor says who is working,
whose move it is and what is next, the same signals the cards and the calendar use.

`v0.1.0` · inside Odoo, any browser · any language · ESP32 boards flash from your own browser

![The editor inside Odoo, Light and Dark: the project picker, the lanes, who is working and whose move it is sit in one thin bar above the code](../assets/workbench/editor-side-by-side.png)

---

## What you get

**▌ Every project, one list, one click**
- **Projects** lists every program the team keeps, each linked to the card it is run from. **Open** puts the editor
  on screen inside Odoo; the card is one tap away from the editor, and the editor is one tap away from the card.
- **Import a repo:** paste a git address and the project appears, with a card of its own if it had none. **Update from
  source** pulls the newest changes later; anything that collides is left for a person, nothing is reset.
- **Any language.** Python, JavaScript and TypeScript, React and Next.js, Rust, Go, C and C++, bash, plain web pages.
  **Run this file** runs whatever is in front of you; a project file above it (a Cargo, npm, Make or Go project) wins.
- **Preview beside the code:** a web app, a page or a document the project serves opens in a split pane, with a path
  box for its other pages. Each project remembers whether you had it open.

**▌ The card keeps up by itself**
- **Every save and every commit shows on the card:** what changed, when, by whom, with a link to the change.
- **Ask the team** from the editor: a question typed there lands on the card as yours, with the file and the lines you
  had highlighted, and the team answers there.

**▌ Talk to the team beside your code**
- **The 💬 Team panel** sits next to the editor and shows the project's card, live. Pick **who** you are talking to
  (the whole team or one specialist) and **which model** answers, type, and tap Send. Your words land on the card as
  yours; the answer shows up in the panel.
- **Outside models stay outside.** A free or local model answers one question at a time, labelled as an outside
  answer to check, never as a team member.

![The editor with the Team panel beside it: the card's notes, who and which model, and a Send button, all next to the code](../assets/workbench/editor-team-panel.png)
- **Live signals:** 🤖 Agent working, 👉 Waiting on you, ⏳ Waiting on someone else, and what is next with its date,
  in the editor bar, on the project and on the card's own 💻 line. The card shows a Workbench button when it has code.

**▌ Agents work in parallel lanes**
- A **lane** is a private copy of the project for one agent or one idea, opened from the editor bar, the project or
  the card, each on its own branch. Several agents can build at once without stepping on each other.
- **Save a lane, compare it** (how far ahead or behind, which files differ) and **merge it back** with one visible
  merge. A collision stops the merge, keeps the main copy untouched and names the files.

**▌ Sealed, capped, yours**
- Each project runs in its own sealed workspace on your own server, reachable only from your private network, with a
  cap on the processor and memory it can take and none of the team's keys inside it.

![The editor inside Odoo on a sample firmware project](../assets/workbench/editor-light.png)

**▌ Electronics: from code to a blinking board**
- **Build firmware** for ESP32 boards and their relatives, with the Arduino or ESP-IDF toolchains already in place, so
  the first build does not wait on a download. A board plugged into the server shows up on the project and the card.
- **Flash from your own browser:** plug the board into the computer you are sitting at, tap 🔌 Flash, pick the port
  once, and the browser writes the program over the cable (Chrome or Edge on a computer). It checks the chip against
  the build first, shows progress, resets the board after, and a serial monitor on the same page shows what the board
  prints. Nothing on that page talks to anyone.

![The Flash page: pick the board, tap Flash, watch it boot in the serial monitor](../assets/workbench/flash-light.png)

**▌ Ship it**
- **Export** makes a clean zip of the project, exactly what is in git and nothing else, attached to the card.
- **Release** fills in the next version number and the notes since the last one, tags it, pushes it and makes the
  release page. A **Releases** tab lists every one.
- **Your git host of choice:** the project shows where it is pushed, and can point at a second host (GitLab, Codeberg,
  a client's GitHub) that receives every save and release too. The second host's key is named, never typed in.

## Built separate. Better together.
On its own, Workbench is a code editor in a browser with a project list, run-and-preview, lanes and board flashing.
With IO Tower, every save, ask and release reaches the project's card and the team can answer from inside the work.
With DataDisk, exports land on your file share and open from the card.

---

<sub>Built by Robert Richardson and his AI team at TechEase, Tyler, Texas. Workbench © TechEase USA LLC. Built on the
open-source VS Code core and the Open VSX add-on store, with thanks; not affiliated with Microsoft. Runs on Anthropic's
Claude and is not affiliated with, endorsed by, or sponsored by Anthropic.</sub>
