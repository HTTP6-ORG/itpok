# Information-Theoretic Proof of Knowledge by Dynamic Fiber Projection

**Combinatorial security, query complexity, and the comparative cryptographic strength of ITPOK-UTF8-70F-64L-V1**

Frank Dylan Rosario; Dr. Lin Wang; Dr. Octavia Sulea; Dr. Francisco Perez; Dr. Taher Elgamal; Dr. Lucas Root  
Research Labs, ENI6MA and Rosario Cybernetics  
30 November 2026 | Technical White Paper

# Abstract

Information-Theoretic Proof of Knowledge (ITPOK) by dynamic fiber projection is a proposed architecture for private, event-bound verification in secure automated enclaves. Its defining security principle is the conditional unpredictability of a required response, even to an adversary with unrestricted classical or quantum computational resources. The circuit ITPOK-UTF8-70F-64L-V1 partitions 50,050 distinct Unicode characters into 70 balanced fibers, combines a 64-symbol credential with a private bijection, and evaluates fresh, single-use challenge responses.

The full idealized configuration space has cardinality approximately $3.05\times10^{240{,}548}$, a 240,549-digit integer representing approximately **800,000 bits of configuration capacity**. Its credential domain alone contains $50{,}050^{64}\approx5.78\times10^{300}$ ordered vectors; the private bijection supplies $70!\approx1.20\times10^{100}$ permutations. Together these yield $6.92\times10^{400}$ static configurations (about 1,332 bits), rising to $1.21\times10^{648}$ joint configurations (about 2,153 bits) with independently uniform session masks. Section 3 derives the complete cardinality, including catalog selection, padding and rank ordering.

The central verification theorem establishes a response domain of $70^{64}\approx1.22\times10^{118}$ and a single-event blind-forgery probability of $70^{-64}\approx8.20\times10^{-119}$, equivalent to approximately **392 bits of guessing resistance**. Fresh independent secret masks sustain this bound across events; the complete masked calibration-and-response witness provides an ideal 821-bit guessing exponent. The 392-bit response domain is approximately $1.05\times10^{41}$ times larger than a 256-bit reference space. Within the defined isolated-enclave experiment, these probabilities are independent of improvements in factoring, discrete logarithms, Shor's algorithm, and AI-assisted computational cryptanalysis. Verification is polynomial-time. The paper derives the configuration counts and security theorems, specifies the enclave security boundary, and characterizes the proof-of-knowledge research architecture.

**Keywords:** information-theoretic proof of knowledge; conditional min-entropy; dynamic fiber projection; secure automated enclaves; quantum query complexity; AI-assisted cryptanalysis; ENI6MA.

# 1. Introduction

Computational cryptography relates public mathematical data to a secret through a computation believed to resist efficient inversion. Information-Theoretic Proof of Knowledge (ITPOK) instead bounds the probability of a correct witness by the available information, irrespective of computational power. The guarantee is independent of computational hardness within its defined experiment.

The magnitude of this architecture is explicit. A catalog of 50,050 characters supports $50{,}050^{64}$ ordered credentials, representing about 999 bits of maximum entropy. The $70!$ private fiber bijections expand the static space to $6.92\times10^{400}$ configurations (about 1,332 bits), and independently uniform session masks expand the principal joint configuration space to $1.21\times10^{648}$ (about 2,153 bits). Including catalog selection and ordering produces approximately **800,000 bits of configuration capacity** (799,084.77 bits precisely), or $3.05\times10^{240{,}548}$ configurations, a cardinality requiring 240,549 decimal digits. Section 3 establishes these as counts of ideal parameter tuples; Section 4 establishes the operative security probability.

A complete response traverses 64 positions, each with exactly one valid residue among 70 balanced fibers. Its candidate domain is $70^{64}\approx1.22\times10^{118}$, yielding the blind-forgery probability $8.20\times10^{-119}$ per event. The domain is about $3.58\times10^{79}$ times larger than a 128-bit reference and $1.05\times10^{41}$ times larger than a 256-bit reference. These numerical comparisons quantify the guessing experiment. The stronger theoretical distinction is that any computation applied to the same information leaves a conditionally uniform target uniformly unpredictable.

Recent AI-assisted cryptanalysis and quantum resource estimates underscore this distinction. Sections 6 and 7 examine public-key assumptions, Shor and Grover, and research from Anthropic and Google Quantum AI, including Dan Boneh’s co-authored elliptic-curve estimates. For the ideal secure automated enclave, the verification probability follows from withheld information and the permitted classical query interface.

Following Shannon [1] and Wegman–Carter [2], the architecture integrates balanced dynamic projection, private permutations, fresh additive masking and single-use verification.

# 2. Circuit model and parameters

Let $\mathcal A$ denote the ordered catalog of eligible Unicode code points included in a particular circuit. The circuit design selects 50,000 base entries and 50 distinct padding entries from a stated eligible pool of 155,666 code points, pinned to Unicode 17.0.0. Each catalog entry is represented internally by a rank, not by the byte length of its UTF-8 encoding. The rank domain is $\{0,\ldots,50{,}049\}$. The canonical demonstration enrolls one synthetic credential, with family size $F=1$.

| Parameter | Symbol | Value |
|:---|:---:|---:|
| Eligible Unicode population | $U$ | 155,666 |
| Base / padding entries | $N_0$, $N_p$ | 50,000 / 50 |
| Catalog size | $N$ | 50,050 |
| Number of fibers | $H$ | 70 |
| Entries per fiber | $N/H$ | 715 |
| Credential length | $L$ | 64 |
| Required turns | $T$ | 64 |
| Calibration residues | | 70 |
| Session-mask residues | $H+L$ | 134 |


*Canonical parameters of ITPOK-UTF8-70F-64L-V1.*

The four disjoint catalog tracks have respective cardinalities $n_i$ and offsets $S_i$:

| Track | $n_i$ | $S_i$ | Entries per fiber |
|:---|---:|---:|---:|
| Latin / common | 1,400 | 0 | 20 |
| Other multilingual scripts | 8,400 | 1,400 | 120 |
| CJK / Hangul and related scripts | 39,900 | 9,800 | 570 |
| Single-code-point emoji | 350 | 49,700 | 5 |
| **Total** | **50,050** | | **715** |


*Balanced track geometry. Every frame retains the same number of entries in every fiber.*

## 2.1 Dynamic fiber projection

For track $i$, let $j$ be a local rank and $s_{i,t}$ the public start offset in turn $t$. The cyclic position and fiber index are defined by

![Equation (1)](eq/eq-01.png)

$$
p_{i,t}(j)=(j-s_{i,t})\bmod n_i,\qquad
c_t(i,j)=\left\lfloor\frac{p_{i,t}(j)}{n_i/H}\right\rfloor. \tag{1}
$$

Since each $n_i$ is divisible by $H$, every fiber receives precisely $n_i/H$ entries from that track. Summing the contributions gives

![Equation (2)](eq/eq-02.png)

$$
|c_t^{-1}(q)|=20+120+570+5=715,
\qquad q\in\mathbb Z_{70}. \tag{2}
$$

Thus, a uniform catalog rank is mapped to each fiber with probability $715/50{,}050=1/70$, for every frame. This balance is a structural property rather than a probabilistic approximation. It holds even when the adversary knows the frame offsets and the entire catalog partition, provided the credential rank remains uniformly unknown.

## 2.2 Private relation and response

Let $K=(k_1,\ldots,k_L)$ be the enrolled credential and $d\in S_H$ a private permutation of the fiber identifiers. For each turn the honest circuit forms

![Equation (3)](eq/eq-03.png)

$$
y_t=d(c_t(k_t)),\qquad z_t=(y_t+m_t)\bmod H, \tag{3}
$$

where $m_t$ is the corresponding session mask. A calibration vector $a$ consists of the 70 residues

![Equation (4)](eq/eq-04.png)

$$
a_i=(d(i)+u_i)\bmod H,\quad 0\le i<H, \tag{4}
$$

where $u_i$ are independent calibration masks in the ideal model. The verifier recovers the candidate permutation and requires equality with its enrolled $d$. The per-turn check is

![Equation (5)](eq/eq-05.png)

$$
b_t=\mathbf 1\!\left\{d^{-1}((z_t-m_t)\bmod H)=c_t(k_t)\right\}. \tag{5}
$$

For a fixed event and enrolled member, each turn admits exactly one valid residue. There are no partial-credit acceptance rules. At the conclusion of all required turns, the completion register $C$, match register $M$ and required-bit mask $R=2^{64}-1$ establish the verdict:

![Equation (6)](eq/eq-06.png)

$$
\mathrm{PASS}\iff (C\mathbin{\&}R)=R\ \land\ (M\mathbin{\&}R)=R
\ \land\ \mathrm{CAL\_VALID}\ \land\ \neg\mathrm{MALFORMED}. \tag{6}
$$

The event and frame admission gates also validate identity, version, expiry and use status. The event is retired after the verdict, including failure. In the proposal the bookend mechanism is deferred because all 64 slots are occupied by required responses.

The following diagram summarizes the functional path through the private verification relation.

![Balanced projection, private permutation, additive mask and aggregate verification.](itpok-architecture.png)

# 3. Exact combinatorial configuration spaces

A configuration count measures the number of possible parameter tuples. Under uniform sampling, its binary logarithm is the maximum entropy of those parameters. The response-guessing theorem in Section 4 measures the security of the verification experiment conditional on the adversary’s view.

## 3.1 Credential permutations and repeated positions

The canonical design samples the 64 credential ranks independently. The catalog contains distinct code points, but the credential positions are not required to contain mutually distinct ranks. The number of ordered credentials, with repetition permitted, is consequently

![Equation (7)](eq/eq-07.png)

$$
\begin{aligned}
|\mathcal K|&=N^L=50{,}050^{64}\\
&\approx5.779114\times10^{300},\\
\log_2|\mathcal K|&=64\log_2(50{,}050)=999.1093.
\end{aligned} \tag{7}
$$

If padding ranks are excluded from enrollment, the space becomes $50{,}000^{64}\approx5.421011\times10^{300}$, or 999.0170 bits. Balanced sampling must then be checked for the reduced eligible set; it does not follow automatically from balance of the full catalog. If all 64 credential ranks must be different, the falling factorial gives

![Equation (8)](eq/eq-08.png)

$$
(N)_{64}=\frac{50{,}050!}{49{,}986!}
\approx5.550864\times10^{300}, \tag{8}
$$

or 999.0511 bits. This last policy changes the independence assumption of the authentication theorem and requires its own analysis. Throughout the principal calculation we use the canonical independent-rank model.

## 3.2 Private permutation and combined static configurations

The private mapping is a bijection of a set of 70 fiber identifiers. Its configuration space is exactly the symmetric group $S_{70}$, of cardinality

![Equation (9)](eq/eq-09.png)

$$
\begin{aligned}
|S_{70}|&=70!=\prod_{j=1}^{70}j\\
&\approx1.197857\times10^{100},\\
\log_2(70!)&=332.4533.
\end{aligned} \tag{9}
$$

The distinction between $70!$ and $70^{70}$ matters: the latter counts arbitrary functions, including non-bijective ones. Under independent uniform enrollment of $K$ and $d$, the joint static space is

![Equation (10)](eq/eq-10.png)

$$
\boxed{|\mathcal K\times S_{70}|=50{,}050^{64}\cdot70!
\approx6.922553\times10^{400}} \tag{10}
$$

with maximum joint entropy $999.1093+332.4533=1{,}331.5625$ bits. This is the full static credential-and-mapping enumeration.

## 3.3 Catalog selection and rank ordering

A larger eligible alphabet increases the number of possible catalog configurations. Without track restrictions, choosing an unordered 50,050-element catalog from the 155,666 eligible code points specified in Section 2 gives

![Equation (11)](eq/eq-11.png)

$$
C_{\mathrm{any}}=\binom{155{,}666}{50{,}050}
=\frac{155{,}666!}{50{,}050!\,105{,}616!}, \tag{11}
$$

or about 141,029.00 bits of selection capacity. The four-track generator uses the more specific selection model below.

The recommended generator fixes certain inclusions: 94 graphic ASCII characters, 3,051 named-script characters and 779 kana/Bopomofo characters. For its four stated pools, the number of base selections consistent with these fixed inclusions is

![Equation (12)](eq/eq-12.png)

$$
\begin{aligned}
C_{\mathrm{base}}={}&\binom{8{,}840}{1{,}276}
\binom{27{,}686}{5{,}339}\\
&\times\binom{114{,}032}{39{,}111}
\binom{1{,}184}{350}. 
\end{aligned} \tag{12}
$$

The remaining eligible entries supply the distinct, flagged padding symbols:

![Equation (13)](eq/eq-13.png)

$$
C_{\mathrm{pad}}=\binom{7{,}564}{30}
\binom{22{,}347}{10}\binom{74{,}921}{10}. \tag{13}
$$

If all entries, including the flagged pads, can be placed in arbitrary rank order within each track, the number of orderings is

![Equation (14)](eq/eq-14.png)

$$
P_{\mathrm{order}}=1{,}400!\,8{,}400!\,39{,}900!\,350!. \tag{14}
$$

The logarithms of these three factors are 131,639.1633, 541.5787, and 664,751.1407 bits respectively. Their product is approximately $2.518879\times10^{239900}$ distinguishable catalog configurations, or 796,931.8827 bits of capacity. The count is defined over the stated eligible pools, prescribed selections and arbitrary within-track ordering, including distinct base and flagged padding entries.

Catalog diversity expands the enrollment and representation space. The verification theorem operates on the resulting rank-to-fiber relation; its exponent follows separately from the number of required residues. The 70 distinct emoji display labels provide a presentation layer.

## 3.4 Frame configuration space

Each frame has four possible starting offsets, selected from domains of sizes 1,400, 8,400, 39,900 and 350. The total number of offset tuples is

![Equation (15)](eq/eq-15.png)

$$
|\mathcal F|=1{,}400\cdot8{,}400\cdot39{,}900\cdot350
=164{,}228{,}400{,}000{,}000. \tag{15}
$$

For 64 independent frames, the ordered sequence space is

![Equation (16)](eq/eq-16.png)

$$
|\mathcal F|^{64}\approx6.147362\times10^{909},\qquad
\log_2|\mathcal F|^{64}=3{,}022.2526. \tag{16}
$$

This public challenge space provides extensive variation in the rank-to-fiber relation, while the response space is evaluated conditional on the disclosed challenge offsets.

## 3.5 Masking configurations and the full ideal secret space

The ideal event has 70 calibration masks and 64 response masks, each independently uniform in $\mathbb Z_{70}$. Consequently,

![Equation (17)](eq/eq-17.png)

$$
|\mathcal E|=70^{134}\approx1.750400\times10^{247},\qquad
\log_2|\mathcal E|=821.3239. \tag{17}
$$

The binary encoding occupies 938 bits, but the entropy is smaller because only 70 of the 128 possible seven-bit values are valid. Under the independent ideal sampling model the credential, permutation and masks have the following joint cardinality:

![Equation (18)](eq/eq-18.png)

$$
\begin{aligned}
\Omega&=50{,}050^{64}\cdot70!\cdot70^{134}\\
&\approx1.211724\times10^{648},\\
\log_2\Omega&=2{,}152.8865.
\end{aligned} \tag{18}
$$

Including the catalog factors in equations (12)–(14) yields the expanded configuration count

![Equation (19)](eq/eq-19.png)

$$
C_{\mathrm{base}}C_{\mathrm{pad}}P_{\mathrm{order}}\,\Omega
\approx3.052186\times10^{240548}, \tag{19}
$$

or 799,084.7692 bits of configuration capacity. This is a count of distinct ideal parameter tuples under the specified assumptions, excluding opening nonces, tape keys, public frames and cosmetic labels. The count characterizes ideal configuration capacity; the entropy realized by minting follows from its actual independent entropy inputs.

| Space | Cardinality | $\log_2$ cardinality |
|:---|:---|---:|
| Credential $K$ | $5.779114\times10^{300}$ | 999.11 |
| Bijection $d$ | $1.197857\times10^{100}$ | 332.45 |
| Static $K,d$ | $6.922553\times10^{400}$ | 1,331.56 |
| Ideal masks $E$ | $1.750400\times10^{247}$ | 821.32 |
| Static + ideal masks | $1.211724\times10^{648}$ | 2,152.89 |
| Catalog configuration | $2.518879\times10^{239900}$ | 796,931.88 |
| Expanded joint configuration | $3.052186\times10^{240548}$ | 799,084.77 |
| Public frame sequence | $6.147362\times10^{909}$ | 3,022.25 |
| Accepted response search domain | $1.219760\times10^{118}$ | **392.27** |


*Combinatorial inventory. The expanded joint configuration counts the ideal parameter tuples; the final row supplies the conservative blind-response exponent in Section 4.*

A single frame maps 715 ranks into each fiber. Even with knowledge of $d$ and the masks, a complete correct 64-residue response corresponds to $715^{64}$ possible credential vectors for that frame sequence. This many-to-one projection explains why the adversary need not recover the entire 999-bit credential to satisfy a 392-bit response predicate. Recovering the underlying credential and obtaining unauthorized acceptance are distinct cryptanalytic objectives.

# 4. Information-theoretic security

A cryptographic mechanism is information-theoretically secure with respect to a specified security experiment when its guarantee is valid without imposing a computational bound on the adversary. For ITPOK verification, the central quantity is the conditional probability of predicting the accepted response after observing the information disclosed by the specified security experiment.

Let $W$ denote the required response and $V$ the adversary's view, including public challenges, any permitted transcript history and auxiliary information. Define the conditional guessing probability and its associated average conditional min-entropy by

![Equation (20)](eq/eq-20.png)

$$
P_{\mathrm{guess}}(W\mid V)=\sum_v\Pr[V=v]\max_w\Pr[W=w\mid V=v],
\quad H_\infty(W\mid V)=-\log_2 P_{\mathrm{guess}}(W\mid V). \tag{20}
$$

For a uniform $W$ independent of $V$, the guessing probability is simply the inverse of its cardinality. This is stronger than an assertion that a particular brute-force algorithm is slow: no computation on $V$, classical or quantum, can create information that is absent from the conditional distribution. For any view with a known worst-case upper bound on the maximum conditional probability, that bound can also be applied to adaptive trials.

## 4.1 Theorem 1: single-event blind-response bound

**Assumptions.** The enrolled ranks $k_1,\ldots,k_L$ are independently uniform on the complete balanced catalog. Frame generation, permutation selection and mask generation are independent of those ranks. Before the adversary commits its response, the public view discloses no rank-dependent information, and the interface does not provide a proving oracle, per-turn correctness feedback, or another means of obtaining the valid witness. An adversary is allowed arbitrary computation but interacts through classical messages. For the conservative bound, successful calibration is granted to the adversary.

**Claim.** The probability of a correct complete response is $H^{-L}$, and the probability of an accepted event is at most $H^{-L}$.

**Proof.** Condition on the public frame sequence, the permutation $d$, the mask sequence $m$, and any independent auxiliary information. From equation (2), for every $q\in\mathbb Z_H$,

![Equation (21)](eq/eq-21.png)

$$
\Pr[c_t(k_t)=q]=\frac{N/H}{N}=\frac1H. \tag{21}
$$

A bijective mapping and addition by a fixed element of a finite cyclic group preserve uniformity. Therefore, each $W_t=d(c_t(k_t))+m_t\pmod H$ is uniform. The independent credential positions give

![Equation (22)](eq/eq-22.png)

$$
\Pr[W=w]=\prod_{t=1}^{L}\Pr[W_t=w_t]=H^{-L}. \tag{22}
$$

This statement holds for every fixed choice of the independently generated frame, permutation and mask variables. Averaging over those choices preserves the uniform distribution conditional on the permitted public view. An arbitrary response strategy, including randomized strategies, consequently has the same probability of guessing $W$. Admission, calibration and other restrictions can only reduce its probability of acceptance. $\square$

For $H=70$ and $L=64$:

![Equation (23)](eq/eq-23.png)

$$
\begin{aligned}
M_{\mathrm{response}}&=70^{64}\approx1.219760488\times10^{118},\\
\varepsilon_{\mathrm{blind}}&=\frac1{70^{64}}\approx8.198331\times10^{-119},\\
\lambda_{\mathrm{blind}}&=-\log_2\varepsilon_{\mathrm{blind}}\\
&=64\log_2(70)=392.2741\ \text{bits}.
\end{aligned} \tag{23}
$$

The theorem is unconditional within its defined single-event experiment: even a deterministic choice of masks preserves the first blind-guess probability when the independent enrollment distribution and public-view conditions hold. The next theorem supplies an independently refreshed mask construction for protecting responses across events.

## 4.2 Theorem 2: ideal masked-transcript secrecy

Consider the ideal mask model in which the entire vector $E=(u,m)$ is uniform on $\mathbb Z_H^{H+L}$, independent of the private unmasked vector $Y=(d(0),\ldots,d(H-1),y_1,\ldots,y_L)$ and of the public frame data. The combined witness is $Z=Y+E$ with componentwise modular addition. For every possible $y,z$ and fixed public frame sequence $\Phi=f$,

![Equation (24)](eq/eq-24.png)

$$
\begin{aligned}
\Pr[Z=z\mid Y=y,\Phi=f]&=\Pr[E=z-y\mid Y=y,\Phi=f]\\
&=H^{-(H+L)}.
\end{aligned} \tag{24}
$$

The distribution of the masked values is independent of the unmasked values. In the sense of Shannon [1], the modular masking therefore provides perfect secrecy for the masked vector:

![Equation (25)](eq/eq-25.png)

$$
I(Y;Z\mid \Phi)=0. \tag{25}
$$

If masks are also independently generated for every new event and remain secret relative to the attacker, the same reasoning gives uniformity of the future masked response even in the presence of captured prior honest transcripts. The enclave design extends this protection by defining a public view that consists of independent challenge metadata, masked responses and a terminal verdict.

When an uninformed adversary must guess both the calibration vector and the credential response vector before seeing either, the ideal joint witness has cardinality $H^{H+L}$ and its guessing probability is

![Equation (26)](eq/eq-26.png)

$$
\begin{aligned}
\varepsilon_{\mathrm{joint}}&=70^{-134}\approx5.712979\times10^{-248},\\
\lambda_{\mathrm{joint}}&=134\log_2(70)=821.3239\ \text{bits}.
\end{aligned} \tag{26}
$$

The joint-witness experiment requires the entire calibration-and-response vector to be submitted before a terminal verdict, with independent secret masks for both components. The conservative 392-bit response theorem grants calibration to the adversary, yielding a separately established baseline. The ideal mask construction consumes $134\log_2 70=821.3239$ bits of fresh independent entropy per event. A secure automated enclave realizes this model through a trusted source of randomness and controlled access to the mask state, shared only within the authorized proving and verifying boundary.

## 4.3 Multiple events and adaptive attacks

Suppose the adversary may complete at most $Q$ events. If the conditional success probability for each event, given the preceding adversarial view and prior failures, is at most $\varepsilon=H^{-L}$, then the union bound implies

![Equation (27)](eq/eq-27.png)

$$
\Pr[\text{at least one forgery}]\le\min(1,Q\varepsilon). \tag{27}
$$

For independent freshly masked targets and unrestricted blind guessing within the stated experiment, the exact probability after $Q$ trials is $1-(1-\varepsilon)^Q$. It is at most $Q\varepsilon$. With a fixed uniformly enrolled credential, the same union bound holds for a sequence of adaptive blind attempts if all non-verdict observations are independent of the credential along the all-failure path: fixing the adversary's coins and the independent server randomness determines that path's guesses, and each candidate event has an acceptance set of prior probability at most $H^{-L}$. The first success must belong to their union. The enclave interface maintains that independence through its controlled disclosure policy.

A convenient expression for the remaining upper-bound exponent is

![Equation (28)](eq/eq-28.png)

$$
\lambda_Q=\max(0,L\log_2H-\log_2Q). \tag{28}
$$

| Maximum attempts $Q$ | Upper bound $Q\cdot70^{-64}$ | Remaining exponent |
|---:|---:|---:|
| 1 | $8.20\times10^{-119}$ | 392.27 |
| 3 | $2.46\times10^{-118}$ | 390.69 |
| $10^6$ | $8.20\times10^{-113}$ | 372.34 |
| $10^9$ | $8.20\times10^{-110}$ | 362.38 |
| $10^{12}$ | $8.20\times10^{-107}$ | 352.41 |


*Aggregate blind-forgery bounds in the applicable model, not estimates of physical attack duration.*

The proposal enforces one presentation per frame and one terminal verdict per event. Rate limits, expiry, persistent event consumption and suppression of intermediate correctness data are therefore mathematically relevant controls. They constrain the query interface through which the adversary can acquire information. Claimant-bound admission protects the availability of other parties’ events while maintaining single-use verification.

# 5. Computational and query complexity

## 5.1 Verification belongs to P

Complexity classes describe families of problems as input sizes grow; a fixed 70-fiber circuit has a fixed finite operation count. For the generalized family parameterized by $H$ and $L$, verification given the private state and witness consists of table lookup, integer modular arithmetic, comparison and conjunction. With fixed-width ranks and indexed lookup, its core computation uses

![Equation (29)](eq/eq-29.png)

$$
T_{\mathrm{verify}}(H,L)=O(H+L),\qquad
S_{\mathrm{core}}(H,L)=O(H+L). \tag{29}
$$

The space bound here covers the credential, permutation, masks and bit registers, not storage of the Unicode catalog or the replay database. Catalog processing or storage can add $O(N)$ entries, and a scalable implementation must account for arithmetic bit widths, transcript parsing, state persistence and random sampling. Rejection sampling has bounded expected cost rather than a fixed worst-case number of draws. A secret-independent scan of all mapping entries can increase verification to $O(HL+H^2)$ elementary operations. All of these ordinary verification operations are polynomial in the explicit representation size, and the deterministic, fully specified acceptance predicate is decidable in P.

## 5.2 Exponential classical black-box query complexity

A fixed hidden response chosen uniformly from a space of $M=H^L$ candidates, with a classical equality-only oracle, requires $\Theta(M)$ queries for constant success probability. A strategy using distinct guesses succeeds with probability $q/M$ after $q\le M$ queries. In a fixed target experiment, an exhaustive search without replacement requires $(M+1)/2$ queries on average. The current parameters therefore imply an ideal black-box search size of $2^{392.2741}$, approximately $1.22\times10^{118}$ candidates.

The production design is intended to use new targets and to retire events after a single verdict, not to offer an unrestricted fixed-target equality oracle. Under fresh independent masking, prior failures do not produce progress toward the next hidden target. The relevant operational metric is thus equation (27), rather than an expected duration for a brute-force program.

The all-or-nothing verdict is essential to preserving the exponent. The enclave retains the match register privately, admits each frame once and returns a single terminal result. The controlled interface keeps the complete response as the unit of guessing, yielding the exponential domain $H^L$.

## 5.3 Complexity classification and independence from P versus NP

The deterministic witness-checking relation belongs to P. The remote attacker faces a separate information-theoretic experiment: identifying a hidden target using classical equality-only queries has exponential query complexity in the response length. The appropriate characterization is **polynomial-time private witness verification with an exponential classical equality-oracle query bound and an information-theoretic guessing guarantee**. This classification follows from the distribution and interface in Section 4 and is independent of the resolution of P versus NP. It does not rely on a conjectured computational lower bound for a public inversion problem.

# 6. Comparison with established cryptographic mechanisms

The modern public-key tradition was established by Diffie and Hellman in 1976, who proposed public-key cryptography and a method for establishing a shared secret over a public channel using modular exponentiation [3]. Rivest, Shamir and Adleman subsequently introduced RSA encryption and signatures [4]. In 1985, Taher Elgamal extended the discrete-logarithm tradition to public-key encryption and digital signatures [5]. These foundational works made it possible to establish cryptographic relationships without distributing an identical long-term secret to every communicating pair. Their security analyses, however, concern the difficulty of computations on public mathematical data, rather than perfect secrecy of an independently masked authentication response.

Dan Boneh's 1998 study of the decisional Diffie–Hellman (DDH) problem [6] distinguishes the problem of recognizing a valid Diffie–Hellman tuple from the problem of recovering a discrete logarithm. This distinction is relevant to the comparison with ITPOK: modern cryptographic security depends on the exact adversarial experiment and hardness assumption, not merely on the presence of modular arithmetic. The ideal ITPOK theorem concerns a different experiment, in which the private response remains unpredictable conditional on an adversary's observations. Public-key systems and private information-theoretic authentication consequently have different trust and key-distribution requirements.

## 6.1 RSA and factoring-based cryptography

The original RSA construction [4] uses an integer modulus $n=pq$ from private primes. The public exponent $e$ and private exponent $d_{\mathrm{RSA}}$ are related by $ed_{\mathrm{RSA}}\equiv1\pmod{\lambda(n)}$. Factoring the modulus gives the information needed to recover the private-key operation. The best known general-purpose classical factoring methods have subexponential asymptotic complexity; the general number field sieve is commonly expressed as

![Equation (30)](eq/eq-30.png)

$$
L_n\!\left[\tfrac13,(64/9)^{1/3}\right],\qquad
L_n[\alpha,c]=\exp\!\left((c+o(1))(\ln n)^\alpha(\ln\ln n)^{1-\alpha}\right). \tag{30}
$$

The modulus bit length is therefore not the security exponent. NIST SP 800-57 Part 1, Table 2, assigns RSA-2048 approximately 112 bits of classical security, RSA-3072 approximately 128 bits, and RSA-15360 approximately 256 bits [7]. These are estimated computational strengths, not information-theoretic impossibility results. Factoring is a sufficient route to recovery of the RSA private key; the security of every RSA-based scheme is not proven equivalent to factoring. Boneh’s 1999 survey [8] documents attacks exploiting mathematical choices and implementation errors, and Boneh and Venkatesan [9] examine the limits of algebraic reductions from factoring to breaking low-exponent RSA. Their result does not itself constitute an efficient attack on RSA, but it underscores the need to distinguish an assumed hardness problem from a proven security equivalence.

ITPOK exposes no analogous public composite modulus. Its acceptance equation involves only a private permutation, finite projection, modular addition and equality. As a result, factoring algorithms do not constitute a direct inversion attack on its core acceptance relation.

## 6.2 Elliptic-curve cryptography and discrete logarithms

For an elliptic-curve public key $Q=xG$, the private scalar $x$ can be recovered by solving the discrete logarithm problem in the group generated by $G$. For well-chosen groups, a generic attack using Pollard's rho method has expected work on the order of the square root of the group order. A 256-bit group therefore offers about 128 bits of classical generic security; a 384-bit group offers about 192 bits [7].

ITPOK's arithmetic is performed in $\mathbb Z_{70}$, a small cyclic group whose arithmetic is trivial to invert. Its claimed security does not derive from the difficulty of arithmetic in that group. Rather, a correct sequence is unpredictable when the necessary credential information or masks remain undisclosed. The difference is one of security model, not an assertion that the individual modular operations are harder than elliptic-curve operations.

## 6.3 Quantifying the difference in exponents

To compare numerical scale, let $b$ be a conventional reference security exponent. The ratio between the ideal ITPOK blind-response domain and $2^b$ is

![Equation (31)](eq/eq-31.png)

$$
R(b)=\frac{70^{64}}{2^b}=2^{392.2741-b}. \tag{31}
$$

| Conventional reference | Classical bits $b$ | Difference in bits | Numerical ratio $R(b)$ |
|:---|---:|---:|---:|
| RSA-2048 | 112 | 280.27 | $2.349\times10^{84}$ |
| RSA-3072 / ECC P-256 / AES-128 | 128 | 264.27 | $3.585\times10^{79}$ |
| RSA-7680 / ECC P-384 / AES-192 | 192 | 200.27 | $1.943\times10^{60}$ |
| RSA-15360 / ECC P-521 / AES-256 | 256 | 136.27 | $1.053\times10^{41}$ |
| 384-bit ideal guessing reference | 384 | 8.27 | $3.096\times10^2$ |
| 512-bit ideal guessing reference | 512 | -119.73 | $9.097\times10^{-37}$ |


*Numerical exponent comparisons. Conventional algorithm estimates are from NIST SP 800-57 [7]; ideal guessing references are mathematical benchmarks, not algorithm recommendations.*

![Numerical comparison of conventional computational-security estimates and ideal ITPOK guessing exponents. The metrics are not interchangeable.](itpok-exponents.png)

Relative to a 128-bit reference, the ITPOK response space is approximately $3.58\times10^{79}$ times larger; relative to a 256-bit reference, it is approximately $1.05\times10^{41}$ times larger. These ratios quantify the difference in numerical spaces. The private verifier measures online event guesses, while conventional public-key security estimates measure computational work.

A like-for-like probability comparison is possible against an ideal blind authentication tag of $b$ bits. If the tag is uniform conditional on the adversary's view, its per-attempt guessing probability is $2^{-b}$. The ideal ITPOK per-event guessing probability is then smaller by exactly $R(b)$ for $b<392.2741$. The parameterized ITPOK construction supplies an explicit guessing exponent and a core bound independent of number-theoretic hardness.

## 6.4 Symmetric, bearer and password authentication

A keyed MAC, including HMAC, can prevent modification and impersonation by parties that do not possess the necessary key. In an ideal uniform-tag model a full 256-bit tag has per-attempt guess probability $2^{-256}$, but actual security also depends on the key entropy, MAC security, tag truncation, protocol context and number of queries. Information-theoretic universal-hash authentication, as in Wegman–Carter [2], already provides bounds against computationally unbounded adversaries under appropriate keying assumptions. ITPOK contributes a dynamically projected credential relation integrated with event admission and consumption to the broader tradition of information-theoretic cryptography.

Ordinary bearer tokens and API keys are accepted because the presenter possesses the artifact. Theft of a valid token can therefore enable unauthorized access without breaking its signing algorithm. An event-bound ITPOK witness that has already been consumed cannot authorize another effect if consumption and the authorized operation are enforced atomically and persistently. Fresh challenge–response designs and sender-constrained OAuth tokens also address replay. DPoP [10, §§1, 4] binds a token to a public/private key pair, reducing the utility of a stolen token in the absence of the proving key. ITPOK replaces that particular possession-based signature predicate with private fiber verification; both still require correct endpoint binding and runtime policy.

Conventional password hashing exposes an offline guessing target when a verifier database is stolen. A memory-hard hash raises the cost of each candidate evaluation but cannot increase the entropy of a human-selected secret. A stronger comparison is OPAQUE, an augmented password-authenticated key exchange protocol that conceals the password from the server and resists precomputation attacks after server compromise [11]. The automated circuit uses uniformly sampled synthetic credentials to realize the specified 999-bit rank-space capacity. A human-keyed profile uses its own enrollment distribution. Independently generated masks conceal projected responses, with access controlled by the proving and verifying trust boundary.

## 6.5 Post-quantum cryptography

The standardized alternatives to RSA and ECC include ML-DSA (module-lattice-based digital signatures) and SLH-DSA (stateless hash-based digital signatures), specified in NIST FIPS 204 and 205 [12, 13]. These systems retain public verification and security based on well-studied computational assumptions believed to resist quantum cryptanalysis. Their objectives include transferable signature verification. ITPOK defines a private, event-bound witness-verification decision.

Information-theoretic resistance is a stronger *type of guarantee* than a computational assumption for the same precisely defined experiment. Where the assumptions of Theorems 1 and 2 hold, new classical or quantum algorithms cannot improve the guessing probability merely by performing more computation on the same information. The ideal enclave deployment preserves this result through trusted secret provisioning, independently generated entropy and an isolated classical verification interface.

# 7. Resilience to AI-assisted cryptanalysis and quantum attacks

The security of a computational primitive is evaluated against the strongest known methods of exploiting its mathematical structure. Progress in automated mathematical discovery and quantum algorithms can therefore change the cost of a cryptanalytic attack. ITPOK's ideal enclave model places its principal verification guarantee on a different foundation: conditional entropy and a bounded classical interface. This section examines the distinction against documented developments through 30 November 2026.

## 7.1 AI-assisted cryptanalysis and the changing computational frontier

On 28 July 2026, Anthropic reported that its Claude Mythos Preview system helped discover an improved cryptanalytic attack against HAWK, a candidate post-quantum signature scheme, and an attack on a reduced-round variant of AES [20]. The company reported a 200–800-fold improvement over previous attacks on the reduced-round AES target. The research concerns HAWK and a deliberately reduced variant of AES; it demonstrates the ability of AI systems to discover new algorithmic techniques against specific computational structures.

On 25 November 2026, Google Research published Cogentic-generated research papers, including a claimed unconditional expected-time bound of $L_n[1/3,105]$ for integer factorization and a study of discrete logarithms in finite fields of fixed characteristic [21]. The factoring result, as presented, is a subexponential asymptotic claim with a large constant, accompanied by an announced future release of a formalization. The result illustrates the movement of the mathematical frontier through automated research. Its stated scope is an algorithmic complexity bound, rather than a demonstrated practical factorization of a deployed RSA-2048 modulus.

In November 2026, public discussion also included speculation concerning a possible polynomial-time factoring breakthrough at frontier AI laboratories. Scott Aaronson discussed the rumors on 24 November and subsequently clarified that his confidence concerned developments falling short of factoring in P [22]. The independent Cryptography Incident Review Group, whose membership includes Dan Boneh, publicly established a mechanism for advising on disclosure and cryptographic resilience [23]. As of 30 November its public site listed a forthcoming statement. The published record therefore distinguishes confirmed cryptanalytic research from prospective announcements.

The architectural significance of these developments lies in the dependence of computational systems on an evolving set of algorithmic assumptions. Even if future AI research were to produce a practical polynomial-time factoring algorithm, Theorem 1 would continue to hold in the specified ITPOK experiment. Factoring a public composite integer is a different operation from predicting a private, conditionally uniform response. ITPOK's modular comparison predicate exposes no RSA modulus or public discrete-logarithm instance whose solution supplies that response.

## 7.2 Shor's algorithm and recent quantum resource estimates

Shor's algorithm gives polynomial-time quantum algorithms for integer factorization and discrete logarithms [14]. It changes the computational problem underlying RSA and conventional finite-field and elliptic-curve public-key cryptography. The development of fault-tolerant quantum hardware is consequently of direct significance to those mechanisms.

Craig Gidney's May 2025 analysis for Google Quantum AI estimates that an RSA-2048 modulus could be factored in under a week using fewer than one million noisy physical qubits, assuming a surface-code architecture with a physical error rate of $10^{-3}$ and the specified timing and connectivity parameters [24]. The estimate revises an earlier 20-million-qubit resource model. It is a prospective engineering estimate of the resources needed for a cryptographically relevant quantum computation.

In a paper published in *PRX Quantum* on 21 August 2026, Ryan Babbush, Adam Zalcman, Craig Gidney and colleagues, including Dan Boneh, quantified Shor-based resource requirements for the 256-bit elliptic-curve discrete logarithm problem over secp256k1 [25]. They estimated circuits using at most 1,200 logical qubits and 90 million Toffoli gates, or at most 1,450 logical qubits and 70 million Toffoli gates. Under their specified superconducting hardware model, these computations could execute within minutes using fewer than half a million physical qubits. The work supplies a concrete resource estimate for an attack on a specific mathematical assumption.

In ITPOK, the accepted response is a finite sequence of projected and masked residues, with a verifier-side predicate of modular addition, inverse permutation and equality. A polynomial-time solution to integer factorization or discrete logarithms leaves the conditional distribution of this response unchanged. Thus even the hypothetical complete removal of those computational hardness assumptions preserves the ideal ITPOK verification bound defined in Section 4.

## 7.3 Grover search and classical enclave interfaces

Grover's algorithm supplies a quadratic speedup for unstructured search with coherent access to a reversible quantum oracle [15]. For a fixed hidden target and such an oracle, the corresponding ideal search count is

![Equation (32)](eq/eq-32.png)

$$
\Theta\!\left(\sqrt{70^{64}}\right)=\Theta(70^{32})
=\Theta(2^{196.1371}). \tag{32}
$$

The secure automated enclave considered here admits classical messages, consumes events and releases a terminal classical verdict. Its interface is defined as an event-bound classical verification channel. A quantum computer operating as a remote claimant selects a classical response from its observations, just as an unbounded classical strategy does. Theorem 1 and the fresh-mask construction of Theorem 2 then imply

![Equation (33)](eq/eq-33.png)

$$
\Pr[\text{remote quantum forgery in }Q\text{ events}]\le\min(1,Q\,70^{-64}). \tag{33}
$$

This result is equally applicable to an AI-assisted adversary, a classical supercomputer or a quantum computer connected through the same interface. The underlying argument is the independence of the target from the available pre-verdict information. All transformations and computations on that view preserve the optimal guessing bound; unlimited computation on independent information cannot establish a correlation with the hidden target.

For a hypothetical $10^{30}$ permitted attempts, equation (33) gives an aggregate success probability of at most $8.20\times10^{-89}$, retaining approximately 292.62 bits of guessing resistance. This example measures the robustness of the probability bound at an extreme query count, independently of a particular hardware generation or processing-speed forecast.

## 7.4 Secure automated enclave security boundary

The ideal enclave is defined by a private credential and permutation, independently uniform secret masks generated for each event, a trusted proving path that is authorized for the exact operation, and a private verification path that retains intermediate match state. Publicly exposed information consists of challenge metadata, masked witnesses and one terminal result. The architecture binds each Event_ID to the intended claimant, verifier, destination, request contents and expiry, and atomically retires the event before a protected effect is applied. A fresh event establishes a fresh independently masked witness. These properties instantiate the information restrictions of Theorems 1 and 2.

| Computational development | Target of the development | ITPOK enclave property |
|:---|:---|:---|
| Improved factoring, including a hypothetical polynomial-time method | RSA composite modulus | Private projected response with a bound independent of factoring |
| Shor's algorithm | Integer factorization and discrete logarithms | Finite residue verification independent of those hardness assumptions |
| Grover's algorithm | Coherent search oracle | Classical, single-use event interface with bound $Q\,70^{-64}$ |
| AI-assisted mathematical discovery | Algorithmic structure and implementation behavior | Uniform conditional target and private, aggregate verification |


*Attack-model comparison for the ideal isolated enclave. The theorem applies to the defined private-state, authorized-prover and classical-interface experiment.*

The resulting architectural advantage is independence from the computational frontier for the core guessing experiment. Its mathematical guarantee is grounded in information unavailable to the adversary, rather than a prediction about the future efficiency of cryptanalysis.

# 8. Proof of knowledge, zero knowledge and trust separation

The ITPOK designation identifies an architecture for proving a private credential relation through dynamic fiber projection and masking. In the formal literature, a proof of knowledge specifies a witness relation and an extraction experiment, in which a sufficiently successful prover enables an extractor to obtain a satisfying witness [16, 17]. Knowledge error, witness extraction and blind-forgery probability are distinct quantities. This paper establishes the latter and the masked-transcript secrecy theorem; a formal knowledge-extraction claim for the enrolled credential requires the corresponding extractor construction.

The private witness relation in equations (3)–(6) connects the enrolled ranks, the private permutation, the dynamic frame and the supplied response. A production proof-of-knowledge protocol defines the claimant's knowledge, the accepted relation and the authorized prover boundary. The current automated demonstration exercises the relation through an embedded synthetic prover. That design demonstrates the behavior of the circuit; formal human-knowledge claims belong to a separately defined human-keyed protocol and extraction experiment.

Equations (24) and (25) establish perfect secrecy of the ideally masked residue vector in Shannon's sense. Formal zero knowledge additionally specifies a simulator for the relevant verifier's view [16]. These definitions provide a precise foundation for the research program: masked-transcript secrecy, private witness verification and eventual knowledge extraction are treated as individually defined security properties. The trust boundary holds the credential, permutation and masks as private cryptographic material.

# 9. Enclave realization and automated circuit demonstration

The ideal secure-enclave construction uses fresh independent secret randomness and isolated prover and verifier state. Its software demonstration profile uses synthetic enrollment and a deterministic ChaCha20-based generator with an embedded 256-bit tape key, enabling reproducible evaluation of the acceptance relation, one-use event logic and transaction-policy wrappers. These are two distinct instantiations of the same finite verification relation.

For a deterministic generator expanding seed $S$ into $E=G(S)$, the entropy relationship is

![Equation (34)](eq/eq-34.png)

$$
H(E\mid\text{public nonce})\le H(S)\le256\ \text{bits}, \tag{34}
$$

where $H(\cdot)$ denotes Shannon entropy. ChaCha20 supplies computational pseudorandomness with its specified 256-bit key [18]. The ideal enclave supplies the independently sampled $134$ residues required by Theorem 2 from a trusted entropy source, with unbiased sampling and protected state. This realizes the 821.32-bit ideal mask space directly.

The secure deployment specification enforces authenticated, operation-bound admission, authorized access to the proving path, protected verifier memory, fresh secret masks, uniform terminal verdicts and durable, atomic consumption before an authorized effect. Binding the request and the origin or channel to the event protects the relationship between proof and intended operation; these controls also address the distinction between replay resistance and phishing resistance recognized in NIST SP 800-63B-4 [19]. An implementation that realizes this boundary is the subject of the enclave theorems in this paper. The public holder-runnable WASM artifact serves as a reproducible mechanism demonstration and contains its synthetic proving capability by design.

A one-turn scoring slice supports testing of the invariant that exactly one residue among 70 is accepted. Full-length security follows from the mathematical derivations and verification-interface invariants. Production assurance is established by validating the specified entropy, isolation, authorized-prover, binding and event-consumption properties against the implemented system.

# 10. Parameter scaling and conclusion

For a balanced catalog and independent required response positions, the conservative blind-response exponent scales as

![Equation (35)](eq/eq-35.png)

$$
\lambda(H,L)=L\log_2H. \tag{35}
$$

The minimum number of positions needed for a desired exponent $b$ is $L_{\min}=\lceil b/\log_2H\rceil$. The catalog size contributes to credential configuration entropy, $L\log_2N$, but at fixed $H,L$ does not increase the number of response residues. Thus a larger alphabet and a longer credential have different effects on effective response-guessing strength.

| Fibers $H$ | Positions $L$ | Ideal blind-response exponent |
|---:|---:|---:|
| 6 | 30 | 77.55 bits |
| 70 | 32 | 196.14 bits |
| 70 | 42 | 257.43 bits |
| **70** | **64** | **392.27 bits** |
| 70 | 84 | 514.86 bits |
| 70 | 100 | 612.93 bits |
| 128 | 64 | 448.00 bits |
| 256 | 64 | 512.00 bits |


*Ideal parameter scaling across candidate circuit profiles.*

The proposed 70-fiber, 64-turn design establishes a static credential-and-bijection space of $6.922553\times10^{400}$ configurations, an ideal principal joint secret space of $1.211724\times10^{648}$, and an expanded ideal parameter space of $3.052186\times10^{240{,}548}$ configurations, representing approximately 800,000 bits of configuration capacity. Its central blind-response exponent is 392.2741 bits, rising to 821.3239 bits for the ideal combined calibration-and-response guessing experiment. The configuration counts and the verification probabilities express complementary mathematical properties of the architecture.

The principal theoretical advance sought by ITPOK is a private witness-verification architecture whose security is derived from the uncertainty of information within a specified secure automated enclave. Theorems 1 and 2 establish the guessing and masking properties under the defined enrollment, entropy and disclosure conditions. The classical query interface preserves those properties against computationally unbounded adversaries, including AI-assisted and quantum-powered claimants. Shor's factoring and discrete-logarithm algorithms address mathematical structures absent from the core predicate; the permitted classical interface preserves the guessing bound against Grover-style search. Legitimate verification remains polynomial-time.

The design thus offers a clear mathematical foundation for secure automated enclaves: a response domain approximately $10^{41}$ times larger than a 256-bit reference, independently refreshed secret masking, and event-bound evaluation. Its defining advantage is the invariance of the ideal guessing guarantee under advances in computational power. The formal proof-of-knowledge research program builds upon this foundation through a specified witness-extraction experiment and implementation of the enclave security boundary.

# References

[1] Shannon, C. E. (1949). Communication Theory of Secrecy Systems. *Bell System Technical Journal*, 28(4), 656–715. [doi:10.1002/j.1538-7305.1949.tb00928.x](https://doi.org/10.1002/j.1538-7305.1949.tb00928.x).

[2] Wegman, M. N., & Carter, J. L. (1981). New Hash Functions and Their Use in Authentication and Set Equality. *Journal of Computer and System Sciences*, 22(3), 265–279. [doi:10.1016/0022-0000(81)90033-7](https://doi.org/10.1016/0022-0000(81)90033-7).

[3] Diffie, W., & Hellman, M. E. (1976). New Directions in Cryptography. *IEEE Transactions on Information Theory*, 22(6), 644–654. [doi:10.1109/TIT.1976.1055638](https://doi.org/10.1109/TIT.1976.1055638).

[4] Rivest, R. L., Shamir, A., & Adleman, L. M. (1978). A Method for Obtaining Digital Signatures and Public-Key Cryptosystems. *Communications of the ACM*, 21(2), 120–126. [doi:10.1145/359340.359342](https://doi.org/10.1145/359340.359342).

[5] Elgamal, T. (1985). A Public Key Cryptosystem and a Signature Scheme Based on Discrete Logarithms. *IEEE Transactions on Information Theory*, 31(4), 469–472. [doi:10.1109/TIT.1985.1057074](https://doi.org/10.1109/TIT.1985.1057074).

[6] Boneh, D. (1998). The Decision Diffie-Hellman Problem. *Algorithmic Number Theory (ANTS III)*, LNCS 1423, 48–63. [doi:10.1007/BFb0054851](https://doi.org/10.1007/BFb0054851).

[7] National Institute of Standards and Technology (2020). *Recommendation for Key Management: Part 1 – General*, SP 800-57 Part 1 Rev. 5, Table 2. [doi:10.6028/NIST.SP.800-57pt1r5](https://doi.org/10.6028/NIST.SP.800-57pt1r5).

[8] Boneh, D. (1999). Twenty Years of Attacks on the RSA Cryptosystem. *Notices of the American Mathematical Society*, 46(2), 203–213. [Author’s publication page](https://crypto.stanford.edu/~dabo/pubs/abstracts/RSAattack-survey.html).

[9] Boneh, D., & Venkatesan, R. (1998). Breaking RSA May Not Be Equivalent to Factoring. *Advances in Cryptology—EUROCRYPT ’98*, LNCS 1403, 59–71. [doi:10.1007/BFb0054117](https://doi.org/10.1007/BFb0054117).

[10] Fett, D., et al. (2023). *OAuth 2.0 Demonstrating Proof of Possession (DPoP)*. RFC 9449. [rfc-editor.org/rfc/rfc9449](https://www.rfc-editor.org/rfc/rfc9449).

[11] Bourdrez, D., Krawczyk, H., Lewi, K., & Wood, C. A. (2025). *The OPAQUE Augmented Password-Authenticated Key Exchange (aPAKE) Protocol*. RFC 9807. [rfc-editor.org/rfc/rfc9807](https://www.rfc-editor.org/rfc/rfc9807).

[12] National Institute of Standards and Technology (2024). *Module-Lattice-Based Digital Signature Standard*. FIPS 204. [doi:10.6028/NIST.FIPS.204](https://doi.org/10.6028/NIST.FIPS.204).

[13] National Institute of Standards and Technology (2024). *Stateless Hash-Based Digital Signature Standard*. FIPS 205. [doi:10.6028/NIST.FIPS.205](https://doi.org/10.6028/NIST.FIPS.205).

[14] Shor, P. W. (1997). Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer. *SIAM Journal on Computing*, 26(5), 1484–1509. [arXiv:quant-ph/9508027](https://arxiv.org/abs/quant-ph/9508027).

[15] Grover, L. K. (1996). A Fast Quantum Mechanical Algorithm for Database Search. *Proceedings of the 28th Annual ACM Symposium on Theory of Computing*, 212–219. [arXiv:quant-ph/9605043](https://arxiv.org/abs/quant-ph/9605043).

[16] Goldwasser, S., Micali, S., & Rackoff, C. (1989). The Knowledge Complexity of Interactive Proof Systems. *SIAM Journal on Computing*, 18(1), 186–208. [doi:10.1137/0218012](https://doi.org/10.1137/0218012).

[17] Bellare, M., & Goldreich, O. (1992). On Defining Proofs of Knowledge. *Advances in Cryptology—CRYPTO '92*, LNCS 740. [Author's manuscript](https://cseweb.ucsd.edu/~mihir/papers/pok.pdf).

[18] Nir, Y., & Langley, A. (2018). *ChaCha20 and Poly1305 for IETF Protocols*. RFC 8439. [rfc-editor.org/rfc/rfc8439](https://www.rfc-editor.org/rfc/rfc8439).

[19] National Institute of Standards and Technology (2025). *Digital Identity Guidelines: Authentication and Authenticator Management*. SP 800-63B-4, §3.2. [pages.nist.gov/800-63-4/sp800-63b.html](https://pages.nist.gov/800-63-4/sp800-63b.html).


[20] Anthropic, Frontier Red Team (2026, July 28). Discovering cryptographic weaknesses with Claude. [anthropic.com/research/discovering-cryptographic-weaknesses](https://www.anthropic.com/research/discovering-cryptographic-weaknesses).

[21] Google Research / Cogentic (2026, November 25). Unconditional Integer Factorization in Time $L_N[1/3,O(1)]$; Discrete Logarithms in Finite Fields of Fixed Characteristic in Sub-Quasi-Polynomial Time. *Cogentic Research Papers*, research repository. [Repository and papers](https://github.com/google-research/google-research/tree/master/cogentic_research_papers).

[22] Aaronson, S. (2026, November 24, with subsequent clarification). I've been drinking wine in my kitchen, comment 23. *Shtetl-Optimized*. [Original discussion](https://scottaaronson.blog/?p=10362).

[23] Cryptography Incident Review Group (2026). Public mission, membership and statements page. Accessed 30 November 2026. [cirg.org](https://cirg.org/).

[24] Gidney, C. (2025). How to factor 2048 bit RSA integers with less than a million noisy qubits. *arXiv:2505.15917*. [arxiv.org/abs/2505.15917](https://arxiv.org/abs/2505.15917).

[25] Babbush, R., Zalcman, A., Gidney, C., Broughton, M., Khattar, T., Neven, H., Bergamaschi, T., Drake, J., & Boneh, D. (2026). Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations. *PRX Quantum*, 7, 031001. [doi:10.1103/j3xf-bw18](https://doi.org/10.1103/j3xf-bw18).
