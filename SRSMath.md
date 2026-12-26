# Spaced Repetition System (SRS) — Mathematical Specification

This document provides the mathematical specification for the Spaced Repetition System (SRS) used in TaalGem Companion: level progression rules, interval scheduling formulas, state transition matrices, queue qualification math, and timer calculations.

---

## 1. Parameters & Base Tables

### 1.1 State Variables
Each review track (Direct or Reverse) maintains two state variables:
- $L \in \{0, 1, 2, 3, 4, 5, 6, 7\}$: Discrete SRS proficiency level.
- $T_{\text{next}} \in \mathbb{N}$: Unix epoch timestamp (milliseconds) representing when the card is next due.

### 1.2 Constants
- $L_{\min} = 0$
- $L_{\max} = 7$

### 1.3 Interval Schedule Table $I$
Intervals are defined in minutes across 7 progression index tiers:

$$I = [10,\, 1440,\, 4320,\, 10080,\, 23040,\, 50400,\, 129600]$$

| Tier $k$ | Minutes ($I[k]$) | Equivalent Time | Phase |
| :---: | :---: | :---: | :--- |
| **0** | $10$ | 10 minutes | Immediate recall |
| **1** | $1{,}440$ | 1 day (24 hours) | First daily consolidation |
| **2** | $4{,}320$ | 3 days | Short-term spacing |
| **3** | $10{,}080$ | 7 days (1 week) | Medium-term spacing |
| **4** | $23{,}040$ | 16 days (~2.3 weeks) | Expanding interval |
| **5** | $50{,}400$ | 35 days (5 weeks) | Long-term memory transfer |
| **6** | $129{,}600$ | 90 days (~3 months) | Mastery threshold |

### 1.4 Companion Pop-up Intervals $P$
$$P = [15,\, 30,\, 60,\, 120] \quad (\text{minutes})$$

---

## 2. Rating Transition Math (`calculateNextSRS`)

When a card is graded with rating $r \in \{\text{again}, \text{hard}, \text{good}, \text{easy}\}$, the system computes the next level $L'$ and interval $\Delta t$ (in minutes).

```
                      Current Level L
                            │
         ┌─────────────┬────┴────────────┬─────────────┐
         ▼             ▼                 ▼             ▼
       Again          Hard             Good          Easy
    (Key: 1)       (Key: 2)          (Key: 3)      (Key: 4)
         │             │                 │             │
    Soft Reset     Level Kept        Advance +1    Advance +2
    L - 2 (L > 2)    ΔL = 0            ΔL = +1       ΔL = +2
    Δt = 22.5 min  Δt = I[L-1]/1.5   Δt = I[L]     Δt = I[L+1]
```

### 2.1 "Again" (Key `1`) — Soft Reset
Rather than resetting experienced cards back to $0$, cards at level $> 2$ receive a **Soft Reset** penalty of $-2$ levels:

$$L' = \begin{cases} \max(L_{\min}, L - 2) & \text{if } L > 2 \\ L_{\min} & \text{if } L \le 2 \end{cases}$$

$$\Delta t = P[0] \times 1.5 = 15 \times 1.5 = 22.5 \text{ minutes}$$

- *Rationale*: Preserves partial memory depth for well-learned cards ($L \ge 3$) while enforcing rapid re-test in $22.5$ minutes.

---

### 2.2 "Hard" (Key `2`) — Level Retained, Compressed Interval
The level does not change, but the interval is compressed relative to the previous tier:

$$L' = L \quad (\Delta L = 0)$$

$$\Delta t = \max\left(10,\, \frac{I\left[\max(0, L - 1)\right]}{1.5}\right)$$

- *Rationale*: Successful recall avoids level demotion, but difficulty prevents advancement. The card is scheduled using the preceding tier's interval divided by $1.5$ (bounded by a $10$-minute floor).

---

### 2.3 "Good" (Key `3`) — Standard Promotion
Card advances by $+1$ level, following the standard interval progression table:

$$L' = \min(L + 1,\, L_{\max}) \quad (\Delta L = +1)$$

$$\Delta t = \begin{cases} I[L] & \text{if } L < 7 \\ I[6] \times 2 = 259{,}200 \text{ min } (180 \text{ days}) & \text{if } L = 7 \end{cases}$$

- *Rationale*: Regular spaced repetition progression. At maximum level ($L = 7$), interval doubles the last tier to $180$ days.

---

### 2.4 "Easy" (Key `4`) — Fast-Track Promotion
Card jumps by $+2$ levels, skipping ahead in the interval schedule:

$$L' = \min(L + 2,\, L_{\max}) \quad (\Delta L = +2)$$

$$\Delta t = \begin{cases} I[L + 1] & \text{if } L < 6 \\ I[6] \times 4 = 518{,}400 \text{ min } (360 \text{ days}) & \text{if } L \ge 6 \end{cases}$$

- *Rationale*: Allows effortless vocabulary to quickly reach long intervals without redundant reviews.

---

### 2.5 Bounds & Timestamp Formula
Final level and timestamp:

$$L_{\text{final}} = \text{clamp}(L',\, L_{\min},\, L_{\max})$$

$$T_{\text{next}} = T_{\text{current}} + (\Delta t \times 60 \times 1000)$$

---

## 3. Complete State Transition Matrix ($L \in [0..7]$)

Exact numerical outcome for each level and rating:

| Current Level $L$ | Rating | Next Level $L'$ | $\Delta L$ | Interval $\Delta t$ | Human Duration | Mastery Tier |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | **Again** | **0** | 0 | $22.5\text{ min}$ | 22.5 minutes | `again` (Red) |
| 0 | **Hard** | **0** | 0 | $10\text{ min}$ | 10 minutes | `again` (Red) |
| 0 | **Good** | **1** | +1 | $10\text{ min}$ | 10 minutes | `again` (Red) |
| 0 | **Easy** | **2** | +2 | $1{,}440\text{ min}$ | 1 day | `hard` (Orange) |
| **1** | **Again** | **0** | -1 | $22.5\text{ min}$ | 22.5 minutes | `again` (Red) |
| 1 | **Hard** | **1** | 0 | $10\text{ min}$ | 10 minutes | `again` (Red) |
| 1 | **Good** | **2** | +1 | $1{,}440\text{ min}$ | 1 day | `hard` (Orange) |
| 1 | **Easy** | **3** | +2 | $4{,}320\text{ min}$ | 3 days | `hard` (Orange) |
| **2** | **Again** | **0** | -2 | $22.5\text{ min}$ | 22.5 minutes | `again` (Red) |
| 2 | **Hard** | **2** | 0 | $960\text{ min}$ | 16 hours | `hard` (Orange) |
| 2 | **Good** | **3** | +1 | $4{,}320\text{ min}$ | 3 days | `hard` (Orange) |
| 2 | **Easy** | **4** | +2 | $10{,}080\text{ min}$ | 7 days (1 week) | `good` (Blue) |
| **3** | **Again** | **1** | -2 | $22.5\text{ min}$ | 22.5 minutes | `again` (Red) |
| 3 | **Hard** | **3** | 0 | $2{,}880\text{ min}$ | 2 days (48 hrs) | `hard` (Orange) |
| 3 | **Good** | **4** | +1 | $10{,}080\text{ min}$ | 7 days (1 week) | `good` (Blue) |
| 3 | **Easy** | **5** | +2 | $23{,}040\text{ min}$ | 16 days | `good` (Blue) |
| **4** | **Again** | **2** | -2 | $22.5\text{ min}$ | 22.5 minutes | `hard` (Orange) |
| 4 | **Hard** | **4** | 0 | $6{,}720\text{ min}$ | 4.67 days | `good` (Blue) |
| 4 | **Good** | **5** | +1 | $23{,}040\text{ min}$ | 16 days | `good` (Blue) |
| 4 | **Easy** | **6** | +2 | $50{,}400\text{ min}$ | 35 days (5 wks) | `easy` (Green) |
| **5** | **Again** | **3** | -2 | $22.5\text{ min}$ | 22.5 minutes | `hard` (Orange) |
| 5 | **Hard** | **5** | 0 | $15{,}360\text{ min}$ | 10.67 days | `good` (Blue) |
| 5 | **Good** | **6** | +1 | $50{,}400\text{ min}$ | 35 days (5 wks) | `easy` (Green) |
| 5 | **Easy** | **7** | +2 | $129{,}600\text{ min}$ | 90 days (~3 mos) | `easy` (Green) |
| **6** | **Again** | **4** | -2 | $22.5\text{ min}$ | 22.5 minutes | `good` (Blue) |
| 6 | **Hard** | **6** | 0 | $33{,}600\text{ min}$ | 23.33 days | `easy` (Green) |
| 6 | **Good** | **7** | +1 | $129{,}600\text{ min}$ | 90 days (~3 mos) | `easy` (Green) |
| 6 | **Easy** | **7** | +1 (cap) | $518{,}400\text{ min}$ | 360 days (~1 yr) | `easy` (Green) |
| **7** | **Again** | **5** | -2 | $22.5\text{ min}$ | 22.5 minutes | `good` (Blue) |
| 7 | **Hard** | **7** | 0 | $86{,}400\text{ min}$ | 60 days (2 mos) | `easy` (Green) |
| 7 | **Good** | **7** | 0 (cap) | $259{,}200\text{ min}$ | 180 days (~6 mos) | `easy` (Green) |
| 7 | **Easy** | **7** | 0 (cap) | $518{,}400\text{ min}$ | 360 days (~1 yr) | `easy` (Green) |

---

## 4. Mastery Tier Classification

Levels map to visual categories:

$$\text{Category}(L) = \begin{cases} \text{'again'} & L \in [0, 1] \\ \text{'hard'} & L \in [2, 3] \\ \text{'good'} & L \in [4, 5] \\ \text{'easy'} & L \in [6, 7] \end{cases}$$

---

## 5. Review Queue & Scheduling Mathematics

### 5.1 Lookahead Horizon ($T_{\text{cutoff}}$)
To prevent cards from becoming due immediately after a session completes, the study queue applies a **2-hour proactive lookahead window**:

$$T_{\text{cutoff}} = T_{\text{now}} + (P[3] \times 60 \times 1000) = T_{\text{now}} + (120 \times 60 \times 1000)$$

A card track (Direct or Reverse) is eligible for review if:

$$T_{\text{next}} \le T_{\text{cutoff}}$$

### 5.2 Queue Sorting
Eligible cards are ordered by ascending due time so the most overdue items are presented first:

$$\text{Queue} = \text{sort}\left(\{ \text{item} \mid T_{\text{next}}(\text{item}) \le T_{\text{cutoff}} \},\, \text{key} = T_{\text{next}}\right)$$

### 5.3 Dual-Direction Tracks
- Each word has two independent tracks: $(L_{\text{direct}}, T_{\text{next, direct}})$ and $(L_{\text{reverse}}, T_{\text{next, reverse}})$.
- In `mixed` mode, both tracks are evaluated independently against $T_{\text{cutoff}}$. A single word can produce two review items if both tracks are due.
- Migration seeding: $L_{\text{reverse}} = \lfloor L_{\text{direct}} / 2 \rfloor$ and $T_{\text{next, reverse}} = 0$.

### 5.4 Mode Distinction
- **Study Mode**: Only cards with $T_{\text{next}} \le T_{\text{cutoff}}$ are included. Each grade updates $(L, T_{\text{next}})$ and removes the card from the due queue.
- **Preview / Practice All Mode**: All cards are included in random shuffle order. **Zero state mutation**: $L$ and $T_{\text{next}}$ calculations are bypassed to preserve review cadence.

---

## 6. Background Daemon Timer Mathematics (`ResetReviewTimer`)

The companion runs a dynamic timer to wake the application when reviews become due:

1. **Current Due Check**:
   $$\text{dueCount} = \sum_{i} \mathbb{I}\left(T_{\text{next}, i} \le T_{\text{now}}\right)$$
   If $\text{dueCount} > 0$ and DND is inactive $\implies$ trigger popup immediately.

2. **Next Wake-up Interval**:
   Find earliest future card:
   $$T_{\text{nextDue}} = \min_{\{i \mid T_{\text{next}, i} > T_{\text{now}}\}} (T_{\text{next}, i})$$

   Compute duration with a $10$-second floor (to absorb clock drift):
   $$\Delta T_{\text{future}} = \max\left(10\text{s},\, T_{\text{nextDue}} - T_{\text{now}}\right)$$

   Timer duration is bounded by the coarse synchronization interval $T_{\text{coarse}}$ (default 60 minutes):
   $$\Delta T_{\text{timer}} = \begin{cases} \min(T_{\text{coarse}},\, \Delta T_{\text{future}}) & \text{if future cards exist} \\ T_{\text{coarse}} & \text{if no cards scheduled} \end{cases}$$

   If Do Not Disturb (DND) is active with remaining duration $T_{\text{dnd}}$:
   $$\Delta T_{\text{timer}} \leftarrow \min(\Delta T_{\text{timer}},\, T_{\text{dnd}})$$

---

## 7. Card Visual Escalation Probability

For the Direct track (Dutch $\to$ English), visual challenge escalates with proficiency level:

$$P(\text{NormalImageCard}) = \begin{cases} 0.70 & \text{if } L_{\text{direct}} > 5 \\ 0.50 & \text{if } 3 < L_{\text{direct}} \le 5 \\ 0.00 & \text{if } L_{\text{direct}} \le 3 \end{cases}$$

$$P(\text{NormalCard}) = 1 - P(\text{NormalImageCard})$$
