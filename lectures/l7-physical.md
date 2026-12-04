---
theme: default
class: text-center
highlighter: shiki
lineNumbers: true
info: "Computer and Communication Networks: Link"
drawings:
  persist: false
fonts:
  mono: Fira Mono
layout: cover
title: 'Computer and Communication Networks: Link'
---

# Computer and Communication Networks: Physical and relationship to Link

Lecture 7

---
layout: three-slots
---

# Lecture outline

<img src="./images/l2-multiple-access-links.png" class="float-right" />

<div>

</div>

::left::

### Part 1 · Multiplexing
Sharing one physical link among many flows



- FDM and OFDM
- WDM
- TDM and statistical TDM
- CDM


::right::

### Part 2 · Medium access control
Deciding who transmits on a shared medium



- Why MAC protocols are needed
- Contention-based (random access) methods
- Non-contention methods
- CSMA/CD in Ethernet, in detail




<!--
Walk through the outline. Ask students what they already know about Ethernet and Wi-Fi before starting.
-->

---
layout: three-slots
---

# Why multiplex?

::left::

<v-clicks>

- One physical link is expensive
- Multiplexing lets many independent flows share it
- The receiver must separate the flows again

</v-clicks>

::right::

<img src="./images/l9-multiplex.png" class="float-right" />

Senders A, B, C → **Multiplexer** → one link → **Demultiplexer** → receivers



<!--
Ask: why not give every pair of hosts its own cable? Answer: cost and scalability.
Multiplexing trades a little complexity for shared capacity.
-->

---

# Multiplexing techniques

| Technique | What is shared | Separation by | Typical use |
|---|---|---|---|
| FDM / OFDM | Frequency band | Frequency | Radio, DSL, cable, Wi-Fi, LTE |
| WDM | Optical fiber | Wavelength | Backbone and long-haul fiber |
| TDM / STDM | Time | Slot position or header | Telephony, SONET, packet switching |
| CDM | Frequency and time | Orthogonal code | 3G cellular (CDMA), GPS |

<!--
Key idea: all techniques split one resource (frequency, time, wavelength, or code space).
OFDM is a special case of FDM; STDM is a special case of TDM.
-->

---
layout: three-slots
---

# FDM: Frequency Division Multiplexing

::left::



- **Idea:** each sender modulates its signal onto its own carrier frequency
- **Cost:** guard bands between channels; analog filters must be sharp
- **Examples:** AM/FM radio, ADSL, cable TV downstream


::right::

<img src="./images/l9-FDM.png" class="float-right" />

Band 1 · guard · Band 2 · guard · Band 3  (frequency axis)



<!--
Stress the difference between the transmission band (bandwidth of one channel) and the carrier frequency.
Ask why guard bands are needed when filters are imperfect.
-->

---
layout: three-slots
---

# OFDM: orthogonal subcarriers

::left::


- **Idea:** split a wide band into many narrow subcarriers spaced 1/T apart, so they are orthogonal
- **Benefit:** no guard bands between subcarriers; robust to frequency-selective fading
- **Used in:** Wi-Fi (802.11a/g/n/ac/ax), LTE, 5G NR, DSL, DVB-T


::right::

<img src="./images/l9-OFDM.png" class="float-right" />

Overlapping subcarrier spectra; each peak falls on the nulls of its neighbours.

<!--
Mention the cyclic prefix: a copy of the end of each symbol is prepended, which absorbs multipath echoes.
Optional short video: search Wikimedia Commons for an OFDM animation and check its license before use.
-->

---
layout: three-slots
---

# WDM: Wavelength Division Multiplexing

::left::


- **Idea:** FDM applied to light; each wavelength is an independent channel on one fiber
- **Dense WDM (DWDM):** 40 to 100+ channels on the C-band
- **Devices:** arrayed waveguide gratings (AWG), optical add-drop multiplexers

::right::
<img src="./images/l9-WDM.png" class="float-right" />
λ1 … λ4 → MUX → one fiber → DEMUX → λ1 … λ4



<!--
Channel counts and spacing vary by system; check the figures in the current ITU-T G.694.1 grid before quoting them.
WDM is called FDM in optics because wavelength and frequency are linked by c = λf.
-->

---

# TDM: Time Division Multiplexing

<div class="grid grid-cols-8 gap-1 text-center text-2xl my-8">
<div class="border-2 p-3">A</div><div class="border-2 p-3">B</div><div class="border-2 p-3">C</div><div class="border-2 p-3">D</div>
<div class="border-2 p-3">A</div><div class="border-2 p-3">B</div><div class="border-2 p-3">C</div><div class="border-2 p-3">D</div>
</div>



- Each user gets a fixed slot in every frame; users take turns on the full link rate
- Weakness: an idle user's slot is wasted
- Telephony (T1, E1): 8-bit slots at 8,000 frames per second, i.e. 64 kb/s per voice channel

<v-click>


# Statistical TDM: slots on demand

<div class="grid grid-cols-8 gap-1 text-center text-2xl my-8">
<div class="border-2 p-3">A</div><div class="border-2 p-3">B</div><div class="border-2 p-3">A</div><div class="border-2 p-3">D</div>
<div class="border-2 p-3">A</div><div class="border-2 p-3">C</div><div class="border-2 p-3">C</div><div class="border-2 p-3">B</div>
</div>

- A multiplexer serves only inputs that have data
- Each slot carries a header naming the source
- Gain with bursty traffic; cost is header overhead and queueing

</v-click>

<!--
Check the arithmetic on the board: 8,000 frames per second times 8 bits gives 64 kb/s per voice channel.
A T1 frame has 24 slots plus one framing bit.
-->

---

# CDM: Code Division Multiplexing

<div class="grid grid-cols-[1fr_auto] gap-12 items-start">
<div class="text-2xl">


- Every sender spreads each bit over a sequence of chips, using its own orthogonal code
- All senders transmit at once on the same frequency
- Receiver takes the inner product with a sender's code; other senders cancel
- Used in CDMA (IS-95, 3G UMTS) and GPS


</div>

| Sender | Code (4 chips) |
|---|---|
| A | +1 +1 +1 +1 |
| B | +1 −1 +1 −1 |
| C | +1 +1 −1 −1 |
| D | +1 −1 −1 +1 |

</div>

Check: code A · code B = 1 − 1 + 1 − 1 = 0 (orthogonal).

<!--
Worked example: A sends bit 1 (+code A), B sends bit 0 (−code B).
Sum over 4 chips: codeA − codeB. Inner product with code A gives +4 (bit 1); with code B gives −4 (bit 0).
Any receiver using a different code sees only noise-like values.
-->

---

# Multiplexing: what to remember

<div class="grid grid-cols-2 gap-16 text-2xl">
<div>

### Fixed allocation
FDM, WDM, TDM: each user owns a band, wavelength or slot.
Simple and predictable, but idle capacity is wasted.

</div>
<div>

### Shared allocation
STDM, CDM, OFDM: users share resources as they need them.
Better utilization, but needs headers, codes or scheduling.

</div>
</div>

<!-- **Exam question:** a link carries 1 Gb/s. Why is STDM usually more efficient than TDM for bursty data?


Expected answer: idle inputs do not occupy slots, so the link serves more bursty users.
-->

---

# Why do we need MAC protocols?

<div class="text-2xl">

In a LAN many stations share one broadcast medium. If two stations transmit at the same time, their signals collide and both frames are lost.

</div>

<div class="grid grid-cols-3 gap-8 mt-10 text-xl">
<div class="border-2 p-6"><b>Medium access control (MAC)</b><br>Rules that decide when each station may transmit.</div>
<div class="border-2 p-6"><b>Lives in the link layer</b><br>The MAC sublayer, directly above the physical layer.</div>
<div class="border-2 p-6"><b>Goal</b><br>Use shared capacity efficiently and fairly, with little coordination overhead.</div>
</div>

 
<!--
Ask: what happens on a shared Wi-Fi channel if two laptops start sending at once? Lead into the ideal MAC protocol.
-->

---

# An ideal multiple access protocol

Given: a multiple access channel (MAC) of rate R bit/s. Desired properties:



1. When one node wants to transmit, it can send at rate R.
2. When M nodes want to transmit, each can send at average rate R/M.
3. Fully decentralized: no special node coordinates, no synchronized clocks.
4. Simple to implement.

<img src="./images/l2-shared-medium.png" class="pt-0 h-50" />
 

<!--
No protocol meets all four goals perfectly. Each class on the next slides trades some of them off.
-->

---

# Taxonomy of MAC protocols

| Class | Idea | Examples |
|---|---|---|
| **Channel partitioning** (non-contention) | Split the channel into time, frequency or code pieces, each owned by one node | TDMA, FDMA, CDMA |
| **Random access** (contention) | No partitioning; nodes transmit freely, collisions are recovered | ALOHA, slotted ALOHA, CSMA, CSMA/CD, CSMA/CA |
| **Taking turns** (non-contention) | Nodes take turns; busier nodes get longer turns | Polling, token passing |

<v-click>

Trade-off: partitioning is fair under heavy load but wastes capacity when few nodes are active. Random access is efficient at light load but suffers collisions at heavy load.

</v-click>

<!--
"Contention" and "non-contention" correspond to the Slovak "súperiace" and "nesúperiace".
CSMA/CD, covered in detail later, is a contention protocol.
-->

---

# Random access: ALOHA


- **Pure ALOHA** (Hawaii, 1970): send immediately; maximum efficiency about **18%** (1/2e)
- **Slotted ALOHA:** transmit only at slot start; maximum efficiency about **37%** (1/e)
- **Recovery:** no acknowledgment means collision; wait a random time and retransmit



Slotted ALOHA efficiency: N nodes, each transmits in a slot with probability p. A slot succeeds with probability Np(1−p)\^(N−1). For large N the maximum over p is 1/e ≈ 0.37.


<!--
Derive 1/e on the board: with p = 1/N, (1 − 1/N)^(N−1) tends to 1/e.
Pure ALOHA has a vulnerable window of two frame times, which halves its efficiency.
-->

---
layout: three-slots
---

# How pure ALOHA works

::left::



1. A frame is ready: send it immediately, without listening.
2. If the receiver gets it intact, it sends an acknowledgment.
3. No acknowledgment means a collision: wait a random time, then retransmit.


::right::

<img src="./images/l9-aloha-timeline.svg" alt="Pure ALOHA timeline: A1 and B1 collide, C1 succeeds" class="w-[640px]" />


<!--
Ask: why does B1 collide with A1 even though B1 starts later?
Answer: B1 starts while A1 is still on the air. Any frame starting within one frame time before or after A1 collides, giving the 2T vulnerable window.
-->

---
layout: three-slots
---

# How slotted ALOHA works


::left::

1. Time is divided into slots of one frame length; stations are synchronized.
2. A frame may start only at the beginning of a slot.
3. Collisions happen only within the same slot. The vulnerable window is halved; efficiency rises to 1/e (about 37%).

::right::


<img src="./images/l9-slotted-timeline.svg" alt="Slotted ALOHA timeline: A1 and B1 collide in slot 2, C1 succeeds in slot 4" class="w-[640px]" />


<!--
Ask: what if frames could start at any time? They could overlap across slot boundaries, which is the pure ALOHA case.
Slotted ALOHA needs clock synchronization.
-->

---

# Carrier sense: CSMA variants

Rule for all variants: listen before transmitting. The variants differ in what happens when the channel is busy, or becomes free.

| Variant | Channel busy | Channel becomes idle |
|---|---|---|
| 1-persistent | Keep listening | Transmit at once (collisions likely) |
| Non-persistent | Wait a random time, then listen again | Transmit (fewer collisions, more idle time) |
| p-persistent (slotted) | Keep listening, next slot | Transmit with probability p, else wait one slot |



Carrier sensing alone does not prevent all collisions: propagation delay means two stations may start at nearly the same time.



<!--
Example for the board: A starts at t=0. B starts at t = τ − ε, just before A's signal reaches it at t = τ.
B senses an idle channel, both transmit, and the collision is detected only after roughly τ.
-->

---

# CSMA/CD in Ethernet

<div class="text-2xl">

CSMA/CD = Carrier Sense Multiple Access with Collision Detection. IEEE 802.3 (Ethernet). Random access, nondeterministic, distributed.

</div>

<div class="grid grid-cols-3 gap-8 mt-10 text-2xl">
<div class="border-2 p-6"><b>1. Listen</b><br>Sense the carrier. Transmit only if the channel is idle.</div>
<div class="border-2 p-6"><b>2. Detect</b><br>Compare the signal on the wire with what you send.</div>
<div class="border-2 p-6"><b>3. Collision</b><br>Abort and back off. Send a jam signal, wait a random time, retry.</div>
</div>

<!--
Key point: collision detection shortens wasted time. Plain CSMA wastes the whole frame.
Detection is easy on wired media and hard on wireless, which is why Wi-Fi uses CSMA/CA.
-->

---

# CSMA/CD: the receive side

<div class="text-2xl">

<v-clicks>

- **Idle:** wait for a carrier; then synchronize bits and wait for the SFD
- **Checks:** pass the frame up only if FCS and length are valid **and** the destination address is our own
- **Otherwise:** any failed check returns the station to idle

</v-clicks>

</div>

<!--
Ask: why must the FCS be checked before the address? A corrupted frame can contain a wrong address.
-->

---

# CSMA/CD: receive state diagram


```mermaid 
%%{init: {
  "look": "classic",
  "theme": "default",
  "themeVariables": { "fontSize": "24px", "lineColor": "#000000" },
  "themeCSS": ".edgeLabel { font-size: 22px; } .flowchart-link { stroke-width: 3px; } marker path { fill: #000000 !important; stroke: #000000 !important; } .marker { fill: #000000 !important; }"
}}%%
flowchart LR
    A(["Start"]) --> B["Idle"]
    B --> C{"Is carrier present?"}
    C -- Yes --> D["Bit synchronization, wait for SFD"]
    D --> E{"Destination MAC matches mine, broadcast, or a joined multicast group?"}
    E -- No --> B
    E -- Yes --> F["Receive rest of frame"]
    F --> G{"Are FCS and frame length correct?"}
    G -- No --> B
    G -- Yes --> H["Pass frame to upper layer"]
    H --> B

    classDef default fill:#036897,stroke:#3399FF,color:#FFFFFF
```

<!--
Walk the diagram from Idle. Every "No" returns the station to Idle.
-->


---

<img src="./images/l9-eth-send.png" alt="Pure ALOHA timeline: A1 and B1 collide, C1 succeeds" class="w-[640px]" />

---

# CSMA/CD: the transmit side



- **Before sending:** wait for an idle carrier and the interframe gap (IFG)
- **While sending:** a collision triggers a jam signal, so every station sees it
- **After a collision:** generate a back-off time, count it down while the channel is idle, retry
- **Attempt limit:** the frame is dropped after the limit



<!--
Check the attempt limit before quoting it: IEEE 802.3 allows 16 attempts in total.
The next two slides show the full procedure as a diagram.
-->

---

# CSMA/CD transmit procedure (1 of 2)

```mermaid
flowchart LR
A[Wait for frame from upper layer, build frame] --> B{Carrier present?}
B -- Yes --> C[Wait for idle channel]
C --> D[Wait InterframeGap]
D --> B
B -- No --> E[Transmit]
E --> F{Collision detected?}
F -- No --> G[Send frame, state: transmission complete]
G --> A
F -- Yes --> H[Send jam signal, increment attempt count]
```

<!--
"No" from Carrier present? means the channel is idle, so the station transmits.
"Yes" means busy, so the station waits for an idle channel and the IFG.
-->

---

# CSMA/CD transmit procedure (2 of 2)

```mermaid
flowchart LR
I[Generate back-off time] --> J{Attempt limit reached?}
J -- Yes --> K[Set state: attempt limit exceeded, drop frame]
J -- No --> L[Wait IFG]
L --> N[Count down back-off time]
N --> M{Carrier present?}
M -- Yes --> Q[Wait for idle channel, IFG, check again]
M -- No --> T[Transmit - see previous slide]
```

<!--
Translated and redrawn from the Slovak original (slide 20). Check the attempt limit with students before quoting it.
-->

---

# Binary exponential back-off

After the m-th collision, the station picks K uniformly from {0, 1, …, 2^m − 1} and waits K × 512 bit times.

| Collision m | K chosen from | Wait (bit times) |
|---|---|---|
| 1 | {0, 1} | 0 or 512 |
| 2 | {0, 1, 2, 3} | 0, 512, 1024 or 1536 |
| 3 | {0, …, 7} | 0 to 3584 in steps of 512 |
| 10 and above | {0, …, 1023} (exponent capped at 10) | up to 523,776 |

<!--
Ask students to compare the maximum wait after the 16th attempt with the frame time of a maximum-size frame, about 12,000 bit times at 10 Mb/s (1.2 ms).
Arithmetic: 2^10 − 1 = 1023; 1023 × 512 = 523,776.
-->

---

# CSMA/CD efficiency

- t_prop: maximum propagation delay between two adapters
- t_trans: time to transmit a maximum-size frame (about 1.2 ms on 10 Mb/s Ethernet)

Approximate efficiency (formula as given in Kurose and Ross):

$$E \approx \frac{1}{1 + 5\, t_{prop} / t_{trans}}$$

E → 1 as t_prop → 0 or t_trans → ∞. Better than ALOHA, still simple, cheap and decentralized.

<!--
Worked example: 10 Mb/s, 512-byte frame gives t_trans ≈ 0.41 ms. With t_prop = 25 µs: E ≈ 1/(1 + 5·0.061) ≈ 0.77.
Check the arithmetic before the lecture.
-->

---

# Non-contention methods

<div class="grid grid-cols-3 gap-8 mt-6 text-2xl">
<div class="border-2 p-6"><b>Channel partitioning</b><br>TDMA: fixed slot per station.<br>FDMA: fixed frequency band per station.</div>
<div class="border-2 p-6"><b>Polling</b><br>A master invites each station in turn. Detail on the next slide.</div>
<div class="border-2 p-6"><b>Token passing</b><br>Only the token holder transmits. Detail on the next slide.</div>
</div>

Non-contention methods avoid collisions, at the price of latency when few stations are active.

<!--
Ask: why does a token ring not need carrier sensing? Only the token holder may transmit, so there are no collisions to detect.
-->

---

# Taking turns: polling and token passing

<div class="grid grid-cols-2 gap-16">
<div>

### Polling

<img src="./images/l9-polling.svg" alt="Polling sequence: master polls stations 1, 2 and 3" class="w-[520px]" />

<div class="text-xl">A master invites each station; concerns: polling delay, overhead, single point of failure. Used by Bluetooth.</div>

</div>
<div>

### Token passing

<img src="./images/l9-token-ring.svg" alt="Token ring: station 2 holds the token and sends data" class="w-[520px]" />

<div class="text-xl">Only the token holder transmits. Concerns: token overhead, latency, recovery when the token is lost. Token Ring (IEEE 802.5), FDDI.</div>

</div>
</div>

<!--
Ask: which of the two needs a master? Polling does; token passing does not, but a lost token must be regenerated.
Only one station transmits at a time, so no station ever needs to detect a collision.
-->

---

# Summary

<v-clicks>

- **Multiplexing** shares one link: FDM/OFDM (frequency), WDM (wavelength), TDM/STDM (time), CDM (code)
- **MAC protocols** decide who transmits: channel partitioning, random access, or taking turns
- **ALOHA** is simple but tops out at 18% (pure) or 37% (slotted)
- **CSMA/CD** listens before sending and stops on collision; Ethernet uses binary exponential back-off

</v-clicks>

Next lecture: CSMA/CA in 802.11 Wi-Fi, where collision detection is impossible.

<!--
Close with the question: why does Wi-Fi use collision avoidance instead of detection?
A radio cannot transmit and listen on the same channel at once, and hidden terminals hide collisions from the sender.
-->

---

# Sources and licences

 J.F. Kurose and K.W. Ross, *Computer Networking: A Top-Down Approach*, (adapted)  Free to use and modify; cite the source; mark adapted slides. Copyright 1996–2025 the authors. 
 Wikipedia: "Multiplexing", "OFDM", "Wavelength-division multiplexing", "Code-division multiple access" (background only, not re-checked) | CC BY-SA 4.0 |
Adaptation inspired by A.S. Tanenbaum, *Computer Networks*, 4th ed., Prentice Hall, 2003 (cited via the Slovak original; no figure reused) | Copyrighted; 
