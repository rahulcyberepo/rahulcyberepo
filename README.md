<div align="center">

<img width="100%" alt="Rahul Kumar Gupta | Y45H" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:090D16,65:370E20,100:C21940&amp;height=186&amp;section=header&amp;text=Rahul%20Kumar%20Gupta&amp;fontColor=FFFFFF&amp;fontSize=48&amp;fontAlignY=39&amp;desc=Y45H%20%20%2F%2F%20%20KOLKATA%2C%20INDIA&amp;descAlignY=61&amp;descSize=17&amp;descColor=FF8095" />

<img width="90%" alt="Network security, access control and lab reports" src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=23&amp;duration=2700&amp;pause=1600&amp;color=EF365C&amp;center=true&amp;vCenter=true&amp;width=720&amp;lines=Network+security+%2F+Web+application+testing;What+can+this+account+actually+access%3F;Test+the+policy.+Document+the+evidence.+Retest." />

## Rahul Kumar Gupta | Cybersecurity & Penetration Testing

**[Live portfolio ↗](https://rahulcyberepo.github.io/rahul-kumar-gupta-cybersecurity-portfolio/) · [Projects](#projects) · [Try a case](#try-a-case) · [Training](#training) · [TryHackMe ↗](https://tryhackme.com/p/rahulcyberlabs)**

</div>

I’m based in **Kolkata, India**, and looking for a **junior penetration tester** or **cybersecurity analyst** role. My projects focus on network security, web application access control and security reporting. I’ve completed **50+ TryHackMe labs** and run a three-machine VMware lab.

I spent two years in digital marketing checking whether clicks turned into genuine enquiries. I bring the same habit to security testing. When a tool flags something, I want to know what the evidence actually proves.

[LinkedIn](https://www.linkedin.com/in/rahul-kumar-gupta-cyberr/) · [Medium](https://medium.com/@rahulcyberepo) · [Portfolio source](https://github.com/rahulcyberepo/rahul-kumar-gupta-cybersecurity-portfolio)

## Projects

### NETSENTINAL · Network security lab

**In progress**  ·  `Nmap`  `VMware`  `Kali Linux`  `Windows 7`  `Metasploitable`

I’m building a journal of how network services appear from another machine. For each result, I record what I observed, what I can infer and what I still need to check.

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

## Try a case

**You’re reviewing a sales portal.** An agent can see only their own leads on screen. A sample export contains 40 records, including 12 assigned to someone else. The policy allows exports of assigned leads only.

**Which conclusion belongs in the report?** Expand your choice.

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

## Training

- **Google Cybersecurity Professional Certificate** · Google
- **Diploma in Cybersecurity** · iCSS, Kolkata

<details>
<summary><strong>What I practise</strong> · Networking, systems and reporting</summary>

- **Cisco Packet Tracer** · IPv4 addressing, subnetting, ARP and DNS
- **Linux and Windows** · Service inventory and network troubleshooting
- **Security reporting** · Permission reviews, evidence summaries and retest notes

</details>

---

<p align="center"><a href="https://tryhackme.com/p/rahulcyberlabs">TryHackMe</a> &nbsp; / &nbsp; <a href="https://github.com/rahulcyberepo?tab=repositories">Repositories</a> &nbsp; / &nbsp; <a href="#projects">Back to projects ↑</a></p>

