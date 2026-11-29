# Sound alerts in graphic log files for complex autonomous systems

**Author:** Rodolfo Berretti · ORCID [0009-0008-3313-1951](https://orcid.org/0009-0008-3313-1951)

**Italian version of this page:** [README.md](README.md)

Demonstration software of a graphic log file for complex autonomous systems. The ground base uses it to verify from outside the decisions taken on board. The example is a mission to Mars: a descent module and three robots, 144 parameters on 4 pages of 6 areas × 6 parameters.

This version adds **sound alerts**. There are only two, easy to tell apart by ear, because they mark serious failures:

| Sound | When it plays |
|---|---|
| **3 high tones** (880 Hz, 0.2 s each) | a parameter crosses the B2 threshold |
| **long low tone** (220 Hz, 5 s) | the signal between the lander and Earth is lost |

Crossing the B1 threshold makes no sound: it shows only as a colour in the grid.

> **Names, values and scenarios are invented and declared**, only to test the method.

## The demos

| Language | Demo |
|---|---|
| Italian | [Open the Italian demo](https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/it.html) |
| English | [Open the English demo](https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/en.html) |

Each demo is a single HTML file: it opens in any browser, with nothing to install. The demos open directly at these addresses:

- start page, with both demos: https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/
- Italian: https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/it.html
- English: https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/en.html

## How to use it

1. Choose the scenario with the **A** or **B** keys at the top of the panel.
2. To simulate the loss of signal, tick **"Loss of signal at T+50 h, with no recovery"**.
3. Press **"Play"**. The simulation starts at T+0 and the frames arrive one at a time, as on the ground. Each frame is 1 hour of mission: the counter next to the controls shows the time, for example "T+36 h".

Browsers let a page play sound only after a click, so the sounds start after "Play" is pressed.

**Sound controls:**

- The **«Listen»** keys play the two sounds before the simulation, so the reader learns to recognise them.
- Sound and colour arrive together. While the 3 tones play, the next frame waits for them to end (0.8 s): each sound starts at the instant its colour appears, and two sounds never overlap.
- The sound playing stops in four ways: "Acknowledge", "Pause", unticking "Sound" or pressing a «Listen» key again.

## Severity classes

Each area of the system has a **class**, that is, the severity of the consequence if one of its parameters crosses B2. The classes are decided at design time, reasoning like someone on board who above all wants to save himself and get home.

| Class | Consequence | Areas in the demo |
|---|---|---|
| **4** | loss of the lander, no way home | descent module: energy, thermal, attitude and structure, computing |
| **3** | loss of the link with Earth | descent module: communications |
| **2** | loss of a robot | robots: energy, thermal, mobility, navigation, communications and computing |
| **1** | loss of scientific data | module instruments; robot arm and instruments |

The class sets the order of the emergencies: if two arrive together, the higher class opens first, and a class 4 emergency at once takes the screen from a lower class one. A **real no return** is a combination of vital parameters, foreseen at design time, entirely beyond the thresholds: for example, in scenario B, the module battery charge beyond B2 together with the solar array power beyond B1.

## Scenario A: wheels of Robot 2 and link of the module

| Mission time | Sound | Cause |
|---|---|---|
| T+42 h | 3 tones | Robot 2, D1 wheel motor current beyond B2: the robot stops and goes into safe mode |
| T+43 h | 3 tones | Module, D1 relay margin beyond B2: the combination "Link of the module" becomes real (class 3). The module takes the screen and Robot 2 is queued |
| T+44 h | 3 tones | Module, D2 packets lost beyond B2 |
| after T+50 h | long tone | Loss of signal, at the first frame that does not arrive (only with the box ticked) |

Before T+42 h the demo is silent.

## Scenario B: dust storm, energy of the module (class 4)

| Mission time | Sound | Cause |
|---|---|---|
| T+36 h | 3 tones | Module, A3 battery charge beyond B2 with A4 beyond B1: the combination "Energy of the module" is complete. It is a real no return of class 4: no way home |
| T+41 h | 3 tones | Module, A4 solar array power beyond B2 |
| T+42 h | 3 tones | Robot 2, D1 wheel motor current beyond B2: the robot stops and is queued |
| T+44 h | 3 tones | Module, A6 dust on arrays beyond B2 |
| T+50 h | 3 tones | Robot 1, E6 camera visibility beyond B2. The atmospheric opacity confirms the fall: it is real, and the robot is queued |
| after T+50 h | long tone | Loss of signal (only with the box ticked) |
| T+55 h | 3 tones | Module, F4 dust opacity beyond B2 (only without the loss of signal) |

Before T+36 h the demo is silent.

The mission time is the one shown by the counter in the demo ("Frame … · T+… h"). The sound starts at the same instant the colour appears in the grid.

## The log file

The **"Store the log file"** key saves the whole sequence in two files:

- an HTML file that opens in any browser: for each frame it holds the summary band, the four grids, the table of on-board values, the time, the coded frame (9 bits per parameter) and the SHA-256 fingerprint of its data;
- a JSON file with the same data.

## Reference publications

This demo adds sound alerts to the work:

- *Multiple graphical log files for several independent, autonomously managed complex systems* (English), DOI [10.5281/zenodo.24477890](https://doi.org/10.5281/zenodo.24477890)
- *File di log grafici multipli per più sistemi complessi indipendenti a gestione autonoma* (Italian), DOI [10.5281/zenodo.24476255](https://doi.org/10.5281/zenodo.24476255)

Circular scheme: Italian DOI [10.5281/zenodo.24398663](https://doi.org/10.5281/zenodo.24398663), English DOI [10.5281/zenodo.24399196](https://doi.org/10.5281/zenodo.24399196). Patent 1183052: DOI [10.5281/zenodo.18519910](https://doi.org/10.5281/zenodo.18519910).

## License and Citation

This project, including the methodology, visual layouts, source code and accompanying documentation, is openly released for the benefit of the scientific, engineering and educational communities.

* **Methodology, layouts and documentation:** licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share, study and adapt the material for any purpose, provided appropriate credit is given to the author.
* **Source code (HTML / JavaScript):** licensed under the [MIT License](https://opensource.org/license/mit), full text in the [`LICENSE`](LICENSE) file. Permission is granted to use, copy, modify and integrate the code into other systems, provided the original copyright notice is retained.

### How to cite this work

If you use this methodology, visual scheme or source code in research, prototypes or publications, please cite the author and the permanent Zenodo DOIs:

> **Berretti, R. (2026).** *Multiple graphical log files for several independent, autonomously managed complex systems.* Zenodo. DOI: [`10.5281/zenodo.24477890`](https://doi.org/10.5281/zenodo.24477890) (English) · Italian version: *File di log grafici multipli per più sistemi complessi indipendenti a gestione autonoma*, DOI: [`10.5281/zenodo.24476255`](https://doi.org/10.5281/zenodo.24476255) — ORCID: [`0009-0008-3313-1951`](https://orcid.org/0009-0008-3313-1951)
>
> Demo: *Sound alerts in graphic log files for complex autonomous systems* — Mars expedition: control grids, coded frame, autonomous decisions and sound alerts.
