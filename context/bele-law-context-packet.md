# Bele Law Context Packet

**As of 2026-12-09.** Source of truth about Bele Law, P.C. for Firm OS.
Live, editable version: https://claude.ai/artifact/Se8kgY8YfjozYhX3fq1R4s
If the two differ, the newer version wins.

Bele Law, P.C. is a solo-led California firm based in San Diego, run by founder Danny Sawaf (State Bar #349894, admitted 2023), handling six consumer-side practice areas in five languages.

| Tag | Meaning |
| --- | --- |
| [V] | Verified: stated on a public page, source linked |
| [I] | Inferred: a reasonable reading of the sources, not stated outright |
| [Gap] | Not found publicly: Danny or Rory should confirm |

## Working notes for Claude

- Danny Sawaf is the founder and the person this Firm OS serves. Rory is a colleague who sometimes writes from Danny's account and says so.
- Treat [I] items as assumptions and [Gap] items as unknown. Ask before relying on either for anything client-facing.
- Never promise outcomes. The firm's site disclaims that prior results don't guarantee similar outcomes, and nothing the firm publishes forms an attorney-client relationship.
- Only Danny gives California legal advice. Khaled Raslan (consultant) does not.

## Firm overview and history

| Fact | Detail | Tag |
| --- | --- | --- |
| Legal name | Bele Law, P.C. ("Attorneys at Law") | [V] https://belelaw.com/about |
| Founder | Danny Sawaf, Founder & Principal Attorney | [V] https://belelaw.com/team |
| Founding story | Founded to give individuals and families the representation usually reserved for large institutions | [V] /about |
| Founding year | Not stated. Danny was admitted in 2023, so likely 2023 or later | [I] |
| Size | One California attorney plus one outside consultant; "deliberately small, personal, and accessible" | [V] /team |
| Service area | All of California; in person in San Diego by appointment, video statewide | [V] /faqs |
| Languages | English, Spanish, Arabic, French, Farsi | [V] /about |
| Vision | Advocacy grounded in "relentlessness, resilience, and accountability" as "daily practice" | [V] /vision |
| Website | Recently rebuilt, appears to be Next.js built with v0 (Vercel). Old pages /the-attorneys, /privacy-policy, /terms-of-use still appear in search but return errors | [I] |

No privacy policy or terms page is currently reachable on the site. Fix before automating intake. [I]

## Practice areas and services

All [V] from https://belelaw.com/practice-areas unless tagged.

| Practice area | Services listed | Notes |
| --- | --- | --- |
| General Civil Litigation | Contract disputes; business litigation; property and real estate disputes | "Prepares every case as if it will go to trial" |
| Employment Law | Wrongful termination; discrimination and harassment; wage and hour claims | For employees and employers |
| Immigration & Crimmigration | Immigration relief and applications; criminal immigration issues; removal defense | Reviews immigration consequences of criminal matters |
| Estate Planning & Family Legacy Planning | Wills and trusts; powers of attorney; health care directives | Aim: avoid court. Islamic inheritance (Faraid) support from outside consultant |
| Family Law | Divorce and legal separation; child custody and parenting time; child and spousal support | Sensitive matters |
| Tenants' Rights | Wrongful eviction; habitability and repairs; rent increases and retaliation | Most-covered topic in the firm's articles (3 of 6) |

- Fees: depend on the matter. Many flat-fee or hourly, some contingency. Discussed at the free consultation. No published rates. [V] /faqs
- Likely fee models: contingency for employee-side employment claims; flat fees for estate planning and immigration filings; hourly with retainer for litigation and family law. [I]
- Distinctive offers: crimmigration and Islamic inheritance planning, which serve Danny's language communities. [I]

## Attorneys and staff

| Person | Role | Credentials | Languages | Tag |
| --- | --- | --- | --- | --- |
| Danny Sawaf | Founder & Principal Attorney; personally oversees every matter, clients get direct access | CA State Bar #349894, admitted 2023. J.D., Thomas Jefferson School of Law. B.A. Political Science, University of Missouri. A.S., Manatee Community College | English, Arabic, French, Farsi | [V] /team, /faqs |
| Khaled Raslan | Independent consultant on Islamic inheritance (Faraid): calculations, share distribution, estate settlement | Attorney at Law (Egypt); LL.B., Cairo University; B.Com; diplomas in Islamic Studies, International Arbitration, IP Arbitration. Not licensed in California; gives no California legal advice | Not stated | [V] /team |

- State Bar licensee page exists: https://apps.calbar.ca.gov/attorney/Licensee/Detail/349894. Status, address of record and discipline record not yet confirmed. [Gap]
- Spanish is offered firm-wide but not listed for Danny, so someone else likely covers it. [I]
- No prior employers or dates in Danny's bio. [Gap]
- No other staff named publicly. [V]

## Locations and contact details

| Item | Detail |
| --- | --- |
| Office | 501 W Broadway, Suite 800, San Diego, CA 92101 |
| Hours | By appointment only |
| Meetings | In person in San Diego or secure video anywhere in California |
| Phone | (562) 660-6177 |
| Email | info@belelaw.com |
| Consultation | https://belelaw.com/consultation |
| Client portal | https://belelaw.com/portal/login |

All [V] from https://belelaw.com/office. The 562 area code is Long Beach / southeast LA County, not San Diego [I]. Suite 800 at 501 W Broadway may be an executive or shared suite [I]. Parking, fax, other offices not listed [Gap].

## Target clients and matters

Stated [V]: individuals and families in high-stakes matters; employment matters for employees and employers; clients anywhere in California in five languages; Muslim families wanting estate plans that follow Faraid.

Likely core client profiles [I]:
1. Arabic-, Farsi- and French-speaking immigrants and families, including non-citizens with criminal exposure needing crimmigration advice.
2. California tenants facing eviction, repairs or rent hikes.
3. Workers with wrongful termination, discrimination or wage claims.
4. Families in divorce or custody, or planning wills and trusts.
5. Small businesses and individuals in contract or property disputes.

Likely not taken [I]: standalone criminal defense, personal injury, bankruptcy, corporate transactions, IP, landlord-side eviction work, matters outside California.

## Brand voice and positioning

Big-firm-quality advocacy delivered personally by the founder. [V] /vision, /about

Taglines [V]: "Every Matter Matters." · "Relentless advocacy. Real results." · "Your matter deserves relentless advocacy." · "Personal attention. Serious advocacy." · "A Modern Law Practice Built on Advocacy, Integrity, and Accountability." · Approach: "listen first, build the evidence, and fight with purpose."

| Value | Meaning [V] |
| --- | --- |
| Relentlessness | Pursue results with focus and resolve; don't stop at the first "no" |
| Resilience | Adapt, persist and stand firm when cases get hard |
| Accountability | Responsive, transparent, results-driven in every interaction |

Client promises [V]: clear case assessment, fees discussed up front, secure client portal, "a lawyer who returns your call."

Voice guide for writing as the firm [I]:
- Confident and direct, not aggressive. Short declarative lines.
- Warm and personal: "you", "your matter", Danny as the named contact.
- Plain English over legalese. No guarantees.
- Signature words: relentless, advocacy, accountability, every matter matters.
- Lead with: direct founder access, five languages, crimmigration, Islamic inheritance planning, modern tech (portal, video).

## Intake and client journey

1. Discover: home page, practice pages, six articles (May to Oct 2026, mostly tenants' rights). CTAs "Free Consultation", "Request a Consultation", "Start Your Request". [V]
2. Request: five-step form at https://belelaw.com/consultation/intake with "Save progress": practice area, your situation, your information, other parties, review and submit. Phone and email also work. [V]
3. Review: answers "reviewed by our team before anyone contacts you." Step 4 is likely the conflict check. [V]/[I]
4. Respond: typically within one business day; firm contacts the prospect to schedule. No self-serve booking visible. [V]
5. Consult: free, confidential, no obligation; in person or video. Framed as intake, attorney consultation, plan. [V]
6. Engage: engagement letter, retainer, payment not described. [Gap]
7. Matter work: client portal (email/password): matters, documents, messages, progress, appointments, invoices. Appears custom-built on the site. [V]/[I]
8. Close and follow up: not described. [Gap]

## Public reviews, press and online presence

As of 2026-12-09 no public reviews, press, Google Business Profile, directory listings (Avvo, Justia, FindLaw, Martindale, Yelp) or social accounts were found. No testimonials on the site. [V for what was searched]

## Gaps for Danny or Rory to fill in

### Firm and people
- [ ] Founding date, and the origin of the name "Bele"
- [ ] Full team, who covers Spanish, roles
- [ ] Danny's prior work history and court admissions beyond California state courts
- [ ] Khaled Raslan's engagement terms and referral process
- [ ] Whether Suite 800 is dedicated or shared; what the 562 number is tied to

### Matters and money
- [ ] Matters accepted and declined, minimums, referral partners
- [ ] Fee schedule by practice area
- [ ] Current caseload mix and growth priorities
- [ ] Engagement letters, trust account handling, payment methods

### Intake and operations
- [ ] Intake form fields for steps 2 to 5 and where submissions go
- [ ] Conflict-check process
- [ ] Who answers the phone; how scheduling works
- [ ] Tools in use: practice management, calendar, email (Microsoft 365 appears connected), billing, e-signature, document storage
- [ ] Whether the client portal is live and connected to a back office
- [ ] Matter closing, review and referral steps

### Brand and marketing
- [ ] Logo, colors, fonts
- [ ] Google Business Profile, directories, social accounts
- [ ] Usable client reviews (with consent)
- [ ] Restore privacy policy and terms of use pages
- [ ] Ideal client and best referral sources

## Sources (opened 2026-12-09)

https://belelaw.com · /about · /team · /vision · /practice-areas · /consultation · /consultation/intake · /faqs · /office · /resources · /portal/login · https://apps.calbar.ca.gov/attorney/Licensee/Detail/349894
