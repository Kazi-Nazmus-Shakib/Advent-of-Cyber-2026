# Advent of Cyber 2026 — Day 2 "Key Under the Mat" (Password Security)

**Platform:** TryHackMe
**Event:** Advent of Cyber 2026
**Focus:** Weak passwords, credential stuffing, OSINT-based guessing, password managers, and MFA

---

## Screenshot Index

- **Figure 1:** Room banner — Key Under the Mat challenge overview
  - Insert **right after** the Room Overview section
- **Figure 2:** Game 1 — The Break-In, 20/20 password classification result
  - Insert **after** the Game 1 results table
- **Figure 3:** Game 2 — Elf Maya R. public profile clues (pet name, age, team, location)
  - Insert **before** the Game 2 profile table row for Maya
- **Figure 4:** Game 2 — Elf Priya K. public profile clues (marriage year, Bali, Milo, cycling)
  - Insert **before** the Game 2 profile table row for Priya
- **Figure 5:** Game 2 — Elf Tom R. public profile clues (gaming, new job, state champs 2011)
  - Insert **before** the Game 2 profile table row for Tom
- **Figure 6:** Game 2 — Stalker's Notebook completed + flag captured
  - Insert **after** the Game 2 results table (before the flag line)
- **Figure 7:** Game 3 — The Spare Key completed, MFA block demonstrated + flag captured
  - Insert **after** the Game 3 results table (before the flag line)

---

## Room Overview

Wareville's SOC dashboard lit up overnight. The alert that cut through everything else: **unauthorised access confirmed on SleighTrack**, the town's mission-critical gift-tracking system. Someone had walked straight into multiple elf accounts and rerouted shipments across three entire regions.

The investigation revealed the same pattern across every compromised account: **genuinely terrible passwords**. Elf Frosty used `snowflake123`. Elf Jingle went with `santa`. Elf Tinsel picked `wareville1`. Not one of those would have slowed a determined attacker for even a second.

This room asked me to understand why that happened, what makes it so easy for attackers, and what the actual fix looks like in practice.

I approached it as a three-part investigation: **classify → attack → defend**.

![Room banner — Key Under the Mat challenge overview](images/figure1.png)

---

## My Starting Point (Knowledge Level + Curiosity)

I'd place my knowledge here as **intermediate-beginner**: I understood that weak passwords are a problem and that credential stuffing exists — but I hadn't worked through the full attacker chain from first guess to full account access in a hands-on environment before.

What kept me engaged is that the room doesn't just tell you passwords are bad. It makes you **be the attacker** — and that changes how the lesson lands.

The question I kept asking myself throughout:

*If I can build a working password guess from two social media posts in under a minute, what does that mean for every account I've ever created with a predictable pattern?*

---

## What I Practiced as a SOC Analyst

This room mapped directly to SOC responsibilities:

- **Detect:** recognise the patterns that make accounts vulnerable before attackers find them
- **Investigate:** trace how a breach happened (weak password + reuse + no MFA = full compromise)
- **Correlate:** connect public OSINT clues to attacker methodology
- **Contain:** understand what actually stops credential attacks (unique passwords + MFA)
- **Document:** write findings clearly so the pattern is visible to anyone reading the report

---

## Tools Used (and Why)

- **PassSec (Elf Robin's static web app)**
  - Three interactive games covering password classification, OSINT-based guessing, and credential stuffing
- **PassVault (in-room password manager)**
  - Used to generate unique passwords and demonstrate how reuse risk disappears when every account has its own credential
- **MFA simulation (OTP to phone)**
  - Used to demonstrate that even a correctly entered stolen password gets stopped when the second factor is unavailable to the attacker

---

## Investigation (First-Person Writeup)

### 1) What makes a password weak? (The attacker's checklist)

Before touching PassSec I reviewed how attackers actually work through a target. The room laid it out as a systematic checklist — not guesswork:

| Attack | How It Works | What It Exploits |
|---|---|---|
| Brute force | Tries every possible character combination | Short passwords with limited character variety |
| Dictionary attack | Tests a prebuilt list of common words, phrases, and leaked passwords | Dictionary words, common substitutions, predictable patterns |
| Credential stuffing | Reuses stolen username and password pairs across other services | Password reuse across accounts |

The room also introduced the concept of a **keyboard walk pattern** — passwords like `qwerty` or `tyuiop` that follow a physical path across the keyboard. Users think they look random. Attackers have wordlists built around them.

**Q: Which attacker technique reuses the same leaked password across multiple services?**
A: Credential Stuffing

**Q: What is the name of the error users make when they create passwords such as qwerty or tyuiop?**
A: Keyboard walk pattern

---

### 2) What does a strong password actually look like? (The fix)

The room walked through fixing the password `dragon` step by step — and the logic matters more than the result:

- **Step 1 — Make it longer:** `dragoncastlefirekingdom`
- **Step 2 — Make it unpredictable:** `marbletrumpetcactusrailway`
- **Step 3 — Add complexity as support:** `m4rbl3-Trump3t-c4ctu5-r4i1W4y@#!`

The key insight: **length and randomness do the real work**. Predictable character swaps like replacing every `a` with `@` do not fool modern cracking tools. Attackers have rules built for exactly that substitution pattern.

**Q: What is the most important best practice you should use in a password?**
A: Length

---

### 3) Game 1 — The Break-In (Password classifier, 20/20)

I worked through 20 passwords and classified each one as either **Survives** or **Cracked** based on the attacker playbook above.

| Password | Result |
|---|---|
| `qwerty123` | Cracked |
| `123456` | Cracked |
| `elephant` | Cracked |
| `iloveyou` | Cracked |
| `Soccer2019` | Cracked |
| `kX9!q` | Cracked |
| `Adm1n2020` | Cracked |
| `Tiger2024` | Cracked |
| `P@ssword` | Cracked |
| `dolphin` | Cracked |
| `zprmvqxutbnhskcw` | Survives |
| `acorn feather quartz willow` | Survives |
| `gecko harbor lantern comet` | Survives |
| `otter maple river cloud` | Survives |
| `quiet glacier violin nine` | Survives |
| `velvet cactus harbor plum` | Survives |
| `b3Kx9mQwZaFtrQp` | Survives |
| `jL8wQznFtkPa3xR` | Survives |
| `xhqzvupmertbn` | Survives |
| `7yQ$mK2pLxRt9nZ` | Survives |

Final score: **20 out of 20**

The pattern was consistent: anything built from a dictionary word, a name, a year, or a keyboard walk got cracked. Anything long, random, and unconnected to human instinct survived.

![Game 1 — PassSec: 20/20 password classification result showing Survives vs Cracked](images/figure2.png)

**Flag: THM{Ch3ckl1st_B34ts_H4ck3rs}**

---

### 4) Game 2 — The Stalker's Notebook (OSINT-based password guessing)

This was the most eye-opening part of the room. I switched roles and played the attacker — working through three public social media profiles to guess each elf's password using only information they had posted publicly.

No technical skill required. Just patience and a social media profile.

---

**Profile 1 — Elf Maya R. (@maya)**

Public clues visible on her profile:
- Pet name: **Coco**
- Upcoming age: **32**
- Favourite team: **Tigers**
- Location: **Bristol**

![Game 2 — Elf Maya R. public profile showing personal clues used to guess her password](images/figure3.png)

---

**Profile 2 — Elf Priya K. (@priya.k)**

Public clues visible on her profile:
- Marriage year: **2019**
- Recent trip to: **Bali**
- Pet name: **Milo**
- Hobby: **cycling**

![Game 2 — Elf Priya K. public profile showing marriage year, pet name, and travel clues](images/figure4.png)

---

**Profile 3 — Elf Tom R. (@tomr)**

Public clues visible on his profile:
- Hobby: **gaming**
- Life event: **new job**
- Achievement: **state champs 2011**
- Routine: **movie marathons, favourite coffee shop**

![Game 2 — Elf Tom R. public profile showing state championship year and personal details](images/figure5.png)

---

**Completed notebook — results:**

| Profile | Clues Used | Password Guessed |
|---|---|---|
| Elf Jake T. | Car nickname (Bessie) + graduation year (2015) | `Bessie2015` |
| Elf Priya K. | Pet name (Milo) + anniversary year (2019) | `Milo2019` |
| Elf Tom R. | His own name + state championship year (2011) | `Tom2011` |

Every single password came directly from information the elves had posted publicly. The attacker needed no tools — just a profile and a pattern.

![Game 2 — Stalker's Notebook completed with all three passwords guessed from public posts](images/figure6.png)

**Flag: THM{Y0ur_P0st5_4r3_Clu35}**

---

### 5) Game 3 — The Spare Key (Credential stuffing + MFA)

A breach at PizzaGo leaked Elf Sam's credentials: `sam.rivera@example.com` / `Sunshine2015`. I ran credential stuffing across four services to demonstrate exactly how reuse turns one breach into many.

| Site | Result | Reason |
|---|---|---|
| MailBox | Broken into | Same password reused |
| Snapgram | Broken into | Same password reused |
| NorthBank | Survived | Different password in use |
| ShopMart | Survived | Different password in use |

CloudDrive used the same password — but sent a **6-digit OTP** to Elf Sam's phone. MFA stopped the attempt completely, even though the password was correct. The attacker had the credential and still couldn't get in.

After setting up **PassVault** and rotating all reused passwords to unique randomly generated strings, retrying the original leaked credentials broke into **0 sites**.

![Game 3 — The Spare Key: credential stuffing stopped by MFA, PassVault setup, flag captured](images/figure7.png)

**Flag: THM{MFA_St0ps_Br34ch3s}**

---

## Root Cause (How the SleighTrack breach happened)

The SleighTrack compromise came down to three compounding failures:

- The elves used **short, predictable passwords** built from personal information that was publicly visible
- They **reused those passwords** across multiple services — one breach opened every door
- **No account had MFA enabled** — a stolen password was all an attacker needed to get in and stay in

No advanced technique was required. The attacker worked through a standard checklist and the elves' own habits did the rest.

---

## Challenges I Faced

- **Separating instinct from analysis in Game 1:** some passwords look complex at a glance (`P@ssword`, `Adm1n2020`) but follow patterns that cracking tools are specifically built to handle. I had to slow down and apply the checklist rather than going by feel.
- **Thinking like an attacker in Game 2:** switching from defender to attacker mindset required deliberately setting aside what I knew about the elves as fictional characters and treating their posts as raw intelligence.
- **Understanding why MFA matters at the credential level:** it's easy to know MFA exists. Watching it block a correctly entered stolen password in real time made the mechanism concrete in a way that reading about it doesn't.

---

## Key Takeaways

- **Human instinct is the weakest link.** Predictable passwords are easy to remember and easy to crack — and those two things are directly connected.
- **Length is the most important factor.** Long passphrases built from random, unrelated words offer far stronger protection than short passwords dressed up with symbol swaps.
- **Attackers have a systematic playbook.** Brute force, dictionary attacks, and credential stuffing all target predictable human habits — not random ones.
- **One breach should not mean total compromise.** A password manager that generates unique passwords for every account eliminates the credential stuffing risk entirely.
- **MFA is the final safety net.** Even a correctly entered stolen password gets stopped when the second factor is not available to the attacker.
- **Context changes everything.** Public social media posts hand attackers exactly the clues they need to build targeted password guesses without any technical skill.

---

## Personal Reflection (Gen Z mindset + work-life balance)

Day 2 reinforced something I think about a lot as someone building toward a career in security. The technical side of password cracking is well understood and well documented. The harder problem is the human side. People are not careless because they do not care. They are careless because security friction is invisible until something goes wrong.

The Stalker's Notebook game made that real for me in a way that reading about OSINT and social engineering never quite does. I built a working password from two social media posts in under a minute. That is not a theoretical attack. That is Tuesday for a motivated attacker.

As a SOC analyst, understanding how attacks actually work at this level — not just what the alert says but what the attacker did to trigger it — is what separates pattern matching from genuine investigation. Day 2 gave me a sharper picture of the credential attack chain from first guess to full account access, and that picture will make me a better analyst when the next SleighTrack alert comes in.

---

## How to add screenshots in a README

1. Save your screenshots inside your repo (example folder: `images/`)
2. Use this format exactly where you want each screenshot to appear:

```
![Caption text here](images/your-file-name.png)
```

Replace each image line in this README with your actual file path:

```
images/figure1.png  →  Room banner
images/figure2.png  →  Game 1 result (20/20)
images/figure3.png  →  Elf Maya R. profile
images/figure4.png  →  Elf Priya K. profile
images/figure5.png  →  Elf Tom R. profile
images/figure6.png  →  Game 2 completed + flag
images/figure7.png  →  Game 3 completed + flag
```
