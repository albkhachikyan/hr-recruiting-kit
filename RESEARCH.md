# Research

Checked on 2026-12-03.

## Why the skill looks like this

- Recruiting is where HR uses AI most (job posts, screening, scheduling): https://www.shrm.org/topics-tools/news/ai-hr-2026-from-hype-to-measured-human-centered-impact (read as a search summary only)
- In a 528-person experiment, people's choices closely followed biased AI recommendations, so the skill gives no recommendations: https://arxiv.org/html/2509.04404v1 (search summary only)
- Anthropic's HR plugin has recruiting skills; the three files checked had partial or no bias and candidate-data safeguards: https://github.com/anthropics/knowledge-work-plugins/tree/main/human-resources
- Skill format: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

## Legal research notes

## EU research notes

Checked on 2026-12-03. Output: recruiting-kit/references/law-eu.md

Method: legal acts were read as official text from the EU Publications Office (publications.europa.eu/resource/celex/<CELEX>), which serves the same acts as the EUR-Lex ELI links cited in the law file (EUR-Lex pages returned empty to the fetch tool).

| Claim checked | Source | Status |
|---|---|---|
| Reg. 2026/1744: dated 8 July, OJ 24 July 2026; Annex III high-risk date 2 December 2027, Annex I 2 August 2028 (Art 1(40)); in force 3rd day after publication | https://eur-lex.europa.eu/eli/reg/2026/1744/oj (CELEX 32026R1744) | confirmed: official. Planner's reported number and date are correct |
| Art 4 replaced ("take measures to support"); new Art 4a; new Art 5 bans (ba, bb) from 2 December 2026; Art 111(2) amended | same | confirmed: official |
| Arts 2(1)(c), 3, 5(1)(f)-(g), 6, 25, 26, 27, 50, 86, 99, 113, Annex III point 4 | https://eur-lex.europa.eu/eli/reg/2024/1689/oj (CELEX 32024R1689) | confirmed: official |
| Draft high-risk classification guidelines (19 May 2026, page updated 23 July 2026): para 12 (general principles, general-purpose AI), para 14 + footnote 6 (Art 25), paras 250-254 and examples (point 4(a)), paras 108-111 (preparatory task, profiling) | https://digital-strategy.ec.europa.eu/en/library/draft-commission-guidelines-classification-high-risk-ai-systems (docs 128559, 128561 under ec.europa.eu/newsroom/dae/redirection/document/) | confirmed: official, but DRAFT and non-binding |
| Prohibition guidelines C(2025) 5052: workplace includes candidates; recruitment emotion recognition prohibited; text sentiment analysis not biometric | https://ai-act-service-desk.ec.europa.eu (PDF linked in law file) | confirmed: official, non-binding |
| GDPR Arts 4(4), 5, 6, 9, 13, 14, 22, 28, 35, 44 | https://eur-lex.europa.eu/eli/reg/2016/679/oj (CELEX 32016R0679) | confirmed: official |
| Meaningful human involvement (WP29 ADM guidelines, endorsed by EDPB) | https://ec.europa.eu/newsroom/article29/items/612053/en ; https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/automated-decision-making-and-profiling_en | confirmed: official |
| CJEU C-634/21 SCHUFA operative part | CELEX 62021CJ0634 | confirmed: official |
| CNIL HR retention reference (2 April 2026, updated 20 May 2026): talent pool up to 2 years; 5-year archive for discrimination claims | https://www.cnil.fr/sites/default/files/2026-04/referentiel_durees_de_conservation_gestion_des_ressources_humaines.pdf | confirmed: official (France only) |
| Directives 2000/43, 2000/78, 2006/54 (Art 14): access to employment | ELI links in law file | confirmed: official (original texts; later consolidated amendments not checked) |
| Pay Transparency Directive Arts 5, 34 | https://eur-lex.europa.eu/eli/dir/2023/970/oj | confirmed: official |
| Late national transposition (only SK, MT, LT, IT in full on time) | https://www.bakermckenzie.com/en/insight/publications/2026/06/european-union-pay-transparency-directive-beyond-the-deadline | secondary source, as of June 2026 |

### Interpretations (ours, not verified)

- A CV-to-criteria evidence table is likely within Annex III point 4(a) (draft para 253) and is likely profiling (GDPR Art 4(4)), which would remove the Art 6(3) filter. This matters for cv-review.md and SKILL.md wording.
- Employer using an assistant is at least a deployer; may become provider under Art 25(1)(c).

### Could not verify

- Final (adopted) version of the high-risk classification guidelines; the draft said further consultation would follow.
- The announced Art 25 value-chain guidelines; no worked example about an employer prompting a general-purpose assistant.
- Whether Art 86 applies before 2 December 2027.
- Current (December 2026) national transposition of 2023/970.
- National rules per Member State (retention, equality grounds, works councils, Art 88 GDPR rules).
- Whether any pending EU proposal to amend the GDPR (including Art 22) has changed status; not researched.
- The AI vendor's own terms and usage policy for hiring use; not researched.

## US research notes

Checked on 2026-12-03. Output: recruiting-kit/references/law-us.md. Link keys below match that file.

| Claim checked | Source key(s) | Status |
|---|---|---|
| Protected traits, ads, photo, tests, age disparate impact | eeoc, ask, marital | confirmed: official |
| Coverage thresholds, ADA inquiries and accommodation, 2000e-2(k), ad bans | t7def, adeadef, adadef, ada, di, ads, adea623, adea631 | confirmed: official (govinfo 2023 US Code edition; later amendments not checked) |
| EEOC AI guidance removed early 2025 | cooley | secondary source |
| EO 14281; EEOC National Enforcement Plan (signed 4 June 2026); DOJ OLC (9 June 2026); EO 14365 | eo14281, nep, doj, eo14365 | confirmed: official |
| Mobley v. Workday pending; hearing 9 March 2027 | mobley | secondary source (as of 15 Nov 2026; docket not checked). A govinfo order of 2 July 2026 confirms the case was live |
| NYC LL144 audit, notice, scope, "substantially assist" definition | nyc, nycfaq (June 2023), nycrule (2023 adoption notice) | confirmed: official (code and rules as currently in force not re-checked; amlegal refused access) |
| NYC Comptroller audit, Dec 2025 | audit | secondary source |
| Illinois HB 3773 content and date | il1 | secondary source (ilga.gov did not answer; LegiScan refused) |
| Illinois draft notice rules withdrawn (June 2026), none adopted by Sept 2026 | iltrack | secondary source; sources differ on 2 vs 26 June |
| Illinois AI Video Interview Act | vi5, vi15, vi20, vishrm | secondary source |
| California FEHA ADS regulations, 1 Oct 2025 | ca | secondary source (calcivilrights.ca.gov refused access) |
| CCPA ADMT rules from 1 Jan 2027 | cppa, cppareg | confirmed: official |
| Colorado SB 26-189 signed 14 May 2026, applies to decisions from 1 Jan 2027 | co (signed act PDF); https://leg.colorado.gov/bills/sb26-189 | confirmed: official. Planner's number correct |
| Colorado enforcement stay | costay | secondary source |
| Record retention, FCRA, California and New York pay rules | cfr (2024 CFR edition), fcra, ftc, capay, nypay | confirmed: official |

### Interpretations (ours)

- "No score" does not by itself remove a tool from NYC (a tag or categorization is a simplified output) or Colorado (a classification or inference can count). Whether a criterion table with "not found" cells meets either test is not settled.
- Colorado excludes some general natural-language tools only if not configured or intended for consequential decisions AND under a use policy prohibiting such use (6-1-1701(2)(b)(III)); a recruiting skill is configured for hiring, so that exclusion likely does not help.

### Could not verify

- Official Illinois statute text and the exact subsection (cited elsewhere as 775 ILCS 5/2-102(L)).
- Official California FEHA regulation text.
- Colorado Attorney General rules (draft; coag.gov page returned empty) and current stay status.
- Any change to California or Illinois law after the sources' dates.
- NYC penalty amounts (sources disagree; omitted).
- Whether 29 CFR 1602 rulemaking proposed in July 2026 affects record retention.
- Other states' AI, pay transparency, ban-the-box and biometric laws (for example Illinois BIPA, New Jersey, Connecticut, Texas); not researched.

### URLs by key

- eeoc: https://www.eeoc.gov/prohibited-employment-policiespractices
- ask: https://www.eeoc.gov/what-shouldnt-i-ask-when-hiring
- marital: https://www.eeoc.gov/pre-employment-inquiries-and-marital-status-or-number-children
- t7def: https://www.govinfo.gov/content/pkg/USCODE-2023-title42/html/USCODE-2023-title42-chap21-subchapVI-sec2000e.htm
- adeadef: https://www.govinfo.gov/content/pkg/USCODE-2023-title29/html/USCODE-2023-title29-chap14-sec630.htm
- adadef: https://www.govinfo.gov/content/pkg/USCODE-2023-title42/html/USCODE-2023-title42-chap126-subchapI-sec12111.htm
- adea631: https://www.govinfo.gov/content/pkg/USCODE-2023-title29/html/USCODE-2023-title29-chap14-sec631.htm
- adea623: https://www.govinfo.gov/content/pkg/USCODE-2023-title29/html/USCODE-2023-title29-chap14-sec623.htm
- ada: https://www.govinfo.gov/content/pkg/USCODE-2023-title42/html/USCODE-2023-title42-chap126-subchapI-sec12112.htm
- di: https://www.govinfo.gov/content/pkg/USCODE-2023-title42/html/USCODE-2023-title42-chap21-subchapVI-sec2000e-2.htm
- ads: https://www.govinfo.gov/content/pkg/USCODE-2023-title42/html/USCODE-2023-title42-chap21-subchapVI-sec2000e-3.htm
- cooley: https://www.cooley.com/news/insight/2025/2025-02-21-gone-but-not-forgotten-federal-laws-still-apply-despite-guidance-disappearance-act
- eo14281: https://www.govinfo.gov/content/pkg/FR-2025-04-28/html/2025-07378.htm
- nep: https://www.eeoc.gov/sites/default/files/2026-06/NEP_-_signed.pdf
- doj: https://www.justice.gov/opa/pr/justice-department-concludes-eeoc-disparate-impact-guidelines-violate-constitution
- eo14365: https://www.govinfo.gov/content/pkg/FR-2025-12-16/html/2025-23092.htm
- mobley: https://botlaborlaw.com/news/mobley-v-workday-ai-hiring-class-certification
- nyc: https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- nycfaq: https://www.nyc.gov/assets/dca/downloads/pdf/about/DCWP-AEDT-FAQ.pdf
- nycrule: https://rules.cityofnewyork.us/wp-content/uploads/2023/04/DCWP-NOA-for-Use-of-Automated-Employment-Decisionmaking-Tools-2.pdf
- audit: https://www.dlapiper.com/en/insights/publications/2026/01/critical-audit-of-nyc-ai-hiring-law-signals-increased-risk-for-employers
- il1: https://www.fisherphillips.com/en/insights/insights/illinois-employers-using-ai-workplace-purposes-need-provide-notice-quick-takeaways-things-to-prepare
- iltrack: https://techne.ai/insights/idhr-ai-rulemaking-tracker/
- vi5: https://codes.findlaw.com/il/chapter-820-employment/il-st-sect-820-42-5/
- vi15: https://codes.findlaw.com/il/chapter-820-employment/il-st-sect-820-42-15/
- vi20: https://codes.findlaw.com/il/chapter-820-employment/il-st-sect-820-42-20/
- vishrm: https://www.shrm.org/in/topics-tools/employment-law-compliance/illinois-employers-must-comply-artificial-intelligence-video-interview-act
- ca: https://www.jacksonlewis.com/insights/californias-new-ai-regulations-take-effect-oct-1-heres-your-compliance-checklist
- cppa: https://cppa.ca.gov/faq.html
- cppareg: https://cppa.ca.gov/regulations/pdf/ccpa_updates_cyber_risk_admt_appr_text.pdf
- co: https://leg.colorado.gov/bill_files/116489/download
- costay: https://www.nortonrosefulbright.com/en/insights/publications/2026/05/xai-sues-doj-intervenes-enforcement-of-colorado-ai-act-suspended
- cfr: https://www.govinfo.gov/content/pkg/CFR-2024-title29-vol4/xml/CFR-2024-title29-vol4-sec1602-14.xml
- fcra: https://www.govinfo.gov/content/pkg/USCODE-2023-title15/html/USCODE-2023-title15-chap41-subchapIII-sec1681b.htm
- ftc: (FTC page, returns 404; removed from the law file)
- capay: https://www.dir.ca.gov/dlse/California_Equal_Pay_Act.htm
- nypay: https://dol.ny.gov/pay-transparency

## Armenia research notes

Checked on 2026-12-03. Output: recruiting-kit/references/law-armenia.md

Official texts were read in Armenian on arlis.am; English wording in the law file is our translation.

| Claim checked | Source | Status |
|---|---|---|
| Labor Code consolidated after HO-281-N (18.06.2026): Arts 3(1)(3), 3.1(1)-(3), 89, 91, 92, 132, 180(3) | https://www.arlis.am/hy/acts/227661 | confirmed: official |
| HO-370-N (July 2026) takes effect 1 January 2027; concerns Art 113, not hiring | https://www.arlis.am/hy/acts/228513 | confirmed: official |
| HO-39-N (Feb 2026): digital contract system mandatory from 1 July 2027 | https://www.arlis.am/hy/acts/221431 | confirmed: official |
| Data protection law consolidated: Arts 3-23, 26, 27 | https://www.arlis.am/hy/acts/229131 | confirmed: official |
| HO-447-N: adopted 4 Dec 2025, published 25 Dec 2025, in force tenth day after (4 January 2026); amends Arts 3, 7, 19, 22, 24 | https://www.arlis.am/hy/acts/218679 | confirmed: official (in-force date computed from Art 6) |
| HO-191-N: removes an age condition for the authority's head; in force 15.08.2026 | https://www.arlis.am/hy/acts/225016 | confirmed: official |
| Adequacy list of 18 June 2026 (decision ԱՏՊԳ-001/26), US organisations entry | https://armenian-lawyer.com/business-immigration/armenian-supplier-security-questionnaire-checklist/ | secondary source (official list not reached: moj.am refused, pdpa.am returned 404) |
| Draft reform (Aug 2026), not adopted | https://csometer.info/updates/armenia-moves-towards-independent-data-protection-oversight-stronger-role-civil-society | secondary source |

### Notes

- "Job ads may not set discriminatory conditions" is existing law (Art 3.1(3), amendment notes 2019 and 2023), not a January 2026 change.
- Military registration documents appear in the 2004 original of Art 89 but not in the current Art 89; left out of the law file.
- Not used: https://vlolawfirm.com/legal-updates/armenia-2026-q2-data-protection describes amendments (72-hour breach notice and others) that do not appear in the current official text.
- Secondary reports say Armenia signed the Council of Europe AI Framework Convention on 27 January 2026; ratification not checked, not used.

### Could not verify

- The official adequacy list and whether a given AI vendor (e.g. a US company) is covered.
- Whether consent alone permits transfer to a non-listed country (Art 27(1) against 27(3)).
- Whether Labor Code Art 132 covers applicants, not only employees.
- Administrative fines for data or job-ad breaches (Code of Administrative Offences not checked).
- Disability accommodation or quota duties in other laws; government decrees under the data law; authority guidance on recruitment (a labour-relations guide is announced on moj.am, not read).

## Second check, 2026-12-03

Source texts were downloaded and the main claims compared with them (not every sentence).

Matched: EU AI Act Annex III 4, Arts 5(1)(f), 25, 26, fines; Omnibus date; draft high-risk guidance on CV matching and exempt examples; prohibition guidance on recruitment; Pay Transparency pay history and dates; GDPR Art 14 timing; Employer Sanctions Directive Art 4; NYC rule and FAQ; Colorado signed act; EEOC enforcement plan and DOJ dates; CFR retention; California and New York pay rules; Armenian Labor Code and data law articles; Law on Foreigners Arts 22.1, 23, 27.

Added: Colorado's other technology exclusions; right-to-work sections for all three; Armenia's 1 November 2026 change.

Still secondary only: Illinois statutes (official site unreachable), Mobley status, NYC enforcement audit, Armenian adequacy list and the 1 November effective date.
