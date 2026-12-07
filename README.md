# Power Line Communication for Smart Grid and Industrial Monitoring

**Project type:** Critical literature review and proposed conceptual framework  
**Status:** Research documentation; **not** an implemented or experimentally validated PLC communication system.

## Project overview

Power Line Communication (PLC) uses existing electrical conductors to carry data. Its performance is affected by channel attenuation, changing network impedance, frequency-selective fading, and impulsive electrical noise. This project reviews these challenges and existing optimization methods, then presents a **conceptual impedance-aware and noise-constrained framework** linking channel conditions to communication performance and the timely delivery of monitoring data.

## Research approach

The research group organized the literature into four themes:

1. Channel propagation and network modeling.
2. Impedance measurement and matching.
3. Impulsive noise and mitigation.
4. Smart-grid and industrial-monitoring integration.

Members extracted study objectives, methods, assumptions, findings, limitations, and framework relevance. Four submitted review documents contained **51 review entries**, of which **five were overlapping entries**, resulting in **46 distinct publications** in the consolidated audit. The final manuscript cites a subset of these publications. The comparison distinguishes field measurements, simulations, analytical models, surveys, and preprints; theoretical capacity, simulated error rates, and measured application throughput are not treated as equivalent.

**Methodology limitation:** The initial database identification, screening, and exclusion totals were not retained. The flow diagram is *PRISMA-inspired* and explicitly marks these totals as not recorded. It is not a fully documented PRISMA 2020 systematic review.

## Proposed solution

The proposed conceptual workflow has six stages:

1. **Electrical network and sensors** — topology, loads, monitoring requirements.
2. **Channel-state estimation** — channel response, impedance, noise.
3. **Communication adaptation** — candidate matching, modulation, coding and noise mitigation.
4. **Link performance assessment** — SNR, Gaussian-reference rate benchmark, error performance.
5. **Monitoring-data delivery** — packet outcomes, retransmissions, delay.
6. **Application-level assessment** — probability of successful delivery before a deadline.

The dotted feedback path returns from application-level assessment to channel-state estimation. It is a proposed control concept, **not an implemented controller**.

### Key evaluation concept

The application-level metric is defined as

`P_timely(T) = Pr(S = 1, L <= T)`

where `S = 1` means a monitoring packet was successfully delivered, `L` is delivery latency, and `T` is the deadline. The impedance-dependent SNR and Gaussian-reference capacity relationships discussed in the manuscript are adapted/established modeling tools. **No experimental performance improvement is claimed.**

The illustrative impedance-dependent discussion focuses on low-voltage broadband PLC at approximately **2–30 MHz**. Narrowband and other network contexts are reviewed for supporting evidence, not assumed to share interchangeable numerical parameters.

For the complete equations, assumptions and citations, refer to **Section 8 of the manuscript**.

## Repository contents

```text
.
├── README.md
├── CITATION.cff
├── .gitignore
├── manuscript/
│   ├── PLC_research_paper.docx
│   └── PLC_research_paper.pdf
├── literature-review/
│   └── PLC_Master_Literature_Audit.xlsx
├── matlab/
│   ├── figure_1_6_1_review_flow.m
│   └── figure_8_2_1_plc_framework.m
├── figures/
│   ├── review_flow_prisma_inspired.png
│   ├── publication_years.png
│   ├── publication_sources_preliminary.png
│   └── framework_conceptual.png
└── framework/
    └── MODEL_NOTES.md
```

## Running the MATLAB scripts

1. Open the `matlab/` folder in MATLAB.
2. Run `figure_1_6_1_review_flow.m` for the PRISMA-inspired diagram.
3. Run `figure_8_2_1_plc_framework.m` for the conceptual framework.
4. Each script is written to export a high-resolution PNG, vector PDF, and editable MATLAB FIG to its own folder.

These scripts **only draw figures**; they do not simulate PLC channels or validate the proposed framework. MATLAB is required to execute the scripts. The scripts have not been run within MATLAB in preparing this repository.

## Limitations and next steps

- The framework has not been experimentally or numerically validated as an integrated system.
- Model parameters need calibration to actual electrical-network and noise data.
- Practical matching hardware, communication protocols, traffic and timing constraints must be specified before implementation.
- Some bibliographic entries and the preliminary publication-source grouping require final checking against publisher records.
- The manuscript is a working academic draft; review it before formal submission.

## Academic integrity

This repository contains the group's research documentation, **not executable evidence of a PLC system implementation**. Refer to the original publications cited in the manuscript. The rights to the research text, diagrams, and review compilation remain with their respective owners; no open-source license is granted by this repository.
