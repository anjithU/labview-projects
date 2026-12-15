# LabVIEW Labs

A collection of my LabVIEW laboratory projects.

## Projects

| Folder | Project | Description |
|--------|---------|-------------|
| [Lab 1](Lab%201/) | `Lab1_zad1.lvproj`, `Lab1_zad1.vi` … `Lab1_zad3.vi` | Project tree, controls and indicators, numeric range limits, switch-selected text ([interactive walkthrough](Lab%201/walkthrough.html)) |
| [Lab 2](Lab%202/) | `Lab2_zad1.vi` … `Lab2_zad5.vi` | Loops, timing, shift registers, PWM, moving average ([interactive walkthrough](Lab%202/walkthrough.html)) |
| [Lab 3](Lab%203/) | `Lab3_zad1.vi` … `Lab3_zad4.vi` | Arrays: nested For Loops, Delete From Array, Build Array, search ([interactive walkthrough](Lab%203/walkthrough.html)) |
| [Lab 4](Lab%204/) | `Lab4_zad1.vi` … `Lab4_zad4.vi`, `Lab4_FFT.vi` (subVI) | Event Structure, clusters, subVI, FFT and peak detection ([interactive walkthrough](Lab%204/walkthrough.html)) |
| [Lab 5](Lab%205/) | `Lab5_zad1.vi`, `Lab5_zad2.vi`, `Glob_Variable.vi` | Parallel loops, global variables, queues (producer/consumer) ([interactive walkthrough](Lab%205/walkthrough.html)) |
| [Lab 6](Lab%206/) | `Lab6_zad1.vi` … `Lab6_zad3.vi` | State machine, error handling, saving and reading .txt files ([interactive walkthrough](Lab%206/walkthrough.html)) |
| [Lab 7](Lab%207/) | `Lab7_zad1.vi`, `Lab7_config.vi` (settings subVI); `Lab7_zad2.vi` not built yet | References, Property and Invoke Nodes, settings subVI window ([interactive walkthrough](Lab%207/walkthrough.html)) |

## How to open

1. Install [NI LabVIEW](https://www.ni.com/labview).
2. Clone the repository:
   ```bash
   git clone https://github.com/anjithU/labview-projects.git
   ```
3. Open the `.vi` file you want to run from its lab folder (Lab 1 also has a `.lvproj` project file). Keep each lab's files together: some VIs call a subVI or global variable from the same folder.

## Walkthroughs

Each lab folder can include a `walkthrough.html`: a self-contained, interactive, click-by-click guide for building that lab in LabVIEW.

- [Lab 1 walkthrough](Lab%201/walkthrough.html)
- [Lab 2 walkthrough](Lab%202/walkthrough.html): Loops, timing, shift registers, PWM, moving average
- [Lab 3 walkthrough](Lab%203/walkthrough.html): Arrays: nested For Loops, Delete From Array, Build Array, search
- [Lab 4 walkthrough](Lab%204/walkthrough.html): Event Structure, clusters, subVI, FFT and peak detection
- [Lab 5 walkthrough](Lab%205/walkthrough.html): Parallel loops, global variables, queues (producer/consumer)
- [Lab 6 walkthrough](Lab%206/walkthrough.html): State machine, error handling, saving and reading .txt files
- [Lab 7 walkthrough](Lab%207/walkthrough.html): References, Property and Invoke Nodes, settings subVI window

To view one, download or clone the repo and open the `.html` file in any web browser (GitHub only shows the source code). If you turn on GitHub Pages for this repo (Settings → Pages → deploy from `main`), it will also be viewable online at `https://anjithu.github.io/labview-projects/Lab%201/walkthrough.html` (change the number for other labs).

Labs 3 and 5 have no written manual in the course files; their walkthroughs are reconstructed from the instructor's solution screenshots.
