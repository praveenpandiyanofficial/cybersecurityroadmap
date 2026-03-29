# 120-Day Day-Wise Syllabus

## Cybersecurity & Ethical Hacking (For Instructors & Students)

**Audience:** Beginners (foundation + practical labs).  
**Format:** **120 teaching days** — one primary topic per day with **two real-world references** for class discussion.  
**Pace:** If your program runs 3 days/week, treat each “day” as one session; total calendar length stretches accordingly.  
**Ethics:** Teach attacks only inside **owned or authorized** lab systems. Unauthorized access is illegal.

### How to use this document
- **Instructors:** Follow days in order; each entry has outcomes, teaching notes, and **two** incident/pattern examples.
- **Students:** Keep a lab journal; never test outside scope.

### Note on “real-life” examples
Summaries are based on **widely reported** incidents and recurring patterns. Details may evolve as investigations continue—cite primary sources for research papers.

---

## Calendar overview (120 days)

| Block | Days | Focus |
|------|------|--------|
| A | 1–28 | Ethics, OS, networking models, TCP/UDP, ports |
| B | 29–56 | IPv4/IPv6, DNS/DHCP, CIA/risk, malware, Linux depth |
| C | 57–84 | Web stack, Nmap, Wireshark, Burp, discovery |
| D | 85–112 | OWASP, SQLi, XSS, auth, IDOR, uploads, passwords, DoS |
| E | 113–119 | Cloud, Python, SOC/SIEM, AI policy, capstone prep |
| F | 120 | Final VAPT project & reporting |
---

## Day 1 — Week 1

**Daily theme:** Cyber roles, threat landscape, and professional ethics

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Cyber roles, threat landscape, and professional ethics
- **Week pedagogy:** Establish **trust and boundaries** first. Assign VM networking diagrams. Discuss real prosecutions for unauthorized access—not to scare, but to set norms.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 1; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 2 — Week 1

**Daily theme:** Lawful testing: authorization, contracts, and bug bounty vs crime

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Lawful testing: authorization, contracts, and bug bounty vs crime
- **Week pedagogy:** Establish **trust and boundaries** first. Assign VM networking diagrams. Discuss real prosecutions for unauthorized access—not to scare, but to set norms.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 1; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 3 — Week 1

**Daily theme:** Computer architecture: CPU, memory, storage, I/O (security lens)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Computer architecture: CPU, memory, storage, I/O (security lens)
- **Week pedagogy:** Establish **trust and boundaries** first. Assign VM networking diagrams. Discuss real prosecutions for unauthorized access—not to scare, but to set norms.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 1; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 4 — Week 1

**Daily theme:** Virtualization: hypervisors, snapshots, networking modes (NAT/host-only)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Virtualization: hypervisors, snapshots, networking modes (NAT/host-only)
- **Week pedagogy:** Establish **trust and boundaries** first. Assign VM networking diagrams. Discuss real prosecutions for unauthorized access—not to scare, but to set norms.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 1; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 5 — Week 1

**Daily theme:** Install Kali Linux (or Debian lab) and verify updates

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Install Kali Linux (or Debian lab) and verify updates
- **Week pedagogy:** Establish **trust and boundaries** first. Assign VM networking diagrams. Discuss real prosecutions for unauthorized access—not to scare, but to set norms.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 1; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 6 — Week 1

**Daily theme:** Windows administration basics for security analysts

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Windows administration basics for security analysts
- **Week pedagogy:** Establish **trust and boundaries** first. Assign VM networking diagrams. Discuss real prosecutions for unauthorized access—not to scare, but to set norms.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 1; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 7 — Week 1

**Daily theme:** Linux shell: pwd, ls, cd, paths — first lab checklist

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Linux shell: pwd, ls, cd, paths — first lab checklist
- **Week pedagogy:** Establish **trust and boundaries** first. Assign VM networking diagrams. Discuss real prosecutions for unauthorized access—not to scare, but to set norms.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 1; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 8 — Week 2

**Daily theme:** Firmware/UEFI risks and secure boot concepts

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Firmware/UEFI risks and secure boot concepts
- **Week pedagogy:** Bridge hardware concepts to **attack surface**: firmware updates, driver supply chain. Have students diagram data flow from keyboard to NIC.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 2; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 9 — Week 2

**Daily theme:** Processes, services, scheduled tasks — persistence preview

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Processes, services, scheduled tasks — persistence preview
- **Week pedagogy:** Bridge hardware concepts to **attack surface**: firmware updates, driver supply chain. Have students diagram data flow from keyboard to NIC.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 2; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 10 — Week 2

**Daily theme:** File systems: NTFS ACLs vs Linux permissions (preview)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** File systems: NTFS ACLs vs Linux permissions (preview)
- **Week pedagogy:** Bridge hardware concepts to **attack surface**: firmware updates, driver supply chain. Have students diagram data flow from keyboard to NIC.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 2; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 11 — Week 2

**Daily theme:** What is a packet? Frames vs packets vs segments

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** What is a packet? Frames vs packets vs segments
- **Week pedagogy:** Bridge hardware concepts to **attack surface**: firmware updates, driver supply chain. Have students diagram data flow from keyboard to NIC.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 2; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 12 — Week 2

**Daily theme:** LAN / WAN / MAN and where trust breaks down

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** LAN / WAN / MAN and where trust breaks down
- **Week pedagogy:** Bridge hardware concepts to **attack surface**: firmware updates, driver supply chain. Have students diagram data flow from keyboard to NIC.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 2; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 13 — Week 2

**Daily theme:** OSI model — map a DNS query through layers

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** OSI model — map a DNS query through layers
- **Week pedagogy:** Bridge hardware concepts to **attack surface**: firmware updates, driver supply chain. Have students diagram data flow from keyboard to NIC.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 2; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 14 — Week 2

**Daily theme:** TCP/IP stack and encapsulation — draw the PDU story

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** TCP/IP stack and encapsulation — draw the PDU story
- **Week pedagogy:** Bridge hardware concepts to **attack surface**: firmware updates, driver supply chain. Have students diagram data flow from keyboard to NIC.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 2; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 15 — Week 3

**Daily theme:** TCP vs UDP — when reliability matters

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** TCP vs UDP — when reliability matters
- **Week pedagogy:** Subnetting needs repetition: alternate **binary** and **calculator** checks until consistent. Tie each subnet to a **security zone** (users vs servers vs management).
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 3; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 16 — Week 3

**Daily theme:** Three-way handshake and SYN flood concept (defense: SYN cookies)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Three-way handshake and SYN flood concept (defense: SYN cookies)
- **Week pedagogy:** Subnetting needs repetition: alternate **binary** and **calculator** checks until consistent. Tie each subnet to a **security zone** (users vs servers vs management).
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 3; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 17 — Week 3

**Daily theme:** Well-known ports vs ephemeral ports — forensics angle

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Well-known ports vs ephemeral ports — forensics angle
- **Week pedagogy:** Subnetting needs repetition: alternate **binary** and **calculator** checks until consistent. Tie each subnet to a **security zone** (users vs servers vs management).
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 3; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 18 — Week 3

**Daily theme:** netstat / ss — map listeners to processes

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** netstat / ss — map listeners to processes
- **Week pedagogy:** Subnetting needs repetition: alternate **binary** and **calculator** checks until consistent. Tie each subnet to a **security zone** (users vs servers vs management).
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 3; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 19 — Week 3

**Daily theme:** IPv4 addressing and CIDR notation

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** IPv4 addressing and CIDR notation
- **Week pedagogy:** Subnetting needs repetition: alternate **binary** and **calculator** checks until consistent. Tie each subnet to a **security zone** (users vs servers vs management).
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 3; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 20 — Week 3

**Daily theme:** Subnetting I: host math with binary (show your work)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Subnetting I: host math with binary (show your work)
- **Week pedagogy:** Subnetting needs repetition: alternate **binary** and **calculator** checks until consistent. Tie each subnet to a **security zone** (users vs servers vs management).
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 3; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 21 — Week 3

**Daily theme:** Subnetting II: VLSM and allocation discipline

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Subnetting II: VLSM and allocation discipline
- **Week pedagogy:** Subnetting needs repetition: alternate **binary** and **calculator** checks until consistent. Tie each subnet to a **security zone** (users vs servers vs management).
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 3; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 22 — Week 4

**Daily theme:** IPv6 addressing essentials (no “security by obscurity”)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** IPv6 addressing essentials (no “security by obscurity”)
- **Week pedagogy:** After IP services, run a **capture-the-flag style** troubleshooting: wrong gateway, DNS failure—debug with tools.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 4; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 23 — Week 4

**Daily theme:** NAT and carrier-grade NAT — implications for logging

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** NAT and carrier-grade NAT — implications for logging
- **Week pedagogy:** After IP services, run a **capture-the-flag style** troubleshooting: wrong gateway, DNS failure—debug with tools.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 4; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 24 — Week 4

**Daily theme:** DNS: recursion, records, cache poisoning awareness

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** DNS: recursion, records, cache poisoning awareness
- **Week pedagogy:** After IP services, run a **capture-the-flag style** troubleshooting: wrong gateway, DNS failure—debug with tools.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 4; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 25 — Week 4

**Daily theme:** DHCP basics — rogue DHCP risk in LAN labs

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** DHCP basics — rogue DHCP risk in LAN labs
- **Week pedagogy:** After IP services, run a **capture-the-flag style** troubleshooting: wrong gateway, DNS failure—debug with tools.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 4; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 26 — Week 4

**Daily theme:** ARP and neighbor discovery — why local trust matters

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** ARP and neighbor discovery — why local trust matters
- **Week pedagogy:** After IP services, run a **capture-the-flag style** troubleshooting: wrong gateway, DNS failure—debug with tools.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 4; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 27 — Week 4

**Daily theme:** Routing overview — default gateway and path asymmetry

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Routing overview — default gateway and path asymmetry
- **Week pedagogy:** After IP services, run a **capture-the-flag style** troubleshooting: wrong gateway, DNS failure—debug with tools.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 4; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 28 — Week 4

**Daily theme:** Networking block review + troubleshooting challenge

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Networking block review + troubleshooting challenge
- **Week pedagogy:** After IP services, run a **capture-the-flag style** troubleshooting: wrong gateway, DNS failure—debug with tools.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 4; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 29 — Week 5

**Daily theme:** CIA triad — trade-offs in real systems

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** CIA triad — trade-offs in real systems
- **Week pedagogy:** Translate **CIA** into workplace stories: email confidentiality, database integrity, payroll availability. Introduce **risk register** as homework template.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 5; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 30 — Week 5

**Daily theme:** Threat vs vulnerability vs risk — qualitative assessment

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Threat vs vulnerability vs risk — qualitative assessment
- **Week pedagogy:** Translate **CIA** into workplace stories: email confidentiality, database integrity, payroll availability. Introduce **risk register** as homework template.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 5; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 31 — Week 5

**Daily theme:** Controls: preventive, detective, corrective; defense in depth

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Controls: preventive, detective, corrective; defense in depth
- **Week pedagogy:** Translate **CIA** into workplace stories: email confidentiality, database integrity, payroll availability. Introduce **risk register** as homework template.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 5; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 32 — Week 5

**Daily theme:** Frameworks intro (NIST CSF / ISO 27001 literacy only)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Frameworks intro (NIST CSF / ISO 27001 literacy only)
- **Week pedagogy:** Translate **CIA** into workplace stories: email confidentiality, database integrity, payroll availability. Introduce **risk register** as homework template.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 5; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 33 — Week 5

**Daily theme:** Threat intelligence sources — responsible consumption

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Threat intelligence sources — responsible consumption
- **Week pedagogy:** Translate **CIA** into workplace stories: email confidentiality, database integrity, payroll availability. Introduce **risk register** as homework template.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 5; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 34 — Week 5

**Daily theme:** Malware taxonomy: virus, worm, trojan, ransomware, rootkit

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Malware taxonomy: virus, worm, trojan, ransomware, rootkit
- **Week pedagogy:** Translate **CIA** into workplace stories: email confidentiality, database integrity, payroll availability. Introduce **risk register** as homework template.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 5; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 35 — Week 5

**Daily theme:** Antivirus vs EDR — telemetry and hunting

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Antivirus vs EDR — telemetry and hunting
- **Week pedagogy:** Translate **CIA** into workplace stories: email confidentiality, database integrity, payroll availability. Introduce **risk register** as homework template.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 5; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 36 — Week 6

**Daily theme:** Host firewalls — Windows Defender Firewall / nftables/ufw concepts

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Host firewalls — Windows Defender Firewall / nftables/ufw concepts
- **Week pedagogy:** Linux week is muscle memory: short daily drills (10 minutes) beat long cram sessions. Highlight **SUID** only after students understand normal permissions.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 6; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**NotPetya (2017):** Destructive malware with ransomware disguise. *Lesson:* supply-chain trust, immutable backups, vendor risk.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 37 — Week 6

**Daily theme:** Linux permissions: chmod, chown, umask, ACLs peek

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Linux permissions: chmod, chown, umask, ACLs peek
- **Week pedagogy:** Linux week is muscle memory: short daily drills (10 minutes) beat long cram sessions. Highlight **SUID** only after students understand normal permissions.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 6; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**WannaCry (2017):** Ransomware spread using **EternalBlue** (SMB). *Lesson:* patching cadence, segmentation, offline backups.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 38 — Week 6

**Daily theme:** Processes: ps, top, systemd units — map services to binaries

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Processes: ps, top, systemd units — map services to binaries
- **Week pedagogy:** Linux week is muscle memory: short daily drills (10 minutes) beat long cram sessions. Highlight **SUID** only after students understand normal permissions.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 6; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Colonial Pipeline (2021):** Ransomware impacting OT-relevant business systems. *Lesson:* IR playbooks, separating IT/OT, crisis communications.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 39 — Week 6

**Daily theme:** Bash productivity: pipes, grep, find (safe patterns)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Bash productivity: pipes, grep, find (safe patterns)
- **Week pedagogy:** Linux week is muscle memory: short daily drills (10 minutes) beat long cram sessions. Highlight **SUID** only after students understand normal permissions.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 6; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**NotPetya (2017):** Destructive malware with ransomware disguise. *Lesson:* supply-chain trust, immutable backups, vendor risk.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 40 — Week 6

**Daily theme:** SSH: keys, known_hosts, tunneling (authorized use only)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** SSH: keys, known_hosts, tunneling (authorized use only)
- **Week pedagogy:** Linux week is muscle memory: short daily drills (10 minutes) beat long cram sessions. Highlight **SUID** only after students understand normal permissions.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 6; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**WannaCry (2017):** Ransomware spread using **EternalBlue** (SMB). *Lesson:* patching cadence, segmentation, offline backups.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 41 — Week 6

**Daily theme:** Cron/at timers — attacker persistence parallels

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Cron/at timers — attacker persistence parallels
- **Week pedagogy:** Linux week is muscle memory: short daily drills (10 minutes) beat long cram sessions. Highlight **SUID** only after students understand normal permissions.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 6; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Colonial Pipeline (2021):** Ransomware impacting OT-relevant business systems. *Lesson:* IR playbooks, separating IT/OT, crisis communications.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 42 — Week 6

**Daily theme:** Logs: journalctl, auth.log — what normal looks like

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Logs: journalctl, auth.log — what normal looks like
- **Week pedagogy:** Linux week is muscle memory: short daily drills (10 minutes) beat long cram sessions. Highlight **SUID** only after students understand normal permissions.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 6; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**NotPetya (2017):** Destructive malware with ransomware disguise. *Lesson:* supply-chain trust, immutable backups, vendor risk.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 43 — Week 7

**Daily theme:** HTTP: methods, status codes, headers — cache and auth headers

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** HTTP: methods, status codes, headers — cache and auth headers
- **Week pedagogy:** Web week: emphasize **server-side trust**. Use DevTools to show how client-side validation can be bypassed ethically in lab.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 7; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 44 — Week 7

**Daily theme:** HTTPS/TLS: certificates, chain of trust, HSTS idea

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** HTTPS/TLS: certificates, chain of trust, HSTS idea
- **Week pedagogy:** Web week: emphasize **server-side trust**. Use DevTools to show how client-side validation can be bypassed ethically in lab.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 7; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 45 — Week 7

**Daily theme:** Cookies: session IDs, flags (HttpOnly, Secure, SameSite)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Cookies: session IDs, flags (HttpOnly, Secure, SameSite)
- **Week pedagogy:** Web week: emphasize **server-side trust**. Use DevTools to show how client-side validation can be bypassed ethically in lab.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 7; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 46 — Week 7

**Daily theme:** Sessions: fixation, rotation on login, logout behavior

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Sessions: fixation, rotation on login, logout behavior
- **Week pedagogy:** Web week: emphasize **server-side trust**. Use DevTools to show how client-side validation can be bypassed ethically in lab.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 7; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 47 — Week 7

**Daily theme:** HTML forms — server-side validation is mandatory

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** HTML forms — server-side validation is mandatory
- **Week pedagogy:** Web week: emphasize **server-side trust**. Use DevTools to show how client-side validation can be bypassed ethically in lab.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 7; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 48 — Week 7

**Daily theme:** JavaScript & same-origin policy — why XSS hurts

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** JavaScript & same-origin policy — why XSS hurts
- **Week pedagogy:** Web week: emphasize **server-side trust**. Use DevTools to show how client-side validation can be bypassed ethically in lab.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 7; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 49 — Week 7

**Daily theme:** Browser DevTools: Network, Application, Console tour

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Browser DevTools: Network, Application, Console tour
- **Week pedagogy:** Web week: emphasize **server-side trust**. Use DevTools to show how client-side validation can be bypassed ethically in lab.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 7; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 50 — Week 8

**Daily theme:** Nmap: host discovery — ping sweep ethics

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Nmap: host discovery — ping sweep ethics
- **Week pedagogy:** Scanning/pcap week: **contract** with students—no internet-wide scanning; lab IPs only. Discuss responsible disclosure if they ever find something accidental.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 8; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 51 — Week 8

**Daily theme:** Nmap: port scanning — timing and scope documents

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Nmap: port scanning — timing and scope documents
- **Week pedagogy:** Scanning/pcap week: **contract** with students—no internet-wide scanning; lab IPs only. Discuss responsible disclosure if they ever find something accidental.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 8; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 52 — Week 8

**Daily theme:** Nmap: version detection — banner noise vs value

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Nmap: version detection — banner noise vs value
- **Week pedagogy:** Scanning/pcap week: **contract** with students—no internet-wide scanning; lab IPs only. Discuss responsible disclosure if they ever find something accidental.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 8; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 53 — Week 8

**Daily theme:** Wireshark: capture hygiene — select the right interface

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Wireshark: capture hygiene — select the right interface
- **Week pedagogy:** Scanning/pcap week: **contract** with students—no internet-wide scanning; lab IPs only. Discuss responsible disclosure if they ever find something accidental.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 8; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 54 — Week 8

**Daily theme:** Display filters vs capture filters — common mistakes

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Display filters vs capture filters — common mistakes
- **Week pedagogy:** Scanning/pcap week: **contract** with students—no internet-wide scanning; lab IPs only. Discuss responsible disclosure if they ever find something accidental.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 8; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 55 — Week 8

**Daily theme:** Following streams — TLS visibility limits

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Following streams — TLS visibility limits
- **Week pedagogy:** Scanning/pcap week: **contract** with students—no internet-wide scanning; lab IPs only. Discuss responsible disclosure if they ever find something accidental.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 8; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 56 — Week 8

**Daily theme:** Lab debrief: document findings like an engagement notebook

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Lab debrief: document findings like an engagement notebook
- **Week pedagogy:** Scanning/pcap week: **contract** with students—no internet-wide scanning; lab IPs only. Discuss responsible disclosure if they ever find something accidental.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 8; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 57 — Week 9

**Daily theme:** Burp Suite: proxy model and installing the CA responsibly

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Burp Suite: proxy model and installing the CA responsibly
- **Week pedagogy:** Burp week: install CA in a **dedicated browser profile**. Teach **scope** as a literal document they must read before testing.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 9; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 58 — Week 9

**Daily theme:** Intercept: modifying requests safely in-scope

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Intercept: modifying requests safely in-scope
- **Week pedagogy:** Burp week: install CA in a **dedicated browser profile**. Teach **scope** as a literal document they must read before testing.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 9; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 59 — Week 9

**Daily theme:** Repeater: manual testing discipline

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Repeater: manual testing discipline
- **Week pedagogy:** Burp week: install CA in a **dedicated browser profile**. Teach **scope** as a literal document they must read before testing.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 9; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 60 — Week 9

**Daily theme:** Intruder: rate limits and avoiding accidental DoS

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Intruder: rate limits and avoiding accidental DoS
- **Week pedagogy:** Burp week: install CA in a **dedicated browser profile**. Teach **scope** as a literal document they must read before testing.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 9; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 61 — Week 9

**Daily theme:** Gobuster/FFuf: directory discovery and false positives

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Gobuster/FFuf: directory discovery and false positives
- **Week pedagogy:** Burp week: install CA in a **dedicated browser profile**. Teach **scope** as a literal document they must read before testing.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 9; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 62 — Week 9

**Daily theme:** Wordlists: choosing size vs precision

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Wordlists: choosing size vs precision
- **Week pedagogy:** Burp week: install CA in a **dedicated browser profile**. Teach **scope** as a literal document they must read before testing.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 9; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 63 — Week 9

**Daily theme:** Rules of engagement: writing scope before clicking send

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Rules of engagement: writing scope before clicking send
- **Week pedagogy:** Burp week: install CA in a **dedicated browser profile**. Teach **scope** as a literal document they must read before testing.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 9; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 64 — Week 10

**Daily theme:** OWASP Top 10 walkthrough — map to your DVWA labs

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** OWASP Top 10 walkthrough — map to your DVWA labs
- **Week pedagogy:** Injection week: keep **DVWA** at lowest levels until reasoning is solid. Contrast **developer fix** (parameterized queries) with **ops fix** (WAF) — both needed.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 10; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 65 — Week 10

**Daily theme:** Injection theory: data vs code boundaries

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Injection theory: data vs code boundaries
- **Week pedagogy:** Injection week: keep **DVWA** at lowest levels until reasoning is solid. Contrast **developer fix** (parameterized queries) with **ops fix** (WAF) — both needed.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 10; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 66 — Week 10

**Daily theme:** SQLi: error-based and union concepts (lab only)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** SQLi: error-based and union concepts (lab only)
- **Week pedagogy:** Injection week: keep **DVWA** at lowest levels until reasoning is solid. Contrast **developer fix** (parameterized queries) with **ops fix** (WAF) — both needed.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 10; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 67 — Week 10

**Daily theme:** DVWA SQLi: manual exploitation with instructor

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** DVWA SQLi: manual exploitation with instructor
- **Week pedagogy:** Injection week: keep **DVWA** at lowest levels until reasoning is solid. Contrast **developer fix** (parameterized queries) with **ops fix** (WAF) — both needed.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 10; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 68 — Week 10

**Daily theme:** Automated SQL tools — legal/ethical guardrails

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Automated SQL tools — legal/ethical guardrails
- **Week pedagogy:** Injection week: keep **DVWA** at lowest levels until reasoning is solid. Contrast **developer fix** (parameterized queries) with **ops fix** (WAF) — both needed.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 10; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 69 — Week 10

**Daily theme:** XSS: reflected vs stored vs DOM (overview)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** XSS: reflected vs stored vs DOM (overview)
- **Week pedagogy:** Injection week: keep **DVWA** at lowest levels until reasoning is solid. Contrast **developer fix** (parameterized queries) with **ops fix** (WAF) — both needed.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 10; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 70 — Week 10

**Daily theme:** DVWA XSS: exercises at lowest safe levels first

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** DVWA XSS: exercises at lowest safe levels first
- **Week pedagogy:** Injection week: keep **DVWA** at lowest levels until reasoning is solid. Contrast **developer fix** (parameterized queries) with **ops fix** (WAF) — both needed.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 10; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 71 — Week 11

**Daily theme:** CSP and output encoding — defense against XSS

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** CSP and output encoding — defense against XSS
- **Week pedagogy:** Advanced web: IDOR stories often become **privacy** incidents—connect to regulations at high level only.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 11; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 72 — Week 11

**Daily theme:** Authentication flaws: weak MFA, predictable tokens

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Authentication flaws: weak MFA, predictable tokens
- **Week pedagogy:** Advanced web: IDOR stories often become **privacy** incidents—connect to regulations at high level only.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 11; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 73 — Week 11

**Daily theme:** Session attacks: hijacking vs fixation

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Session attacks: hijacking vs fixation
- **Week pedagogy:** Advanced web: IDOR stories often become **privacy** incidents—connect to regulations at high level only.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 11; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 74 — Week 11

**Daily theme:** CSRF — tokens and SameSite (overview)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** CSRF — tokens and SameSite (overview)
- **Week pedagogy:** Advanced web: IDOR stories often become **privacy** incidents—connect to regulations at high level only.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 11; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 75 — Week 11

**Daily theme:** IDOR: horizontal vs vertical access issues

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** IDOR: horizontal vs vertical access issues
- **Week pedagogy:** Advanced web: IDOR stories often become **privacy** incidents—connect to regulations at high level only.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 11; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 76 — Week 11

**Daily theme:** File upload: content vs extension — server-side validation

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** File upload: content vs extension — server-side validation
- **Week pedagogy:** Advanced web: IDOR stories often become **privacy** incidents—connect to regulations at high level only.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 11; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 77 — Week 11

**Daily theme:** Parameter tampering: hidden fields are not secrets

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Parameter tampering: hidden fields are not secrets
- **Week pedagogy:** Advanced web: IDOR stories often become **privacy** incidents—connect to regulations at high level only.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 11; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 78 — Week 12

**Daily theme:** Online brute force vs offline hash cracking

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Online brute force vs offline hash cracking
- **Week pedagogy:** Password/DoS week: discuss **user harm** from lockouts; ethical tension between security and availability.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 12; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 79 — Week 12

**Daily theme:** Hydra lab — local service only, with lockout awareness

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Hydra lab — local service only, with lockout awareness
- **Week pedagogy:** Password/DoS week: discuss **user harm** from lockouts; ethical tension between security and availability.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 12; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 80 — Week 12

**Daily theme:** Password storage: salts, pepper, Argon2/bcrypt/scrypt

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Password storage: salts, pepper, Argon2/bcrypt/scrypt
- **Week pedagogy:** Password/DoS week: discuss **user harm** from lockouts; ethical tension between security and availability.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 12; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 81 — Week 12

**Daily theme:** Offline cracking — legal datasets only (your own hashes)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Offline cracking — legal datasets only (your own hashes)
- **Week pedagogy:** Password/DoS week: discuss **user harm** from lockouts; ethical tension between security and availability.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 12; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 82 — Week 12

**Daily theme:** DoS categories: volumetric, protocol, application

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** DoS categories: volumetric, protocol, application
- **Week pedagogy:** Password/DoS week: discuss **user harm** from lockouts; ethical tension between security and availability.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 12; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 83 — Week 12

**Daily theme:** DDoS case patterns and CDN/scrubbing concepts

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** DDoS case patterns and CDN/scrubbing concepts
- **Week pedagogy:** Password/DoS week: discuss **user harm** from lockouts; ethical tension between security and availability.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 12; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 84 — Week 12

**Daily theme:** Mitigations: rate limits, CAPTCHA trade-offs, architecture

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Mitigations: rate limits, CAPTCHA trade-offs, architecture
- **Week pedagogy:** Password/DoS week: discuss **user harm** from lockouts; ethical tension between security and availability.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 12; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 85 — Week 13

**Daily theme:** IaaS / PaaS / SaaS — who patches what?

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** IaaS / PaaS / SaaS — who patches what?
- **Week pedagogy:** Cloud week: **shared responsibility** poster on the wall—students should explain it without slides.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 13; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 86 — Week 13

**Daily theme:** IAM keys and roles — least privilege on day one

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** IAM keys and roles — least privilege on day one
- **Week pedagogy:** Cloud week: **shared responsibility** poster on the wall—students should explain it without slides.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 13; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 87 — Week 13

**Daily theme:** Public buckets/blobs — recurring misconfiguration pattern

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Public buckets/blobs — recurring misconfiguration pattern
- **Week pedagogy:** Cloud week: **shared responsibility** poster on the wall—students should explain it without slides.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 13; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 88 — Week 13

**Daily theme:** EC2 / Azure VM — security groups / NSGs in plain language

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** EC2 / Azure VM — security groups / NSGs in plain language
- **Week pedagogy:** Cloud week: **shared responsibility** poster on the wall—students should explain it without slides.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 13; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 89 — Week 13

**Daily theme:** Metadata endpoints — SSRF awareness (conceptual)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Metadata endpoints — SSRF awareness (conceptual)
- **Week pedagogy:** Cloud week: **shared responsibility** poster on the wall—students should explain it without slides.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 13; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 90 — Week 13

**Daily theme:** Cloud logging: CloudTrail / equivalent — detection opportunity

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Cloud logging: CloudTrail / equivalent — detection opportunity
- **Week pedagogy:** Cloud week: **shared responsibility** poster on the wall—students should explain it without slides.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 13; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Memcached amplification (2018):** Huge volumetric attacks. *Lesson:* service hardening, provider scrubbing.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 91 — Week 13

**Daily theme:** Mini lab: tag resources; review a sample bucket policy

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Mini lab: tag resources; review a sample bucket policy
- **Week pedagogy:** Cloud week: **shared responsibility** poster on the wall—students should explain it without slides.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 13; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Mirai / Dyn (2016):** IoT botnet DDoS. *Lesson:* default credentials, IoT lifecycle, DNS dependency.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 92 — Week 14

**Daily theme:** Python: syntax, venv, pip — safe install habits

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Python: syntax, venv, pip — safe install habits
- **Week pedagogy:** Python week: celebrate **readability**—security tools are maintained by teams. Pair programming optional.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 14; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Recurring public S3/Blob exposures:** Misconfigured object storage. *Lesson:* policy-as-code, IAM reviews.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 93 — Week 14

**Daily theme:** Sockets: educational TCP connect scan to localhost

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Sockets: educational TCP connect scan to localhost
- **Week pedagogy:** Python week: celebrate **readability**—security tools are maintained by teams. Pair programming optional.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 14; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**AI-enabled phishing:** Faster, more convincing lures. *Lesson:* verification for payments, user reporting.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 94 — Week 14

**Daily theme:** Parse CSV/JSON logs — structure for SOC readiness

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Parse CSV/JSON logs — structure for SOC readiness
- **Week pedagogy:** Python week: celebrate **readability**—security tools are maintained by teams. Pair programming optional.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 14; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Recurring public S3/Blob exposures:** Misconfigured object storage. *Lesson:* policy-as-code, IAM reviews.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 95 — Week 14

**Daily theme:** pathlib and walking directories — hash inventory scripts

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** pathlib and walking directories — hash inventory scripts
- **Week pedagogy:** Python week: celebrate **readability**—security tools are maintained by teams. Pair programming optional.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 14; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**AI-enabled phishing:** Faster, more convincing lures. *Lesson:* verification for payments, user reporting.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 96 — Week 14

**Daily theme:** requests library — calling APIs with tokens redacted

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** requests library — calling APIs with tokens redacted
- **Week pedagogy:** Python week: celebrate **readability**—security tools are maintained by teams. Pair programming optional.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 14; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Recurring public S3/Blob exposures:** Misconfigured object storage. *Lesson:* policy-as-code, IAM reviews.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 97 — Week 14

**Daily theme:** argparse CLI — build tools others can run

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** argparse CLI — build tools others can run
- **Week pedagogy:** Python week: celebrate **readability**—security tools are maintained by teams. Pair programming optional.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 14; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**AI-enabled phishing:** Faster, more convincing lures. *Lesson:* verification for payments, user reporting.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 98 — Week 14

**Daily theme:** Mini-project: combine scanner + CSV asset list (lab)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Mini-project: combine scanner + CSV asset list (lab)
- **Week pedagogy:** Python week: celebrate **readability**—security tools are maintained by teams. Pair programming optional.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 14; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Recurring public S3/Blob exposures:** Misconfigured object storage. *Lesson:* policy-as-code, IAM reviews.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 99 — Week 15

**Daily theme:** SOC tiers T1/T2/T3 — escalation and metrics

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** SOC tiers T1/T2/T3 — escalation and metrics
- **Week pedagogy:** SOC week: bring **sample** (redacted) logs. Time-box triage to mirror real pressure.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 15; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 100 — Week 15

**Daily theme:** SIEM pipeline: ingest → parse → correlate → alert

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** SIEM pipeline: ingest → parse → correlate → alert
- **Week pedagogy:** SOC week: bring **sample** (redacted) logs. Time-box triage to mirror real pressure.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 15; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 101 — Week 15

**Daily theme:** Detection engineering mindset — signal vs noise

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Detection engineering mindset — signal vs noise
- **Week pedagogy:** SOC week: bring **sample** (redacted) logs. Time-box triage to mirror real pressure.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 15; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 102 — Week 15

**Daily theme:** NIST IR phases — tabletop vocabulary

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** NIST IR phases — tabletop vocabulary
- **Week pedagogy:** SOC week: bring **sample** (redacted) logs. Time-box triage to mirror real pressure.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 15; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 103 — Week 15

**Daily theme:** Playbooks — what analysts actually follow

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Playbooks — what analysts actually follow
- **Week pedagogy:** SOC week: bring **sample** (redacted) logs. Time-box triage to mirror real pressure.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 15; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 104 — Week 15

**Daily theme:** Windows auth log stories — brute force timeline

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Windows auth log stories — brute force timeline
- **Week pedagogy:** SOC week: bring **sample** (redacted) logs. Time-box triage to mirror real pressure.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 15; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 105 — Week 15

**Daily theme:** Triage workshop: one alert end-to-end

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Triage workshop: one alert end-to-end
- **Week pedagogy:** SOC week: bring **sample** (redacted) logs. Time-box triage to mirror real pressure.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 15; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 106 — Week 16

**Daily theme:** AI for triage assistance — validate every claim

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** AI for triage assistance — validate every claim
- **Week pedagogy:** AI week: run a **redaction exercise**—what must be stripped before any cloud LLM?
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 16; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 107 — Week 16

**Daily theme:** Data leakage policy — what never goes to external LLMs

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Data leakage policy — what never goes to external LLMs
- **Week pedagogy:** AI week: run a **redaction exercise**—what must be stripped before any cloud LLM?
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 16; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 108 — Week 16

**Daily theme:** Threat hunting — hypothesis-driven searches

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Threat hunting — hypothesis-driven searches
- **Week pedagogy:** AI week: run a **redaction exercise**—what must be stripped before any cloud LLM?
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 16; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 109 — Week 16

**Daily theme:** Purple team exercises — communicate without blame

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Purple team exercises — communicate without blame
- **Week pedagogy:** AI week: run a **redaction exercise**—what must be stripped before any cloud LLM?
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 16; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 110 — Week 16

**Daily theme:** Tabletop: ransomware hour-one decisions

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Tabletop: ransomware hour-one decisions
- **Week pedagogy:** AI week: run a **redaction exercise**—what must be stripped before any cloud LLM?
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 16; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Secondary case / pattern:**  
**SolarWinds Orion (2020):** Compromised software build. *Lesson:* signing, SBOM, monitoring admin tools, least privilege.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 111 — Week 16

**Daily theme:** Syllabus revision — mind map from memory

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Syllabus revision — mind map from memory
- **Week pedagogy:** AI week: run a **redaction exercise**—what must be stripped before any cloud LLM?
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 16; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Secondary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 112 — Week 16

**Daily theme:** Mock assessment: short MCQ + one practical checklist

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Mock assessment: short MCQ + one practical checklist
- **Week pedagogy:** AI week: run a **redaction exercise**—what must be stripped before any cloud LLM?
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 16; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Marriott / Starwood:** Long dwell time. *Lesson:* detection metrics, log coverage, key management.

**Secondary case / pattern:**  
**Sony Pictures (2014):** Spear-phishing and wiper malware. *Lesson:* executive targeting, segmentation, destructive malware prep.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 113 — Week 17

**Daily theme:** VAPT planning: scope, RoE, communication plan

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** VAPT planning: scope, RoE, communication plan
- **Week pedagogy:** Final prep: **rubric** for the VAPT report visible from day one; peer review reduces fear of grading.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 17; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**AI-enabled phishing:** Faster, more convincing lures. *Lesson:* verification for payments, user reporting.

**Secondary case / pattern:**  
**Capital One (2019):** **SSRF** and cloud configuration. *Lesson:* IAM, metadata hardening, WAF limits.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 114 — Week 17

**Daily theme:** DVWA: recon + scan + prioritized testing

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** DVWA: recon + scan + prioritized testing
- **Week pedagogy:** Final prep: **rubric** for the VAPT report visible from day one; peer review reduces fear of grading.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 17; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Recurring public S3/Blob exposures:** Misconfigured object storage. *Lesson:* policy-as-code, IAM reviews.

**Secondary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 115 — Week 17

**Daily theme:** OWASP Juice Shop: breadth pass (time-boxed)

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** OWASP Juice Shop: breadth pass (time-boxed)
- **Week pedagogy:** Final prep: **rubric** for the VAPT report visible from day one; peer review reduces fear of grading.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 17; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**AI-enabled phishing:** Faster, more convincing lures. *Lesson:* verification for payments, user reporting.

**Secondary case / pattern:**  
**Heartbleed (2014):** OpenSSL memory read. *Lesson:* rapid patching, cert rotation, defense in depth.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 116 — Week 17

**Daily theme:** Professional report sections — evidence standards

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Professional report sections — evidence standards
- **Week pedagogy:** Final prep: **rubric** for the VAPT report visible from day one; peer review reduces fear of grading.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 17; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Recurring public S3/Blob exposures:** Misconfigured object storage. *Lesson:* policy-as-code, IAM reviews.

**Secondary case / pattern:**  
**Bangladesh Bank / SWIFT (2016):** Fraudulent transfers. *Lesson:* dual controls, SWIFT anomaly monitoring.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 117 — Week 17

**Daily theme:** Peer review of drafts — constructive feedback

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Peer review of drafts — constructive feedback
- **Week pedagogy:** Final prep: **rubric** for the VAPT report visible from day one; peer review reduces fear of grading.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 17; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**AI-enabled phishing:** Faster, more convincing lures. *Lesson:* verification for payments, user reporting.

**Secondary case / pattern:**  
**Uber (2016):** Secrets in repos. *Lesson:* secret scanning in CI/CD, vaulting, key rotation.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 118 — Week 17

**Daily theme:** Presentation skills: explain risk to non-technical staff

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Presentation skills: explain risk to non-technical staff
- **Week pedagogy:** Final prep: **rubric** for the VAPT report visible from day one; peer review reduces fear of grading.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 17; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**Recurring public S3/Blob exposures:** Misconfigured object storage. *Lesson:* policy-as-code, IAM reviews.

**Secondary case / pattern:**  
**RSA SecurID (2011):** Threat to authentication vendor. *Lesson:* MFA supply chain; plan for vendor compromise.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 119 — Week 17

**Daily theme:** Pre-capstone consolidation — rubric alignment

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Daily focus:** Pre-capstone consolidation — rubric alignment
- **Week pedagogy:** Final prep: **rubric** for the VAPT report visible from day one; peer review reduces fear of grading.
- **Teach (classroom):** Connect theory to employer tasks: document assumptions, show commands at a readable pace, and link each topic to **detection** or **hardening**.
- **Hands-on:** Use the institute’s lab manual for Week 17; if unavailable, substitute with DVWA/Juice Shop on isolated VMs only.
- **Formative check:** Exit ticket — “one sentence I can explain to a friend” + “one log or artifact I would show a mentor.”

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**AI-enabled phishing:** Faster, more convincing lures. *Lesson:* verification for payments, user reporting.

**Secondary case / pattern:**  
**Twitter / X (2020):** SIM swap / social engineering. *Lesson:* phishing-resistant MFA, help-desk verification.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.

---

## Day 120 — Week 18

**Daily theme:** Capstone delivery: full web VAPT + professional report & presentation

### Learning outcomes (students should be able to)
- Explain today’s ideas in plain language (no unexplained jargon in the exit ticket).
- Name **one defensive control** and **one detective signal** related to the topic.
- Follow **authorization rules** for all labs and tools.

### What to teach (lecture, demo, discussion)
- **Teach:** End-to-end rehearsal: recon → scanning → exploitation (in-scope) → clear remediation. Emphasize **accuracy** over hype.
- **Deliverables:** Executive summary, scope, methodology, findings with evidence, prioritized fix roadmap.
- **Professional skills:** Peer review, respectful communication with “blue” defenders, responsible disclosure etiquette.
- **Ethics:** Submit only what you can prove; never exaggerate impact.

### Real-world examples (use for story-based teaching)
**Primary case / pattern:**  
**MOVEit Transfer (2023):** Mass exploitation of managed file transfer. *Lesson:* edge systems, emergency patching, customer notification.

**Secondary case / pattern:**  
**Equifax (2017):** **Apache Struts** patching failure. *Lesson:* asset inventory, vuln management SLAs.

**Facilitator prompts (pick 2–3):**
- Which control failed first—people, process, or technology?
- What log sources would help you prove what happened?
- How does this story change **secure design** choices for a new product?

### Lab / homework
- **Reflection (150–300 words):** Summarize the day + link **one** real example to a defensive action.
- **Practical:** Complete the week’s hands-on task in the approved lab environment only.



---

## After Day 120

- **Portfolio:** One polished VAPT report + one Python automation script with README.  
- **Next steps:** Security+, CySA+, PNPT-style paths per region; join CTFs; internships.  
- **Habit:** Read **CWE/CVE** notes weekly; subscribe to one quality incident write-up source.

*Generated by `generate_120_day_syllabus.py`. Edit weekly notes to match your institution’s lab kit.*

