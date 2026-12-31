# Bùi Thế Dũng (The Dung Bui)

**Information Systems Undergraduate · UET–VNU Hanoi**  
*SAT Lab @ VNU-UET · SAT/MaxSAT Encodings, Formal Verification, Combinatorial Optimization & Software Systems*

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=FVmThvgAAAAJ)
[![arXiv](https://img.shields.io/badge/arXiv-2611.22043-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.22043)
[![Research Email](https://img.shields.io/badge/Research-dungbt.research%40gmail.com-24292F?style=flat-square&logo=gmail&logoColor=white)](mailto:dungbt.research@gmail.com)
[![Student Email](https://img.shields.io/badge/VNU_Email-25023189%40vnu.edu.vn-0B5394?style=flat-square)](mailto:25023189@vnu.edu.vn)

---

## About

I am a second-year Information Systems undergraduate at the University of Engineering and Technology, Vietnam National University, Hanoi (UET–VNU), and an undergraduate researcher at **SAT Lab @ VNU-UET**. My work focuses on **SAT/MaxSAT encodings, formal verification, and combinatorial optimization**—building exact solvers, independent verification pipelines, and cross-paradigm benchmarks for NP-hard scheduling, routing, and matching problems—alongside reliable software systems.

## Technical Reports & Competitions

- **A Hybrid Exact–Heuristic Solver for the Integrated Passenger and Parcel Transportation Problem**<br>
  **The Dung Bui**, Ha Thu Nguyen. *arXiv:2611.22043*, 2026.<br>
  *SOICT 2026 Student Contest (**Team SyncWave**) — Finalist & Technical Report Session Presenter (1 of 8 invited teams).*<br>
  *Contribution: Conceptualization, hybrid methodology design, and technical report.*<br>
  [[arXiv](https://arxiv.org/abs/2611.22043)] · [[PDF](https://arxiv.org/pdf/2611.22043)] · [[Code](https://github.com/bui-the-dung/Integrated-Passenger-and-Parcel-Transportation-SOICT-2026)] · [[Contest](https://soict.org/competition/)]

## Selected Projects & Research Artifacts

### SAT/MaxSAT, Formal Verification & Optimization

| Repository | Summary & Experimental Highlights |
| :--- | :--- |
| [**Peer-Norm-Two-Sided-Matching-SAT**](https://github.com/bui-the-dung/pn-tsm-sat) | SAT/MaxSAT encoding suite (`A0`–`A5`), `MUSX` conflict diagnosis, and independent Zero-SAT verifier for Peer-Norm Two-Sided Matching. Verified **640/640** scaling runs up to *N* = 1000, *k* = 25 (`A3` cuts CDCL conflicts by **>20×**; `MUSX` certifies `UNSAT` cores in **0.57–1.03s** median), with cross-paradigm boundaries against `HiGHS`, `CP-SAT`, and `Clingo`. |
| [**Integrated-Passenger-and-Parcel-Transportation-SOICT-2026**](https://github.com/bui-the-dung/Integrated-Passenger-and-Parcel-Transportation-SOICT-2026) | Single-file, standard-library Python hybrid exact–heuristic solver combining `O(1)` latest-arrival slack, ALNS, and exact route enumeration with Set Packing branch-and-bound, Lagrangian bounds, and reduced-cost fixing. Scored **487,237** total benefit across 38 official instances (max 277s, 279 MB RAM). |
| [**Firefighter-Problem-SAT-MaxSAT-CPSAT**](https://github.com/bui-the-dung/Firefighter-Problem-SAT-MaxSAT-CPSAT) | Exact SAT, MaxSAT, and CP-SAT encodings with bound-based preprocessing for the Firefighter Problem. Proves optimality on **300/300** 50-vertex graphs (2.0s avg vs. 2.8s BBGRL) and outperforms BBGRL on **42/300** 100-vertex instances, with scalability analysis for *n* ≥ 500. |
| [**MDVSP-MaxSAT**](https://github.com/bui-the-dung/MDVSP-MaxSAT) | Exact SAT/MaxSAT + CEGAR encoding for the Multi-Depot Vehicle Scheduling Problem. Verified optimal on small instances, with an empirical negative-result analysis of variable-explosion bottlenecks on large graphs. |

### Software & Information Systems

| Repository | Summary & Technical Highlights |
| :--- | :--- |
| [**Realtime-Auction-JavaFX**](https://github.com/bui-the-dung/Realtime-Auction-JavaFX) | Multi-client real-time auction platform built with JavaFX, SQL, and a concurrent client–server architecture, featuring role-based workflows, synchronized live bidding, anti-sniping time extension, and automated wallet settlement. |

## Current Focus

- Modular incremental SAT pipelines and Pseudo-Boolean encodings (Order, Totalizer, BinMerge, GTE) for combinatorial scheduling (**RCPSP/max**).
- Independent Zero-SAT verification, `MUSX`/UNSAT-core conflict diagnosis, and reproducible cross-paradigm benchmarks (`SAT/MaxSAT` vs. `MILP`, `CP-SAT`, `ASP`).
- Open to research collaborations, lab projects, and software engineering or optimization internships.

## Technical Skills

| Area | Stack |
| :--- | :--- |
| **Languages** | Python, Java, SQL, LaTeX |
| **Solvers & Optimization** | PySAT, Hermax, HiGHS, OR-Tools CP-SAT, Clingo · PB Encodings, MUSX, CEGAR, ALNS |
| **Tools & Systems** | JavaFX, NumPy, Pandas, Matplotlib, pytest, Git |
