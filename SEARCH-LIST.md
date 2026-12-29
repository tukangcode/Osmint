# 🔎 OSMIL Source Hunt List (Working Document)

> **Purpose:** Everything worth finding for the "build-your-own-army" buildout — doctrine, ground track, aviation/UAS track, video channels, and laws. Sources you find get dropped into the slots marked `🔎 **Needed:**` in the other files. When a slot is filled, tick it here and (optionally) delete this file before merging, or keep it as the standing backlog.
>
> **Source rules (from [CONTRIBUTING.md](CONTRIBUTING.md)):** official government portals, accredited orgs, museums, public archives, or respected educational channels. Unclassified / public-domain only. No pirated PDFs, no paywall bypasses.

---

## A. Doctrine — American Way

- [ ] Confirm current UAS doctrine designations on APD: search `site:armypubs.army.mil unmanned aircraft systems` — verify the FM 3-04-series UAS number and the status of **ATP 3-04.64** (*Multi-Service TTP for Tactical Employment of UAS*).
- [ ] Armor/cavalry doctrine: search APD for the armored brigade and cavalry squadron ATP/TC numbers (armor + recon).
- [ ] Field artillery: search APD for the current FM/ATP field artillery + fire support designations.
- [ ] Declassified crew manuals on **DTIC** (`discover.dtic.mil`): search `tank crew manual`, `small arms training film declassified`.
- [ ] Video: **Forces TV** (military aviation/land ops channel) — verify handle and add to MEDIA.md.
- Example queries: `US Army cavalry scout doctrine ATP`, `DTIC declassified tank manual TM 9`, `armypubs unmanned aircraft systems ATP`.

**Goes into:** `doctrine/american.md`, `curriculum/ground.md`, `curriculum/aviation.md`, `MEDIA.md`

## B. Doctrine — Russo-Ukrainian Way

- [ ] **Ukraine MoD** English site/newsroom (`mod.gov.ua/en`) — find the official YouTube/channel handle for footage + doctrine releases.
- [ ] **Army of Drones** — official portal URL + the "Army of Drones Bonus" points-system page (government project by MinDigital Transformation + MoD).
- [ ] **Brave1** defense-tech cluster (`brave1.ua`) — verify and grab a link or two on the drone procurement pipeline.
- [ ] **ISW** (Institute for the Study of War) — search `Institute for the Study of War` to confirm the site URL; pick 2–3 campaign analyses on drone warfare.
- [ ] **RUSI** (`rusi.org`) — search for RUSI papers on FPV drones / attrition warfare.
- [ ] **Military Review** (US Army University, `militaryreview.army.mil`) — search `drone`, `Russia Ukraine doctrine`, `kill web`.
- [ ] **Defense Express** (`defenseexpress.com.ua`) — Ukrainian defense analysis; verify scope fit.
- [ ] Soviet legacy: search DTIC / archives for `Soviet deep operations doctrine`, `deep battle declassified` for the classical root of the Russian school.
- Example queries: `Army of Drones Ukraine official site`, `Brave1 defense cluster drones`, `Ukrainian battalion UAV company structure`, `Russian battalion tactical group doctrine analysis`.

**Goes into:** `doctrine/russo-ukrainian.md`, `curriculum/aviation.md` (FPV/tactical UAS modules), `MEDIA.md`

## C. Doctrine — Middle East Way

- [ ] **IDF** — verified: `idf.il/en` + `youtube.com/@IsraelDefenseForces`. Hunt: IDF conceptual/doctrinal documents (search `IDF doctrine concept document`, `IDF ground forces doctrine urban`), Iron Dome layered-defense explainers.
- [ ] **INSS** (Institute for National Security Studies, Israel) — search `INSS Israel think tank` for the URL; grab 1–2 briefs on drones/air defense.
- [ ] **Turkey (TSK)** — find the official Turkish Armed Forces channel/site; Turkish drone (Baykar) ecosystem coverage.
- [ ] **Gulf states** — Saudi / UAE / Qatar air force official channels; "local military manufacturing" programs (e.g., Saudi Vision 2030 defense offset).
- [ ] Regional lessons: `Azerbaijan Armenia 2020 drone lessons`, `Red Sea Houthi drone anti-ship missile analysis` — pick reputable open analyses.
- Example queries: `IDF loitering munition history`, `Israel UAV pioneer Heron Searcher`, `Gulf air force modernization drones`.

**Goes into:** `doctrine/middle-east.md`, `MEDIA.md`

## D. Doctrine — Asian Way

- [ ] **China (PLA)** — verify `eng.chinamil.com.cn` (China Military Net English) + PLA Daily; search `PLA informatized warfare`, `PLA combined arms brigade reform`, `China drone swarm production` (Wing Loong / CH series).
- [ ] **Japan (JGSDF)** — verified: `@JGSDFchannel` + `mod.go.jp/gsdf`. Hunt: Type 16/Type 10 mobility articles, JGSDF drone integration news.
- [ ] **India** — verified: `@ADGPIINDIANARMY` + `indianarmy.nic.in`. Hunt: Make-in-India defense manufacturing, SapperScout UGV, TAARA humanoid robot (news coverage OK).
- [ ] **South Korea** — verify `mnd.go.kr` (MND) and find the KDF official channel; K2/K9 export stories.
- [ ] **Singapore** — verify `mindef.gov.sg` (MINDEF); search `Singapore Total Defence drone`, `SAF unmanned systems`.
- Example queries: `PLA rocket force doctrine`, `K2 Black Panther combined arms`, `Singapore MINDEF drone integration`.

**Goes into:** `doctrine/asia.md`, `MEDIA.md`

## E. Doctrine — Indonesian / Domestic Way

- [ ] **TNI AU** — search `TNI AU YouTube official` (Angkatan Udara channel handle) + `tni-au.mil.id`.
- [ ] **Kemhan / Lemhannas** — verify `kemhan.go.id` and Lemhannas site; hunt public doctrine papers: `Sishankamrata`, `Sripoc sentra rakyat geo bangsa`, `Wawasan Nusantara`, `Ipoleksosbudhankam`, `ALut Army Aviation Land TNI AD`.
- [ ] **Jurnal Yudhagama** — verified hosted on `tniad.mil.id`; collect 3–5 PDFs on doctrine/leadership/territory.
- [ ] **Industry** — verify **Pindad** (`pindad.com`: Anoa, Pusa, Harimau) and **PTDI** exact site; local UAS startups/competitions (`kompetisi drone Indonesia`, `VTOL Indonesia startup`).
- [ ] **Drone regs** — find the official **CASR Part 107 (PM 63/2021)** PDF + **PM 37/2020** on `dephub.go.id`; find the exact **SIDOPI** registration portal URL (a third-party blog calls it "SIDOPI GO").
- Example queries: `Sishankamrata sistem pertahanan rakyat semesta dokumen`, `doktrin ALut TNI AD pdf`, `regulasi drone Indonesia CASR 107 pdf`, `Jurnal Yudhagama TNI AD pdf`.

**Goes into:** `doctrine/indonesia.md`, `LAWS.md` (UAS section), `MEDIA.md`

## F. Ground Track Materials (`curriculum/ground.md`)

- [ ] APD: verify TC numbers for **M249 / M240 machine guns**, **mortars**, **ATGM/anti-armor** (search `site:armypubs.army.mil TC 3-22` series).
- [ ] Infantry platoon/squad tactics manual (search `infantry rifle platoon squad TC armypubs`).
- [ ] Field fortifications manual (search `army field fortifications TC manual`).
- [ ] Call for fire / target handoff reference (search `call for fire 9-line army`).
- [ ] Declassified armor films: search NARA / PeriscopeFilm / FedFlix for `Patton tank training film`, `M48 M60 crew drill`.
- [ ] Patrol operations + land nav practice maps (USGS topo already listed; find free quad maps for your own area).

## G. Aviation / UAS Track Materials (`curriculum/aviation.md`)

- [ ] **FAA Part 107** official page (`faa.gov/uas`) + a current knowledge-test study guide; confirm the test is still the same format.
- [ ] **FAA handbooks** — verify current editions: *Pilot's Handbook of Aeronautical Knowledge* (FAA-H-8083-25) and *Airplane Flying Handbook* (FAA-H-8083-3) on `faa.gov`.
- [ ] **EASA** drone categories page (EU rules, for comparison).
- [ ] **Indonesia CASR 107** official PDF (see section E).
- [ ] FPV education channels — verify handles: **Joshua Bardwell** (FPV builds/piloting), **UAV Coach** (UAS business/ops education), **Mr. Steele** (FPV cinematography).
- [ ] Mapping/GIS tutorials (orthophotos from drone imagery) — pick one reputable free/official source.
- [ ] Already verified this round: **ATP 3-04.64**, TRADOC paper **No.26-1148** (*Integrating sUAS and Loitering Munitions into Company and Below*, Apr 2026), **C-sUAS Reference Guide** (2023), Military Review Jul–Aug 2025 *Unmanned Aircraft and the Revolution in Operational Warfare*.

## I. Equipment Operation Links (`EQUIPMENT.md`)

- [ ] **Field kitchen / mobile catering** — search `DVIDS field kitchen mobile kitchen army` (US) and `TNI AD dapur umum lapangan` (Indonesia); [American Red Cross mobile feeding](https://www.redcross.org/) already seeded.
- [ ] **Water purification / field power / shelters / laundry** — search `army water purification video`, `field generator army clips`, `army field shower sanitation`.
- [ ] **Boats** — US Navy RIB/patrol boat + LCAC clips (✅ channel seeded; find the actual videos); TNI AL channel/site (`TNI AL YouTube official`, `tni-al.mil.id`); Turkey/Gulf fast-boat content.
- [ ] **Tanks by nation** — K2 (Korea MND/KDF 🔎), Leopard 2 (Bundeswehr 🔎), Challenger (British Army 🔎), T-64/T-72 retrofit (Ukraine MoD 🔎); Merkava/Arjun/Type 10 already have official channels.
- [ ] **Indonesian platforms** — Pindad official (Anoa, Maung, Harimau): verify `pindad.com` URLs; PTDI site.
- [ ] **Engineering** — bridging, dozer, obstacle clips: `army bridging operations video`, `dozer fighting position digging`.
- [ ] **European channels** — British Army, Bundeswehr, Armée de Terre official YouTube (verify handles).
- [ ] **Turkey** — TSK official channel; Baykar/Bayraktar TB2 ecosystem videos.

## J. Warfare Guide Sources (`WARFARE.md`)

- [ ] **Search & destroy + air assault clips** — `US Army search and destroy exercise video`, `air assault helicopter DVIDS clip`.
- [ ] **Field kitchen / water purification / arsenal-depot clips** — `DVIDS field kitchen mobile kitchen army`, `TNI AD dapur umum lapangan`, `army water purification video`, `US Army supply depot operations video`, `TNI AD Alpal depot`.
- [ ] **USA faction** — `US Army squad platoon exercise video`, `US Army logistics convoy DVIDS`.
- [ ] **Ukraine/Russia** — `Ukraine trench fortification defense video`, `Ukraine FPV strike analysis`, `Russian battalion tactical group exercise`.
- [ ] **Syria/Sudan** — `Syria conflict tactics analysis`, `Sudan SAF RSF conflict analysis Khartoum`.
- [ ] **Libya** — `Libya conflict analysis urban warfare`, `Libya National Army GNA analysis`.
- [ ] **TNI insurgency** — `TNI counterinsurgency DOM operations`, `TNI Kodam territorial structure`, `Jurnal Yudhagama counterinsurgency paper`.
- [ ] **Unit composition references** — `squad platoon company battalion regiment division sizes army manual`.

## K. Budget Arms Guide Sources (`ARMS.md`)

- [ ] **Surplus dealer links per class** — `M1 Garand surplus for sale`, `AKM surplus dealer`, `Mosin Nagant surplus`, `Lee-Enfield No4 for sale`, `FN FAL surplus`, `HK G3 surplus`, `Carcano M91 for sale`, `Pindad SS2 V-80 Indonesia`.
- [ ] **Review / price-guide videos** — `Forgotten Weapons Mosin`, `Forgotten Weapons AK`, `best cheap surplus rifle 2026`, `surplus rifle price guide`.
- [ ] **Current price-guide site** — `surplus rifle price guide 2026`.
- [ ] **Ammo availability check** — `7.62x39 ammo price`, `.30-06 ammo price`, `7.62x54R ammo price`, `9x18 Makarov ammo`.

## H. Where Each Find Goes (quick map)

| Find type | Drop it into |
| :--- | :--- |
| Doctrine paper / manual / concept doc | matching `doctrine/<school>.md` → "Canonical Sources" |
| Equipment operation video / link (weapon, vehicle, boat, drone, utility) | matching row in `EQUIPMENT.md` |
| Warfare guide source (clip, analysis, manual) | matching slot in `WARFARE.md` |
| Budget arms list / dealer / review link | matching slot in `ARMS.md` |
| Official YouTube channel | `MEDIA.md` → matching country section |
| Gun/tank/UAS training film or tutorial | `MEDIA.md` + matching `curriculum/*.md` module |
| Law / regulation (firearms, UAS, radio) | `LAWS.md` |
| YouTube channel or video for a specific module | the `🔎 Needed:` line inside that module |

---

[← Back to Main OSMIL Index](README.md) | [Doctrine Hub →](DOCTRINE.md) | [Curriculum →](CURRICULUM.md)
