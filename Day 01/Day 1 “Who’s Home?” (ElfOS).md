# Advent of Cyber 2026 — Day 1 “Who’s Home?” (ElfOS)

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Focus:** Windows user accounts, groups, and Security Event logs (4720 / 4624)

![Advent of Cyber 2026 Day 1 Cover](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image1.png)
<p align="center">
  <em>Advent of Cyber 2026 – Day 1, “Who’s Home?” challenge overview</em>
</p>

---

## Challenge Overview (What I was investigating)

Wareville is supposed to be quiet—everyone is gone—but my SOC view still showed signs that the Wareville Workstation wasn’t actually idle. That’s the moment I stopped treating this like a normal “answer the questions” exercise and started treating it like a mini incident.

In this room, **McSkidy** has to figure out who’s active by assessing **user accounts**, then **disable the account that shouldn’t be there**.

From a SOC analyst / incident responder perspective, this room felt very realistic because it forces the same workflow we use in real investigations:

- identify what exists (accounts + privileges),
- build a timeline (Event IDs),
- validate with context (Notice Board / Mail),
- then contain the threat safely (disable, don’t delete).

---

## My mindset + curiosity going in

I’d describe my knowledge at this stage as **growing and confident on fundamentals**, but still building experience on how to correlate everything cleanly. I understand the “what” behind OS accounts and Event Viewer, but I still enjoy the challenge of connecting:

**who created something → what privileges they had → what activity happened later → whether it makes sense.**

What kept me curious is that the room doesn’t just ask “find the flag.” It asks me to act like a detective: *Which account looks suspicious, and why?* Off-hours activity is often where attackers hide, but defenders also schedule legitimate tasks—so I had to be careful and not jump to conclusions too early.

---

## Core concepts reinforced (OS + accounts)

One of the biggest concepts I reinforced here is that the **operating system sits between the user and the hardware**. It’s the intermediary that:

- keeps track of who is allowed to use the machine,
- checks identity at login,
- and controls what access each user can have.

That means that if an unwanted “guest” is present, the evidence often shows up in account-related artifacts:

- Local accounts inventory (**Local Users and Groups**)
- Privilege boundaries (**Users vs Administrators group membership**)
- Audit trail (**Event Viewer → Security log**)

I also liked how the room made privileges feel concrete:

- **Standard users** can use apps and manage their own files but can’t change system setup.
- **Administrators** are the “master key” accounts—install software, change settings, and create/disable accounts.
- **Built-in accounts** like **Administrator** and **Guest** are usually unused or disabled—so if they’re suddenly active, that’s a big signal.

---

## Tools I used (and what SOC purpose they served)

### Local Users and Groups

This tool helped me answer: **“Who exists on this machine, and who has admin privileges?”**  

It’s basically my account inventory + privilege check.

### Event Viewer (Security log)

This helped me answer: **“What happened, and when?”**  

Filtering by specific Event IDs let me focus on evidence instead of noise.

In this room, two Event IDs mattered most:

- **4720** — a user account was created
- **4624** — a user successfully logged in

---

## Step-by-step investigation (Day 1)

![ElfOS desktop tools](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image2.png)
![ElfOS desktop tools](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image3.png)

<p align="center">
  <em>ElfOS workstation desktop showing the available investigation tools</em>
</p>



### 1) Who has access? (Local Users and Groups)

I started with **Local Users and Groups** because I needed a baseline: *What accounts are on this workstation right now?*  

Even though Wareville was “empty,” the accounts still existed. The question became: *Which one(s) should not be there, or which one(s) have suspicious privilege levels?*

What I found:

- The machine had multiple accounts listed.
- The **Administrators group** contained accounts that should be tightly controlled.


---

### 2) Who are the admins? (Group membership)

Next, I checked the **Administrators** group specifically. This is where SOC thinking gets serious, because admin access is the difference between “someone logged in” and “someone can change the system.”

Once I saw which accounts were in that group, I knew I had to treat them as higher-risk.

---

![Account creation events — Event ID 4720](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image4.png)
<p align="center">
  <em>Security Event ID 4720 showing newly created user accounts and their creators</em>
</p>


### 3) Who is new? (Event ID 4720 — account creation)

Then I moved to **Event Viewer → Security log** and filtered for **Event ID 4720** (account creation). This step felt like building the timeline backbone of the investigation.

The room’s log evidence showed account creation events and—more importantly—**who created them**.

**Account creation findings (boxed timeline):**

> **Event 4720 — New Account Creations**
>
> | Date & Time (room format) | Created by | New account |
> |---|---|---|
> | 30/11/2026 10:05:22 | vihari | buzz |
> | 29/11/2026 23:47:36 | Administrator | betti_user |
> | 18/11/2026 11:20:14 | vihari | holly |

This is where the “investigation” feeling really clicked for me:  
Seeing the **built-in Administrator** account creating **betti_user** immediately raised a red flag. In a SOC mindset, built-in emergency accounts are supposed to be high-trust but low-frequency. If they’re being used normally, the incident severity increases.



---

![Suspicious remote logon — Event ID 4624](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image5.png)
<p align="center">
  <em>Security Event ID 4624 highlighting betti_user's suspicious remote logon activity</em>
</p>


### 4) Who was active last night? (Event ID 4624 — logons)

After identifying who was new, I needed to confirm behavior. So I filtered **Event Viewer** again, this time for **Event ID 4624** (successful logon).

The room also gives a key context window:

- Wareville emptied at **18:00 on 30 Nov**
- McSkidy logged in at **08:00 on 1 Dec**

So logons inside that window are the ones I should treat as suspicious first.

**Suspicious logons (boxed timeline):**

> **Event 4624 — Logons within the “office empty” window**
>
> | Date & Time | Account | Logon Type | Meaning |
> |---|---|---|---|
> | 01/12/2026 02:00:03 | svc_backup | 5 (Service) | matches nightly backup behavior |
> | 01/12/2026 03:12:47 | betti_user | 10 (Remote) | remote access while office empty |
> | 01/12/2026 08:00:12 | McSkidy_Admin | 2 (Local) | expected login |

At first, I reminded myself that off-hours doesn’t automatically mean malicious—scheduled systems and monitoring can create legitimate logons. The room even supports that with the backup explanation.

But **betti_user logging in remotely at 03:12** didn’t have an immediate “safe explanation,” and when combined with the earlier admin account creation, it became the strongest suspect.


---

![Notice Board and Mail context](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image6.png)
![Notice Board and Mail context](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image7.png)
![Notice Board and Mail context](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image8.png)

<p align="center">
  <em>Notice Board and email evidence used to validate account activity and investigate potential phishing</em>
</p>

### 5) Check the alibis (Notice Board + Mail)

This is where I correlated evidence with context.

From the **Notice Board** and **Mail**, I gathered:

- **buzz** is a new intern
- **backups run nightly at 2am**
- the built-in **Administrator** account is meant for emergencies only
- **Holly** is away until **2 January**
- there are holiday-related remote monitoring explanations

That helped me clear some activity as legitimate. The key issue remained **betti_user**, because it had:

- been created by the **built-in Administrator**
- been added to **Administrators** (full control)
- logged in remotely at a time the office was empty
- and had no clean explanation from the room’s context

In SOC terms, this is exactly what “correlation” means: one piece alone can look harmless, but multiple pieces together create a consistent suspicious story.


---

![Account disabled and challenge flag](https://github.com/Kazi-Nazmus-Shakib/Advent-of-Cyber-2026/blob/main/Day%2001/Day01image9.png)
<p align="center">
  <em>betti_user successfully disabled as part of incident containment, revealing the challenge flag</em>
</p>

### 6) Containment: disable the imposter account

Finally, I moved to containment. In incident response, containment is not about deleting evidence—it’s about stopping the threat while preserving what you need for further analysis.

So I went back to **Local Users and Groups**, opened the suspicious account (**betti_user**), and disabled it using **Account is disabled**.

That is what led to the flag.



**Flag:** `THM{b3tt1_d4ngs_l0ck3d_0ut}`

---

## Root cause (phishing context)

The room also ties the incident to a mailbox message about a “paid holiday” offer. From a SOC/IR lens, this is likely related to credential compromise or phishing leading to elevated access.

The phishing indicators included:

- mismatched sender/reply-to domains
- “too good to be true” offer with an urgent deadline
- instruction to keep it secret
- link asking the user to confirm details with their work login (credential harvesting behavior)

One thing I paid attention to: I checked whether the email timeline matched the moment admin-level access was already present. The timestamps suggest the attacker likely already had the required access by the time the email arrived, so the email likely aligns with the broader story rather than being the immediate first timestamp of account creation in the log timeline.

---

## Challenges I faced

- **Avoiding false positives**: Off-hours logons can be legitimate (service tasks, monitoring). I had to use the Notice Board context to filter what mattered.
- **Building a coherent timeline**: The room’s date format required careful attention so I didn’t misread the window.
- **Connecting privilege to behavior**: The “admin created a new admin” relationship was the strongest evidence, and I had to treat it as more than coincidence.

---

## Key Takeaways (SOC analyst style)

- Always review accounts, group membership, and account creation events together.
- Who created the account matters as much as which account was created.
- Use Event IDs:
  - **4720** for account creation evidence
  - **4624** for successful logon evidence
- Validate off-hours activity with context (scheduled tasks / monitoring).
- Disable suspicious accounts for containment while preserving evidence.

---

## Personal reflection (ElfOS vibe + Gen Z mindset)

I really enjoyed the ElfOS storytelling approach—it made the technical investigation feel less like a robotic checklist and more like actual detective work. The characters (including **Steve the Snowman**) made me stay engaged, and I liked how the room still stayed professional in its structure.

Also, the theme around **Holly prioritizing her holiday / work-life balance** felt relevant. In a SOC career, mental health and sustainability aren’t optional—they directly affect performance. I’m Gen Z too, and I genuinely believe the best analysts are the ones who stay curious, but also know when to step back so they don’t burn out.

---

## Screenshot placement recap (by PDF page)

- **Page 1:** (cover/banner/overview) — if you want it at the top
- **Page 2:** ElfOS desktop tools — insert before `### 1) Who has access?`
- **Page 3:** suspicious remote logon (4624 / betti_user) — insert before `### 4) Who was active last night?`
- **Page 4:** Notice Board context — insert before `### 5) Check the alibis`
- **Page 6:** account disabled + flag — insert before `### 6) Containment`


