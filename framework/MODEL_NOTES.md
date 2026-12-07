# Conceptual framework notes

This framework is a **research proposal** for assessing how PLC channel quality affects monitoring-data delivery, not an implemented solution.

## Stages

| Stage | Inputs or activity | Indicative outputs |
|---|---|---|
| 1. Electrical network and sensors | Wiring topology, load profiles, monitoring traffic | Scenario inputs |
| 2. Channel-state estimation | Transfer function, source/load impedance, background and impulsive noise | Estimated channel state |
| 3. Communication adaptation | Matching choice, modulation, coding, mitigation | Candidate communication settings |
| 4. Link performance assessment | Effective channel, received noise, transmit constraints | SNR, Gaussian-reference rate, error estimates |
| 5. Monitoring-data delivery | Protocol overhead, retransmissions and packets | Packet success, latency |
| 6. Application-level assessment | Delivery outcomes and deadline | Timely delivery probability |

The feedback from Stage 6 to Stage 2 is **conceptual**. The model does not specify a fitted estimator or feedback controller.

## Mathematical scope

- `Y(f,t) = H(f,t) X(f,t) + N(f,t)`: established linear channel representation under an approximately stationary observation interval.
- `N(f,t) = N_b(f,t) + N_i(f,t)`: simplified conceptual decomposition; independence is not automatic.
- `Gamma(f) = (Z_L(f) - Z_0(f))/(Z_L(f) + Z_0(f))`: idealized transmission-line reflection coefficient; minimizing reflection does not generally maximize SNR.
- `gamma_k(t) = P_s,k(t) * |H_eff,k(t;Z_s,Z_r)|^2 / P_n,k(t;Z_s,Z_r)`: **adapted system-level subcarrier SNR representation**. Consistent normalization must be used; it is not a verbatim equation from Zhang (2020).
- `C_G(t) = sum_k Delta_f_k * log2(1 + gamma_k(t))`: Gaussian-reference capacity benchmark with explicit channel/noise assumptions; not measured goodput or a universal capacity bound for impulsive noise.
- `P_timely(T) = Pr(S = 1, L <= T)`: **proposed application-level metric definition**. It does not by itself measure sensing accuracy or full electrical-network observability.

For scholarly attribution and detailed assumptions, read Section 8 of the manuscript and the original literature cited there.
