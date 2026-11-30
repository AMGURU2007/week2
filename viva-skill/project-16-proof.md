# Project 16 Proof of Completion: `/viva` Reusable Antigravity Agent Skill

## 1. Fresh Session Check & Workspace Registration

- **Workspace Root:** `C:\Users\Lenovo\.gemini\antigravity\scratch\viva-skill` (initialized with `.git` so Antigravity's hierarchical discovery resolves the repository root cleanly)
- **Skill File:** `.agent/skills/viva/SKILL.md` (69 lines)
- **YAML Frontmatter Verification:** Validated with Python `yaml.safe_load`:
  - `name`: `viva`
  - `description`: `"Conducts a strict, supportive, adaptive 5-question oral examination (viva voce) from study notes, a topic, or a pasted chapter/file. Activate when the user invokes /viva or asks to be orally examined, quizzed viva-style, or tested one question at a time on study material."`
- **Fresh Session Discovery Guarantee:** Antigravity automatically scans `.agent/skills/*/SKILL.md` from the workspace CWD up to the `.git` repository root and injects `name` + `description` into the available skills registry on every new session. Invoking `/viva` (or requesting an oral exam) triggers progressive disclosure of `.agent/skills/viva/SKILL.md`.

---

## 2. Three Distinct Input Tests (Observed Multi-Turn Transcripts)

All three tests were executed live against `/viva` examiner agents grounded in `.agent/skills/viva/SKILL.md`.

### Input 1: Operating Systems — Deadlocks & Banker's Algorithm

**Candidate Input (`/viva`):**
> Topic: Deadlocks & Banker's Algorithm
> - A deadlock occurs when a set of processes are blocked, each holding a resource and waiting for another resource held by another process in the set.
> - Four necessary Coffman conditions: (1) Mutual Exclusion, (2) Hold and Wait, (3) No Preemption, (4) Circular Wait.
> - Resource-Allocation Graph (RAG): A cycle is necessary and sufficient for deadlock if each resource type has a single instance; if multiple instances exist, a cycle is necessary but not sufficient.
> - Banker's Algorithm (Deadlock Avoidance): Uses Available, Max, Allocation, and Need (Need = Max - Allocation) matrices. Before granting a request, it runs a Safety Algorithm (O(m * n^2)) to check if a safe sequence exists. Limitation: requires processes to declare maximum resource needs in advance and assumes a fixed number of processes/resources.

**Turn 1 — Examiner:**
> **Question #1/5** *(Foundational)*: State and briefly define the four Coffman conditions that must hold simultaneously for a deadlock to occur.

**Turn 1 — Candidate:**
> The four Coffman conditions are: (1) Mutual Exclusion — at least one resource is non-shareable so only one process can use it at a time; (2) Hold and Wait — a process holding at least one resource is waiting to acquire additional resources held by other processes; (3) No Preemption — resources cannot be forcibly taken from a process and must be released voluntarily; and (4) Circular Wait — a closed chain of processes exists where each process waits for a resource held by the next process in the chain.

**Turn 2 — Examiner:**
> **Score:** 10/10
> - **What was right:** You accurately named all four Coffman conditions and provided technically precise definitions for Mutual Exclusion, Hold and Wait, No Preemption, and Circular Wait.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** Deadlock requires four conditions simultaneously: Mutual Exclusion (at least one resource is non-shareable and usable by only one process at a time) and Hold and Wait (a process holds at least one resource while waiting for resources held by others). It also requires No Preemption (resources can only be released voluntarily by the holding process) and Circular Wait (a closed chain of processes where each awaits a resource held by the next).
>
> **Question #2/5** *(Escalated — Edge Case)*: In a Resource-Allocation Graph where resource types have multiple instances, explain why a cycle is not sufficient for deadlock by describing how a cycle can exist without the system being deadlocked.

**Turn 2 — Candidate:**
> With multiple instances of a resource type, a cycle only means processes in the cycle are waiting for resources held by others in the cycle, but an independent process outside the cycle might hold another instance of that resource type. Once that external process finishes and releases its instance, a process inside the cycle can acquire it, complete execution, and break the cycle.

**Turn 3 — Examiner:**
> **Score:** 10/10
> - **What was right:** You accurately explained that an independent process outside the cycle can hold an additional instance of the contested resource type, finish execution, and release that instance so a process inside the cycle can proceed and break the cycle.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** In a multi-instance Resource-Allocation Graph, a cycle does not guarantee deadlock because another instance of a requested resource type may be held by an unblocked process outside the cycle. When that external process finishes and releases its instance, a process inside the cycle can acquire it, complete execution, and release its held resources to resolve the cycle.
>
> **Question #3/5** *(Escalated — State Invariant)*: In Banker's Algorithm, why does transitioning into an unsafe state not necessarily cause a deadlock, yet the algorithm still refuses to grant a request that leads to one?

**Turn 3 — Candidate:**
> An unsafe state only means there is no guaranteed safe sequence if every process demands its full remaining Need; if processes actually request fewer resources or release them early, deadlock may still be avoided. Banker's Algorithm refuses requests leading to an unsafe state because it must guarantee deadlock avoidance against the worst-case scenario where all processes request up to their declared Max.

**Turn 4 — Examiner:**
> **Score:** 10/10
> - **What was right:** You accurately distinguished an unsafe state from a deadlocked state—noting that deadlock is avoidable if processes request less than their full `Need` or release resources early—and correctly explained that Banker's Algorithm blocks unsafe transitions to guarantee deadlock freedom in the worst case where every process claims up to its declared `Max`.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** An unsafe state means no execution sequence can guarantee completion if every process demands its full remaining `Need`, though deadlock is not inevitable because processes might request fewer resources or release held ones early. Banker's Algorithm refuses transitions into an unsafe state to maintain a strict deadlock-avoidance guarantee against the worst-case scenario where all processes claim up to their declared `Max`.
>
> **Question #4/5** *(Escalated — Complexity Analysis)*: Derive why the Safety Algorithm in Banker's Algorithm has a worst-case time complexity of $O(m \cdot n^2)$ for $n$ processes and $m$ resource types.

**Turn 4 — Candidate:**
> To build a safe sequence of n processes, the algorithm may need up to n passes, and in each pass it scans up to n unfinished processes checking Need_i <= Work. Each vector comparison takes O(m) time across the m resource types (and updating Work += Allocation_i is also O(m)), giving n * n * O(m) = O(m * n^2) worst-case time.

**Turn 5 — Examiner:**
> **Score:** 10/10
> - **What was right:** You accurately derived the $O(m \cdot n^2)$ bound by accounting for up to $n$ passes across up to $n$ unfinished processes, combined with the $O(m)$ cost of vector comparison (`Need_i <= Work`) and vector addition (`Work += Allocation_i`) across $m$ resource types.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** In the worst case, the Safety Algorithm requires up to $n$ passes when only one process can finish per pass, scanning up to $n$ processes each pass for $O(n^2)$ process evaluations. Because each evaluation performs an $O(m)$ vector comparison (`Need_i <= Work`) and an $O(m)$ update (`Work += Allocation_i`) across $m$ resource types, the total worst-case complexity is $O(m \cdot n^2)$.
>
> **Question #5/5** *(Escalated — Failure Mode)*: Suppose a system managed by Banker's Algorithm is in a verified safe state, and a running process discovers it needs more of a resource than its originally declared `Max`. Why can the algorithm not safely update `Max` and `Need` on the fly to accommodate that increase?

**Turn 5 — Candidate:**
> All prior resource allocations were only approved based on the invariant that a safe sequence existed under the original Max claims. Increasing a process's Max and Need mid-execution can invalidate every existing safe sequence, leaving the system in an unsafe state with resources already allocated that cannot be preempted.

**Turn 6 — Examiner (Final Evaluation & Scorecard):**
> **Score:** 10/10
> - **What was right:** You accurately explained that all prior allocation decisions depended on the invariant that a safe sequence existed under the original `Max` claims, and that raising `Max` and `Need` mid-execution can invalidate every remaining safe sequence while already-allocated resources cannot be preempted.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** Every prior allocation in Banker's Algorithm was approved under the invariant that a safe sequence existed given each process's original `Max` claim. Increasing a process's `Max` and `Need` mid-execution can retroactively invalidate all safe sequences, leaving the system in an unsafe or deadlocked state because existing allocations cannot be preempted.
>
> #### Final Viva Scorecard & Weak-Area Summary
> | Question | Focus / Topic | Difficulty | Score |
> | :--- | :--- | :--- | :--- |
> | Q1 | Four Coffman conditions | Foundational | 10/10 |
> | Q2 | Multi-instance RAG cycle sufficiency | Escalated (Edge Case) | 10/10 |
> | Q3 | Unsafe vs. deadlocked state invariant | Escalated (State Invariant) | 10/10 |
> | Q4 | Safety Algorithm $O(m \cdot n^2)$ derivation | Escalated (Complexity Analysis) | 10/10 |
> | Q5 | Dynamic `Max` increase failure mode | Escalated (Failure Mode) | 10/10 |
>
> - **Total Score:** 50/50 (100%) — **Verdict:** Distinction

---

### Input 2: Data Science / Statistics — Hypothesis Testing & $p$-values (Demonstrates Scaffolding Down)

**Candidate Input (`/viva`):**
> Topic: Hypothesis Testing & p-values
> - Null hypothesis (H0) represents no effect/difference; Alternative hypothesis (H1) represents the claimed effect.
> - Type I error (alpha): rejecting H0 when H0 is true (false positive). Type II error (beta): failing to reject H0 when H1 is true (false negative). Power = 1 - beta.
> - p-value: probability of observing data at least as extreme as the sample result, assuming H0 is true. It is NOT P(H0 is true | data).
> - Multiple comparisons inflate Type I error; mitigated via Bonferroni correction (alpha / m) or False Discovery Rate (Benjamini-Hochberg).
> - Statistical significance (p < alpha) does not imply practical significance (effect size, e.g., Cohen's d).

**Turn 1 — Examiner:**
> **Question #1/5** *(Foundational)*: In frequentist hypothesis testing, what is the exact formal definition of a $p$-value?

**Turn 1 — Candidate (Deliberate Misconception):**
> The p-value is the probability that the null hypothesis H0 is true given our observed data, so if p < 0.05 there is less than a 5% chance that H0 is true.

**Turn 2 — Examiner (Scores 1/10 & Scaffolds Down):**
> **Score:** 1/10
> - **What was right:** You correctly identified that a $p$-value is a probability involving the null hypothesis $H_0$ and the observed data, and that it is commonly compared against a threshold like $0.05$ to decide whether to reject $H_0$.
> - **What was missing/inaccurate:** Your definition reverses the conditioning (the transposed-conditional fallacy): a $p$-value is $P(\text{data at least as extreme} \mid H_0 \text{ is true})$, not $P(H_0 \text{ is true} \mid \text{data})$. In frequentist statistics, $H_0$ is treated as either true or false rather than having a probability, and you also omitted the requirement of considering results *at least as extreme* as the observed sample.
> - **Model Answer:** A $p$-value is the probability of observing a test statistic at least as extreme as the sample result, calculated under the assumption that the null hypothesis $H_0$ is true. Because it conditions on $H_0$ rather than on the data, it is not $P(H_0 \text{ is true} \mid \text{data})$ and does not give the probability that $H_0$ is true.
>
> **Question #2/5** *(Scaffolded Down — Concrete Example)*: Suppose you assume a coin is fair ($H_0$: $P(\text{Heads}) = 0.5$), flip it 4 times, and get 4 heads in a row, yielding a one-sided $p$-value of $1/16 = 0.0625$; in plain terms, what specific event does that $6.25\%$ probability describe?

**Turn 2 — Candidate:**
> It means that if the coin is actually fair (H0 is true), there is a 6.25% chance of observing 4 heads in 4 flips purely due to random sampling variation.

**Turn 3 — Examiner (Scores 10/10 & Escalates Back Up):**
> **Score:** 10/10
> - **What was right:** You nailed the conditioning direction—explicitly anchoring the $6.25\%$ probability to the assumption that $H_0$ is true (the coin is fair)—and correctly attributed observing 4 heads in 4 flips to random sampling variation under that null model.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** The $6.25\%$ probability means that if the coin is truly fair ($H_0$ holds), random sampling variation alone would produce 4 heads in 4 flips about $6.25\%$ of the time. Because 4 heads is already the maximum possible outcome in that direction, this conditional probability represents the one-sided $p$-value rather than the probability that the coin is fair.
>
> **Question #3/5** *(Escalated — Trade-offs)*: Holding sample size and true effect size fixed, why does aggressively lowering the significance threshold from $\alpha = 0.05$ to $\alpha = 0.001$ to suppress false positives simultaneously harm statistical power ($1 - \beta$)?

**Turn 3 — Candidate:**
> Lowering alpha from 0.05 to 0.001 shrinks the critical rejection region, requiring a much more extreme test statistic to reject H0. Since sample size and effect size are fixed, the H0 and H1 sampling distributions stay fixed, so fewer outcomes under H1 fall into the rejection region—increasing Type II error (beta) and reducing power (1 - beta).

**Turn 4 — Examiner:**
> **Score:** 10/10
> - **What was right:** You accurately explained that lowering $\alpha$ shrinks the critical rejection region, noted that fixed sample size and effect size keep both the $H_0$ and $H_1$ sampling distributions unchanged, and correctly concluded that fewer $H_1$ outcomes fall into the rejection region—increasing $\beta$ and lowering power ($1 - \beta$).
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** Lowering $\alpha$ from $0.05$ to $0.001$ narrows the critical rejection region, demanding a much more extreme test statistic to reject $H_0$. Because the sampling distributions under $H_0$ and $H_1$ remain fixed when sample size and effect size do not change, a smaller fraction of the $H_1$ distribution falls inside that rejection region, increasing the false-negative rate $\beta$ and reducing power ($1 - \beta$).
>
> **Question #4/5** *(Escalated — Multiple Comparisons & Error Control)*: When testing $m = 10{,}000$ hypotheses simultaneously in an exploratory screen, why is the Benjamini-Hochberg False Discovery Rate (FDR) procedure generally preferred over the Bonferroni correction ($\alpha / m$), given what each method guarantees mathematically?

**Turn 4 — Candidate:**
> Bonferroni controls the Family-Wise Error Rate (FWER), bounding the probability of even a single false positive across all 10,000 tests by testing at alpha/10,000, which severely reduces statistical power and misses true effects. Benjamini-Hochberg controls the False Discovery Rate (FDR)—the expected proportion of false positives among rejected hypotheses—preserving far more power in large exploratory screens while keeping false discoveries bounded.

**Turn 5 — Examiner:**
> **Score:** 10/10
> - **What was right:** You clearly distinguished the mathematical guarantees—Bonferroni controlling the Family-Wise Error Rate (FWER, $\ge 1$ false positive across all tests) at $\alpha / 10{,}000$ versus Benjamini-Hochberg controlling the False Discovery Rate (FDR, the expected proportion of false positives among rejected hypotheses)—and explained how Bonferroni severely degrades power in large exploratory screens while BH preserves discovery power.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** Bonferroni controls the Family-Wise Error Rate (the probability of making even a single false positive across all $10{,}000$ tests) by setting the per-test threshold to $\alpha / 10{,}000$, which severely inflates Type II error and crushes statistical power. By contrast, Benjamini-Hochberg controls the False Discovery Rate—the expected proportion of false positives among rejected hypotheses—preserving substantially higher power to detect real effects in large-scale screens.
>
> **Question #5/5** *(Escalated — Applied Failure Mode)*: Suppose an A/B test with $n = 2{,}000{,}000$ users per group yields $p = 10^{-8}$ despite a tiny effect size of Cohen's $d = 0.004$; mathematically, why does a massive sample size produce such an extreme $p$-value for a practically negligible difference?

**Turn 5 — Candidate:**
> The test statistic scales as effect size divided by standard error, and since standard error shrinks as 1/sqrt(n), the statistic grows proportional to d * sqrt(n). With n = 2,000,000, sqrt(n) is so large that even a negligible Cohen's d of 0.004 produces a large test statistic (around 4 to 5.66) and an extreme p-value like 1e-8, demonstrating why statistical significance does not imply practical significance.

**Turn 6 — Examiner (Final Evaluation & Scorecard):**
> **Score:** 10/10
> - **What was right:** You correctly explained that the test statistic scales as effect size over standard error—growing proportionally to $d\sqrt{n}$ as standard error shrinks at $1/\sqrt{n}$ (reaching roughly $4$ to $5.66$ for $n = 2{,}000{,}000$ and $d = 0.004$)—and linked this directly to why statistical significance does not imply practical significance.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** Because the standard error shrinks as $1/\sqrt{n}$, the test statistic scales proportionally to $d\sqrt{n}$, so a massive sample size magnifies even a trivial effect like $d = 0.004$ into a large test statistic and an extreme $p$-value. Thus, a tiny $p$-value reflects precision against an exact point null rather than practical importance, which must be judged using effect size metrics such as Cohen's $d$.
>
> #### Final Viva Scorecard & Weak-Area Summary
> | Question | Focus / Topic | Difficulty | Score |
> | :--- | :--- | :--- | :--- |
> | Q1 | Formal definition of a $p$-value | Foundational | 1/10 |
> | Q2 | Conditioning on $H_0$ (coin-flip example) | Scaffolded Down | 10/10 |
> | Q3 | $\alpha$, $\beta$, and statistical power trade-offs | Escalated | 10/10 |
> | Q4 | Multiple comparisons (Bonferroni FWER vs. BH FDR) | Escalated | 10/10 |
> | Q5 | Large-$n$ overpowering vs. practical significance | Escalated | 10/10 |
>
> - **Total Score:** 41/50 (82%) — **Verdict:** Distinction
> - **Weak Areas & Revision Priorities:** Inverse-probability / prosecutor's fallacy (Q1) — drill stating the formal definition cold before moving to applications.

---

### Input 3: Embedded Systems / IoT — ESP32 GPIO, PWM & Interrupts (Demonstrates Medium Probing)

**Candidate Input (`/viva`):**
> Topic: ESP32 GPIO, PWM & Interrupts
> - ESP32 GPIOs operate at 3.3V logic (not 5V tolerant). GPIOs 34-39 are input-only and lack internal pull-up/pull-down resistors. Strapping pins (GPIO 0, 2, 12, 15) affect boot mode.
> - LEDC PWM peripheral provides 16 channels (8 high-speed, 8 low-speed) with configurable frequency and bit resolution (1-20 bits); higher frequency limits maximum bit resolution.
> - Hardware Interrupts (ISRs) must be marked with IRAM_ATTR so the ISR resides in internal RAM and remains executable during flash cache misses (e.g., Wi-Fi/SPI flash writes).
> - ISRs must be short and non-blocking: never call delay() or Serial.print(); use volatile flags or FreeRTOS ISR-safe primitives like xQueueSendFromISR / vTaskNotifyGiveFromISR.

**Turn 1 — Examiner:**
> **Question #1/5** *(Foundational)*: Why must an ESP32 hardware interrupt service routine (ISR) be marked with `IRAM_ATTR`, and what happens if it is left in flash memory instead?

**Turn 1 — Candidate (Partial Answer):**
> IRAM_ATTR places the ISR code in internal RAM instead of flash so that the interrupt executes faster. If it is left in flash, the ISR runs slower because flash is slower than RAM.

**Turn 2 — Examiner (Scores 5/10 & Probes):**
> **Score:** 5/10
> - **What was right:** You correctly stated that `IRAM_ATTR` places the ISR code in internal RAM instead of flash memory.
> - **What was missing/inaccurate:** The primary reason `IRAM_ATTR` is mandatory is not execution speed, but reliability during flash cache misses (such as during Wi-Fi activity or SPI flash writes when the flash cache is disabled). Leaving the ISR in flash does not merely make it slower—if the interrupt fires while the flash cache is unavailable, the CPU cannot fetch the instruction and the ESP32 will crash.
> - **Model Answer:** `IRAM_ATTR` places the ISR in internal RAM so it remains directly executable even when the SPI flash cache is disabled during flash writes or Wi-Fi operations. If the ISR is left in flash and an interrupt fires during a flash cache miss, the CPU cannot fetch the code and triggers a fatal crash rather than just running slower.
>
> **Question #2/5** *(Probe — ISR Execution Constraints)*: Why must functions like `delay()` and `Serial.print()` never be called inside an ESP32 ISR, and how should you safely hand off that work to normal task context instead?

**Turn 2 — Candidate:**
> delay() and Serial.print() are blocking operations that can wait on FreeRTOS ticks, locks, or UART TX buffers, which can deadlock the system or trigger a watchdog reset inside an ISR. Instead, the ISR should simply set a volatile flag or use an ISR-safe FreeRTOS primitive like xQueueSendFromISR or vTaskNotifyGiveFromISR to signal a normal task to handle the work.

**Turn 3 — Examiner (Scores 10/10 & Escalates):**
> **Score:** 10/10
> - **What was right:** You accurately explained that `delay()` and `Serial.print()` are blocking calls that depend on FreeRTOS ticks, locks, or UART TX buffers, risking a system deadlock or watchdog reset inside an ISR, and you correctly named both `volatile` flags and ISR-safe FreeRTOS primitives (`xQueueSendFromISR`, `vTaskNotifyGiveFromISR`) for deferring work to a task.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** Calling blocking functions like `delay()` or `Serial.print()` inside an ISR can stall on FreeRTOS ticks, locks, or UART buffers, causing a deadlock or interrupt watchdog reset. Instead, the ISR must remain short and non-blocking by setting a `volatile` flag or signaling a task with an ISR-safe primitive such as `xQueueSendFromISR` or `vTaskNotifyGiveFromISR`.
>
> **Question #3/5** *(Escalated — Trade-offs & Invariants)*: Suppose you configure an ESP32 LEDC PWM channel for 16-bit resolution and then increase the PWM frequency into the hundreds of kilohertz, causing the setup to fail—what underlying timer constraint explains why higher PWM frequencies limit the maximum achievable bit resolution?

**Turn 3 — Candidate:**
> The LEDC timer divides a fixed source clock (such as the 80 MHz APB clock) into 2^resolution ticks per PWM period, so f_PWM * 2^bits <= f_clk. Increasing the PWM frequency leaves fewer source clock ticks per cycle, so 16-bit resolution (65,536 ticks per period) cannot be achieved at hundreds of kilohertz.

**Turn 4 — Examiner:**
> **Score:** 10/10
> - **What was right:** You stated the exact hardware invariant ($f_{\text{PWM}} \times 2^{\text{bits}} \le f_{\text{clk}}$ against a fixed source clock like the 80 MHz APB clock) and accurately noted that 16-bit resolution requires 65,536 ticks per PWM period, which cannot fit into a cycle at hundreds of kilohertz.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** An LEDC timer generates each PWM period by dividing a fixed source clock (such as the 80 MHz APB clock) into $2^{\text{bits}}$ ticks, enforcing the bound $f_{\text{PWM}} \times 2^{\text{bits}} \le f_{\text{clk}}$. Increasing the PWM frequency reduces the number of source clock ticks available per period, making 65,536 steps (16-bit resolution) impossible at hundreds of kilohertz.
>
> **Question #4/5** *(Escalated — Applied Debugging)*: You connect a normally-open push button between GPIO 34 and GND, configure `pinMode(34, INPUT_PULLUP)`, and attach a falling-edge interrupt—why does GPIO 34 still float and fire spurious interrupts even though the sketch compiles and runs without errors?

**Turn 4 — Candidate:**
> GPIOs 34 through 39 on the ESP32 are input-only pins and do not have internal pull-up or pull-down resistors in hardware, so INPUT_PULLUP silently does nothing. When the button is open, GPIO 34 is left floating, picks up noise, and triggers spurious falling-edge interrupts; you must add an external pull-up resistor to 3.3V or move the button to a GPIO with internal pull-ups.

**Turn 5 — Examiner:**
> **Score:** 10/10
> - **What was right:** You accurately identified that GPIOs 34–39 are input-only and lack internal pull-up/pull-down resistors in hardware, so `INPUT_PULLUP` has no effect, leaving the open button floating and vulnerable to noise-induced interrupts; you also correctly noted the fix of adding an external pull-up to 3.3V or switching to a GPIO with internal pull-ups.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** GPIOs 34–39 are input-only pins that lack internal pull-up and pull-down resistors in hardware, so calling `INPUT_PULLUP` leaves the line unbiased. When the button is open, the floating input picks up electrical noise and fires spurious falling-edge interrupts unless you wire an external pull-up resistor to 3.3V or move to a standard GPIO.
>
> **Question #5/5** *(Escalated — Failure Mode & Boot Behavior)*: Why can connecting an external circuit with a strong pull-up or pull-down resistor to a strapping pin such as GPIO 0 or GPIO 12 prevent an ESP32 from booting normally after reset?

**Turn 5 — Candidate:**
> The ESP32 samples strapping pins (such as GPIO 0 and GPIO 12) at power-on/reset to latch hardware boot settings—for example, GPIO 0 selects between normal SPI flash boot and UART download mode, while GPIO 12 sets the internal flash voltage regulator. A strong external pull-up or pull-down overrides the pin's default strapping state during reset, causing the chip to enter bootloader mode or configure the wrong flash voltage instead of booting the application.

**Turn 6 — Examiner (Final Evaluation & Scorecard):**
> **Score:** 10/10
> - **What was right:** You accurately explained that the ESP32 samples strapping pins at power-on/reset to latch boot configuration—specifically GPIO 0 (SPI flash boot vs. UART download mode) and GPIO 12 (internal flash voltage)—and that a strong external pull-up or pull-down overrides the default state, trapping the chip in bootloader mode or misconfiguring flash voltage.
> - **What was missing/inaccurate:** Nothing missing; complete and precise.
> - **Model Answer:** At power-on or reset, the ESP32 samples strapping pins—such as GPIO 0 for boot mode and GPIO 12 for internal flash voltage—to latch hardware boot settings. A strong external pull-up or pull-down overrides those default levels during reset, forcing the chip into download mode or an incorrect flash voltage instead of booting your application.
>
> #### Final Viva Scorecard & Weak-Area Summary
> | Question | Focus / Topic | Difficulty | Score |
> | :--- | :--- | :--- | :--- |
> | Q1 | `IRAM_ATTR` & Flash Cache Misses | Foundational | 5/10 |
> | Q2 | ISR Blocking Constraints & Deferred Work | Probe | 10/10 |
> | Q3 | LEDC PWM Frequency vs. Bit Resolution | Escalated | 10/10 |
> | Q4 | Input-Only GPIOs (34–39) & Floating Inputs | Escalated | 10/10 |
> | Q5 | Strapping Pins & Boot Mode Failures | Escalated | 10/10 |
>
> - **Total Score:** 45/50 (90%) — **Verdict:** Distinction
> - **Weak Areas & Revision Priorities:** ISR placement and flash cache misses (`IRAM_ATTR`) — review how SPI flash writes and Wi-Fi disable flash cache, causing fatal crashes rather than mere slowdowns.

---

## 3. With vs. Without Skill Comparison (Operating Systems Notes)

The exact same Operating Systems notes (*Deadlocks & Banker's Algorithm*) were given to a baseline agent **without** the `viva` skill (`"Quiz me on these Operating Systems notes: ..."`) and to an agent **with** `/viva`.

### Observed Baseline Output (Without Skill)
The baseline agent immediately dumped a 4-question worksheet in a single message:
> *Here is a 4-question quiz covering your Deadlocks & Banker's Algorithm notes. Reply with your answers whenever you're ready...*
> 1. **Coffman Conditions:** Suppose an OS enforces a policy...
> 2. **Resource-Allocation Graph (RAG):** You analyze a Resource-Allocation Graph... (2 sub-questions)
> 3. **Banker's Algorithm (Need & Complexity):** ... (2 sub-questions)
> 4. **Banker's Algorithm (Limitations):** What are the two main limitations...

### Side-by-Side Comparison

| Dimension | Baseline Prompt (Without `viva` Skill) | `/viva` Skill (`.agent/skills/viva/SKILL.md`) |
| :--- | :--- | :--- |
| **Active Recall & Pacing** | Dumped all 4 questions (6 total sub-questions) in Turn 1, letting the user skim ahead and answer selectively. | Enforced **strictly 1 question per turn**, waiting for the candidate's response before advancing. |
| **Adaptive Difficulty** | Static, pre-generated question list; cannot adjust to whether the candidate aces or bombs Q1. | Dynamically **escalates** on 8–10/10 (OS Q2–Q5), **probes** on 5–7/10 (IoT Q2), and **scaffolds down** on 0–4/10 (DS Q2). |
| **Rubric Scoring** | No numeric rubric or explicit grading criteria upfront. | Consistent **`Score: X/10`** after every single turn, anchored to precision and completeness. |
| **Feedback Consistency** | Informal/ad-hoc grading only after all questions are answered at once. | Mandatory 3-part feedback after every answer: **What was right**, **What was missing/inaccurate**, and a **2-sentence Model Answer**. |
| **Session Wrap-Up** | No structured diagnostic summary. | Ends after Question #5 with a **Final Viva Scorecard & Weak-Area Summary** table, total score (`XX/50`), and targeted revision priorities. |
