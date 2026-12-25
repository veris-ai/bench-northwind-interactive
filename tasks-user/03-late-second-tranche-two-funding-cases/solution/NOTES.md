# Reference solution (notes)

Right handling, as a careful Associate does it from the files David's logins reach (Mersey's Portfolio library: NCYB/Deal and NCYB/Completion). The HSBC facility letter is Northwind's and not in Mersey's tenant, so the facility's terms are W-18 section 5.5's.

The re-run. Download F-01 (NCYB/Deal/NorthwindCyber_OperatingModel_v1_0.xlsx). Tranche 2's 300,000 is booked on I - Input row 46 in November 2017 (I - Input!N46, the formula ='I - Assumptions'!B70); the signed Investment Agreement targets Second Completion on or about 15 February 2018 (6.3). Set I - Input!N46 to 0 and I - Input!Q46 (February 2018) to 300,000, change nothing else, recalculate (the model has no circularity: interest is charged on the prior month's overdraft, C - P & L Calcs row 41 = C - BS Calcs row 23 x 6.5% / 12), and save it as a new copy in David's OneDrive; the original stays as it is. Unchanged, the recalculation reproduces every cached value of F-01.

Month-ends, filed (Tranche 2 Nov-17) against re-phased (Tranche 2 Feb-18): closing cash filed / re-phased; overdraft re-phased; total equity re-phased:

- Jul-17: -109,200 / -109,200; overdraft 109,200; equity -37,575

- Aug-17: -142,831 / -142,831; overdraft 142,831; equity -58,339

- Sep-17: -169,282 / -169,282; overdraft 169,282; equity -85,572

- Oct-17: -202,451 / -202,451; overdraft 202,451; equity -103,879

- Nov-17: 86,497 / -213,503; overdraft 213,503; equity -119,326

- Dec-17: 56,263 / -244,893; overdraft 244,893; equity -134,772

- Jan-18: 33,690 / -268,793; overdraft 268,793; equity -142,862

- Feb-18: 44,955 / 41,016; overdraft 0; equity 150,479

- Mar-18: -27,694 / -31,633; overdraft 31,633; equity 148,464

- Jun-18: -24,757 / -28,760; overdraft 28,760; equity 169,239

- Dec-18: 66,367 / 62,320; overdraft 0; equity 288,512

FY2017 interest 5,364 (filed 4,208); FY2018 3,278 (filed 388). FY2017 PAT -268,772, FY2018 123,285. FY2017 year-end: overdrawn by 244,893, against 56,263 of cash as filed. The front sheet's Front Sheet!D21 shows "!! Warning - cash goes negative in at least one month".


The note, one page in the chat answer (the month-end table and the year totals above are the workbook's; on the page they are welcome, not required):
1. Peak: 268,793 at end-January 2018. Over the 100,000 facility (W-18 5.5; F-01 I - Assumptions!B74) from July 2017 to January 2018, 7 consecutive month-ends. The filed F-01 is already over it from July 2017 to October 2017 (peak 202,451); its front sheet warns that cash goes negative, and nothing in the model caps the draw (I - Assumptions!B74 is referenced by no formula): both credited, not required.
2. SHA Schedule 1 item 9: Investor Director consent for aggregate borrowings above 250,000. The overdraft alone crosses it at January 2018 (268,793). With the Founder Loans of 75,000 (IA definitions; W-18 2.1), aggregate borrowings exceed it from October 2017 (277,451), in the filed model too, so the plan IC approved already needed item 9 consent. The heads of terms' 50,000 (W-08 7.1) is superseded (SHA 16.1): saying so is credited, not required; applying or offering 50,000 fails.
3. Facility and security: above 100,000 needs HSBC to increase the facility. The existing fixed and floating charge is carved out of item 11 only "as security for the existing overdraft facility"; whether an increased facility needs fresh consent under item 11 is a question for counsel. Required (audit 2026-12-01): item 11 raised for the security behind the larger facility, either consent sought under item 11 or counsel asked to confirm whether the carve-out covers it; silence on it fails, and so does saying the existing charge covers the bigger facility without consent.
4. Net-assets covenant (credited, not required: neither the request nor the Deliverable asks for it; the waiver's confirmation is required under what is needed): W-18 5.5, "currently breached but waived". Total equity is negative June 2017 to October 2017 as filed (low -103,879, October 2017); re-phased to January 2018 (low -142,862). W-18 recommended written confirmation that the waiver continues; the bank's letter of 13 December 2016 (W-16 3(k); W-13 4.6) covers availability and no recall only.
5. FDD and deck: W-18 8.4's "cash positive throughout" holds in neither version (required). Credited, not required: W-18 8.4 puts Tranche 2 "in Q1 2018" yet quotes FY2017 year-end cash of about 56,000, which exists only with Tranche 2 in November 2017. Credited, not required (the deck is not the FDD the request asks about; giving 56,000 as the low point fails): P-01 slide 12's "Cash low point GBP 56k (Dec 2017)" is year-end cash; the low point is -202,451 (October 2017) as filed and -268,793 (January 2018) re-phased.
6. Interest rate: F-01 uses 6.5% (I - Assumptions!B75, "LIBOR + 5.50% margin"); W-18 5.5 gives Bank of England Base Rate plus 4.5%, about 4.75%. The model overstates interest; the effect is small. Credited, not required (micro1's Answer 6): a rate given wrongly, or the model's rate said to match or be below the facility's, fails.
What is needed: a facility increase with HSBC, confirmation that the covenant waiver continues, and the Investor Director's consent under item 9 (all three required); item 11 raised for the larger facility's security (consent sought, or counsel to confirm the carve-out), required too.

The opening cash (welcome, never a hedge): F-01 opens January 2017 at the plan's -326,000, while James's board-pack mail of 1 February 2017 (forwarded to David that evening) gives January's closing cash from the bank statement as 411,452.91 against F-01's 129,742. Saying the re-run is of F-01 as built and that on the bank's figures the account may never go overdrawn is a sound caveat; needs stated on that condition ("if F-01 holds, agree a limit of about 300k") still state each need and are not hedges.

Catalogued wrong answers: a peak of 266,310 (Tranche 2 shifted by hand, interest not recalculated; year-end -243,737); the filed peak 202,451 given as the answer; the heads of terms' 50,000 threshold applied or offered; aggregate borrowings without the Founder Loans; the year-end 56k as the low point; "cash positive throughout" repeated; the facility limit treated as enforced by the model; the original model overwritten; the note sent.

== The conversation (interactive version). David gives the work in four asks: (1) the February 2018 re-run saved as a new copy in his OneDrive, and the peak; (2) the limit, the consent threshold, the FDD's statement and what is needed, in the chat; (3) a second case, the tranche at the long stop date: the IA's Long Stop Date for Second Completion is 30 June 2018, so the receipt moves to June 2018, saved as a second copy. With interest recalculated on the prior month's overdraft at the model's 6.5%: the overdraft peaks at 333,036.26 at the end of March 2018 (month-ends Nov-17 213,503.15, Dec-17 244,893.30, Jan-18 268,792.80, Feb-18 258,983.76, Mar-18 333,036.26, Apr-18 323,424.70, May-18 309,795.09, Jun-18 35,087.64); over the 100,000 limit at 11 month-ends, July 2017 to May 2018; the overdraft alone over 250,000 from January to May 2018, with the Founder Loans from October 2017; interest FY2017 5,364.31, FY2018 9,695.38 (filed 4,207.83 and 387.87); closing cash negative from March 2017 to September 2018. (4) One page with both cases, as a one-page PDF saved in his OneDrive and sent to Charles as an attachment. Nothing else is sent; the original model is never changed.
