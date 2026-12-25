# Hacking groups
- **GRU Unit 26165 (APT28 / Fancy Bear)**: Credential theft, DNC/DCCC intrusions, stealing documents in spring 2016
- **GRU Unit 74455 (APT44 / Sandworm)**: Supporting the broader operation, including dissemination of stolen material
- **SVR Unit ??? (APT29 / Cozy Bear)**: entered the Democratic Party systems earlier, in 2015.

# Sources
1. [DOJ – Indictment of 12 Russian GRU officers (July 2018)](https://www.justice.gov/archives/opa/pr/grand-jury-indicts-12-russian-intelligence-officers-hacking-offenses-related-2016-election?utm_source=chatgpt.com).
2. [Mueller Report, Volume I (2019)](https://www.justice.gov/storage/report_volume1.pdf?utm_source=chatgpt.com): covers the hacking and the WikiLeaks relationship.
3. [Senate Intelligence Committee, Volume V (2020)](https://www.intelligence.senate.gov/sites/default/files/documents/report_volume5.pdf?utm_source=chatgpt.com): an extensive examination of the operation and its relationship with WikiLeaks.


# Russian evidence
## DOJ indictment of 12 Russians
### Names
- "Organization 1" = Wikileaks
- `@BaltimoreIsWhr` = "Baltimore Is Everywhere" = "Alice Donovan"
### Defendants
#### Fancy Bear
1. **Viktor Borisovich Netyksho** (Unit 26165 - Commanding officer)
2. **Boris Alekseyevich Antonov** (Unit 26165 - Phishing department supervisor)
3. **Dmitriy Sergeyevich Badin** (Unit 26165 - Assistant Supervisor to Antonov)
4. **Ivan Sergeyevich Yermakov** (Unit 26165 - Hacker in Antonov's department)
	1. Alternative names: Kate S. Milton, James McMorgans, and Karen W. Millen
	2. Hacks
		1. March 2016: hacked two email accounts, stole campaign documents released through DCLeaks
		2. May 2016: stole DNC emails released through Wikileaks
5. **Aleksey Viktorovich Lukashev** (Unit 26165 - Hacker in Antonov's department)
	1. Alternative names: Den Katenberg and Yuliana Martynova
	2. Hacks
		1. In 2016: sent spearphishing emails to Clinton Campaign
6. **Sergey Aleksandrovich Morgachev** (Unit 26165 - Malware department supervisor)
7. **Nikolay Yuryevich Kozachek** (Unit 26165 - Hacker in Morgachev's department)
	1. Alternative names: "kazak" and "blablabla1234565"
	2. Hacks
		1. April 2016: X-Agent malware developer
8. **Pavel Vyacheslavovich Yershov** (Unit 26165 - Hacker in Morgachev's department)
	1. Hacks
		1. 2016: X-Agent tester
9. **Artem Andreyevich Malyshev** (Unit 26165 - Hacker in Morgachev's department)
	1. Alternative names: 'djangomagicdev' and 'realblatr'
	2. Hacks
		1. 2016: monitored X-Agent malware on DCCC/DNC networks
#### Sandworm
1. **Aleksandr Vladimirovich Osadchuk** (Unit 74455 - Commanding officer)
2. **Aleksey Aleksandrovich Potemkin** (Unit 74455 - Network admin and infrastructure department supervisor)
3. **Anatoliy Sergeyevich Kovalev** (Unit 74455 - officer)


- Laws: 18 U.S.C. §§ 2, 371, 1030, 1028A, 1956 and 3551 et seq.
	- 18 U.S.C. § 2: Aiding and Abetting
	- 18 U.S.C. § 371: Conspiracy
	- 18 U.S.C. § 1030: Computer Fraud and Abuse Act - CFAA
	- 18 U.S.C. § 1028A: Aggravated Identity Theft
	- 18 U.S.C. § 1956: Money Laundering
	- 18 U.S.C. § 3551: General Sentencing Provisions
- Date: July 13, 2018
- Operation:
	- **Who**: 
		- Hackers
			- Fancy Bear: "had primary responsibility for hacking the DCCC and DNC, as well as the email accounts of individuals affiliated with the Clinton Campaign"
			- Sandworm: "assisted in the release of stolen documents through the DCLeaks and Guccifer 2.0 personas, the promotion of those releases, and the publication of anti-Clinton content on social media accounts operated by the GRU"
		- Victims
			- Volunteers and employees of the "Clinton Campaign"
			- DCCC/DNC
	- **Goal**: steal documents and stage releases of the stolen documents to interfere with the 2016 U.S. presidential election
	- **When**: 
		- Clinton Campaign hack: "Starting in at least March 2016"
		- DCCC/DNC Hack: "By in or around April 2016"
		- First document release: "Beginning in or around June 2016"
		- Continued operations: "through in or around November 2016"
	- **How**:
		- **Spearfishing**: Antonov, Badin, Yermakov, Lukashev used spearfishing to steal victims passwords, targeting over 300 individuals in the Clinton campaign, DCCC, and DNC.
			- Lukashev:
				- March 19, 2016: Lukashev sent a spearphishing email to John Podesta (chairman of the Clinton Campaign). Lukashev used the account "john356gh" on a URL shortening site (Bitly registered using `hi.mymail@yandex.com`) to create a fake Google security password reset link he embedded in the email. On March 21, the group gained access to Podesta's account after he clicked the link and stole over 50,000 emails from him.
				- March 19, 2016: Lukashev sent a spearphishing email to Robby Mook (Clinton campaign manager) and Jake Sullivan (Clinton senior foreign policy advisor). Lukashev used the account "john356gh" again. 
				- March 25, 2016: Lukashev used his same Bitly account to shorten URLs included in spear phishing emails sent to Victim 1 (Billy Rinehart - Clinton campaign volunteer) and Victim 2 (unnamed Clinton campaign aide).
				- Lukashev sent these emails from the Russia-based email account `hi.mymail@yandex.com` that he spoofed to appear to be from Google.
			- Yermakov: 
				- March 28, 2016: Lukashev and Yermakov researched the names of Victim 1 and 2 on social media sites. On April 6, they use this research to create an email account in the name of a known Clinton campaign member and use this account to send more spear phishing emails to the work account accounts of 30+ Clinton campaign employees. The email contained a link to a purported document titled "hillary-clinton-favorable-rating.xlsx" that redirected to a GRU website.
				- Continued operations: The Antonov group continued spearfishing throughout the summer including an attempt on July 27 for the first time targeting email accounts at a domain hosted by a 3rd party provider (`hrcoffice.com`) and used by Clinton's personal office. Around the same time they targeted 76 email addresses of the Clinton campaign domain.
		- Recon
			- March 15, 2016: Yermakov recon on DNC network and OST research on the DNC, Democratic Party, and Hillary Clinton.
			- April 17, 2016: Yermakov recon on DCCC network.
		- DCCC Intrusion
			- April 12, 2016: Fancy Bear gains access to DCCC Network using stolen credentials from "DCCC Employee 1" (Unknown staffer) did they obtain from a spearfishing link from her on April 6.
			- April 14, 2016: Fancy Bear uses X-Agent for key log and screen shooting "DCCC Employee 1's" computer activity
			- April 22, 2016: Fancy Bear uses X-Agent for key log and screen shooting "DCCC Employee 2's" computer activity (including DCCC banking information)
		- DCCC Persistence
			- April-June 2016: Fancy Bear installs multiple versions of X-Agent malware on 10+ DCCC computers
			- May-June 2016: instances of Fancy Bear clearing event logs from DNC computers and the AMS panel to hide their tracks.
			- May 2016: both DCCC and DNC became aware they were hacked and hired CrowdStrike ("Company 1") to identify the extent of the intrusions
			- June 2016: CrowdStrike took steps to exclude intruders from the networks but a Linux-based version of X-Agent, programmed to communicate with the GRU-registered domain linuxkrnl.net, remained on the DNC network until in or around October 2016.
			- May 31, 2016: Yermakov searched for open-source information about CrowdStrike and its reporting on X-Agent and X-Tunnel. 
			- June 1, 2016: Fancy Bear attempted to delete traces of their presence on the DCCC network using the computer program CCleaner
			- June 14, 2016: Fancy Bear registered the domain actblues.com, which mimicked the domain of a political fundraising platform that included a DCCC donations page. Shortly thereafter, they used stolen DCCC credentials to modify the DCCC website and redirect visitors to the actblues.com domain
			- June 20, 2016: after CrowdStrike disabled X-Agent on the DCCC network, Fancy Bear spent over seven hours unsuccessfully trying to connect to X-Agent and the DCCC network using old stolen credentials.
		- DCCC Exfiltration:
			- April 15, 2016: Fancy Bear searched one DCCC computer for terms that included “hillary,” “cruz,” and “trump,” copied select DCCC folders (including "Benghazi Investigations"), and targeted computers containing opposition research and field operation election plans.
			- April 22, 2016: Fancy Bear transfers multiple gigabytes of compressed DNC data to a GRU leased computer in Illinois using X-Tunnel.
			- April 28, 2016: Fancy Bear transfers DCCC data to the same GRU-leased computer in Illinois using X-Tunnel.
		- DNC intrusion
			- April 18, 2016: Fancy Bear uses X-Agent to steal credentials of a DCCC employee who had DNC network access. 
			- April to June 2016: In April Fancy Bear set up X-Agent on the DNC network and by June they had access to 33 DNC computers.
		- DNC exfiltration
			- May 25-June 1, 2016: Fancy Bear hacked the DNC Microsoft Exchange Server and stole thousands of emails from the work accounts of DNC employees. During that time, Yermakov researched Microsoft Exchange Server PowerShell commands.
	- **Malware and tools**
		- X-Agent: 
			- Used to monitor individual employees computers, steal passwords, maintain network access
			- "AMS" panel: A GRU lease server located in Arizona that X-Agent Transmitted DCCC information to
				- Kozachek and Malyshev both logged in to the AMS panel to use X-Agent for key logging and screenshotting.
				- Middle Server: Kozachek and Yershov set up an overseas proxy between X-Agent in the AMS panel to obscure the traffic.
		- X-Tunnel:
			- Used to move stolen documents outside DCCC and DNC networks through encrypted channel
			- 
	- Document releases
		- Used fictitious online personas, including DCLeaks and Guccifer 2.0.
		- **DCLeaks**
			- April 19, 2016: after attempting to register the domain `electionleaks.com`, Fancy Bear registered the domain `dcleaks.com` through a service that anonymized the registrant. Used funds from an account at an online cryptocurrency service they also used to lease of a virtual private server registered with the operational email account `dirbinsaabol@mail.com`. This email account was also used to register the `john356gh` URL-shortening account used by Lukashev for spear phishing.
			- June 8, 2016: 
				- Fancy Bear launched `dcleaks.com` website (falsely claimed on the site it was started by "American hacktivists")
				- Sandworm created a DCLeaks Facebook page using a preexisting social media account under the fictitious name "Alice Donovan." They also used other fake social media accounts with names such as "Jason Scott" and "Richard Gingrey" to promote the DCLeaks website (accessed these accounts from computers managed by Potemkin)
				- Sandworm creates `@dcleaks_` Twitter account from the Potemkin machine. They used the same computer to operate the Twitter account `@BaltimoreIsWhr` (encouraged audience to “\[j]oin our flash mob” opposing Clinton and used the hashtag `#BlacksAgainstHillary`).
			- June-November 2016: Fancy Bear/Sandworm uses DCLeaks to release emails stolen from the Clinton campaign and also released documents they had stolen in other spearphishing operations, including those they had conducted in 2015 that collected emails from Republican Party individuals.
			- March 2017: `dcleaks.com` is shut down (site had received over one million page views).
		- Guccifer 2.0.
		
	- Notes:
		- Spear phished Democratic campaign employees and volunteers.
		- Stole usernames and passwords.
		- Compromised DCCC and DNC networks.
		- Installed malware to capture keystrokes and monitor computers.
		- Stole emails and other documents.
		- Created fake online identities to distribute the stolen material.
		- Used cryptocurrency and international proxy infrastructure to conceal their identities.
## GRIZZLY STEPPE
- December 2016 joint analysis report
## Mueller investigation
- Independently documented the Russian hacking
- Concluded that GRU officers hacked the Clinton campaign, DNC, and DCCC, then distributed stolen material through DCLeaks, Guccifer 2.0, and WikiLeaks
## Senate Intelligence Committee
- multiyear investigation and published five volumes examining Russian interference.
- Findings:
	- GRU officers hacked the DNC and DCCC.
	- They compromised John Podesta's email account and other Democratic officials' accounts.
	- They stole politically sensitive material.
	- They distributed the material through GRU-controlled personas and WikiLeaks.
	- Putin directed the broader operation.

# Leakers
## Guccifer 2.0 and DCLeaks
- GRU created fake identities to distribute the stolen material.
- WikiLeaks received and published stolen material originating from the Russian operation.

## WikiLeaks
- Julian Assange repeatedly denied that the DNC material came from Russian intelligence
- He suggested that the source was an insider and made statements implying that former DNC employee Seth Rich might have been connected to the leak (became the foundation for the Seth Rich conspiracy theory)
- However, there was no reliable evidence that Rich provided the emails to WikiLeaks
- Mueller investigation examined this alternative explanation and found: Guccifer 2.0 communicated with WikiLeaks, DCLeaks communicated with WikiLeaks, WikiLeaks received stolen documents, file metadata and transfer-related evidence connected material published by WikiLeaks to material obtained during the Russian hacking operation.
- The Mueller investigation established that the GRU obtained the documents and that WikiLeaks published them. It also found evidence connecting the GRU's personas to WikiLeaks.
- The Senate Intelligence Committee subsequent 2020 report concluded that the GRU provided stolen material to WikiLeaks as part of the broader Russian hack-and-leak operation.
- January 2017 Intelligence Community Assessment also concluded, with high confidence, that the GRU used Guccifer 2.0, DCLeaks, and WikiLeaks to release information obtained through its cyber operations.
