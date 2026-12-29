<a href="#challenges"><img width="100%" src="https://github.com/rahulcyberepo/rahulcyberepo/raw/f214c16e437832e35ed677db41d3f79f52252963/y45h-orbit.svg" alt="Rahul Kumar Gupta · Y45H · Pentesting · Open the challenges"></a>

<div align="center">

**[◈ Portfolio ↗](https://rahulcyberepo.github.io/rahul-kumar-gupta-cybersecurity-portfolio/) &nbsp; · &nbsp; [Challenges](#challenges) &nbsp; · &nbsp; [Projects](#projects) &nbsp; · &nbsp; [Training](#training) &nbsp; · &nbsp; [TryHackMe ↗](https://tryhackme.com/p/rahulcyberlabs)**

</div>

## Challenges

**Pick a case.** Expand an answer to check your reasoning.

<details open>
<summary><strong>01 &nbsp; / &nbsp; Web security &nbsp; · &nbsp; The extra 12 records</strong></summary>

A sales agent can export only leads assigned to them. In this simulated portal, the dashboard shows their own leads. The export contains **40 records**, including **12 belonging to other agents**.

**What would you put in the report?**

<details>
<summary>A · The on-screen filter proves access control works.</summary>

The filter covers one view. The export needs its own check against the same policy.

</details>

<details>
<summary>B · The export returned 12 records outside the agent’s scope.</summary>

**Correct.** That’s the finding the sample supports. After the fix, repeat the export with the same data and confirm it contains only the 28 assigned records.

</details>

<details>
<summary>C · All 40 customer records were stolen.</summary>

The sample shows excessive access. It doesn’t establish theft or what happened to the records afterward.

</details>

</details>

<details>
<summary><strong>02 &nbsp; / &nbsp; Network security &nbsp; · &nbsp; A silent port</strong></summary>

A port that was open yesterday now shows **filtered** in my VMware lab. What does today's result establish?

<details>
<summary>A · The service has stopped.</summary>

The result leaves the service state unknown. A filtering rule could prevent a response even if the service is still running.

</details>

<details>
<summary>B · A firewall on the host blocked the traffic.</summary>

That’s one possible explanation. This result alone can’t tell us where the traffic was filtered.

</details>

<details>
<summary>C · I can’t tell whether the port is open or closed.</summary>

**Correct.** I’d record the result as filtered and compare it with the machine’s service inventory and firewall logs.

</details>
</details>

## Projects

### NETSENTINAL · Network security lab

**In progress**  ·  `Nmap`  `VMware`  `Kali Linux`  `Windows 7`  `Metasploitable`

I use a three-machine VMware lab to compare which services are reachable across machines. For each result, I record what I observed, what I can infer and what I still need to check.

<details>
<summary><strong>Open the field notes</strong> · Three TCP port states</summary>

| State | What I can say | What I still need to check |
| --- | --- | --- |
| Open | A service accepted a connection or responded as listening. | Is this service expected here? |
| Closed | The port was reachable with no listener detected. | Should the service be running? |
| Filtered | The result doesn’t establish whether the port is open. | Do the network rules or logs explain the result? |

</details>

### Sales portal · Access control review

I compared **six simulated access decisions** against a sales agent’s permissions. Two actions exceeded the role. The demo includes a second set of records to show how I’d check the fix.

<details>
<summary><strong>Review the findings and retest</strong></summary>

| Action | Before | Expected after the fix |
| --- | --- | --- |
| Read an assigned lead | Allowed | Allowed |
| Read another agent’s lead | Allowed | Denied |
| Export the full customer list | Allowed | Denied |

The retest keeps one permitted action as a control. Blocking every request would hide the original issue while breaking the sales agent’s job.

</details>

<details>
<summary><strong>Related prototype</strong> · Checking AI-generated security reports</summary>

I compared two sample summaries against the review. My checks flag incorrect counts, missing actions, exposed email addresses and unsupported claims of a breach. I still read the summary myself because a phrase like “no evidence of a breach” can confuse a keyword check.

</details>

## Training

**50+ TryHackMe labs completed**

- **Google Cybersecurity Professional Certificate** · Google
- **Diploma in Cybersecurity** · iCSS, Kolkata

<details>
<summary><strong>What I practise</strong> · Networking, systems and reporting</summary>

- **Cisco Packet Tracer** · IPv4 addressing, subnetting, ARP and DNS
- **Linux and Windows** · Service inventory and network troubleshooting
- **Security reporting** · Permission reviews, evidence summaries and retest notes

</details>


---

<div align="center">

[LinkedIn](https://www.linkedin.com/in/rahul-kumar-gupta-cyberr/) &nbsp; / &nbsp; [Medium](https://medium.com/@rahulcyberepo) &nbsp; / &nbsp; [Back to challenges ↑](#challenges)

</div>
