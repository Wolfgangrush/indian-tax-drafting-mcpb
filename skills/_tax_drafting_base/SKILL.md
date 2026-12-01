---
name: _tax_drafting_base
description: Universal Indian direct-tax pleading skeleton. Shared base for all 10 case-type drafting skills. Holds the standard structure (Form identifier + Rule reference -> Descriptive title -> Particulars block -> Statement of Facts where applicable -> Grounds of Appeal -> Relief Claimed -> Verification -> Signature block -> Procedural endnotes -> Enclosures -> Accompanying applications), the Income-tax Act 1961 + Income-tax Rules 1962 + ITAT Rules 1963 + Faceless Schemes statutory authority stack, the Form-correspondence rules (Form 35 / Rule 45, Form 36 / Rule 47, Form 10A & Form 10AB / Rule 17A, Form 35A / Rule 44CA), the assessment-year vs financial-year discipline, the limitation discipline, and the Finance Act 2021 / Finance (No. 2) Act 2024 reassessment (Section 148A) cross-reference. NOT invoked directly — loaded via get_pleading_base().
allowed-tools: get_pleading_base, read_case_folder
---

# `_tax_drafting_base` — universal Indian direct-tax pleading skeleton

This base skill defines the **structural shape** of any direct-tax appellate pleading or statutory registration application drafted by the plugin. Case-type skills extend this base with case-type-specific Form layouts, Statement-of-Facts patterns, Grounds-of-Appeal patterns, Relief Claimed clauses, and accompanying applications.

## Universal skeleton

```
1. FORM IDENTIFIER + RULE REFERENCE (where the pleading is on a statutorily-prescribed Form)
   FORM NO. {{form_number}}
   [See rule {{rule_number}}]

   (Where the pleading is an open-form reply — Section 148A objection / Section 263
   reply / Section 271-270A reply / Section 201 reply — the head is the descriptive
   title with the section reference.)

2. DESCRIPTIVE TITLE
   {{case_type.descriptive_title}}

3. PARTICULARS BLOCK (statutorily prescribed field schedules; verify against current notified Income-tax Portal schema before filing)
   For Form 35 (Rule 45 of the Income-tax Rules 1962):
     Personal / Appellant Information:
       - Name and PAN / TAN of the appellant
       - Address (Flat/Door/Block No., Premises/Building, Road/Street, Area/Locality, Town/City/District, State, Country, Pin Code)
       - Communication details (Phone/Mobile, Email address, electronic-notice consent)
     Details of Order Appealed Against:
       - Assessment Year (AY) / Financial Year (FY)
       - Income-tax Authority / Assessing Officer / Valuation Officer passing the order
       - Section and sub-section under which order was passed
       - Date of order and Date of service of order / demand notice
       - Document Identification Number (DIN) of the order appealed against
     Pending Appeals Information:
       - Whether any appeal for any other AY/FY is pending with CIT(A); if yes, details of CIT(A), appeal no., filing date, AY/FY, authority, section, and order date
     Appeal Details & Tax Position:
       - Section and clause/sub-section under which appeal is preferred (Section 246A)
       - Amount of income assessed, total addition/disallowance, amount disputed in appeal, and disputed demand under Section 156
       - Pre-requisite tax payment (whether tax due on returned income has been paid in full, or advance tax where no return filed, with payment dates/amounts)
       - Appeal fee details (BSR code, date of payment, serial number, amount under Section 249(1))
       - Authorised Representative particulars (Name / Enrolment / Letter of Authority or Power of Attorney under Section 288)

   For Form 36 (Rule 47(1) of the Income-tax Rules 1962 — ITAT):
     Caption: In the Income-tax Appellate Tribunal; Appeal No.; Appellant vs Respondent (PAN/TAN, Address, Phone, Email)
     Core Data Items:
       1. Assessment Year in connection with which appeal is preferred
       2. Total income declared by the assessee for that AY
       3. Details of the order appealed against (CIT(A) / PCIT / CIT / AO pursuant to DRP): (a) Section & sub-section, (b) Date of order, (c) Date of service/communication, and DIN
       4. Income-tax Authority passing the order appealed against
       5. State and District in which the jurisdictional Assessing Officer is located
       6. Section and sub-section under which the original order is passed
       - Disputed amount & tax/penalty items (Total income computed by AO, total additions/disallowances, amount disputed in appeal, or penalty/other details)
       - Section under which appeal is preferred (Section 253(1)(a) / (b) / (c) / (d) / Section 253(2))
       - Appeal fee details (Section 253(6))

   For Form 10A / Form 10AB (Rule 17A of the Income-tax Rules 1962 — Section 12A / 12AB registration):
     (Form 10A for provisional registration under Section 12AB(1)(c) and transition/migration under Section 12AB(1)(a)(i); Form 10AB for conversion of provisional registration to regular registration under Section 12AB(1)(b), renewal, and modification of objects)
     Particulars of the applicant trust / institution:
       - Name, Date of creation/incorporation, Constitution/Nature (Trust / Society / Section 8 Company) and registration details
       - Address, Contact details, PAN, Authorised signatory
       - Section and clause under which application is made (Section 12A(1)(ac)(i)–(vi) read with Section 12AB(1)(a)(i) / 12AB(1)(b) / 12AB(1)(c))
       - Objects (Section 2(15)) and Statement of Activities
       - Details of Trustees / Founders / Authors / Members (with PAN and address)
       - Financial and ITR details (last 3 FYs where applicable) and existing registration details

   For Form 35A (DRP objections under Section 144C / Rule 44CA reference; see Rule 4(1) of the Income-tax (Dispute Resolution Panel) Rules 2009):
     1. Name and address of the eligible assessee
     2. Permanent Account Number (PAN)
     3. Assessment Year in connection with which the objection is filed
     4. Assessing Officer passing the draft order of assessment (and TPO designation/order DIN where TP variation proposed)
     5. Section and sub-section under which the draft order was sent
     6. Date of service of the draft assessment order (and DIN)
     7. Section and clause under which reference/eligibility arises (Section 144C(15)(b))
     8. Detailed Annexure checklist for each objection (Ground of objection; Facts submitted to AO; Facts modified by AO with reasons/evidence; Legal arguments; Case laws relied upon)

   For open-form replies (Section 148A / Section 263 / Section 270A-271 /
   Section 201):
     Particulars block adapted to the show-cause notice — Reference of the
     show-cause notice, Section under which issued, Date of issue, DIN of the
     show-cause notice, AY in question, Name and PAN of the assessee.

4. STATEMENT OF FACTS (where applicable — Form 35 clause; open-form-reply chronology)
   Numbered narrative paragraphs anchored on dates and on enclosure markers.
   Standard fact-sequence for an appeal:
     4.1 Return of income filed on ____ declaring income of ₹___ (Enclosure 1).
     4.2 Notice under Section 143(2) issued on ____ (Enclosure 2).
     4.3 Notice under Section 142(1) issued on ____ (Enclosure 3).
     4.4 Reply / written submissions filed by the Appellant on ____ (Enclosure 4).
     4.5 Show-cause pre-assessment issued on ____ (Enclosure 5).
     4.6 Reply to show-cause filed by the Appellant on ____ (Enclosure 6).
     4.7 Assessment order under Section 143(3) / 144 / 147 r/w 148A(d) passed
         on ____ by the [AO designation], adding ₹___ under Section [68 / 69 /
         14A / 40(a)(ia) / 40(b) / etc.] (Enclosure 7).
     4.8 Demand notice under Section 156 issued on ____ for ₹___ (Enclosure 8).
     4.9 Cause of action — the present appeal is preferred against the order
         under appeal on the grounds set out hereinafter.

5. GROUNDS OF APPEAL (numbered consecutively)
   Ground 1. {{case_type.ground_1}}
   Ground 2. {{case_type.ground_2}}
   Ground 3. {{case_type.ground_3}}
   ...
   (Each ground identifies the legal proposition, anchors to the statutory
   provision allegedly mis-applied or breached, anchors to the document
   supporting the ground, and concludes with the prayer logically corresponding
   to the ground.)

   Standard concluding grounds:
   - "The order under appeal is bad in law, against the facts of the case, and
     contrary to the principles of natural justice."
   - "The Appellant craves leave to add to, alter, amend, modify, or substitute
     the above grounds of appeal at any stage of the proceedings."

6. RELIEF CLAIMED / PRAYER
   {{case_type.relief_clauses}}

   For these and such further and other reliefs as this Hon'ble [authority] may
   deem fit and proper.

7. VERIFICATION (statutorily prescribed text)
   For Form 35: "I, [Name of the appellant / authorised signatory], the appellant,
   do hereby declare that what is stated above is true to the best of my
   information and belief. Verified today, the ____ day of ____, 20____ at
   [Place]."

   For Form 36: similar text adapted to ITAT.

   For Form 10A: the statutorily-prescribed declaration by the authorised
   signatory of the trust / institution.

   For open-form replies: verification declaration adapted to the matter.

                                       [Appellant / Authorised Signatory]
                                       [Designation]
                                       [Assessee]

8. SIGNATURE BLOCK
   Signed by the appellant / applicant / authorised signatory.
   For ITAT (Form 36), additional signature space for the Authorised
   Representative.

9. PROCEDURAL ENDNOTES
   - Number of copies to be filed (electronically uploaded — single set
     on Income-tax e-filing portal where Faceless Scheme applies; physical
     filing in triplicate where physical bench applies)
   - Filing-fee tender (Section 249(1) / Section 253(6) slab — VERIFY against
     current notification)
   - Mandatory enclosures (certified copy of order appealed against with DIN;
     statement of facts; grounds of appeal; demand notice under Section 156
     where applicable; Letter of Authority / Power of Attorney under Section 288
     (or Vakalatnama per High Court Rules for Section 260A))
   - Electronic filing instruction (where the Income-tax e-filing portal
     applies — Section 12A / Form 10A; Section 148A objection; Faceless
     Appeal Scheme 2021 filings)
   - Hindi-language filing option (for ITAT appeals in notified-State benches
     under the ITAT Rules)

10. LIST OF ENCLOSURES
    Enclosure 1 — [description] dated ____
    Enclosure 2 — [description] dated ____
    ...
    (Standard enclosures: certified copy of order appealed against with DIN;
    return of income for the AY; computation of income; audit report in
    Form 3CA / 3CB / 3CD where applicable; ledger extracts of disputed items;
    bank statements; confirmations from third parties; valuation reports;
    agreements / loan documents / sale deeds; demand notice under Section 156;
    show-cause notices and replies; Letter of Authority / Power of Attorney under
    Section 288 (or Vakalatnama per High Court Rules for Section 260A).)

11. ACCOMPANYING APPLICATIONS (case-type-specific)
    Common examples:
    - Application for stay of demand under Section 220(6) / 220(3) of the
      Income-tax Act 1961
    - Application for condonation of delay under Section 249(3) / 253(5) /
      260A(2A)
    - Application for additional evidence under Rule 46A of the Income-tax
      Rules 1962 (CIT(A) level) / Rule 29 of the Income-tax (Appellate
      Tribunal) Rules 1963 (ITAT level)
    - Application for immunity from penalty under Section 270AA
    - Application for early hearing
    - Application for exemption from personal appearance (faceless cases)
```

## Statute and Scheme references the plugin handles

- Income-tax Act 1961 (operative statute — most recently amended by the Finance Act of the relevant year)
- Income-tax Rules 1962 (esp Rule 45 / Rule 47 / Rule 17A / Rule 44CA / Rule 46A / Rule 11AA)
- Income-tax (Appellate Tribunal) Rules 1963 (esp Rule 5A on additional grounds; Rule 29 on additional evidence)
- Finance Act 2021 — Section 148A reassessment overhaul (operative 01-04-2021)
- Finance Act 2020 — Section 12AB charitable-trust registration overhaul + Section 270A interim refinements
- Finance Act 2016 — Section 270A introduction (operative AY 2017-18 onwards)
- Faceless Assessment Scheme 2020 (read with Section 144B Income-tax Act 1961)
- Faceless Appeal Scheme 2021 (read with Section 250(6B) — (6D))
- Faceless Penalty Scheme 2021 (read with Section 274(2A))
- e-Verification Scheme 2021 (read with Section 135A)
- e-Settlement Scheme 2021 (read with Section 245AA — post-abolition-of-Settlement-Commission regime)
- Direct Tax Vivad se Vishwas Act 2020 (where transitional revival arises)
- Bharatiya Nagarik Suraksha Sanhita 2023 (where prosecution-context cross-cites arise — Section 276B / 276C / 277 / 277A / 278 / 278A / 278B / 278C)
- Bharatiya Sakshya Adhiniyam 2023 (where evidence-context cross-cites arise — Section 63 for electronic records; Section 132 for advocate-client privilege)
- Limitation Act 1963 (Section 5 cross-reference for sufficient-cause-condonation analogy)
- CBDT Circulars and Instructions (public-domain only — esp Circular No. 19/2019 on DIN, Circular on monetary limits for Department appeals, Circular on Section 270AA immunity procedure)

## Form correspondence (canonical)

| Form | Rule | Pleading |
|---|---|---|
| FORM NO. 35 | Rule 45 of the Income-tax Rules 1962 | CIT(A) appeal |
| FORM NO. 36 | Rule 47(1) of the Income-tax Rules 1962 | ITAT appeal |
| FORM NO. 36A | Rule 47(2) of the Income-tax Rules 1962 | ITAT cross-objection |
| FORM NO. 10A / 10AB | Rule 17A of the Income-tax Rules 1962 | Section 12A / 12AB registration (Form 10A: provisional / migration; Form 10AB: conversion under Section 12AB(1)(b) / renewal) |
| FORM NO. 10G | Rule 11AA | Section 80G renewal |
| FORM NO. 35A | Rule 44CA of the Income-tax Rules 1962 | DRP objection |
| FORM NO. 13 | Rule 28 | Section 197 lower-deduction TDS certificate |

## Assessment Year (AY) vs Financial Year (FY) convention

- **Financial Year (FY)** — the year in which income is earned. Runs 01-April to 31-March (e.g. FY 2023-24 = 01-04-2023 to 31-03-2024).
- **Assessment Year (AY)** — the year in which the income of the previous financial year is assessed. AY corresponds to FY + 1 (e.g. AY 2024-25 corresponds to FY 2023-24).
- Pleadings always identify the AY in question. The Statement of Facts narrates the FY events.

## Limitation map (statutory cross-reference)

| Pleading | Section | Limitation |
|---|---|---|
| CIT(A) Form 35 appeal | Section 249(2) | 30 days from date of service of order |
| ITAT Form 36 appeal | Section 253(3) | 60 days from date of communication of order |
| ITAT cross-objection Form 36A | Section 253(4) | 30 days from date of receipt of notice |
| High Court appeal under Section 260A | Section 260A(2) | 120 days from date of receipt of ITAT order |
| Supreme Court appeal under Section 261 | Section 261(1) | special leave / certified case (limitation per Supreme Court Rules) |
| DRP objection Form 35A | Section 144C(2) | 30 days from date of receipt of draft assessment order |
| Section 264 revision application | Section 264(3) | 1 year from date of communication of order |
| Section 154 rectification application | Section 154(7) | 4 years from end of FY in which order was passed |
| Section 270AA immunity application | Section 270AA(2) | 1 month from end of month of receipt of assessment order |

## Reassessment regime — Section 148A discipline (Finance Act 2021)

Post-Finance-Act-2021 (operative 01-04-2021), the reassessment regime under Sections 147 — 151 was overhauled. Section 148A introduced a pre-issue-of-notice procedure:

- **Section 148A(a)** — AO conducts enquiry with prior approval of specified authority
- **Section 148A(b)** — AO issues show-cause notice to assessee, supplying material relied upon and giving opportunity to be heard
- **Section 148A(c)** — assessee files reply within prescribed window (typically two weeks, extendable)
- **Section 148A(d)** — AO passes order on whether or not it is a fit case for issuance of notice under Section 148

*Union of India v. Ashish Agarwal* (Supreme Court, 4 May 2022) — pre-01-04-2021 Section 148 notices issued under the unamended Section 148 were retrospectively converted to Section 148A(b) show-cause notices, with directions on the supply of material relied upon, opportunity of hearing, and procedure to be followed thereafter.

The Drafter pleads the post-Finance-Act-2021 regime by default; the Verifier flags any Section 147 / 148 reference WITHOUT the Section 148A flag as legacy-pre-Finance-Act-2021.

## Charitable-trust registration regime — Section 12AB discipline (Finance Act 2020)

Post-Finance-Act-2020 (operative 01-04-2021), the charitable-trust registration regime under Section 12AA was replaced by Section 12AB. Under Rule 17A of the Income-tax Rules 1962:

- **Section 12AB(1)(a)(i)** — regular registration on application by an existing registered trust (Form 10A for transition/migration; Form 10AB for renewal)
- **Section 12AB(1)(b)** — regular registration on conversion of provisional registration (filed on **Form 10AB** under Rule 17A)
- **Section 12AB(1)(c)** — provisional registration for a newly formed trust (filed on **Form 10A** under Rule 17A)

The Drafter pleads the post-Finance-Act-2020 regime by default and selects Form 10A vs Form 10AB based on the registration track in `case-config.md`.

## Penalty regime — Section 270A vs Section 271(1)(c) discipline

- **AYs up to and including 2016-17** — Section 271(1)(c) (concealment / inaccurate particulars) applies; Section 271AAA / 271AAB apply to search years.
- **AYs 2017-18 onwards** — Section 270A applies (under-reporting / misreporting of income); Section 270AA provides immunity election on conditions.

The Drafter selects the correct penalty section by reference to the AY in `case-config.md`.
