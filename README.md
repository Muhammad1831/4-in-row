<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showroom/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showroom/banner-light.svg" />
  <img src="docs/showroom/banner-light.svg" width="100%" alt="Four in a Row — 8x8 Terminal Edition in C" />
</picture>

<p align="center">
  <a href="https://sajjad-dehghan.ir/projects/four-in-a-row"><b>PLAY 8×8 BROWSER EDITION ↗</b></a> &nbsp;·&nbsp;
  <a href="#terminal-captures"><b>TERMINAL CAPTURES ↓</b></a> &nbsp;·&nbsp;
  <a href="#technical-highlights"><b>TECHNICAL HIGHLIGHTS ↓</b></a> &nbsp;·&nbsp;
  <a href="#compile--run"><b>COMPILE &amp; RUN ↓</b></a>
</p>

## Academic Context & Collaboration

Built as the final project for **Fundamentals of Programming** (B.Sc. Computer Engineering, Bu-Ali Sina University), co-authored as a pair with [**Sajjad Dehghan**](https://github.com/sajjad-dehghan).

- **Original C Engine (this repository):** Self-contained 8×8 two-player Connect Four terminal game written in pure C (`main.c`) with ANSI color selection, four-axis win detection, and a custom binary save/replay format.
- **Interactive Web Showroom:** Sajjad later built an [8×8 browser edition](https://sajjad-dehghan.ir/projects/four-in-a-row) faithfully preserving our original C game rules and replayable saves so anyone can try the game in a browser without compiling C locally.

---

## Terminal Captures

Real PowerShell captures of the compiled C program running on Windows:

<p align="center">
  <img src="docs/showroom/menu.png" width="48%" alt="Main terminal menu showing Help, Play, Save continuation, Binary file inspector, and Exit" />
  <img src="docs/showroom/color-select.png" width="48%" alt="Two-player ANSI color selection preventing duplicate token colors" />
</p>

<p align="center">
  <img src="docs/showroom/gameplay.png" width="48%" alt="Active 8x8 ASCII/ANSI Connect Four grid during two-player match" />
  <img src="docs/showroom/win-state.png" width="48%" alt="Diagonal four-in-a-row win detection announcing Player 2 victory" />
</p>

<details>
<summary><b>Binary Save Inspector Output (<code>0</code> &amp; <code>1</code> Bitstream)</b></summary>
<br/>
<p align="center">
  <img src="docs/showroom/binary-save.png" width="56%" alt="Terminal dump of the custom binary save file showing bit-packed player, column, and color records" />
</p>
</details>

---

## Technical Highlights

- **8×8 Gravity Grid & 4-Axis Win Scanner (`check_four_nuts`):** Evaluates horizontal, vertical, and both diagonal directions after each move while detecting full-board draws (`check_board`).
- **Bit-Packed Save & Replay Serialization (`ConvertB_info` / `ConvertB_step` / `FWrite` / `FRead`):** Encodes each move (active player, chosen column, and token color) into compact binary bit arrays persisted to disk, allowing interrupted matches to resume from the exact board state or be inspected raw from the main menu.
- **Input Validation & Distinct Player Colors (`Color` & `ChoiseColumn`):** Prevents out-of-bounds columns, overflowing full columns, or both players choosing identical ANSI colors, and supports mid-match exit (`-1`) with state preservation.

---

## Compile & Run

Uses standard C headers plus `<conio.h>` (Windows MinGW / MSVC console input):

```bash
gcc main.c -o four_in_a_row -lm
./four_in_a_row
```

---

## License & Credits

Co-authored by **Muhammad Saleh** ([`@Muhammad1831`](https://github.com/Muhammad1831)) and **Sajjad Dehghan** ([`@sajjad-dehghan`](https://github.com/sajjad-dehghan)).  
Released under the [MIT License](LICENSE).
