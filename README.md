# Engineering Coursework Portfolio

Selected coursework by **Chenze Qi**, a Software Engineering undergraduate at **Shandong University (Class of 2029)** and an exchange student at **UC Berkeley**.

This portfolio introduces my coursework across data structures, data analysis, database systems, and computer architecture.

## Project index

| Project | Course | Main technologies | Engineering focus |
| --- | --- | --- | --- |
| [World explorer](#world-explorer) | CS61B · Proj 5 | Java | Team project, procedural generation, BFS, line of sight |
| [WordNet search](#wordnet-search) | CS61B · Proj 4C/4D | Java | Graph traversal, intersections, frequency ranking |
| [Particle simulator](#particle-simulator) | CS61B · Proj 0 | Java | Local rules and grid updates |
| [Map benchmarks](#map-benchmarks) | CS61B · HW 05/07 | Java | BSTs, hashing, timing experiments |
| Deque implementations | CS61B · Proj 1/2 | Java | Data structure APIs, generics, testing |
| NGram word-frequency explorer | CS61B · Proj 4A | Java | Data parsing, maps, time series |
| Percolation simulation | CS61B · Proj 3 | Java | Connectivity modeling, simulation, statistics |
| RookieDB | CS186 | Java, SQL, Maven | Indexing, query processing, transaction concurrency |
| Computer architecture projects | CS61C | C, RISC-V, Logisim | Low-level programming and CPU organization |

## World explorer

[Play Starlit Ruins in your browser →](https://manuel-sdu.github.io/#explore)

This independent JavaScript adaptation adds a crystal hunt and a portal. The original team project and its Java source remain private.

**CS61B · Proj 5 · Java**

Our team built a tile world from a seed. Click a destination to walk there, explore with limited visibility, then save and resume.

We connected rooms with corridors and used breadth-first search to route the player around walls. A nearby tile can still be hidden if a wall blocks the view. The interface supports English, Chinese and Spanish.

## WordNet search

**CS61B · Proj 4C/4D · Java**

Find more specific terms shared by several words, then rank them by usage over a chosen period.

The query combines two kinds of data. A directed graph identifies candidate words and historical NGram counts determine which candidates make the top k. Changing the years can change the ranking even when the graph stays fixed.

## Particle simulator

**CS61B · Proj 0 · Java**

Watch sand fall, water flow, plants grow and fire spread as particles react to neighboring cells.

The project links individual particle behavior to a grid simulation. A barrier changes where a particle can move, while a limited lifespan changes how long it remains active.

## Map benchmarks

**CS61B · HW 05/07 · Java**

I implemented a binary search tree map and a hash map, then timed operations on both.

The experiments connect timing measurements to the structure behind a common API. Tree shape affects the length of a search path, while key distribution affects how many entries share a hash bucket.

## Deque implementations

**Context:** Course projects implementing a double-ended queue through linked and array-based representations.

**Work represented:** Java implementations and accompanying test files for the course’s deque interface.

**Technical focus:** Generic collections, object-oriented interfaces, boundary cases, and the relationship between representation choices and operation costs.

## NGram word-frequency explorer

**Context:** A course application for exploring historical word-frequency data.

**Work represented:** Implementations of time-series and word-history data structures, file parsing, and query handlers within the course-provided application framework.

**Technical focus:** Organizing a dataset for repeated queries, working with time ranges and relative frequencies, and separating data processing from presentation.

## Percolation simulation

**Context:** A grid-based simulation used to study connectivity and percolation behavior.

**Work represented:** A Java implementation of the percolation model, alongside simulation, statistics, and testing files.

**Technical focus:** Modeling state, connectivity queries, input validation, and interpreting experimental results.

## RookieDB database systems

**Context:** A sequence of projects extending an instructor-provided educational database system.

**Coursework areas:** SQL, B+ tree indexing, join algorithms, query optimization, and transaction concurrency. These are distinct course components with separate implementation and testing requirements.

**Technical focus:** Understanding how storage, query execution, and concurrency control fit together in a database codebase, using the course-provided engine and test infrastructure.

## Computer architecture

**Context:** CS61C coursework connecting C programming, RISC-V assembly, and digital logic.

**Coursework areas:** Memory and pointers, assembly-level execution, and processor datapath and control, including the CS61CPU project.

**Technical focus:** Connecting software behavior to the hardware that executes it, and developing a foundation for reasoning about low-level correctness.

## Source availability and attribution

This repository contains public project descriptions. Coursework follows instructor-provided specifications and uses course frameworks and libraries, including Princeton’s algs4 library for the percolation project.

CS61C and CS186 explicitly restrict public distribution of solutions. Source code stays in the original private repositories. Any future sharing will follow the applicable course rules and permissions.

- [CS61C course policies](https://cs61c.org/fa26/policies/)
- [CS186 academic integrity guidelines](https://cs186berkeley.net/integrityguidelines/)

## About me

I’ve worked with Shandong University’s **CAI working group** since September 2026, researching the reliability of data generated by AI agents. I’m seeking **software engineering internships in the United States and China**.

[GitHub profile](https://github.com/Manuel-SDU) · [LinkedIn](https://www.linkedin.com/in/chenze-qi-a41589440/)
