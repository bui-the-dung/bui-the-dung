# Bùi Thế Dũng (The Dung Bui)
 
**Information Systems Undergraduate · UET–VNU Hanoi**  
*SAT Lab @ VNU-UET · SAT/MaxSAT Encodings, Formal Verification, Combinatorial Optimization & Software Systems*
 
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=FVmThvgAAAAJ)
[![arXiv](https://img.shields.io/badge/arXiv-2611.22043-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.22043)
[![Research Email](https://img.shields.io/badge/Research-dungbt.research%40gmail.com-24292F?style=flat-square&logo=gmail&logoColor=white)](mailto:dungbt.research@gmail.com)
[![Student Email](https://img.shields.io/badge/VNU_Email-25023189%40vnu.edu.vn-0B5394?style=flat-square)](mailto:25023189@vnu.edu.vn)
 
---
 
## About
 
I am a second-year Information Systems undergraduate at the University of Engineering and Technology, Vietnam National University, Hanoi (UET–VNU), and an undergraduate researcher at **SAT Lab @ VNU-UET**. I build exact and hybrid solvers for hard scheduling, routing and matching problems, check their results with independent verifiers, and develop software systems in Java.
 
## Technical Reports & Competitions
 
- **A Hybrid Exact–Heuristic Solver for the Integrated Passenger and Parcel Transportation Problem**<br>
  **The Dung Bui**, Ha Thu Nguyen. *arXiv:2611.22043*, 2026.<br>
  *SOICT 2026 Student Contest (**Team SyncWave**): Finalist & Technical Report Session Presenter (1 of 8 invited teams).*<br>
  *Contribution: Conceptualization, hybrid methodology design, implementation, and technical report.*<br>
  [[arXiv](https://arxiv.org/abs/2611.22043)] · [[PDF](https://arxiv.org/pdf/2611.22043)] · [[Code](https://github.com/bui-the-dung/Integrated-Passenger-and-Parcel-Transportation-SOICT-2026)] · [[Contest](https://soict.org/competition/)]
 
## Selected Projects & Research Artifacts
 
### SAT/MaxSAT, Formal Verification & Optimization
 
| Repository | Summary & Experimental Highlights |
| :--- | :--- |
| [**Peer-Norm Two-Sided Matching**](https://github.com/bui-the-dung/pn-tsm-sat) | SAT/MaxSAT encodings, conflict diagnosis and an independent verifier for a two-sided matching problem. Verified **640/640** scaling runs (up to *N* = 1000, *k* = 25); the best encoding cuts solver conflicts by **more than 20×**. |
| [**Passenger & Parcel Routing (SOICT 2026)**](https://github.com/bui-the-dung/Integrated-Passenger-and-Parcel-Transportation-SOICT-2026) | Standard-library Python solver combining exact route selection with large neighborhood search. Total benefit of **487,237** on 38 official instances, within the 5-minute limit (max 277s, 279 MB RAM). |
| [**Firefighter Problem**](https://github.com/bui-the-dung/Firefighter-Problem-SAT-MaxSAT-CPSAT) | With Nguyễn Kim Trung Đức (SAT encoding design): implemented the SAT, MaxSAT and CP-SAT solvers, preprocessing and experiments. CP-SAT proved optimality on all **300** 50-vertex graphs and improved on the BBGRL reference results on **42 of 300** 100-vertex graphs. |
| [**Multi-Depot Vehicle Scheduling**](https://github.com/bui-the-dung/MDVSP-MaxSAT) | Exact SAT/MaxSAT approach with iterative refinement (CEGAR). Optimal on small instances; analyzed why the number of variables makes large instances intractable. |
 
### Software & Information Systems
 
| Repository | Summary & Technical Highlights |
| :--- | :--- |
| [**Real-time Auction Platform**](https://github.com/bui-the-dung/Realtime-Auction-JavaFX) | Team of 4. Multi-client auction system (JavaFX, Java sockets, MySQL) with live bidding. **My work:** database schema and data access layer, login and registration with password hashing, and password recovery by email OTP with rate limiting and expiry. |
 
## Current Focus
 
- Incremental SAT pipelines and Pseudo-Boolean encodings for project scheduling (**RCPSP/max**).
- Independent verification of solver results and reproducible benchmarks across SAT/MaxSAT, MILP, CP-SAT and ASP.
- Open to research collaborations, lab projects, and software engineering or optimization internships.
 
## Technical Skills
 
| Area | Stack |
| :--- | :--- |
| **Languages** | Python, Java, SQL, LaTeX |
| **Solvers & Optimization** | PySAT, Hermax, HiGHS, OR-Tools CP-SAT, Clingo · PB Encodings, MUSX, CEGAR, ALNS |
| **Tools & Systems** | JavaFX, MySQL, Maven, NumPy, Pandas, Matplotlib, pytest, Git |
 
