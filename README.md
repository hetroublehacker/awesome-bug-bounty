# Awesome Bug Bounty [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
A comprehensive curated list of Bug Bounty Programs and write-ups from the Bug Bounty hunters.

## Table of Contents
- [Getting Started](#getting-started)
- [Learning Platforms & Courses](#learning-platforms--courses)
- [Books](#books)
- [Cheatsheets & Methodologies](#cheatsheets--methodologies)
- [Tools](#tools)
  - [Recon](#recon)
  - [Scanning & Fuzzing](#scanning--fuzzing)
  - [Exploitation & Payloads](#exploitation--payloads)
  - [Wordlists](#wordlists)
  - [Recon Frameworks](#recon-frameworks)
- [Burp Suite & Caido Extensions](#burp-suite--caido-extensions)
- [Modern Topic Resources](#modern-topic-resources)
  - [API Security](#api-security)
  - [Cloud Security](#cloud-security)
  - [Mobile Security](#mobile-security)
  - [LLM / AI Security](#llm--ai-security)
  - [Web3 & Smart Contracts](#web3--smart-contracts)
  - [Subdomain Takeover](#subdomain-takeover)
  - [SSRF](#ssrf)
  - [OAuth & JWT](#oauth--jwt)
  - [Race Conditions](#race-conditions)
- [Video Resources](#video-resources)
- [Podcasts & Newsletters](#podcasts--newsletters)
- [Blogs & Write-Ups](#blogs--write-ups)
- [Communities](#communities)
- [Platforms](#platforms)
- [Aggregators](#aggregators)
- [Contribution guide](contributing.md)

### Getting Started
- [How to Become a Successful Bug Bounty Hunter](https://hackerone.com/blog/what-great-hackers-share) - HackerOne's perspective on what successful researchers share.
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - Free, hands-on web security training from the makers of Burp Suite.
- [HackerOne Hacker101](https://www.hacker101.com/) - Free video lessons plus a CTF that unlocks private program invites.
- [Awesome list of bug bounty cheatsheets](https://github.com/EdOverflow/bugbounty-cheatsheet) - EdOverflow's classic tip-and-payload reference.
- [Resources for Beginner Bug Bounty Hunters](https://github.com/nahamsec/Resources-for-Beginner-Bug-Bounty-Hunters) - NahamSec's curated starter kit.
- [The Bug Hunter's Methodology v4](https://www.bugcrowd.com/resources/webinars/the-bug-hunters-methodology-v4-recon/) - Jason Haddix's foundational recon methodology.

### Learning Platforms & Courses
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - Free, hands-on web security training from the makers of Burp Suite.
- [HackerOne Hacker101](https://www.hacker101.com/) - Free video lessons plus a CTF that unlocks private program invites.
- [HackTheBox](https://www.hackthebox.com/) - Vulnerable machine and lab environment with realistic targets.
- [HackTheBox Academy](https://academy.hackthebox.com/) - Structured paths from beginner to web and penetration-testing certifications.
- [TryHackMe](https://tryhackme.com/) - Guided rooms covering offensive and defensive security topics.
- [PentesterLab](https://pentesterlab.com/) - Web-application focused exercises with detailed write-ups.
- [Bugcrowd University](https://www.bugcrowd.com/hackers/bugcrowd-university/) - Free training modules covering vulnerability classes and methodology.
- [INE](https://ine.com/) - Practical penetration testing and bug bounty courses.
- [OffSec Courses](https://www.offsec.com/courses-and-certifications/) - Industry-standard offensive security certifications including OSWE for web.
- [PortSwigger API Security Academy](https://portswigger.net/web-security/api-testing) - Dedicated free API testing track.

### Books
- [Bug Bounty Bootcamp](https://nostarch.com/bug-bounty-bootcamp) - by Vickie Li. Practical end-to-end methodology and vulnerability walk-through.
- [Real-World Bug Hunting](https://nostarch.com/bughunting) - by Peter Yaworski. Disclosed-report-driven tour of real bugs.
- [The Web Application Hacker's Handbook, 2nd Edition](https://portswigger.net/web-security/web-application-hackers-handbook) - by Stuttard & Pinto. Foundational web hacking reference.
- [Hacking APIs](https://nostarch.com/hacking-apis) - by Corey J. Ball. Modern API offensive testing.
- [Black Hat GraphQL](https://nostarch.com/black-hat-graphql) - by Nick Aleks & Dolev Farhi. GraphQL-specific attack techniques.
- [The Hacker Playbook 3](https://www.thehackerplaybook.com/) - by Peter Kim. Red-team-flavored offensive playbook.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - Free, comprehensive testing methodology.
- [OWASP Mobile Application Security Testing Guide](https://mas.owasp.org/MASTG/) - Free mobile-equivalent of WSTG.
- [Web Hacking 101](https://leanpub.com/web-hacking-101) - by Peter Yaworski. Classic disclosed-bug walkthroughs (superseded by Real-World Bug Hunting).

### Cheatsheets & Methodologies
- [HackTricks](https://book.hacktricks.wiki/) - Encyclopedic offensive security wiki by Carlos Polop.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) - Curated payloads and bypasses for web vulnerabilities.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - Reference methodology for web app testing.
- [OWASP API Security Top 10](https://owasp.org/API-Security/) - Standard taxonomy for API vulnerabilities.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) - Foundational web vulnerability taxonomy.
- [PortSwigger XSS Cheat Sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet) - Maintained payload reference.
- [Bug Bounty Cheatsheet](https://github.com/EdOverflow/bugbounty-cheatsheet) - by EdOverflow. Tips, tricks, and payloads.
- [Can I take over XYZ?](https://github.com/EdOverflow/can-i-take-over-xyz) - Living list of services with subdomain-takeover potential.

### Tools

#### Recon
- [Subfinder](https://github.com/projectdiscovery/subfinder) - Fast passive subdomain enumeration via dozens of sources.
- [Amass](https://github.com/owasp-amass/amass) - In-depth attack-surface mapping and asset discovery.
- [Assetfinder](https://github.com/tomnomnom/assetfinder) - Lightweight subdomain finder by tomnomnom.
- [httpx](https://github.com/projectdiscovery/httpx) - Multi-purpose HTTP probing toolkit.
- [katana](https://github.com/projectdiscovery/katana) - Next-generation crawling and spidering framework.
- [naabu](https://github.com/projectdiscovery/naabu) - Fast port scanner written in Go.
- [gau](https://github.com/lc/gau) - Fetch known URLs from AlienVault, Wayback, Common Crawl, and URLScan.
- [waybackurls](https://github.com/tomnomnom/waybackurls) - Pull historical URLs from the Wayback Machine.
- [Chaos](https://chaos.projectdiscovery.io/) - ProjectDiscovery's curated subdomain dataset.
- [github-subdomains](https://github.com/gwen001/github-subdomains) - Mine GitHub for subdomains of a target.

#### Scanning & Fuzzing
- [Nuclei](https://github.com/projectdiscovery/nuclei) - YAML-template-driven vulnerability scanner.
- [ffuf](https://github.com/ffuf/ffuf) - Fast web fuzzer for content discovery and parameter brute-forcing.
- [feroxbuster](https://github.com/epi052/feroxbuster) - Recursive content discovery in Rust.
- [gobuster](https://github.com/OJ/gobuster) - Directory, DNS, and vhost brute-forcer.
- [Arjun](https://github.com/s0md3v/Arjun) - HTTP parameter discovery suite.
- [kiterunner](https://github.com/assetnote/kiterunner) - Contextual API endpoint discovery.
- [dirsearch](https://github.com/maurosoria/dirsearch) - Web path scanner.

#### Exploitation & Payloads
- [sqlmap](https://github.com/sqlmapproject/sqlmap) - Automatic SQL injection and database takeover.
- [dalfox](https://github.com/hahwul/dalfox) - Powerful XSS scanner and parameter analyzer.
- [interactsh](https://github.com/projectdiscovery/interactsh) - Out-of-band interaction harness for OAST testing.
- [tplmap](https://github.com/epinna/tplmap) - Server-side template injection detection and exploitation.
- [Commix](https://github.com/commixproject/commix) - Command-injection exploitation tool.
- [gf](https://github.com/tomnomnom/gf) - grep wrapper with reusable patterns for triaging output.
- [qsreplace](https://github.com/tomnomnom/qsreplace) - Replace query-string values for fuzzing pipelines.

#### Wordlists
- [SecLists](https://github.com/danielmiessler/SecLists) - The de facto wordlist collection for security testers.
- [Assetnote Wordlists](https://wordlists.assetnote.io/) - High-signal, regularly refreshed wordlists.
- [Jhaddix all.txt](https://gist.github.com/jhaddix/86a06c5dc309d08580a018c66354a056) - Classic merged DNS wordlist.

#### Recon Frameworks
- [reconftw](https://github.com/six2dez/reconftw) - All-in-one automated recon framework chaining dozens of tools.
- [Osmedeus](https://github.com/j3ssie/osmedeus) - Workflow engine for offensive security with reusable scan modules.
- [Axiom](https://github.com/pry0cc/axiom) - Dynamic, distributed cloud infrastructure for offensive operations.
- [Sn1per](https://github.com/1N3/Sn1per) - Automated pentesting framework with attack-surface management.
- [bbot](https://github.com/blacklanternsecurity/bbot) - Recursive OSINT and recon framework with a large module ecosystem.
- [Nemesis](https://github.com/SpecterOps/Nemesis) - Offensive data-enrichment and analysis pipeline by SpecterOps.

### Burp Suite & Caido Extensions
- [Burp Suite](https://portswigger.net/burp) - The de-facto web testing proxy. Community is free, Pro is paid.
- [Caido](https://caido.io/) - Modern alternative web security testing proxy.
- [Autorize](https://github.com/Quitten/Autorize) - Automated authorization testing extension for Burp.
- [ActiveScan++](https://github.com/PortSwigger/active-scan-plus-plus) - Extends Burp's active scanner with additional checks.
- [Turbo Intruder](https://github.com/PortSwigger/turbo-intruder) - High-volume request engine, ideal for race conditions.
- [Param Miner](https://github.com/PortSwigger/param-miner) - Hidden parameter and header brute-forcer.
- [Collaborator Everywhere](https://github.com/PortSwigger/collaborator-everywhere) - Inject Collaborator payloads into all in-scope traffic.
- [HTTP Request Smuggler](https://github.com/PortSwigger/http-request-smuggler) - Detect HTTP request-smuggling vulnerabilities.
- [Logger++](https://github.com/PortSwigger/logger-plus-plus) - Searchable, filterable request log.
- [JWT Editor](https://github.com/PortSwigger/jwt-editor) - Edit and attack JSON Web Tokens.

### Modern Topic Resources

#### API Security
- [OWASP API Security Top 10](https://owasp.org/API-Security/) - Authoritative API vulnerability taxonomy.
- [PortSwigger API Testing Academy](https://portswigger.net/web-security/api-testing) - Free hands-on API labs.
- [Hacking APIs](https://nostarch.com/hacking-apis) - Comprehensive book by Corey J. Ball.
- [PortSwigger GraphQL](https://portswigger.net/web-security/graphql) - Targeted GraphQL attack guide.
- [Black Hat GraphQL](https://nostarch.com/black-hat-graphql) - Book-length GraphQL offensive techniques.
- [Postman](https://www.postman.com/) - API request and collection tool used during testing.

#### Cloud Security
- [HackTricks Cloud](https://cloud.hacktricks.wiki/) - Cloud-pentesting wiki for AWS, Azure, GCP and Kubernetes.
- [Pacu](https://github.com/RhinoSecurityLabs/pacu) - AWS exploitation framework.
- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) - Vulnerable-by-design AWS lab.
- [Prowler](https://github.com/prowler-cloud/prowler) - Multi-cloud security best-practices auditor.
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) - Multi-cloud security auditing tool.
- [CloudFox](https://github.com/BishopFox/cloudfox) - Find exploitable attack paths in cloud infrastructure.
- [flaws.cloud](https://flaws.cloud/) - Hands-on AWS-misconfiguration CTF.
- [flaws2.cloud](https://flaws2.cloud/) - Sequel CTF covering attacker and defender perspectives.

#### Mobile Security
- [OWASP MASTG](https://mas.owasp.org/MASTG/) - Mobile Application Security Testing Guide.
- [Frida](https://frida.re/) - Dynamic instrumentation toolkit for native apps.
- [Objection](https://github.com/sensepost/objection) - Frida-powered runtime mobile-exploration toolkit.
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) - All-in-one mobile static and dynamic analysis framework.
- [jadx](https://github.com/skylot/jadx) - Decompiler for Android APKs.
- [apktool](https://github.com/iBotPeaches/Apktool) - Reverse-engineering tool for Android apps.

#### LLM / AI Security
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) - Authoritative LLM-vulnerability taxonomy.
- [PortSwigger Web LLM Attacks](https://portswigger.net/web-security/llm-attacks) - Free labs on prompt injection and LLM abuse.
- [Prompt Injection Primer (PIPE)](https://github.com/jthack/PIPE) - Joseph Thacker's primer on prompt-injection attacks.
- [Embrace The Red](https://embracethered.com/blog/) - Johann Rehberger's research blog on AI/LLM security.
- [HackerOne AI Safety](https://www.hackerone.com/ai-safety) - HackerOne's AI safety and bug bounty resources.

#### Web3 & Smart Contracts
- [Immunefi](https://immunefi.com/) - Leading Web3 bug bounty platform.
- [Solodit](https://solodit.cyfrin.io/) - Aggregated audit-finding database.
- [Secureum](https://www.secureum.xyz/) - Smart-contract security education.
- [Cyfrin Updraft](https://updraft.cyfrin.io/) - Free smart-contract security and auditing courses.
- [Code4rena](https://code4rena.com/) - Competitive auditing platform.
- [Sherlock](https://www.sherlock.xyz/) - Audit and bug-bounty platform with coverage guarantees.
- [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz/) - DeFi-themed CTF.
- [Ethernaut](https://ethernaut.openzeppelin.com/) - Solidity-based wargame from OpenZeppelin.

#### Subdomain Takeover
- [Can I take over XYZ?](https://github.com/EdOverflow/can-i-take-over-xyz) - Service-fingerprint database.
- [Subjack](https://github.com/haccer/subjack) - Subdomain takeover scanner.
- [Subzy](https://github.com/PentestPad/subzy) - Modern subdomain takeover detector.
- [A Guide to Subdomain Takeovers 2.0](https://www.hackerone.com/blog/guide-subdomain-takeovers-20) - Conceptual guide to the bug class.

#### SSRF
- [PortSwigger SSRF Academy](https://portswigger.net/web-security/ssrf) - Free SSRF labs and reference.
- [SSRFmap](https://github.com/swisskyrepo/SSRFmap) - SSRF fuzzer and exploitation tool.
- [Gopherus](https://github.com/tarunkant/Gopherus) - Generate gopher payloads for SSRF chains.

#### OAuth & JWT
- [PortSwigger OAuth Academy](https://portswigger.net/web-security/oauth) - Hands-on OAuth security labs.
- [PortSwigger JWT Academy](https://portswigger.net/web-security/jwt) - Hands-on JWT security labs.
- [jwt.io](https://jwt.io/) - JWT decoding and inspection tool.
- [JWT Editor](https://github.com/PortSwigger/jwt-editor) - Burp extension to attack JWTs.
- [Hacking the Cloud](https://hackingthe.cloud/) - Cloud-side identity-attack reference.

#### Race Conditions
- [PortSwigger Race Conditions Academy](https://portswigger.net/web-security/race-conditions) - Single-packet attack labs and theory.
- [Turbo Intruder](https://github.com/PortSwigger/turbo-intruder) - High-throughput tooling for race conditions.
- [Smashing the State Machine](https://portswigger.net/research/smashing-the-state-machine) - James Kettle's seminal race-condition research.

### Video Resources
- [NahamSec](https://www.youtube.com/@NahamSec) - Bug bounty methodology, recon, and live hacking.
- [STÖK](https://www.youtube.com/@STOKfredrik) - Storytelling-driven bug bounty content and interviews.
- [InsiderPhD](https://www.youtube.com/@InsiderPhD) - Beginner-friendly bug bounty and methodology.
- [IppSec](https://www.youtube.com/@ippsec) - HackTheBox walkthroughs with rigorous explanation.
- [LiveOverflow](https://www.youtube.com/@LiveOverflow) - Deep technical dives into vulnerabilities and CTFs.
- [John Hammond](https://www.youtube.com/@_JohnHammond) - CTFs, malware analysis, and offensive tutorials.
- [Farah Hawa](https://www.youtube.com/@FarahHawa) - Web hacking and bug bounty explainers.
- [zSeano](https://www.youtube.com/@zseano) - Bug-bounty walkthroughs and methodology.
- [Critical Thinking Podcast](https://www.youtube.com/@criticalthinkingpodcast) - Video versions of the podcast.
- [HackerOne](https://www.youtube.com/@Hacker0x01) - Live hacking event recordings and educational content.
- [Bugcrowd](https://www.youtube.com/@Bugcrowd) - Bug bounty webinars and Bugcrowd University.

### Podcasts & Newsletters
- [Critical Thinking - Bug Bounty Podcast](https://www.criticalthinkingpodcast.io/) - Justin Gardner, Joseph Thacker, and guests on technical bug-bounty topics.
- [Bug Bounty Reports Explained](https://www.bugbountyexplained.com/) - Grzegorz Niedziela's deep-dive write-ups in podcast and video form.
- [Intigriti Bug Bytes](https://www.intigriti.com/researchers/blog/bug-bytes) - Monthly community-powered newsletter and write-up roundup.
- [HackerOne Hacktivity](https://hackerone.com/hacktivity) - Stream of public disclosures across HackerOne programs.
- [PortSwigger Research](https://portswigger.net/research) - James Kettle's team's web-security research output.

### Blogs & Write-Ups
- [PortSwigger Research](https://portswigger.net/research) - Premier web-security research output.
- [Assetnote Research](https://www.assetnote.io/resources/research) - Attack-surface and pre-auth research.
- [ProjectDiscovery Blog](https://blog.projectdiscovery.io/) - Tooling-driven research from the ProjectDiscovery team.
- [HackerOne Hacktivity](https://hackerone.com/hacktivity) - Public disclosure stream across HackerOne programs.
- [InfoSec Write-Ups](https://infosecwriteups.com/) - Aggregated community write-ups on Medium.
- [samcurry.net](https://samcurry.net/) - High-impact-target research by Sam Curry.
- [hahwul.com](https://www.hahwul.com/) - dalfox author's research and notes.
- [Intigriti Blog](https://blog.intigriti.com/) - Researcher-focused tutorials and write-ups.
- [Bugcrowd Blog](https://www.bugcrowd.com/blog/) - Methodology, program insights, and platform updates.
- [HackerOne Blog](https://www.hackerone.com/blog) - Industry posts and program-side insight.
- [labs.detectify.com](https://labs.detectify.com/) - Detectify Labs research blog.
- [stephensclafani.com](http://stephensclafani.com/) - by Stephen Sclafani.
- [breaksec.com](https://www.breaksec.com/) - by Nir Goldshlager.
- [exploit.co.il/blog](http://exploit.co.il/blog/) - by Shai Rod.

### Communities
- [r/bugbounty](https://www.reddit.com/r/bugbounty/) - Subreddit for bug-bounty discussion.
- [r/netsec](https://www.reddit.com/r/netsec/) - Broader netsec aggregator.
- [Bugcrowd Discord](https://www.bugcrowd.com/community/) - Official Bugcrowd researcher community.
- [Critical Thinking Discord](https://www.criticalthinkingpodcast.io/) - Community for the podcast.
- [HackerOne Community](https://community.hackerone.com/) - Official HackerOne discussion.

### Platforms
- [HackerOne](https://hackerone.com/) - Largest crowdsourced security platform with both public and private programs.
- [Bugcrowd](https://bugcrowd.com/) - Major bug bounty platform with public, private, and managed services.
- [Intigriti](https://intigriti.com/) - European bug bounty platform with strong public-program presence.
- [YesWeHack](https://www.yeswehack.com/) - European bug bounty and vulnerability disclosure platform.
- [Synack](https://www.synack.com/) - Vetted-researcher platform for enterprise and government targets.
- [Cobalt](https://cobalt.io/) - Pentest-as-a-service platform with bug bounty offerings.
- [Immunefi](https://immunefi.com/) - Leading Web3 and smart-contract bug bounty platform.
- [HackenProof](https://hackenproof.com/) - Web3-focused bug bounty platform.
- [Open Bug Bounty](https://www.openbugbounty.org/) - Non-profit, coordinated-disclosure platform for website vulnerabilities.
- [Federacy](https://www.federacy.com/) - Bug bounty platform geared toward startups.
- [Hackrate](https://hckrt.com/) - European crowdsourced security testing platform.

## Aggregators

- [BountyHQ](https://bountyhq.secapps.com/)

## License

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Dheeraj Joshi](https://github.com/djadmin) has waived all copyright and related or neighboring rights to this work.
