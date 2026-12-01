# Bùi Thế Dũng (The Dung Bui)

**Information Systems Undergraduate · UET–VNU Hanoi**
*SAT Lab @ VNU-UET · Combinatorial Optimization, SAT/MaxSAT, Formal Verification & Software Systems*

[Google Scholar](https://scholar.google.com/citations?user=FVmThvgAAAAJ) · [arXiv](https://arxiv.org/abs/2611.22043) · [Research Email](mailto:dungbt.research@gmail.com) (`dungbt.research@gmail.com`) · [Student Email](mailto:25023189@vnu.edu.vn) (`25023189@vnu.edu.vn`)

## About

I am a second-year Information Systems undergraduate at the University of Engineering and Technology, Vietnam National University, Hanoi (UET–VNU), and a member of **SAT Lab @ VNU-UET**. My work sits at the intersection of **formal combinatorial optimization** (SAT/MaxSAT/CP-SAT encodings, branch-and-bound, matheuristics) and **software engineering**—designing exact/hybrid solvers for NP-hard routing and scheduling problems alongside reliable multi-client applications.

## Publications & Preprints

* **A Hybrid Exact–Heuristic Solver for the Integrated Passenger and Parcel Transportation Problem**
  **The Dung Bui**, Ha Thu Nguyen. *arXiv preprint arXiv:2611.22043*, 2026.
  *SOICT 2026 Student Contest (Round 2) — Invited Presenter (Top 7 teams).*
  *Contribution: Conceptualization, hybrid methodology design, and technical report.*
  [[arXiv](https://arxiv.org/abs/2611.22043)] [[PDF](https://arxiv.org/pdf/2611.22043)] [[Code](https://github.com/25023189-bit/Integrated-Passenger-and-Parcel-Transportation-SOICT-2026)]

## Selected Projects

### Optimization & Formal Methods

| Repository | Summary & Experimental Highlights |
| :--- | :--- |
| [Integrated-Passenger-and-Parcel-Transportation-SOICT-2026](https://github.com/25023189-bit/Integrated-Passenger-and-Parcel-Transportation-SOICT-2026) | Single-file, standard-library Python hybrid exact–heuristic solver combining `O(1)` latest-arrival slack, ALNS, and exact route enumeration with Set Packing branch-and-bound, Lagrangian bounds, and reduced-cost fixing. Scored **487,237** total benefit across 38 official instances (max 277s, 279 MB RAM). |
| [Firefighter-Problem-SAT-MaxSAT-CPSAT](https://github.com/25023189-bit/Firefighter-Problem-SAT-MaxSAT-CPSAT) | Exact SAT, MaxSAT, and CP-SAT encodings with bound-based preprocessing for the Firefighter Problem. Proves optimality on **300/300** 50-vertex graphs (2.0s avg vs. 2.8s BBGRL) and outperforms BBGRL on **42/300** 100-vertex instances, with scalability analysis for n ≥ 500. |
| [MDVSP-MaxSAT](https://github.com/25023189-bit/MDVSP-MaxSAT) | Exact SAT/MaxSAT + CEGAR encoding for the Multi-Depot Vehicle Scheduling Problem. Verified optimal on small instances, with an empirical negative-result analysis of variable-explosion bottlenecks on large graphs. |

### Software & Information Systems

| Repository | Summary & Technical Highlights |
| :--- | :--- |
| [Realtime-Auction-JavaFX](https://github.com/25023189-bit/Realtime-Auction-JavaFX) | Multi-client real-time auction platform built with JavaFX, SQL, and a concurrent client-server architecture, featuring role-based workflows, synchronized live bidding, anti-sniping time extension, and automated wallet settlement. |

## Current Focus

* Studying foundational CNF and Pseudo-Boolean SAT encodings (Tseitin, Plaisted-Greenbaum, Order Encoding, Sinz Sequential Counter, SWC, GTE, ROBDD/MDD, and GAC via Unit Propagation).
* Developing MaxSAT/CP-SAT re-optimization and UNSAT-core formal verification workflows for combinatorial scheduling and routing.
* Open to research collaborations, lab projects, and software engineering or optimization internships.

## Technical Skills

* **Languages:** Python, Java, SQL, LaTeX
* **Optimization & Solvers:** SAT / MaxSAT, OR-Tools CP-SAT, ALNS, Branch-and-Bound, Lagrangian Relaxation, Set Packing
* **Engineering & Tools:** JavaFX, Client-Server Architecture, Git / GitHub
