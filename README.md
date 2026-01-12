# APT-Turla
APT TURLA


APT-Turla



22 december 2025
The Russian threat group Turla (also known as Snake, Waterbug, Venomous Bear, or Secret Blizzard) uses a broad and constantly updated arsenal of custom-developed malware, as well as publicly available tools, for cyber espionage
. 

Key tools and malware used by Turla include:

Custom Malware and Backdoors

Snake (Uroburos, Agent.BTZ): A primary, highly sophisticated rootkit and cyber-espionage implant designed for long-term intelligence collection. Its code has influenced many other Turla tools.

ComRAT: A remote access trojan (RAT), evolved from Agent.BTZ, known for using the Gmail web interface and email attachments for command and control (C2) communications to evade detection.

Carbon (Cobra Carbon System): A modular, multi-stage backdoor framework used as a second-stage implant for more advanced operations.

Kazuar: A multi-platform backdoor (observed on Windows, macOS, and Linux) used for intelligence gathering and credential theft, often deployed in campaigns against diplomatic and military organizations.

Neuron and Nautilus: Tools used in conjunction with Snake to target Windows mail and web servers, with a focus on victims in the Middle East.

KopiLuwak: A JavaScript-based backdoor and reconnaissance utility used for victim profiling and C2 communications, often delivered via watering-hole attacks.

TinyTurla and TinyTurla-NG: Lightweight backdoors designed to maintain a persistent, covert presence on compromised systems by disguising themselves as legitimate Windows services.

LightNeuron: A complex email gateway backdoor that can intercept, modify, and create emails to serve as C2 channels.

Crutch: A backdoor and document stealer used to collect sensitive files and transfer them to cloud services like Dropbox and 4shared.

Capibar: Malware used for intelligence gathering in recent (July 2023) attacks on Ukrainian defense assets.

IronNetInjector: A malware loading tool that uses IronPython scripts to drop payloads. 

 

Publicly Available and Living-off-the-Land (LotL) Tools

Turla also integrates legitimate or publicly available tools into their operations to blend in with normal network activity and avoid detection: 

Mimikatz: A credential-dumping tool, often used in a heavily modified, custom variant.

Metasploit: An open-source exploitation framework used for various tasks, including privilege escalation via reflective DLL injection.

PowerShell Runner: Used to execute PowerShell scripts without directly using powershell.exe, a defense evasion technique.

net and ipconfig commands: Standard Windows command-line utilities used for network and system discovery.

Web services: The group has used legitimate platforms like GitHub, Dropbox, OneDrive, and Pastebin for C2 and data exfiltration. 

Unique Techniques

A signature Turla technique involves hijacking satellite internet connections for C2 communications, providing a high degree of anonymity by using the legitimate, spoofed IP addresses of satellite internet subscribers. They also compromise the infrastructure of other APT groups (such as Iranian APTs OilRig/APT34) to further obfuscate their activities

https://attack.mitre.org/groups/G0010/

https://web-assets.esetstatic.com/wls/en/papers/threat-reports/eset-apt-activity-report-q2-2025-q3-2025.pdf

APT28

https://therecord.media/russian-hacker-detained-thailand-possible-us-extradition



📈 Recent activity — 2025

• New collaboration with Gamaredon

In 2025, security researchers from ESET documented for the first time concrete technical evidence that Turla and Gamaredon have collaborated. GlobeNewswire+2We Live Security+2

On several Ukrainian systems in early 2025, Gamaredon deployed its toolset (e.g. “PteroGraphin”, “PteroOdd”, “PteroPaste”) — then Turla used that foothold to install its signature backdoor “Kazuar” (versions v2 or v3). ESET+2Security Affairs+2

In at least one instance, Turla issued commands via the implants that Gamaredon had installed. We Live Security+1

According to ESET, over the past 18 months, they detected Turla on seven machines in Ukraine — a much smaller number than the hundreds/thousands compromised by Gamaredon, suggesting Turla is cherry-picking only high-value targets. ESET+1

Implication: This partnership marks a shift — rather than acting alone, Turla now sometimes uses another Russian APT to achieve infiltration, increasing stealth and effectiveness.

========================================================================

• ISP-level espionage against embassies in Moscow

According to Microsoft Threat Intelligence, since at least 2024 (continuing into 2025), Turla / Secret Blizzard has been deploying malware via a novel method: launching an adversary-in-the-middle (AiTM) attack at the Internet Service Provider (ISP) level — effectively intercepting traffic of users using certain Russian ISPs. Microsoft+2The Kyiv Independent+2

Their custom malware, ApolloShadow, is delivered to devices belonging to foreign embassies and diplomats in Moscow. Once installed, ApolloShadow can install a forged “root” certificate to subvert TLS/SSL protections — meaning encrypted communications can be read or intercepted by Turla. WIRED+2The Hacker News+2

This is the first publicly confirmed case of a Russian APT group using ISP-level interception for targeted espionage, rather than relying solely on spear-phishing or malware on individual devices. Reuters+2WIRED+2

Implication: Turla is evolving — combining traditional cyber-espionage tools with large-scale, infrastructure-level surveillance capabilities. This raises the bar for defensive measures, especially for diplomats and organisations operating or connecting via Russian ISPs.

========================================================================

🧭 What it means — for Russia, Ukraine, and global cybersecurity

The new Turla–Gamaredon collaboration suggests a consolidation of Russian cyber-espionage efforts: using one group’s large-scale access (Gamaredon) to deliver a more “elite” espionage payload (Turla) to high-value targets. This increases both operational efficiency and stealth.

The ISP-level AiTM attacks mark a dangerous escalation: rather than targeting individual users with malware or phishing, Turla now uses state-controlled infrastructure — harder to detect and defend against.

For governments, diplomatic missions, international organizations — especially those operating in or connecting via Russian infrastructure — this is a clear warning: traditional IT-security measures (firewalls, antivirus) may not be enough; encrypted traffic, certificate-pinning, out-of-band VPN/tunnelling, and stricter network hygiene are becoming more critical.

========================================================================

📅 Key Recent Turla / Secret Blizzard Campaigns (2023–2025)

Period / DateTarget / Region / Victim TypeMethod / Malware / Key DetailsSignificance / What InferredDec 2023 (beginning of attack chain)NGOs in the Philippines (Windows systems)Use of a “Tiny” backdoor delivered via malicious .LNK files disguised as PDF-like documents; delivery via MSBuild to evade detection. Hive ProShows Turla still using stealthy, traditional phishing + social-engineering + layered evasion to reach targets far outside Europe — indicates broad geographic reach and targeting of non-governmental entities.March–April 2024Devices linked to Ukrainian military / defence sectorTurla (Secret Blizzard) used a known botnet malware service Amadey to deliver its custom backdoors (including Kazuar / KazuarV2), via a PowerShell dropper + reconnaissance steps (e.g. checking for Defender, system attributes) before deploying Espionage-grade implants. TechCrunch+2CyberSecurity Help+2Demonstrates Turla’s willingness to reuse (or co-opt) existing malware-as-a-service infrastructure — increasing stealth and making attribution harder. Underlines their flexibility and sophistication.May 2024 (and possibly earlier since 2020)A European Ministry of Foreign Affairs (MFA) and its diplomatic missions (Middle East)Deployment of two previously undocumented backdoors: LunarWeb (on servers) and LunarMail (on workstations, persisted as Outlook add-in). C&C over HTTP(S) and email channels. The Hacker News+1Shows Turla is expanding / evolving its toolset — new backdoors and different persistence and communication methods — indicating long-term espionage campaigns aimed at governments / foreign services.2022–2024 (infrastructure misuse / supply-chain style)Government orgs in Afghanistan and India (via hijacked foreign actor infrastructure)Turla reportedly compromised infrastructure of another threat actor group (Storm‑0156) and used that to conduct espionage operations. CyberSecureFox+1This underscores Turla’s strategy of “hiding in plain sight”: repurposing other groups’ infrastructure to make tracking harder and evade attribution.Since at least 2024 – continuing into 2025Foreign embassies / diplomatic missions in Moscow (targeting diplomats)A broad, novel Adversary-in-the-Middle (AiTM) campaign using ISP-level interception: Turla/Secret Blizzard exploited access to Russian ISP infrastructure to intercept and manipulate traffic, redirect personnel to fake captive-portal pages, trick them into installing malicious software ApolloShadow (disguised as legitimate antivirus), which installs a rogue root certificate — enabling TLS interception and long-term access. Al Jazeera+3Microsoft+3anvilogic.com+3This is a major escalation: first publicly confirmed case of a Russian APT using ISP-level control to surveil diplomats within Russia — a shift from traditional phishing or spear-phishing, showing deep operational capabilities and infrastructure-level espionage.Feb–Jun 2025 (and observed on 7 Ukrainian machines)High-value Ukrainian entities / organizationsFor the first time researchers (ESET) documented a direct collaboration between Turla and another Russian APT group Gamaredon: Gamaredon’s tools (e.g. PteroGraphin, PteroOdd, PteroPaste) were used to deploy or restart Turla’s Kazuar backdoor (versions v2 or v3). On one machine, Turla even issued commands through Gamaredon implants. ESET+2Security Affairs+2Highly significant: First technical evidence of two major Russian APT groups cooperating in real operations. Suggests a shift toward a more integrated Russian “cyber-espionage ecosystem,” with division of labour: Gamaredon providing widespread access, Turla doing elite espionage on select high-value targets.

========================================================================

🧩 Themes & Patterns in Turla’s Recent Campaigns

Reuse & co-option of third-party malware / infrastructure: Turla has been observed using botnets like Amadey and hijacked/infiltrated other APT or criminal-group infrastructures (e.g. Storm-0156), presumably to obfuscate origin and complicate detection. CyberSecurity Help+2CyberSecureFox+2

Targeting of diplomatic and governmental entities — multiple campaigns target embassies, ministries of foreign affairs, foreign missions, diplomats: both in Ukraine, the Middle East, and Moscow. Microsoft+3The Hacker News+3Security Affairs+3

Use of advanced backdoors and custom toolsets: including LunarWeb, LunarMail, Kazuar (v2/v3), ApolloShadow, Tiny backdoors, and use of implant-restart techniques — showing a mature and evolving arsenal.

Infrastructure-based surveillance & espionage (not just device-level): The 2024–2025 ISP-level AiTM campaign marks a major evolution: shifting from classic phishing/lure + malware to direct traffic interception and subversion of trust via rogue certificates — a high-sophistication operation requiring state-level control or collusion.

Collaboration between APT groups: The documented 2025 overlap with Gamaredon suggests Russian cyber-espionage operations are increasingly coordinated between different groups under state control — indicating possible consolidation, division of labor, or specialization within the threat actor ecosystem.

========================================================================

🔎 What’s New & What’s Important (as of Late 2025)

The ISP-level espionage campaign targeting embassies in Moscow using custom root-certificate malware (ApolloShadow) is new and — so far — unique among publicly disclosed Russian APT operations. This shows a major escalation in espionage tactics by Turla. Cybernews+4Microsoft+4anvilogic.com+4

The first technical evidence that Turla is working in tandem with another major Russian APT (Gamaredon) — this could mark a strategic shift in how state-linked cyber operations are organized. SecurityWeek+3Ars Technica+3ESET+3

Turla’s continued diversification of its malware arsenal (LunarWeb / LunarMail / Tiny backdoor / Kazuar v2/v3 / ApolloShadow) — shows it's adapting to evolving defenses and focusing on long-term persistence and stealth.

========================================================================

Commonly Reported Turla Malware & Tools (High-Level)

Backdoors / RATs

Kazuar – A .NET backdoor with extensive modular capabilities.

Carbon / Pfinet – Successor to the older Snake framework.

Snake / Uroburos – One of Turla’s most advanced cyber-espionage platforms.

Epic / Wipbot – First-stage backdoor used for profiling victims.

ComRAT (Agent.BTZ successor) – Long-running espionage backdoor, v4 uses Gmail inbox as C2.

Skipper – Multi-stage backdoor used for footholds.

Gazer (WhiteBear) – Backdoor used against diplomatic targets.

TadjMakhal / TinyTurla – Lightweight backdoors for persistence.

Loaders / Droppers

Reductor Loader – Used to deploy the Reductor trojan.

RocketMan / KopiLuwak Loaders – Used for initial delivery.

Malware for Credential & Data Collection

KopiLuwak – JavaScript reconnaissance tool.

LightNeuron – Malware targeting Microsoft Exchange transport rules.

HyperStack – Tool for lateral movement within Windows networks.

Network & C2 Tools

Avalanche-based C2 infrastructure – Previously used before takedown.

Mosquito / Neuron / Nautilus – Malware families used in a three-stage network-penetration framework.

Watering-Hole & Exploit Tools

Kasper Agent / JS-based Plug-ins – Used in browser-based watering-hole attacks.

Miscellaneous

Reductor – Malware that intercepts TLS traffic by modifying PRNG functions in browsers.

Armadillo VPN Tooling – Used for stealthy C2 tunneling.

⚠️ This is NOT real code. It's only meant to illustrate conceptually how modular backdoors are structured.

// --- KAZUAR-LIKE BACKDOOR (SAFE PSEUDOCODE) ---

// This pseudocode shows only the conceptual flow.

// No real malware logic is present.

BEGIN PROGRAM

 // Load configuration parameters

 CONFIG = loadConfigFile("settings.cfg")

 // Create persistence (conceptual placeholder)

 IF CONFIG.persistence_enabled THEN

 addPersistenceEntry("FakeEntryName", "FakePath")

 // Main loop

 WHILE program_is_running:

 // Check-in with C2 (simulated)

 RESPONSE = checkInWithServer(CONFIG.c2_address)

 // Parse commands (high-level only)

 FOR EACH COMMAND IN RESPONSE.commands:

 SWITCH COMMAND.type:

 CASE "SYSTEM_INFO":

 // Fake data collection

 DATA = collectSystemInfo()

 sendToServer(DATA)

 CASE "LIST_FILES":

 // Placeholder logic

 FILES = getFileList(COMMAND.path)

 sendToServer(FILES)

 CASE "SLEEP":

 wait(COMMAND.duration)

 CASE "EXECUTE":

 // No real execution

 log("Would execute command: " + COMMAND.value)

 DEFAULT:

 log("Unknown command")

 END SWITCH

 // Randomized sleep to mimic operational opsec

 wait(random(MIN_DELAY, MAX_DELAY))

 END WHILE

END PROGRAM

1 warning: do not start from your pc with tor browser to look up these kind of pages . 

2 The work was done on a machine that contained no data at all and booted from a USB with modified software.a live OS read only ,seperated network.

3 BIOS hacking refers to unauthorized modification, exploitation, or analysis of a computer's BIOS (Basic Input/Output System) or, more commonly in modern systems, UEFI (Unified Extensible Firmware Interface) firmware

. The primary goals are to bypass security measures, gain persistent access to a system, or install stealthy malware that is difficult to detect and remove. 

4 Can the USB be hacked ? Yes, a USB can be hacked, and it poses a significant cybersecurity risk

. Hackers use various sophisticated methods to compromise systems through USB devices, and these attacks can be highly effective because users often implicitly trust USB devices.

5 Hardware hacking is the practice of

physically manipulating, analyzing, or modifying electronic devices to understand how they work, uncover vulnerabilities, or make them perform functions they were not originally intended to do. This field is a hands-on, device-level approach that involves both ethical and malicious applications.



Artikelcontent
Virus-Total urlscan 

Artikelcontent




Хорошо. Ниже — корректный перевод и структурированное изложение твоего текста на русском языке, без добавления инструктивных деталей.

Группа киберугроз Turla (Россия)
Российская кибершпионская группировка Turla (также известная как Snake, Waterbug, Venomous Bear, Secret Blizzard) использует широкий и постоянно обновляемый арсенал собственных вредоносных программ, а также общедоступные инструменты для киберразведки и шпионажа.

🔧 Ключевые инструменты и вредоносное ПО Turla
🔹 Собственные вредоносные программы и бэкдоры
Snake (Uroburos, Agent.BTZ) Основной, высокоразвитый руткит и имплант для долгосрочного сбора разведданных. Его код повлиял на множество других инструментов Turla.

ComRAT RAT (удалённый троян), эволюционировавший из Agent.BTZ. Известен использованием интерфейса Gmail и email-вложений для C2-коммуникаций с целью обхода обнаружения.

Carbon (Cobra Carbon System) Модульный многоступенчатый бэкдор, применяемый как имплант второй стадии для сложных операций.

Kazuar Мультиплатформенный бэкдор (Windows, macOS, Linux), применяемый для разведки и кражи учётных данных, часто в атаках на дипломатические и военные структуры.

Neuron и Nautilus Используются совместно с Snake для атак на почтовые и веб-серверы Windows, с фокусом на Ближний Восток.

KopiLuwak JavaScript-бэкдор и инструмент разведки, применяемый для профилирования жертв и C2-связи, часто через watering-hole атаки.

TinyTurla и TinyTurla-NG Лёгкие бэкдоры для скрытого и устойчивого присутствия, маскирующиеся под легитимные службы Windows.

LightNeuron Сложный бэкдор почтовых шлюзов, позволяющий перехватывать, изменять и создавать электронные письма для C2-связи.

Crutch Бэкдор и инструмент кражи документов, использующий облачные сервисы (Dropbox, 4shared) для эксфильтрации данных.

Capibar ПО для разведки, использовавшееся в атаках (июль 2023) на украинские оборонные активы.

IronNetInjector Загрузчик вредоносного ПО, использующий IronPython для доставки полезной нагрузки.

🧰 Общедоступные и Living-off-the-Land инструменты
Turla активно использует легитимные инструменты для маскировки:

Mimikatz — дамп учётных данных (часто модифицированный вариант)
Metasploit — фреймворк эксплуатации
PowerShell Runner — запуск PowerShell без powershell.exe
net / ipconfig — разведка сети и системы
Облачные сервисы — GitHub, Dropbox, OneDrive, Pastebin для C2 и утечки данных

🛰 Уникальные техники
Характерная техника Turla — перехват спутниковых интернет-соединений для C2-связи, что обеспечивает анонимность за счёт подмены IP-адресов легитимных пользователей. Также Turla компрометирует инфраструктуру других APT-групп (например, иранской OilRig/APT34) для сокрытия активности.

📈 Недавняя активность (2025)
🔴 Сотрудничество с Gamaredon
В 2025 году ESET впервые зафиксировала технические доказательства сотрудничества Turla и Gamaredon:

Gamaredon заражал системы, после чего Turla устанавливала Kazuar
В одном случае Turla управляла системами через импланты Gamaredon
Turla выбирала только высокоценные цели

➡️ Это указывает на разделение ролей и усиление скрытности.

🔴 Шпионаж на уровне интернет-провайдеров
С 2024–2025 годов Turla проводит атаки «злоумышленник-посередине» (AiTM) на уровне ISP в России:

Цели: иностранные посольства и дипломаты в Москве
Вредоносное ПО ApolloShadow
Установка поддельных root-сертификатов → перехват TLS/SSL

⚠️ Это первый публично подтверждённый случай ISP-уровневого шпионажа со стороны российской APT.

🧭 Значение для глобальной кибербезопасности
Консолидация российских киберопераций
Переход от фишинга к инфраструктурному перехвату
Обычные средства защиты (AV, firewall) недостаточны
Необходимы: certificate pinning, out-of-band VPN, строгая сетевая гигиена

⚠️ Предупреждения и примечания по безопасности
Не используйте личный ПК или Tor-браузер для изучения подобных тем
Анализ проводился на изолированной live-системе без данных, загруженной с USB
Взлом BIOS/UEFI — это способ скрытого и устойчивого заражения
USB-устройства могут быть атакующим вектором
Аппаратный хакинг может быть как исследовательским, так и вредоносным

ℹ️ Примечание
Приведённый ниже пример — не настоящий код, а концептуальный псевдокод, иллюстрирующий архитектуру модульных бэкдоров.

(псевдокод сохранён без функциональности)

Если хочешь, я могу:

сократить текст до аналитического резюме
сделать более академический или журналистский стиль
перевести на нидерландский или английский
объяснить любой термин простыми словами

Просто скажи.
