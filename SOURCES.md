# Sources — Canadian Privacy Scan

A record of where this scan's information comes from. It has three parts:

1. **Monitored sources**: where each update looks for new developments.
2. **Cited in the current edition**: every source linked on the live page, rebuilt from `scan.json` by `python3 tools/sources.py`.
3. **Update log**: one row per update, recording what was checked and what changed.

Older editions' sources stay in the git history of this file.

## 1. Monitored sources

### Primary sources (cite these first)

| Source | What to check |
|---|---|
| [LEGISinfo](https://www.parl.ca/legisinfo) | Federal bill stages (C-36, C-34, C-22, new privacy, AI, cyber or online-safety bills) |
| [openparliament.ca](https://openparliament.ca) | Bill summaries and debate dates (backup when LEGISinfo won't load) |
| [Office of the Privacy Commissioner of Canada](https://www.priv.gc.ca) | News releases, reports of findings, guidance, advice to Parliament |
| [Commission d'accès à l'information du Québec](https://www.cai.gouv.qc.ca) | News, decisions, sanctions, guidance |
| [OIPC British Columbia](https://www.oipc.bc.ca) | Investigation reports, orders, guidance |
| [OIPC Alberta](https://oipc.ab.ca) | Investigation reports, orders, guidance |
| [IPC Ontario](https://www.ipc.on.ca) | Guidance, decisions (PHIPA, FIPPA/MFIPPA) |
| [Supreme Court of Canada](https://www.scc-csc.gc.ca) | Pending: *Facebook v. Privacy Commissioner* (No. 41538) |
| [CanLII](https://www.canlii.org) | Appellate privacy decisions, class action certification rulings |
| [ISED](https://ised-isde.canada.ca) | AI and privacy policy, consultations |
| [Treasury Board Secretariat](https://www.canada.ca/en/treasury-board-secretariat.html) | Privacy Act modernization |
| [Canada Gazette](https://gazette.gc.ca) | Regulations and coming-into-force orders |

### News (use to spot developments; cite only when no primary source exists)

| Source | Notes |
|---|---|
| [The Globe and Mail](https://www.theglobeandmail.com) | Canadian technology, politics and business coverage. Paywalled. |
| [The Washington Post](https://www.washingtonpost.com) | US technology coverage affecting Canadian privacy (cross-border platforms, AI companies). Paywalled. |

### Secondary analysis (used when no primary source is published)

Law firm bulletins (e.g., Fasken, Osler, Bennett Jones, McCarthy Tétrault, Blakes, Gowling WLG) and IAPP. Prefer the regulator's own document when it exists.

## 2. Cited in the current edition

<!-- cited:start -->
_Generated from `scan.json` (current to 2026-12-30). Do not edit by hand._

### Monthly brief

- **Lawful access is now law, but not yet in force.**
  - [LEGISinfo: C-22 (Royal Assent Dec. 16)](https://www.parl.ca/legisinfo/en/bill/45-1/c-22)
  - [Lawful Access Act, 2026 (assented text)](https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/royal-assent)
- **Two large breaches to watch: Alberta's government and Bell.**
  - [Government of Alberta: cybersecurity incident](https://www.alberta.ca/cybersecurity-incident)
  - [OPC news release (Dec. 17, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261217/)
- **Clearview AI has now lost at Alberta's top court too.**
  - [2026 ABCA 400 (Alberta Court of Appeal)](https://www.albertacourts.ca/docs/default-source/ca/2026abca0400.pdf?sfvrsn=fb9da782_1)
  - [Alberta OIPC release (Dec. 10, 2026)](https://oipc.ab.ca/alberta-court-of-appeal-upholds-information-and-privacy-commissioners-order-regarding-clearview-ai/)
- **The new privacy and online safety bills carry into 2027.**
  - [LEGISinfo: Bill C-36](https://www.parl.ca/legisinfo/en/bill/45-1/c-36)
  - [CHPC study page (briefs)](https://www.ourcommons.ca/Committees/en/CHPC/StudyActivity?studyActivityId=13668976)
  - [OPC Children's Privacy Code](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261020/)

### Items

- **Alberta government breach may affect up to about 350,000 people** · AB · 2026-12-22 · last checked 2026-12-30
  - Citation: Government of Alberta, Cybersecurity incident (updated Dec. 22, 2026); Alberta OIPC statement, Dec. 17, 2026.
  - [Government of Alberta: cybersecurity incident](https://www.alberta.ca/cybersecurity-incident)
  - [Alberta OIPC statement (Dec. 17, 2026)](https://oipc.ab.ca/alberta-information-and-privacy-commissioner-statement-on-the-cyberattack-experienced-by-government-of-alberta/)
- **Privacy Commissioner investigates Bell Canada breach involving reported use of AI** · FED · 2026-12-17 · last checked 2026-12-29
  - Citation: OPC news release, Dec. 17, 2026.
  - [OPC news release (Dec. 17, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261217/)
- **Bill C-22: the lawful access law has passed; key parts are not yet in force** · FED · 2026-12-16 · last checked 2026-12-29
  - Citation: Lawful Access Act, 2026, S.C. 2026, c. 34 (former Bill C-22).
  - [LEGISinfo: C-22 (Royal Assent Dec. 16)](https://www.parl.ca/legisinfo/en/bill/45-1/c-22)
  - [Lawful Access Act, 2026 (assented text)](https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/royal-assent)
  - [Senate Debates, Dec. 14, 2026](https://sencanada.ca/en/content/sen/chamber/451/debates/114db_2026-12-14-e)
  - [OPC statement to Senate SECD (Nov. 2, 2026)](https://www.priv.gc.ca/en/opc-actions-and-decisions/advice-to-parliament/2026/parl_261102/)
- **PowerSchool breach: company meets its federal commitments; school boards faulted on vendor oversight** · MULTI · 2026-12-10 · last checked 2026-10-04
  - Citation: OPC news release, Dec. 10, 2026; Ontario IPC and Alberta OIPC reports (Nov. 18, 2025); NL OIPC Report P-2026-001.
  - [OPC news release (Dec. 10, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261210/)
  - [NL OIPC release](https://www.gov.nl.ca/releases/2026/oipc/0512n01/)
  - [The Logic](https://thelogic.co/briefing/privacy-commissioners-castigate-school-boards-responses-to-powerschool-cyberbreach/)
- **Clearview AI loses in Alberta, BC and Quebec courts: scraping faces from the web broke privacy law** · MULTI · Feb, Oct & Dec 2026 · last checked 2026-10-22
  - Citation: Clearview AI Inc v Alberta (Information and Privacy Commissioner), 2026 ABCA 400 (Dec. 4, 2026); Clearview AI Inc. v. British Columbia (Information and Privacy Commissioner), 2026 BCCA 67 (Feb. 18, 2026); Court of Québec decision upholding CAI order (reported Oct. 16, 2026). Alberta PIPA, SA 2003, c. P-6.5; BC PIPA, SBC 2003, c. 63; Quebec Private Sector Act, CQLR c. P-39.1.
  - [2026 ABCA 400 (Alberta Court of Appeal)](https://www.albertacourts.ca/docs/default-source/ca/2026abca0400.pdf?sfvrsn=fb9da782_1)
  - [Alberta OIPC release (Dec. 10, 2026)](https://oipc.ab.ca/alberta-court-of-appeal-upholds-information-and-privacy-commissioners-order-regarding-clearview-ai/)
  - [Dentons/DWW summary](https://www.dww.com/articles/clearview-ai-breached-bc-privacy-law-appeal-court-holds)
  - [CAI: Court of Québec upholds order (French)](https://www.cai.gouv.qc.ca/actualites/clearview-ai-lordonnance-de-la-commission-confirmee-par-la-cour-du-quebec)
  - [Court of Québec decision (SOQUIJ)](https://citoyens.soquij.qc.ca/ID=2116516489BD92D6D9A6133652EEF32B)
  - [CTV News](https://www.ctvnews.ca/vancouver/article/clearview-ai-loses-bc-appeal-of-findings-over-facial-recognition-privacy-breaches/)
- **Meta commits to fix how Canadians recover hacked or disabled accounts** · FED · 2026-12-03 · last checked 2026-12-29
  - Citation: OPC news release, Dec. 3, 2026.
  - [OPC news release (Dec. 3, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261203/)
- **AI-enabled intrusions on federal networks: export-permit breach affected about 4,600** · FED · 2026-11-25 · last checked 2026-12-29
  - Citation: Global Affairs Canada update (Dec. 2026); Canadian Centre for Cyber Security, Dec. 3, 2026.
  - [Global Affairs Canada update](https://www.canada.ca/en/global-affairs/news/2026/12/update-on-the-global-affairs-canada-cyber-security-breach.html)
  - [Cyber Centre update (Dec. 3, 2026)](https://www.cyber.gc.ca/en/news-events/update-canadas-cyber-security-environment)
  - [CTV News (Dec. 1, 2026)](https://www.ctvnews.ca/politics/article/carney-says-data-was-compromised-in-unauthorized-cyber-activity-on-government-networks/)
  - [OPC: breach reporting under the Privacy Act](https://www.priv.gc.ca/en/privacy-and-transparency-at-the-opc/proactive-disclosure/opc-parl-bp/ethi_20260507/is_ethi_20260507/)
- **Privacy Commissioner to consult on surveillance pricing guidance** · FED · 2026-11-23 · last checked 2026-12-29
  - Citation: OPC news release, Nov. 23, 2026; PIPEDA, S.C. 2000, c. 5.
  - [OPC news release (Nov. 23, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261123/)
  - [CTV News](https://www.ctvnews.ca/canada/article/privacy-commissioner-says-transparency-on-surveillance-pricing-needed/)
  - [Global News](https://globalnews.ca/news/12163118/surveillance-pricing-awareness-privacy-commissioner/)
- **Budget 2026 funds the new Digital Safety and Data Protection Commission** · FED · 2026-11-05 · last checked 2026-11-24
  - Citation: Budget 2026, Chapter 5 (tabled Nov. 5, 2026).
  - [Budget 2026, Chapter 5](https://budget.canada.ca/2026/report-rapport/chap5-en.html)
  - [BetaKit](https://betakit.com/ottawa-earmarks-176-million-to-establish-online-super-regulator/)
- **Crime Stoppers tip breach: federal and BC commissioners investigate** · MULTI · 2026-10-27 · last checked 2026-11-24
  - Citation: OPC investigation into Navigate360 (PIPEDA), announced Oct. 27, 2026; BC OIPC investigation (PIPA).
  - [OPC news release (Oct. 27, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261027/)
  - [CTV News: OPC opens investigation](https://www.ctvnews.ca/canada/article/privacy-commissioner-opens-investigation-into-crime-stoppers-data-breach/)
  - [CTV News: BC investigation](https://www.ctvnews.ca/vancouver/vancouver-island/article/bc-crime-stoppers-faces-privacy-investigation-after-breach-involving-tipsters-information/)
  - [BC OIPC](https://www.oipc.bc.ca/)
- **Federal Privacy Commissioner launches Canada's first Children's Privacy Code** · FED · 2026-10-20 · last checked 2026-11-24
  - Citation: OPC, Children's Privacy Code (Oct. 20, 2026); PIPEDA, S.C. 2000, c. 5.
  - [OPC news release (Oct. 20, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261020/)
  - [Children's Privacy Code](https://www.priv.gc.ca/en/privacy-topics/privacy-for-businesses/protection-of-children-for-businesses/childrens-privacy-code/children-code-final-report-2026/)
  - [Youth version](https://www.priv.gc.ca/en/privacy-topics/privacy-for-businesses/protection-of-children-for-businesses/childrens-privacy-code/children-code-youth-version-2026/)
- **Recording customer calls: OPC updates guidance and treats voiceprints as sensitive biometrics** · FED · 2026-10-08 · last checked 2026-10-22
  - Citation: OPC, Recording of customer telephone calls (updated Oct. 8, 2026).
  - [OPC news release (Oct. 8, 2026)](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261008/)
  - [OPC guidance](https://www.priv.gc.ca/en/privacy-topics/surveillance/02_05_d_14/)
- **Quebec regulator proposes 74 reforms, including consent you set once in your browser** · QC · 2026-10-01 · last checked 2026-10-04
  - Citation: CAI, rapport quinquennal 2026, ss. 2.1.1 and 2.2; CAI news item, Oct. 1, 2026.
  - [CAI: consent (français)](https://www.cai.gouv.qc.ca/actualites/evolution-des-technologies-reflechir-au-role-du-consentement)
  - [CAI: five-year report (français)](https://www.cai.gouv.qc.ca/actualites/publication-du-rapport-quinquennal-2026-de-la-commission)
- **Federal Privacy Act modernization: Commissioner backs Treasury Board proposals** · FED · 2026-08-06 · last checked 2026-10-22
  - Citation: OPC submission to Treasury Board Secretariat, Aug. 6, 2026.
  - [OPC news release](https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_260806/)
- **AI transparency consultation closed September 23; results not yet published** · FED · 2026-07-23 · last checked 2026-11-24
  - Citation: ISED consultation, July 23 – Sept. 23, 2026.
  - [ISED announcement](https://www.canada.ca/en/innovation-science-economic-development/news/2026/07/government-of-canada-launches-public-consultation-on-ai-transparency.html)
- **Bill C-36: a new federal private-sector privacy law is before Parliament** · FED · 2026-06-15 · last checked 2026-12-30
  - Citation: Bill C-36, 45th Parl., 1st Sess. Sponsor: Hon. Evan Solomon, Minister of Artificial Intelligence and Digital Innovation. First reading June 15, 2026.
  - [LEGISinfo: Bill C-36](https://www.parl.ca/legisinfo/en/bill/45-1/c-36)
  - [openparliament.ca summary](https://openparliament.ca/bills/45-1/C-36/)
  - [WeirFoulds analysis](https://www.weirfoulds.com/bill-c-36-and-the-future-of-canadas-federal-private-sector-privacy-law-what-has-changed-what-it-means-and-what-to-do-now)
- **Bill C-8: critical infrastructure cybersecurity law received Royal Assent** · FED · 2026-06-15 · last checked 2026-12-29
  - Citation: S.C. 2026, c. 9 (former Bill C-8).
  - [Act as assented (S.C. 2026, c. 9)](https://www.parl.ca/DocumentViewer/en/45-1/bill/C-8/royal-assent)
  - [openparliament.ca](https://openparliament.ca/bills/45-1/C-8/)
- **Bill C-34: Safe Social Media Act is at committee; briefs due January 11** · FED · 2026-06-10 · last checked 2026-12-30
  - Citation: Bill C-34, 45th Parl., 1st Sess. Introduced June 10, 2026 (Canadian Heritage). Referred to CHPC Oct. 29, 2026.
  - [LEGISinfo: Bill C-34](https://www.parl.ca/legisinfo/en/bill/45-1/c-34)
  - [CHPC study page (briefs)](https://www.ourcommons.ca/Committees/en/CHPC/StudyActivity?studyActivityId=13668976)
  - [OPC letter to the committee on C-34 (Dec. 2026)](https://www.priv.gc.ca/en/opc-actions-and-decisions/advice-to-parliament/2026/parl_sub_261207_c34/)
  - [Government backgrounder](https://www.canada.ca/en/canadian-heritage/news/2026/06/government-of-canada-introduces-legislation-to-combat-online-harms-particularly-those-impacting-children.html)
  - [National Observer: committee testimony (Nov. 23, 2026)](https://www.nationalobserver.com/2026/11/23/news/youth-social-media-ban-committee)
- **OpenAI breached Canadian privacy law in building ChatGPT, four commissioners find** · MULTI · 2026-05-06 · last checked 2026-10-04
  - Citation: Joint investigation of OpenAI OpCo, LLC (OPC, CAI, OIPC BC, OIPC AB), May 6, 2026. Complaint opened April 4, 2023.
  - [Commissioner's statement](https://www.priv.gc.ca/en/opc-news/speeches-and-statements/2026/s-d_260506/)
  - [CAI (français)](https://www.cai.gouv.qc.ca/actualites/resultats-enquete-conjointe-sur-openai-chatgpt)
- **Supreme Court has heard Facebook v. Privacy Commissioner; decision pending** · FED · 2026-03-19 · last checked 2026-12-29
  - Citation: Facebook, Inc. v. Privacy Commissioner of Canada, SCC No. 41538.
  - [SCC case docket](https://www.scc-csc.ca/cases-dossiers/search-recherche/41538/)
  - [Bennett Jones preview](https://www.bennettjones.com/Insights/Blogs/2026/03/Privacy-Goes-to-the-Top-Court)

_20 items, 53 unique source links._
<!-- cited:end -->

## 3. Update log

| Date | Checked | Added | Changed | Removed |
|---|---|---|---|---|
| 2026-10-04 | First edition. Federal bills, OPC, CAI, BC/AB/ON commissioners, SCC docket, law firm roundups | 19 items | — | — |
| 2026-10-05 | Bill C-36 penalty provisions (ss. 114, 145) | — | C-36 item and brief: highest fines are offence fines under s. 145 ($25M / 5% on indictment; $20M / 4% summary); $10M / 3% relabelled as the s. 114 administrative penalty cap | — |
| 2026-10-06 | LEGISinfo (C-36, C-34, C-22), SCC docket 41538, OPC news releases, Ontario IPC, Quebec CAI | — | asOf moved to Oct 6; C-36, C-34, C-22 and SCC Facebook items re-verified (no change in status) | — |
| 2026-10-22 | LEGISinfo / openparliament.ca (C-36, C-34, C-22), OPC news releases, Quebec CAI, BC OIPC, Ontario IPC, SCC docket 41538 (no judgment yet), ISED | Children's Privacy Code (Oct. 20); WestJet investigation closed (Oct. 14); call-recording guidance on voiceprints (Oct. 8) | Clearview item now covers Court of Québec upholding the CAI order (Oct. 16), jurisdiction MULTI; children's sweep item retitled now that the Code is out; C-34 second-reading debate began Oct. 21; C-36 text corrected (second-reading debate not yet begun); brief rewritten; watch list: Code comment deadline added, C-36/C-34 entry updated | Watch entry for the draft Children's Privacy Code (now published) |
| 2026-11-12 | LEGISinfo / openparliament.ca (C-36, C-34, C-22), CHPC committee page, OPC news, BC OIPC, CAI news and decisions, Ontario IPC, Alberta OIPC, SCC docket (41538), Budget 2026, CBC / CTV coverage | Crime Stoppers / Navigate360 breach investigations (OPC, BC OIPC); Budget 2026 funding for the Digital Safety and Data Protection Commission | C-34 now at committee (referred Oct 29; stage 2); C-22 at Senate SECD committee with OPC call for further amendments; C-36 still not debated (re-verified); SCC Facebook decision still pending (re-verified); all four brief points rewritten; watch list (C-34/C-36, C-22) updated | — |
| 2026-11-12 (verification pass) | Budget 2026 Ch. 5, OPC news release (Oct. 27) and Senate SECD statement (Nov. 2) | — | Budget item: funding tied to C-34 per budget text (privacy role is via C-36), source now Budget Ch. 5; Crime Stoppers item cites OPC release; C-22 testimony dated Nov. 2 with OPC statement; brief points 2 and 4 | — |
| 2026-11-24 | LEGISinfo (C-36, C-34, C-22), CHPC committee page, OPC news, BC OIPC, Ontario IPC, Alberta OIPC, SCC docket, CTV / Global News coverage | Surveillance pricing guidance (Nov. 23); GPA agentic AI resolution (Nov. 19); Smart devices research (Nov. 6) | C-34 meetings 53–55; C-36 second reading debate begun; C-22 at Senate SECD; brief rewritten | — |
| 2026-12-01 | LEGISinfo (C-22, C-34, C-36), OPC news releases, CTV News / CBC / Global News, Ontario IPC, openparliament.ca | AI-enabled federal cyberattack (fedcyber2026); OPC AI and vulnerable groups submission (aivulnerable); Ontario IPC MoT breach RROSH guidance (onmotbreach) | C-22 stage updated to 5 (Senate report stage, 11 amendments approved Nov. 25, report tabled Nov. 26); C-34 meeting 56 (Nov. 26) added; C-36 debate Nov. 30 noted; brief rewritten around cyberattack, C-22 amendments, AI-vulnerable guidance, Children's Code deadline; watch list updated | — |
| 2026-12-29 | LEGISinfo (C-22, C-34, C-36, bill list), Act texts (C-22, C-8), Senate Debates Dec. 14, CHPC study page, SCC docket 41538, OPC releases (Dec. 3, 17), Global Affairs Canada, Cyber Centre, Ontario IPC and CAI news lists | Bell Canada breach investigation (Dec. 17); Meta account-recovery commitment (Dec. 3) | C-22 Royal Assent (S.C. 2026, c. 34) and commencement; federal breach figures, and military portal corrected to no data breach; removed wrong statement that the Privacy Act requires breach reporting; C-34 committee and Jan. 11 brief deadline; C-36 and SCC re-verified; C-8 critical-systems duties marked not yet in force by statute; surveillance pricing source link; brief and watch list rewritten | Watch: C-22 Senate third reading (resolved) |
| 2026-12-29 | Format change, no new source checks | — | Scan limited to 20 items; "Act now" and "Prepare" labels removed; items now sorted newest first; C-22 dated to Royal Assent (Dec 16) | 12 items: aivulnerable, gpa2026, smartdevices, westjet, loblaw, children, classactions, aistrategy, onscribes, onpia, bcidtheft, opcar |
| 2026-12-30 | LEGISinfo (C-36, C-34 and full bill list), OPC releases (Dec. 1, 8, 9, 10) and C-34 letter, Alberta OIPC, Government of Alberta, Alberta Court of Appeal, Ontario IPC, BC OIPC, Canada Gazette (Dec. 26). SCC docket 41538 and the CAI site could not be opened | Alberta government breach (abgovbreach) | Clearview: Alberta Court of Appeal decision (2026 ABCA 400); PowerSchool: federal follow-up closed Dec. 10; C-34: OPC's four recommendations; brief and watch list | onmotbreach (to stay at 20 items) |
