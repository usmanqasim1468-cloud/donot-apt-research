# 🕵️ APT Research: Donot Team (APT-C-35)

### `Threat Profile • Campaign Timeline • Infection Chain • OSINT Pivoting • MITRE ATT&CK • Defence`

<p align="center">
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-G0067-6E2C8B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Malpedia-Viceroy%20Tiger-1F6FEB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AlienVault-OTX-00A3A3?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ThreatFox-malware%3ADonot-D9534F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VirusTotal-lure%20%2B%20behaviour-394EFF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/urlscan.io-history-2E7D32?style=for-the-badge" />
  <img src="https://img.shields.io/badge/crt.sh-certificates-555555?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Shodan-host-B71C1C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/WHOIS%20%2F%20RDAP-registration-F57C00?style=for-the-badge" />
</p>

<p align="center">
  <b>A South Asian espionage group followed from vendor reports to its own servers, using free OSINT tools.
  The method has barely changed in four years. The servers change every year.</b>
</p>

---

## ⚡ Overview

I researched **Donot Team**, also tracked as **APT-C-35**, a cyber-espionage group that has been spying on
governments and militaries in South Asia for about ten years. Pakistan is its favourite target.

I read what the security companies have published, then took their indicators and followed them myself
through free OSINT tools to see what is still there and what has changed.

**The headline:** the group barely changes its methods, but it changes its servers all the time. Its
command servers live on cheap domains that are dropped after about a year, and some of the old ones now
belong to parking companies. **An old Donot domain showing up in today's logs is worth checking, but it is
not proof that Donot is back.**

> ⚠️ **This repository is documentation only.** No malware samples, binaries or payloads are stored here.
> No sample was downloaded or run. All lookups were done in Chrome on a Windows host, and behaviour comes
> from public sandbox records. Every domain and IP below is **defanged**.

---

## 🎯 What This Work Demonstrates

| Area | Implementation |
| --- | --- |
| 🧭 Threat Profiling | Names, origin, goals, targets and tooling pulled together from MITRE, Malpedia and vendor reports |
| 🗓️ Campaign Tracking | Ten years of confirmed campaigns, from the first yty write-up in 2018 to November 2026 |
| 🔗 Infection Chain | The remote template trick and the User-Agent gate explained step by step |
| 🔎 OSINT Pivoting | One lure hash and a set of C2 domains followed through VirusTotal, ThreatFox, RDAP, crt.sh, urlscan.io and Shodan |
| ⏳ Infrastructure Lifecycle | Domains traced from registration to expiry, and one traced to a new owner |
| 🎯 Threat Framework | Only vendor-described behaviour mapped to MITRE ATT&CK, with a source for every row |
| 🧾 Indicators | Hashes, domains, IPs and hosts, each with why it matters and where it came from |
| 🛡️ Detection Thinking | Defences aimed at the group's habits, not at domains it throws away |
| ✅ Honest Reporting | Re-registered domains, shared cloud IPs and search noise called out instead of counted as hits |

---

# 🧭 Who Donot Team Is

| | |
| --- | --- |
| **Names** | Donot Team, APT-C-35 (Qihoo 360), Mint Tempest (Microsoft), Viceroy Tiger (CrowdStrike), Origami Elephant, SectorE02 |
| **MITRE ATT&CK** | Group **G0067**. Main software: **yty (S0248)** |
| **Active since** | At least 2016. Some vendors trace related activity back to 2013 |
| **Suspected origin** | South Asia. Most vendors assess it as India-aligned. In 2021 Amnesty International linked part of its infrastructure to Innefu Labs, an India-based company, which points to a possible contractor model |
| **What it wants** | Intelligence: documents, passwords, keystrokes and screenshots. No ransomware, no theft of money |
| **Who it targets** | Government, military, defence, energy and diplomatic staff in Pakistan, Bangladesh and Sri Lanka, and since 2025 a European foreign ministry |
| **Platforms** | Windows (yty/Jaca, EHDevel, GEdit, LoptikMod) and Android (StealJob and fake chat, VPN and holiday-themed apps) |
| **How it gets in** | Spear-phishing with RTF or Word files, password-protected RAR archives on Google Drive, and LNK shortcuts |

> **APT-C-35 is not APT35.** APT35 (Charming Kitten) is an Iranian group. The two have nothing to do with
> each other, and the names are easy to mix up.

---

# 🗓️ Ten Years of Campaigns

The targets move around. The method stays almost the same.

| Date | Target | What happened | Reported by |
| --- | --- | --- | --- |
| Mar 2018 | South Asian governments | First public write-up of yty, the modular framework the group still uses | NETSCOUT ASERT |
| Oct 2021 | An activist in Togo | Fake Android chat apps and spyware emails sent to a human-rights defender | Amnesty International |
| Jan 2022 | Military and government, South Asia | The same organisations attacked again every few months to win back access | ESET |
| Aug 2022 | Pakistan's defence sector | RTF files with remote templates, new yty/Jaca modules, browser stealers and a reverse shell | Morphisec |
| Jan-Feb 2025 | Several (new servers) | About 20 new Donot command servers reported in four weeks | ThreatFox (my research) |
| Jul 2025 | A Southern European foreign ministry | Fake email from a defence attaché, a Google Drive link and a passworded RAR that dropped LoptikMod | Trellix |
| Jul-Aug 2026 | Bangladesh military and defence | RTF dressed as the biography of a Bangladesh Air Force officer; AES-encrypted traffic; tasks posing as OneDrive | Cyderes, BGD e-GOV CIRT |
| Nov 2026 | Pakistan's nuclear and energy sectors | An open directory exposed a Donot toolkit with Go-based reverse shells and credential harvesting; 44 IOCs | AlienVault OTX |

The 2026 Bangladesh lure carried the name of a real Air Force officer, and the 2025 European lure
mentioned a real kind of official visit. **This group does its homework before it sends anything.**

---

# 🔗 How an Infection Works

Based on Morphisec's 2022 analysis of a campaign against Pakistan's defence sector, plus what I saw
myself when I looked up the same lure in the VirusTotal sandbox.

### The bait

The victim gets an email with an RTF or Word file. Nothing inside the file is malicious, so a mail
scanner that opens it finds nothing. The file only holds a link to a "template" on the attacker's server.

### The trick that fools sandboxes

```text
Word opens the file
      │
      └── asks the attacker's server for a .php "template"
              │
              ├── User-Agent contains "MSOffice"  →  document with a malicious macro
              └── anything else                   →  empty decoy
```

Office adds "MSOffice" to the request by itself. A security tool that checks the link from a normal
browser sees a blank page and marks it clean. On top of that, the template links only stay live for a
short time.

### The payload

1. The macro waits in a long counting loop first, to wear out sandboxes that only watch for a few minutes.
2. It runs 32-bit or 64-bit shellcode to match the version of Word.
3. The shellcode downloads its next parts disguised as `.ico` and `.png` images, and DLLs disguised as `.mp3` and `.mp4` files.
4. A main DLL reports back to the server and downloads only the modules the operator chooses.
5. Scheduled tasks keep it running after a restart. Batch files later delete those tasks and themselves.

### What it steals

Each module has one job: keylogging, screenshots, finding documents, uploading files, or opening a
reverse shell. Four small programs steal saved passwords and history from Chrome and Firefox and save
them as encrypted `.rnm` files ready for upload.

> **Four years later, the core trick has not changed.** The 2026 Bangladesh version follows the same
> chain. It only adds AES-128-CBC encryption to its traffic and names its scheduled task after OneDrive
> telemetry.

---

# 🔎 What I Found Myself

I took one lure hash from Morphisec and a set of C2 domains from ThreatFox and followed them through six
free tools.

| Tool | What I looked at | What it showed |
| --- | --- | --- |
| **VirusTotal** | Lure `s003.doc` | **23 of 61** engines flag it. Popular label `trojan.rtfdl` (RTF downloader). Antiy-AVL names it `Trojan[APT]/Win32.Donot` |
| **VirusTotal** | Behaviour tab | Word started through `cmd.exe`; `rundll32` with `davclnt.dll` reaching out to `mak.logupdates[.]xyz`. The template trick, happening |
| **VirusTotal** | Relations tab | `logupdates[.]xyz` shows a creation date of **3 December 2026**, two days before I looked. The lure contacted it in 2022, so the name expired and someone else registered it |
| **ThreatFox** | `malware:Donot` | **33** indicators in total, about **20** of them in four weeks at the start of 2025 |
| **RDAP / WHOIS** | `giffyserve[.]info` | Registered 27 January 2025, never renewed, now "pending delete inactive" |
| **crt.sh** | `giffyserve[.]info`, `mglassservice.com` | Let's Encrypt renewals every three months, then a stop; a ZeroSSL certificate after re-registration |
| **urlscan.io** | `azure.mglassservice[.]com` | Used to sit on Google Cloud, now points to a parking address |
| **Shodan** | `34.41.139[.]193` | Google Cloud space with hundreds of open ports |

### Servers registered in batches

On 17 January 2025 one researcher reported around ten Donot domains within minutes, and on 26 January
another reported seven more. The names are made to look like dull services: `updash`, `servicecesap`,
`storagedrive`, `downlogz`. The endings are cheap ones: `.buzz`, `.xyz` and `.info`. That is a group that
builds a fresh set of servers for each campaign and throws them away afterwards.

### One domain, from start to end of life

```text
giffyserve[.]info
      │
      ├── 27 Jan 2025   Registered through NameSilo, privacy protection on
      ├── 10 Feb 2025   Reported as Donot botnet C2 on ThreatFox (75% confidence, AS399629)
      ├── to Nov 2025   Let's Encrypt certificates renewed every three months
      ├── after         Left to expire
      └── today         WHOIS says the name is free to buy

One year, one campaign, then gone.
```

### A C2 domain that changed owners

`azure.mglassservice[.]com` had a certificate in July 2024 and was reported as Donot C2 in February 2025.
In November 2025 the domain was registered again at Dynadot, with `abovedomains.com` name servers, which
are used for parking. It now resolves to a Trellian parking address, `103.224.212[.]142`.

> **The name looks just as malicious as before, but the server behind it is now a parking page.**
> Blocking it is fine. Saying "Donot is active on this domain today" would be wrong.

### A cloud IP that tells you nothing

Before it was parked, the domain pointed to `34.41.139[.]193`, a Google Cloud address. Shodan shows
hundreds of open ports on it, which is typical of shared cloud space that gets handed from customer to
customer. Blocking that IP today would mostly hit innocent users.

### One small overlap

ThreatFox puts `giffyserve[.]info` on **AS399629** (BLNWX). In the VirusTotal sandbox, the 2022 lure
contacted `64.190.113[.]121`, which is on the same AS399629. The same small network turning up in two
separate Donot cases is worth writing down. This network also hosts parked domains, though, so the match
may come from parking and not from the group. **I am treating it as a lead, with low confidence.**

The 2022 reverse-shell server (`162.33.177[.]41`) and a 2025 ThreatFox host
(`162-33-178-135.cprapid[.]com`) also sit in neighbouring address space, which hints that the group goes
back to the same VPS provider.

### Search noise

Searching OTX for "Donot" returned more than **3,000** results, and most of them had nothing to do with the
group. Words like "donotreply" match too. I had to sort by date and read the titles before trusting any
of them.

---

# 🧾 Indicators of Compromise

Domains and IPs are defanged. Most of these are old, so they are more useful for searching past logs than
for a live block list. Hashes are SHA-256.

| Type | Value | Why it matters | Source |
| --- | --- | --- | --- |
| SHA-256 | `486f772d81a3b90ba76617fd5f49d9ca99dac1051a9918222cfa25117888a1d5` | RTF lure `s003.doc`, 23/61 on VirusTotal | Morphisec, VirusTotal |
| SHA-256 | `d566680ca3724ce242d009e5a46747c4336c0d3515ad11bede5fd9c95cf6b4ce` | Weaponised document | Morphisec |
| SHA-256 | `28c71461ac5cf56d4dd63ed4a6bc185a54f28b2ea677eee5251a5cdad07077b8` | Weaponised document | Morphisec |
| SHA-256 | `9761bae130d40280a495793fd639b2cb9d8c28ad7ac3a8f10546eb3d2fc3eefc` | Weaponised document | Morphisec |
| SHA-256 | `2c84b325b8dc5554f216cb6a0663c8ff5d725b2f26a5e692f7b3997754c98d4d` | yty/Jaca module | Morphisec |
| SHA-256 | `a70038cdf5aea822d3560471151ce8f8bacd259655320dea77d48ccfa5b5af4f` | yty/Jaca module | Morphisec |
| Domain | `mak.logupdates[.]xyz` | Template server the lure contacts (domain since re-registered) | VirusTotal |
| Domain | `worldpro[.]buzz` | C2, 2022 campaign | Morphisec |
| Domain | `doctorstrange[.]buzz` | C2, 2022 campaign | Morphisec |
| Domain | `ser.dermlogged[.]xyz` | C2, 2022 campaign | Morphisec |
| Domain | `clipboardgames[.]xyz` | C2, 2022 campaign | Morphisec |
| IP | `162.33.177[.]41` | Reverse-shell server | Morphisec |
| Domain | `azure.mglassservice[.]com` | C2, February 2025. Now parked | ThreatFox |
| Domain | `giffyserve[.]info` | Botnet C2, 75% confidence. Expired | ThreatFox |
| Domain | `caplinks[.]buzz` | C2, January 2025 | ThreatFox |
| Domain | `toolgpt[.]buzz` | C2, January 2025 | ThreatFox |
| Host | `162-33-178-135.cprapid[.]com` | C2 on a cPanel VPS, January 2025 | ThreatFox |
| Domain | `ikhfaavpn[.]com` | VPN-themed name, August 2023. Fits the fake-app lures | ThreatFox |
| IP:Port | `193.149.176[.]226:4000` and `:9090` | C2, August 2023 | ThreatFox |
| IP | `64.190.113[.]121` | Contacted in the sandbox, AS399629. Low confidence | VirusTotal |

The 44 hashes from the November 2026 open-directory finding are in the
[OTX pulse](https://otx.alienvault.com/pulse/6aebe77996e5898936c60b87).

---

# 🎯 MITRE ATT&CK Mapping

The starting list came from the MITRE pages for the group (G0067) and yty (S0248). I added only techniques
that a vendor report describes. **Nothing here is a guess.**

| Tactic | Technique | What Donot does with it | Source |
| --- | --- | --- | --- |
| Initial Access | **T1566.001** Spearphishing Attachment | Sends RTF or Word attachments to defence and diplomatic staff | Morphisec, Cyderes |
| Initial Access | **T1566.002** Spearphishing Link | Sends a Google Drive link to a passworded RAR | Trellix |
| Execution | **T1204.002** User Execution: Malicious File | Waits for the victim to open the file or a fake PDF | Trellix, Morphisec |
| Defense Evasion | **T1221** Template Injection | Remote template injection, gated by the User-Agent | Morphisec, BGD e-GOV CIRT |
| Execution | **T1059.003** Windows Command Shell | Uses `cmd.exe`, batch files and a hidden `cmd.exe` reverse shell | Morphisec, VirusTotal |
| Persistence | **T1053.005** Scheduled Task | Creates scheduled tasks named after Office or OneDrive | MITRE G0067, Cyderes |
| Defense Evasion | **T1027.002**, **T1027.016** | Packs its binaries and adds junk code | MITRE G0067 |
| Defense Evasion | **T1497.001** System Checks | Checks for virtual machines and sandboxes | MITRE G0067, Trellix |
| Defense Evasion | **T1070.004** File Deletion | Batch files delete the tasks and themselves | Morphisec |
| Discovery | **T1082**, **T1016**, **T1033**, **T1057**, **T1083**, **T1018**, **T1680** | Collects system, network, user, process, file, remote host and local storage details | MITRE G0067, S0248 |
| Credential Access | **T1555.003** Credentials from Web Browsers | Steals saved passwords from Chrome and Firefox | Morphisec |
| Collection | **T1056.001**, **T1113**, **T1005** | Logs keys, takes screenshots and copies local files | MITRE G0067 |
| Command and Control | **T1071.001** Web Protocols | Talks to its servers over HTTP and HTTPS | Morphisec, ThreatFox |
| Command and Control | **T1102.002** Bidirectional Communication | Reads its C2 settings from a Google Doc | MITRE S0248 |
| Exfiltration | **T1041** Exfiltration Over C2 Channel | Uploads encrypted `.rnm` files over the C2 channel | Morphisec |

---

# 🛡️ What Defenders Should Do

Donot's habits are predictable, so the best defences aim at the habits and not at individual domains,
which it replaces every year.

| # | What to do | Where to look | Stops |
| --- | --- | --- | --- |
| 1 | Alert when Word connects to a domain under 30 days old. Hunt proxy logs for a User-Agent containing "MSOffice" going to a new domain. Strip or sandbox RTF files at the mail gateway | Proxy logs, Sysmon Event ID 3, mail gateway logs | T1221, T1566.001 |
| 2 | Turn on the Attack Surface Reduction rules that stop Office creating child processes. Alert on `winword.exe` starting `cmd.exe`, `rundll32.exe` or `schtasks.exe` | Sysmon Event ID 1, EDR | T1059.003 |
| 3 | Review new scheduled tasks named after Office, OneDrive or "telemetry" that run files from ProgramData, AppData or Temp | Security Event ID 4698, Sysmon Event ID 11 | T1053.005 |
| 4 | Quarantine password-protected archives from outside senders, show file extensions, and block programs running from Downloads and Temp | Mail gateway, EDR | T1566.002, T1204.002 |
| 5 | Load the ThreatFox `malware:Donot` list into the firewall and SIEM. Watch for new `.buzz`, `.xyz` and `.info` domains that the business does not use | DNS, firewall and proxy logs | T1071.001 |
| 6 | Stop browsers saving passwords through Group Policy. Alert when any other program reads Chrome "Login Data" or Firefox "logins.json" | EDR, Event ID 4663 | T1555.003 |
| 7 | Block side-loaded APKs on official phones with MDM. Tell staff that a surprise "biography" or "visit schedule" should be checked by phone before opening | MDM reports, phishing mailbox | Android spyware, lures |

---

# 📊 My Assessment

| Judgement | Confidence | Why |
| --- | --- | --- |
| Donot Team is still active and focused on South Asian government and defence targets | **High** | New campaigns were reported in July, August and November 2026 |
| It will keep using RTF template injection and the yty/Jaca framework | **Moderate** | The same chain runs from 2022 to 2026 with only small changes (AES, OneDrive-style task names) |
| It is widening its interest to South Asian diplomacy abroad | **Moderate** | The 2025 European foreign ministry attack used a Bangladesh-themed lure |
| AS399629 is a preferred hosting choice | **Low** | Only two data points, and the network also hosts parked domains |

**My verdict:** active, patient and predictable. Treat it as a standing threat.

---

# 🧠 Key Takeaways

```text
SIX THINGS I WOULD TELL ANYONE
        │
        ├── The method outlives the servers: detect the behaviour, not the name
        ├── A blank page is not a clean page: the payload is served only to Microsoft Office
        ├── Old indicators change owners: check before you attribute
        ├── Cloud IPs make poor indicators: blocking shared space hurts innocent users
        ├── Searches pick up noise: "Donot" on OTX matches "donotreply"
        └── Two data points are a lead, not a pattern
```

---

# 🚧 Scope and Limits

* **No sample was downloaded or run.** Behaviour comes from the VirusTotal sandbox record and from
  vendor reports, not from a run of my own.
* **The infection chain is Morphisec's 2022 analysis.** I confirmed parts of it in the VirusTotal
  behaviour tab, but did not reverse engineer any module.
* **Lookups are a snapshot from December 2026.** Domains expire, get re-registered and move hosts, so
  the WHOIS, DNS and certificate results will drift.
* **The AS399629 overlap rests on two data points** and the network also hosts parked domains.
* **The November 2026 toolkit hashes are not repeated here.** They are listed in the OTX pulse.

---

# 📂 Repository Structure

```text
donot-apt-research/
│
├── README.md
├── LICENSE
│
└── docs/
    └── Donot-APT-Research.pdf          # full 15-page report, 15 labelled figures
```

---

# 📚 Full Documentation

The complete report in **`docs/`** runs to 15 pages with 15 labelled figures. It covers the group's
profile, the campaign timeline, the infection chain with Morphisec's diagrams, every OSINT pivot with the
screenshot that shows it (VirusTotal, ThreatFox, RDAP, urlscan.io, crt.sh, WHOIS and Shodan), the ATT&CK
mapping, the indicators table, defender actions, the assessment and the full reference list. Screenshots
show public threat intelligence and lookup tools only.

---

# 🔗 References

* MITRE ATT&CK, [Donot Team (G0067)](https://attack.mitre.org/groups/G0067/) and [yty (S0248)](https://attack.mitre.org/software/S0248/)
* Morphisec, [APT-C-35 Gets a New Upgrade](https://www.morphisec.com/blog/apt-c-35-new-windows-framework-revealed/) (Aug 2022)
* ESET, [DoNot Go! Do not respawn!](https://www.eset.com/blog/en/research/donot-go-do-not-respawn/) (Jan 2022)
* Amnesty International, [Togo activist targeted with spyware](https://www.amnesty.org/en/latest/news/2021/10/togo-activist-targeted-with-spyware-by-notorious-hacker-group/) (Oct 2021)
* Trellix, [DoNot APT attack on Southern European government entities](https://www.trellix.com/blogs/research/from-click-to-compromise-unveiling-the-sophisticated-attack-of-donot-apt-group-on-southern-european-government-entities/) (Jul 2025)
* The Hacker News, [DoNot APT targets European foreign ministries](https://thehackernews.com/2025/07/donot-apt-expands-operations-targets.html) (Jul 2025)
* Cyderes Howler Cell, [DoNot intrusion against Bangladesh military](https://www.cyderes.com/howler-cell/tracking-donot-apt-c-35-bangladesh-military-intrusion) (2026)
* BGD e-GOV CIRT, [DoNot (APT-C-35) advisory](https://cirt.gov.bd/advisories/donot-apt-c-35) (Aug 2026)
* Malpedia, [Viceroy Tiger](https://malpedia.caad.fkie.fraunhofer.de/actor/viceroy_tiger)
* ThaiCERT (ETDA), [Donot Team card](https://apt.etda.or.th/cgi-bin/showcard.cgi?g=Donot%20Team)
* ThreatFox, [malware:Donot](https://threatfox.abuse.ch/browse.php?search=malware%3ADonot)
* AlienVault OTX, [exposed Donot toolkit pulse](https://otx.alienvault.com/pulse/6aebe77996e5898936c60b87) (Nov 2026)
* VirusTotal, [lure 486f772d...88a1d5](https://www.virustotal.com/gui/file/486f772d81a3b90ba76617fd5f49d9ca99dac1051a9918222cfa25117888a1d5)
* urlscan.io, [azure.mglassservice.com](https://urlscan.io/result/01a1aec0-6e6e-719e-8b36-11ada73919d4/)
* crt.sh, [mglassservice.com](https://crt.sh/?q=%25.mglassservice.com)
* Shodan, [34.41.139.193](https://www.shodan.io/host/34.41.139.193)

---

# ⚖️ Disclaimer

For education and defensive research only. No samples are distributed here, indicators are defanged, and
live malware should never be handled outside an isolated environment.

---

# 👨‍💻 Author

### Muhammad Usman

**Cybersecurity Student | Security Operations | Blue Team | Threat Intelligence**

---

<p align="center">

### 🔎 Read → Pivot → Verify → Map → Defend

**⭐ Star this repository if an old C2 domain ever turned out to be a parking page.**

</p>
