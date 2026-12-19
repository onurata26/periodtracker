# Oky English sample content · Findings for maintainers

**19 December 2026** · Independent localisation checks · [English sample](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts) · [Application snapshot](https://github.com/Oky-period-tracker/periodtracker/tree/c549b96fb6ad173a823ddd71307d8bd1fdb4a450) · [Context in PR 303](https://github.com/Oky-period-tracker/periodtracker/pull/303#issuecomment-7874275104)

**Suggested first action.** Ask the content owner to check the three contraception examples below before other locales reuse the English text. If an upstream CMS generates the sample, correct it there and regenerate the related articles, cards and quizzes together.

## Three examples to check first

- **Injection effectiveness.** The [article](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1441-L1449) gives over 99% for both typical and perfect use. The [card](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5644-L5650) gives 99% without specifying use. The [NHS](https://www.nhs.uk/contraception/choosing-contraception/how-well-it-works-at-preventing-pregnancy/) reports 94% for typical use and over 99% for perfect use.
- **Breastfeeding.** The [article](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1765-L1773) allows six hours between feeds day and night. [CDC](https://www.cdc.gov/contraception/hcp/usmec/lactational-amenorrhea-method.html) specifies four hours by day and six at night, alongside the other two criteria.
- **Vasectomy.** The [article](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1828-L1836) presents 20 ejaculations as an alternative to a semen check. [CDC](https://www.cdc.gov/contraception/hcp/usspr/permanent-contraception.html) says the count is unreliable.

The sample marks these three articles as disabled and the card as enabled. No production deployment or real user data was inspected. The source file is generated. Each record link points to the version examined, including the ID and the sample flag.

## Scope and decisions

The register covers 117 articles selected during translation checks, plus 32 earlier records in the appendix. That makes 149 distinct records. Some share a single underlying concern. Four had a supported main point. The two additional quiz examples and the two import checks are counted separately.

| Decision | General articles | App help | Total | What to do |
|---|---:|---:|---:|---|
| [Correct](#corrections) | 36 | 8 | 44 | Check the discrepancy and amend the source where applicable. |
| [Qualify](#context) | 44 | 11 | 55 | Specify product, audience, jurisdiction or app version. |
| [Verify](#evidence-gaps) | 8 | 6 | 14 | Request supporting evidence before retaining the claim. |
| [Retain](#supported-points) | 4 | 0 | 4 | Preserve the supported point. |
| [Earlier checks](#earlier-checks) | | | 32 | Follow up on the earlier translation notes. |

**How to read the register.** A row describes the specific point checked. The numbers are local review IDs. Follow the linked title to the English record. The flag is the value of `live` in this sample. A source may support only part of a claim. A gap in evidence does not establish that a claim is false. National guidance needs local validation. This review does not constitute clinical or legal approval.

The app comparisons use the legacy `app/` and v9 `mobile/` directories at the linked commit. A mismatch can mean the article targets a different version. Client code alone cannot establish backend policy, anonymity or outcomes for every upgrade.

## Related records

**Help directory.** These 22 records mention help or a health centre. The [sample directory](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5787-L5805) contains a single GB entry. The Turkish draft has no active directory entry. Check each destination, including offline behaviour and urgent support, before enabling it for a new locale. The [privacy and terms arrays](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L6161-L6162) are empty in this sample. Confirm how a deployment supplies them.

[153][ref001] · [214][ref002] · [216][ref003] · [272][ref004] · [335][ref005] · [342][ref006] · [346][ref007] · [E07][ref008] · [E08][ref009] · [E13][ref010] · [E14][ref011] · [E15][ref012] · [E16][ref013] · [E17][ref014] · [E19][ref015] · [E20][ref016] · [E21][ref017] · [E22][ref018] · [E23][ref019] · [E24][ref020] · [E25][ref021] · [E26][ref022]

**Two additional quiz records.** The [acne question](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5045-L5062) marks False as correct. The [hymen question](https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5153-L5170) marks True as correct. In both, `response.correct` begins with “Incorrect” and the opposite field affirms the answer. The [legacy quiz component](https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/screens/DayScreen/components/DayTracker/QuizCard.tsx#L88-L95) selects the message by correctness. Check both feedback branches without changing the key. These two IDs are outside the 149-record register.

**For developers.** See [two local import checks](#import-checks) at the end. These involve the main application repository.

## Corrections

28 of these 44 records have the sample flag enabled. Check audience and version before applying any changes.

### General articles (36)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| 22 · [What is COVID-19?][ref023] | On | Distinguish the December 2019 report of a pneumonia cluster from identification of the virus in January 2020. | [WHO 1][ref024] · [WHO 2][ref025] |
| 28 · [What if coronavirus is spreading in my community?][ref026] | On | Make clear that difficulty breathing alone can warrant emergency care. Travel reporting should never delay care. | [CDC][ref027] · [WHO][ref024] |
| 34 · [How do you use the contraceptive pill?][ref028] | Off | Limit the seven-day break to packs that require it. Some 28-day packs contain active tablets throughout. | [NHS 1][ref029] · [NHS 2][ref030] |
| 39 · [What are the advantages of the IUD?][ref031] | Off | Distinguish copper from hormonal IUDs. Some hormonal IUD starts require seven days of additional protection. | [CDC][ref032] · [WHO][ref033] |
| 48 · [How does contraception work?][ref034] | Off | Explain the main mechanism of each method separately. Remove the blanket claim about preventing implantation. | [WHO 1][ref035] · [WHO 2][ref033] · [WHO 3][ref036] |
| 63 · [How do you use the IUD?][ref037] | Off | Align the start of protection with item 39. Qualify procedure length and replacement intervals by product. | [CDC][ref032] · [WHO][ref033] · [NHS 1][ref038] · [NHS 2][ref039] |
| 66 · [What is a vasectomy ?][ref040] | Off | Sperm may remain after vasectomy. Explain the need for another method until success is confirmed. | [CDC][ref041] · [Cleveland Clinic][ref042] |
| 73 · [What is the male condom?][ref043] | Off | Replace the pregnancy guarantee with risk reduction. Describe limits for infections transmitted through uncovered skin. | [WHO][ref044] · [CDC][ref045] · [NHS][ref046] |
| 74 · [How effective is the contraceptive injection?][ref047] | Off | Separate typical and perfect use. The NHS reports 94% and over 99%, respectively, over one year. Update E32 together. | [NHS][ref046] · [CDC][ref048] |
| 75 · [How do you use the contraceptive injection?][ref049] | Off | The one- or three-month schedule misses two-month preparations. Name the product and check its timing and backup rules. | [Family Planning Handbook][ref050] · [CDC][ref048] · [Türkiye Ministry of Health][ref051] |
| 84 · [What is the contraceptive pill?][ref052] | Off | Remove the general warning against progestin-only pills for teenagers. Age alone does not support that restriction. | [CDC][ref053] · [WHO][ref035] |
| 91 · [How many times can I use the emergency contraceptive pill?][ref054] | Off | Replace the symmetric five-day rule. Guidance distinguishes the order of ulipristal and levonorgestrel and different intervals. | [WHO][ref036] · [FSRH][ref055] |
| 96 · [What are the disadvantages of the emergency copper IUD?][ref056] | Off | Separate the criteria for placing a copper IUD from advice on emergency contraceptive pills when pregnancy is uncertain. | [WHO][ref036] · [CDC][ref032] |
| 97 · [What are the disadvantages of emergency contraceptive pills?][ref057] | Off | Avoid discouraging timely advice solely because pregnancy is suspected. Explain the limits of pills in an established pregnancy. | [WHO][ref036] · [FSRH][ref055] |
| 110 · [How do you use exclusive breastfeeding?][ref058] | Off | Correct the feeding intervals. CDC specifies at most four hours by day and six at night, along with the other two criteria. | [CDC][ref059] |
| 117 · [How do you use vasectomy?][ref060] | Off | Remove the option to substitute 20 ejaculations for semen analysis. Explain interim protection until confirmation. | [CDC][ref041] |
| 128 · [How long before the fertilized egg reaches the womb?][ref061] | On | Separate arrival in the uterus from implantation. The sample conflates their approximate timing. | [MSD Manual][ref062] |
| 132 · [How do I know if I am pregnant?][ref063] | Off | Reconcile the claim about unprotected sex with contraceptive failure. Consolidate the repeated testing instructions. | [NHS 1][ref064] · [NHS 2][ref065] · [NHS 3][ref046] |
| 134 · [What is an ectopic pregnancy?][ref066] | Off | Replace the prediction of certain death with clear urgency, emergency warning signs and appropriate assessment. | [NHS 1][ref067] · [NHS 2][ref068] |
| 145 · [I’m tired all the time…is there something wrong with me?][ref069] | On | Remove the blanket classification of yoghurt and kefir as iron-rich. Fatigue alone cannot establish anaemia. | [NHS][ref070] · [NIH 1][ref071] · [NIH 2][ref072] |
| 149 · [How do I know if the beauty products I use are safe?][ref073] | On | Remove the categorical list of toxic ingredients. Safety depends on formulation and exposure, and natural origin is no guarantee. | [FDA 1][ref074] · [FDA 2][ref075] |
| 154 · [How can I make my skin whiter?][ref076] | On | Remove citrus face-mask advice given the risk of skin reactions in sunlight. Specify which products and ingredients pose risks. | [FDA][ref077] · [Cleveland Clinic][ref078] |
| 167 · [What should I do about pain during my period?][ref079] | On | List paracetamol and acetaminophen as names for one ingredient. Avoid suggesting that they are separate medication choices. | [FDA][ref080] · [NHS][ref081] |
| 168 · [Is it normal to have pain during my period?][ref082] | On | Separate common cramps from fainting. Include a clear prompt for assessment after fainting and for severe or worsening pain. | [NHS 1][ref081] · [NHS 2][ref083] |
| 188 · [I have lots of clots in my menstrual flow, is this normal?][ref084] | On | The question concerns many clots. Replace blanket reassurance with signs of heavy bleeding and when to seek assessment. | [NHS][ref085] · [CDC][ref086] |
| 214 · [I feel sad or worried all the time... should I be worried?][ref002] | On | Replace the uninterrupted-sadness requirement. Make clear that readers can seek help immediately and verify the referral. | [WHO][ref087] · [NIMH][ref088] · [NHS][ref089] · [Help entries][ref090] |
| 216 · [I am young & being pressured to get married. What can I do?][ref003] | On | Direct refusal may increase danger. Put safety and access to confidential, trusted support first. | [UNICEF][ref091] · [UK guidance][ref092] · [Help entries][ref090] |
| 218 · [Why does child marriage happen?][ref093] | On | Remove the claim that almost no boys marry before 15. UNICEF documented substantial numbers in its 2019 analysis. | [UNICEF 1][ref091] · [UNICEF 2][ref094] |
| 220 · [Which rights are respected in my country?][ref095] | On | Distinguish signing, ratification or accession, and implementation of a treaty. | [UNICEF 1][ref096] · [UNICEF 2][ref097] |
| 221 · [As a girl, do I have any specific rights?][ref098] | On | The UN General Assembly adopted the Declaration. Separate the source of each right from conditions such as voting age. | [UN 1][ref099] · [UN 2][ref100] · [UNICEF][ref101] |
| 224 · [What does it mean when people talk about ‘human rights’?][ref102] | On | Describe adoption in 1948. Remove the claim that every UN member signed the Declaration as a treaty. | [UN 1][ref099] · [UN 2][ref100] · [UNICEF][ref096] |
| 236 · [Is it true that women who have their periods are impure, dirty, sick or even cursed?][ref103] | On | Retain the message against stigma. Pregnancy can occur before a first period, so prior menstruation is not a prerequisite. | [NHS 1][ref104] · [NHS 2][ref105] |
| 266 · [If your body has both girl and guy parts… what does it mean?][ref106] | On | Broaden the definition of intersex traits beyond small external differences. Remove categorical anatomical claims. | [NHS][ref107] · [WHO][ref108] |
| 274 · [How will your life be affected if you’re gay?][ref109] | On | The count of 30 countries is dated. Remove it or cite a dated list of jurisdictions. Check family law claims separately. | [Pew][ref110] · [WHO][ref108] |
| 276 · [What are the parts inside girls’ bodies?][ref111] | On | Describe sperm cells as moving through the reproductive tract. Distinguish semen from sperm and specify vaginal birth. | [Cleveland Clinic 1][ref112] · [Cleveland Clinic 2][ref113] · [Cleveland Clinic 3][ref114] |
| 309 · [What are the parts on the outside of boys’ bodies?][ref115] | On | The epididymis stores and transports sperm cells. Correct the reference to semen. | [Cleveland Clinic 1][ref042] · [Cleveland Clinic 2][ref114] |

### App help (8)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| 311 · [What happens if I log out of the app?][ref116] | On | The v9 logout dialog says the profile stays on the phone. Separate sign-out, deletion and recovery on a different phone. | [Legacy index][ref117] · [v9 LogOutPopup][ref118] · [v9 en][ref119] |
| 315 · [How does PeriodTracker keep my account secure?][ref120] | On | The legacy editor can display the selected secret question. Narrow the visibility claim and confirm support capabilities. | [v9 types][ref121] · [Legacy EditSecretModal][ref122] · [Legacy ForgotPassword][ref123] |
| 319 · [Why do I need to log in every time I open the app?][ref124] | On | In the v9 snapshot the relevant settings row opens a placeholder. Remove the instruction to turn off the prompt there. | [v9 SettingsScreen][ref125] · [v9 WhosUsingOkyScreen][ref126] |
| 323 · [What do I do if I forget my username?][ref127] | On | The v9 profile picker shows saved names. Direct users there first when they still have the same phone. | [v9 WhosUsingOkyScreen][ref126] · [Legacy registry][ref128] · [v9 en][ref119] |
| 326 · [I asked PeriodTracker a question but didn't get a reply - why not?][ref129] | On | The v9 contact row opens a placeholder. Avoid claiming messages reach the team through this path. | [v9 SettingsScreen][ref125] |
| 335 · [Why does it say 'that seems too long for a period'?][ref005] | On | Separate the app limit from medical advice. Help for heavy bleeding should not depend on reaching 11 days. Verify the referral. | [Legacy PredictionEngine 1][ref130] · [Legacy PredictionEngine 2][ref131] · [NHS][ref085] · [Help entries][ref090] |
| 337 · [Is any encyclopedia content restricted for different ages?][ref132] | On | The v9 encyclopedia checks article minimum age. Remove the unrestricted-access claim for that version and verify other content types independently. | [v9 articles][ref133] · [v9 EncyclopediaContext][ref134] |
| 339 · [Why does it say 'sorry dear, that's too long ago to change'?][ref135] | On | The legacy check uses available history, resulting period length and spacing. A fixed ten-day cutoff misdescribes the logic. | [Legacy PredictionEngine 1][ref130] · [Legacy PredictionEngine 2][ref131] |

## Context

### General articles (44)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| 3 · [What is the difference between gender and sex?][ref136] | On | Distinguish social roles, personal identity and expression. Allow for variation in sex characteristics. | [WHO][ref108] |
| 18 · [Does COVID-19 affect older people more?][ref137] | On | Keep the risk associated with older age. Qualify the list of conditions by the strength of evidence for each. | [CDC][ref138] |
| 26 · [What should I do if my family or I show symptoms?][ref139] | On | Remove the time-dependent comparison of cold and flu prevalence. Retain the advice on reducing contact when ill. | [WHO][ref024] · [CDC][ref027] |
| 29 · [How can I protect myself and others?][ref140] | On | Explain ventilation and risk reduction alongside distance. A one-metre gap cannot guarantee protection. | [WHO 1][ref141] · [WHO 2][ref142] · [CDC][ref027] |
| 32 · [What are the advantages of tubal ligation?][ref143] | Off | Separate possible ovarian cancer risk reduction from the other benefits of sterilisation. Avoid implying protection against STIs. | [Family Planning Handbook][ref144] · [CDC][ref041] |
| 45 · [What are the best way for teenagers to prevent pregnancy?][ref145] | Off | Separate typical-use effectiveness from ease of access, cost and STI protection. These vary by method and setting. | [NHS][ref046] · [WHO 1][ref044] · [WHO 2][ref146] |
| 59 · [How effective is fertility awareness?][ref147] | Off | Name the fertility awareness method and study population. The quoted annual rates cannot represent every method. | [NHS][ref046] · [CDC 1][ref148] · [CDC 2][ref149] |
| 65 · [What are the advantages of the female condom?][ref150] | Off | Remove the unsupported claim of superior STI protection. Specify that access and possible reactions vary. | [CDC 1][ref151] · [CDC 2][ref045] · [WHO][ref044] |
| 70 · [How effective is the female condom?][ref152] | Off | The pregnancy estimates match the NHS table. Remove the unsupported comparison of HIV prevention with external condoms. | [NHS][ref046] · [CDC][ref151] |
| 80 · [What are the advantages of the contraceptive pill?][ref153] | Off | Identify combined pills and distinguish possible prevention from treatment of existing cysts. Source the breast cyst claim separately. | [Family Planning Handbook][ref154] · [WHO][ref035] |
| 81 · [How effective is the contraceptive pill?][ref155] | Off | The sample gives 95% for typical use, while the NHS gives 91%. Cite a population, duration and consistent reference. | [NHS][ref046] · [WHO][ref035] |
| 82 · [Why do some people use two contraceptive methods?][ref156] | Off | Retain the rationale for dual protection. Source or remove the combined near-100% estimate. | [WHO][ref044] · [NHS][ref046] |
| 85 · [What are the disadvantages of the contraceptive pill?][ref157] | Off | Separate pill-specific timing from possible side effects. Qualify causal claims about weight and libido. | [NHS 1][ref029] · [NHS 2][ref030] · [NHS 3][ref158] · [NHS 4][ref159] |
| 93 · [How effective is the male condom?][ref160] | Off | Source the annual typical-use estimate. The sample reports 12 pregnancies per 100 and the NHS estimate implies 18. | [NHS][ref046] · [WHO][ref044] · [CDC][ref149] |
| 99 · [What are the advantages of the emergency copper IUD?][ref161] | Off | Avoid a promise that nobody will know. Specify the device when giving duration of protection. | [WHO 1][ref033] · [WHO 2][ref036] · [NHS][ref038] |
| 104 · [How long do I have to get emergency contraception?][ref162] | Off | Distinguish product-specific instructions from general five-day guidance. Emphasise prompt access to advice. | [WHO][ref036] · [CDC][ref163] · [NHS][ref164] |
| 106 · [How well does the emergency copper IUD prevent pregnancy?][ref165] | Off | Give the time window and retain the qualifier “over” in the WHO estimate for a copper IUD. | [WHO][ref036] |
| 108 · [How do you use emergency contraceptive pills?][ref166] | Off | Check local dispensing rules. Align timing with item 104 instead of giving every product the same instructions. | [NHS][ref164] · [CDC][ref163] · [WHO][ref036] |
| 126 · [Is teenage pregnancy a bad thing?][ref167] | On | Describe increased risks without assuming a particular education outcome. Check legal claims and provide safe access to support. | [WHO][ref146] · [UNICEF 1][ref091] · [UNICEF 2][ref168] |
| 130 · [How long is pregnancy?][ref169] | On | Specify whether the estimate starts at conception or the last menstrual period. These conventions differ by about two weeks. | [Cleveland Clinic][ref170] · [NHS][ref171] |
| 135 · [What is a tubal pregnancy?][ref172] | Off | Keep the rupture warning. Allow for individual management under specialist supervision. | [NHS 1][ref067] · [NHS 2][ref068] |
| 136 · [What should I do if I think I am pregnant?][ref173] | Off | Avoid suggesting marriage as a solution. Check available options locally and emphasise support without pressure. | [NHS][ref064] · [UNICEF 1][ref091] · [UNICEF 2][ref168] |
| 140 · [My boyfriend is pressuring me to have sex…what should I do?][ref174] | On | Preserve freely given consent. Avoid assigning blame to someone under pressure or assuming uniform legal consequences. | [UNICEF 1][ref168] · [UNICEF 2][ref101] |
| 146 · [Why does my weight change when I have my period?][ref175] | On | Fluid retention can occur. Avoid a universal 1.5–2.5 kg range or a guarantee of spontaneous resolution. | [Cleveland Clinic][ref176] |
| 153 · [Is it bad that I want to change things about my body?][ref001] | On | Retain support for distress about appearance. Verify the destination before directing readers to the help directory. | [NHS][ref177] · [Help entries][ref090] |
| 159 · [Do periods cause anaemia or iron deficiency?][ref178] | On | Separate dietary information from decisions about iron supplements. Address heavy bleeding as a possible underlying cause. | [NHS 1][ref070] · [NHS 2][ref085] |
| 189 · [The colour of my menstrual flow changes – sometimes it’s dark and other times it’s light, is this normal?][ref179] | On | Colour can vary. Remove the categorical claim that changes can never matter, especially with pain or unexpected bleeding. | [NHS 1][ref180] · [NHS 2][ref085] · [NHS 3][ref181] |
| 195 · [My cycle is irregular, is this a problem?][ref182] | On | Explain which prolonged gaps warrant assessment even in the early years after periods begin. | [AAP][ref183] · [NHS][ref184] |
| 200 · [What is a menstrual cycle?][ref185] | On | Distinguish adult cycle ranges from adolescent patterns. Align the related quiz and card E28 and E31. | [NHS][ref105] · [AAP][ref183] |
| 201 · [When does ovulation happen?][ref186] | On | Present the interval as approximate. Use the same source as item 197 and explain prediction uncertainty. | [NHS][ref105] · [CDC][ref148] |
| 208 · [What age do girls start their periods? At what age do periods stop?][ref187] | On | Separate the range of possible ages from advice to seek assessment if periods have not started by age 15. | [NHS 1][ref188] · [NHS 2][ref189] |
| 217 · [Is there anything I can do to stop child marriage?][ref190] | On | Add privacy safeguards to public advocacy suggestions. Avoid putting a child in charge of confronting people who may pose a risk. | [UNICEF 1][ref091] · [UNICEF 2][ref191] |
| 219 · [Is it OK to get married when you're under 18?][ref192] | On | Retain the definition and documented risks. Source the claim about the next generation’s education separately. | [UNICEF][ref091] · [WHO][ref146] |
| 222 · [My rights aren’t being respected. What should I do?][ref193] | On | Check whether the named complaint bodies exist locally. Prioritise safety before confrontation, mediation or publicity. | [UNICEF 1][ref101] · [UNICEF 2][ref191] · [UK guidance][ref092] |
| 223 · [As a young person, do I have any ‘rights’?][ref194] | On | Include the qualification in Article 1 of the Convention. Avoid a universal claim about legal capacity at age 18. | [UNICEF][ref101] |
| 261 · [What does transgender mean?][ref195] | On | Define transgender identity in relation to sex assigned at birth. Distinguish expression from identity and avoid a universal body narrative. | [WHO][ref108] · [APA][ref196] |
| 262 · [Why are some people transgender?][ref197] | On | Retain uncertainty about causes. Avoid using proposed factors to explain any individual’s identity. | [APA][ref196] |
| 263 · [Are transgender people gay?][ref198] | On | Clarify that a trans person can have any sexual orientation. Avoid a categorical opening answer. | [WHO][ref108] · [APA][ref199] |
| 264 · [How is your life different if you’re transgender?][ref200] | On | Describe optional social, legal and medical changes without a prescribed sequence. Check local access. | [WHO 1][ref201] · [WHO 2][ref108] |
| 270 · [Why are some people gay?][ref202] | On | Avoid presenting a list of established causes of sexual orientation. The evidence does not identify a single explanation. | [APA][ref199] |
| 272 · [Am I gay?][ref004] | On | Avoid treating attraction as a phase or promising future certainty. Verify a safe, immediate support route for urgent distress. | [APA][ref199] · [NIMH][ref088] · [Help entries][ref090] |
| 277 · [What are the parts on the outside of girls’ bodies?][ref203] | On | Describe the visible part of the clitoris accurately. Avoid implying that hymen appearance establishes sexual history. | [Cleveland Clinic][ref112] · [WHO][ref204] |
| 279 · [At what age do boys start making sperm and ejaculating?][ref205] | On | Allow for variation in puberty. Remove the absolute statement that sperm production never stops. | [AAP][ref206] · [Cleveland Clinic 1][ref042] · [Cleveland Clinic 2][ref114] |
| 308 · [Are there male and female sperm?][ref207] | On | Qualify the typical XX and XY patterns and avoid implying that they determine every individual’s development or identity. | [MedlinePlus 1][ref208] · [MedlinePlus 2][ref209] · [WHO][ref108] |

### App help (11)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| 316 · [How do I change my secret question?][ref210] | On | The legacy question editor contains these fields. Check the v9 profile flow before describing the same steps. | [Legacy EditSecretModal][ref122] · [v9 MyProfileScreen][ref211] · [v9 types][ref212] |
| 318 · [How do I change my password?][ref213] | On | The legacy password dialog accepts the new password and secret answer. Verify the sequence and availability for each version. | [Legacy EditPasswordModal][ref214] · [v9 MyProfileScreen][ref211] · [v9 types][ref212] |
| 321 · [How do I change my username?][ref215] | On | In v9, use Settings and the profile form. Account for nickname availability when describing the save action. | [v9 SettingsScreen][ref125] · [v9 MyProfileScreen][ref211] · [v9 types][ref212] |
| 324 · [Why can't I put in period information for the future?][ref216] | On | The legacy date dialog blocks future entries. Qualify the lower limit for editing the earliest cycle. | [Legacy DayModal][ref217] · [Legacy PredictionEngine][ref131] |
| 325 · [Can I use PeriodTracker with more than one user?][ref218] | On | Describe shared profiles, visible names and password entry. Test relaunch behaviour before promising isolation in every situation. | [v9 WhosUsingOkyScreen][ref126] · [v9 LogOutPopup][ref118] · [v9 SettingsScreen][ref125] |
| 330 · [I share a phone with my sister - can I still use PeriodTracker?][ref219] | On | Align the shared-device instructions with item 325. Check the password prompt on relaunch for the specified version. | [v9 WhosUsingOkyScreen][ref126] · [v9 LogOutPopup][ref118] · [v9 SettingsScreen][ref125] |
| 332 · [Why can't I put in a period length of more than 11 days?][ref220] | On | The legacy history check rejects a computed length of 11 or more in one path. Test 10, 11 and 12 days in each editing flow. | [Legacy PredictionEngine 1][ref130] · [Legacy PredictionEngine 2][ref131] · [Legacy DayModal][ref221] |
| 341 · [Can I change the dates I put in when I first signed up?][ref222] | On | Distinguish onboarding answers from editable cycle history. Avoid promising that every additional entry improves prediction accuracy. | [Legacy PredictionEngine][ref131] · [Legacy smartPredictionSaga][ref223] |
| 342 · [Can boys use PeriodTracker too?][ref006] | On | Check the actual welcome screen before directing users to an information button. Verify the help directory and the separate claim about user research. | [v9 types][ref121] · [v9 WelcomeScreen][ref224] · [v9 EncyclopediaContext][ref134] |
| 344 · [Why does it say 'that is too close to the previous period'?][ref225] | On | The legacy two-day rule appears in specific paths. Describe when it applies without treating it as a medical rule or a universal error message. | [Legacy PredictionEngine 1][ref130] · [Legacy PredictionEngine 2][ref131] · [Legacy PredictionEngine 3][ref226] · [Legacy DayModal][ref221] |
| 346 · [My period was due, but it didn't come. What should I do?][ref007] | On | Provide appropriate guidance on late periods and pregnancy testing. Verify the support destination for each locale. | [NHS 1][ref184] · [NHS 2][ref064] · [AAP][ref183] · [Help entries][ref090] |

## Evidence gaps

### General articles (8)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| 23 · [Where is this information from?][ref227] | On | Joint school guidance exists. Ask for a version-specific record before claiming UNICEF checked every message. | [UNICEF][ref228] |
| 133 · [How many sperm does it take to fertilize the egg?][ref229] | On | A single sperm normally fertilises the egg. Source or remove the asserted prerequisite of about 50 sperm. | [Cleveland Clinic][ref113] · [MSD Manual][ref062] |
| 150 · [How can I change my body?][ref230] | On | Source or remove deterministic predictions about weight and muscle gain based on three body types. | [NIDDK][ref231] |
| 151 · [Why do I struggle to lose/put on weight?][ref232] | On | Remove the unsupported explanation of inevitable fat storage in anticipation of future starvation. Focus on adequate nutrition. | [NIDDK][ref231] |
| 197 · [Is ovulation on Day 14, in the middle of the cycle?][ref233] | On | Retain variability. Source or remove the six-day example and avoid treating a calendar prediction as confirmation. | [NHS][ref105] · [CDC][ref148] |
| 280 · [What are spontaneous erections?][ref234] | Off | Spontaneous erections are documented. Source or remove the daily figure of 20 or more. | [AAP][ref235] |
| 291 · [What color is semen?][ref236] | On | Source or remove the fixed first year of clear semen. Appearance can vary. | [Cleveland Clinic][ref114] · [AAP][ref206] |
| 300 · [How many sperm are in an ejaculation?][ref237] | On | Source the claimed average of 180 million per ejaculation. Distinguish total count from concentration per millilitre. | [MedlinePlus][ref238] · [Cleveland Clinic][ref114] · [AAP][ref206] |

### App help (6)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| 312 · [How does PeriodTracker keep my day card and period dates private?][ref239] | On | The legacy prediction request includes an identifier and cycle fields. Check data handling and the applicable policy before promising complete anonymity or local-only storage. | [Legacy smartPredictionSaga][ref223] · [v9 en][ref240] · [v9 SettingsScreen][ref125] |
| 313 · [What happens if I use PeriodTracker on a different phone?][ref241] | On | Verify exactly which records transfer across devices. Profile recovery alone cannot establish what happens to every diary entry. | [v9 en 1][ref119] · [v9 accountService][ref242] · [v9 en 2][ref240] |
| 314 · [Do I lose my information if I update the app?][ref243] | On | Test supported upgrade paths with local and synced profiles. Distinguish updates, reinstalls and device changes before making retention guarantees. | [Legacy legacyMigration][ref244] · [v9 en][ref119] · [v9 types][ref212] |
| 320 · [Why does PeriodTracker take up more space than my other apps?][ref245] | Off | Downloaded articles are stored locally. Comparative storage use and exclusive local storage of diary entries need separate evidence. | [v9 articleService][ref246] · [v9 downloadService][ref247] · [v9 en][ref240] |
| 322 · [What do I do if I forget my secret answer?][ref248] | On | The legacy recovery form uses a secret answer. Confirm support policy and alternatives before recommending a new account. | [Legacy ForgotPassword][ref123] · [v9 types][ref212] · [v9 accountService][ref242] |
| 338 · [Why is this app heavier than other apps on my phone?][ref249] | On | Align this second storage article with 320. Retain the two distinct record IDs while resolving the duplicate advice. | [v9 articleService][ref246] · [v9 downloadService][ref247] · [v9 en][ref240] |

## Supported points

### General articles (4)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| 20 · [Are antibiotics effective in treating COVID-19?][ref250] | On | Retain the distinction between viral infection and a clinician treating a separate bacterial infection. | [WHO][ref251] |
| 21 · [What is this section about?][ref252] | On | This introduction describes the section’s purpose. Check the dated claims below before encouraging readers to share it. | [WHO][ref024] · [UNICEF][ref228] |
| 24 · [What are the symptoms?][ref253] | On | The symptom examples are consistent with guidance. Make breathing difficulty easy to identify as an emergency sign. | [WHO][ref024] · [CDC][ref027] |
| 27 · [Should I wear a medical mask?][ref254] | On | The combination of masks, ventilation and hygiene is supported. Keep local advice current. | [WHO 1][ref142] · [WHO 2][ref141] · [CDC][ref027] |

## Earlier checks

These 26 articles, three quizzes and three cards retain their earlier scope. A directory check covers the referral only.

### Articles (26)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| E01 · [Are there any medicines to prevent or treat COVID-19?][ref255] | On | Recheck treatment availability and the universal prevention claim by country, date and eligible population. | [CDC 1][ref256] · [CDC 2][ref257] |
| E02 · [What are the advantages of the contraceptive implant?][ref258] | Off | Replace the fixed 24-hour start with implant-specific initiation and backup guidance. | [CDC 1][ref259] · [CDC 2][ref048] |
| E03 · [How well do emergency contraceptive pills work?][ref260] | Off | Check the 70 kg threshold and time-specific percentages against the named emergency contraceptive product. | [WHO][ref036] · [CDC][ref163] |
| E04 · [What are the advantages of the contraceptive injection?][ref261] | Off | Replace the fixed 24-hour start with injection-specific guidance on timing and additional protection. | [CDC 1][ref259] · [CDC 2][ref048] |
| E05 · [How does emergency contraception work?][ref262] | Off | Align the copper IUD mechanism with WHO guidance on preventing fertilisation. Remove the categorical implantation claim. | [WHO][ref036] |
| E06 · [How effective is exclusive breastfeeding?][ref263] | Off | Match item 110 on all three criteria and the different daytime and overnight intervals. | [CDC][ref059] |
| E07 · [I said no, but my boyfriend forced me. What should I do?][ref008] | On | Verify that the referral offers safe access to support after sexual assault. | [Help entries][ref090] |
| E08 · [I had sex but I didn't want to. How do I stop feeling bad?][ref009] | On | Check that readers can reach confidential support after unwanted sex. | [Help entries][ref090] |
| E09 · [How do I use a menstrual cup?][ref264] | On | Tie cup removal, cleaning and maximum wear to the product instructions. Distinguish disposable and reusable products. | [FDA][ref265] |
| E10 · [How often should I change a menstrual cup?][ref266] | On | Check the fixed 12-hour interval and replacement timeline against product-specific instructions. | [FDA][ref265] |
| E11 · [My period is heavy, is this normal?][ref267] | On | Replace the total of 16 products per period as a defining threshold. Retain rate of saturation and impact on daily life. | [CDC][ref086] |
| E12 · [What is spotting?][ref268] | On | Explain when to have unexpected bleeding assessed and highlight urgent symptoms. Align the quiz E27. | [NHS][ref181] |
| E13 · [What is self-harm?][ref010] | On | Check that the self-harm article points to a working, appropriate support service. | [Help entries][ref090] |
| E14 · [How do I know if I am depressed? (or someone else)][ref011] | On | Confirm that the depression referral is available to readers seeking help for themselves or a friend. | [Help entries][ref090] |
| E15 · [I feel like dying sometimes... is this normal?][ref012] | On | Put immediate danger guidance first. Verify the crisis support destination before enabling this article. | [WHO][ref087] · [NIMH][ref088] · [Help entries][ref090] |
| E16 · [I am already married. What can I do?][ref013] | On | Verify age-appropriate, confidential support for someone already married as a child. | [Help entries][ref090] |
| E17 · [Am I just moody or am I depressed?][ref014] | On | Separate symptom duration from the timing of urgent help. Check the destination linked from the article. | [WHO][ref087] · [NIMH][ref088] · [Help entries][ref090] |
| E18 · [How should I take care of my skin?][ref269] | On | Use age-specific sleep guidance. Source or remove the fixed daily water target. | [CDC][ref270] |
| E19 · [I'm a boy but I feel like I'm really a girl. What can I do?][ref015] | On | Verify the availability and confidentiality of support for young people exploring identity. | [Help entries][ref090] |
| E20 · [I'm a girl but feel like I'm really a boy. What can I do?][ref016] | On | Apply the same referral check to this separate identity article. | [Help entries][ref090] |
| E21 · [I think I have been abused sexually…what should I do?][ref017] | On | Check that the referral reaches a service equipped for suspected sexual abuse. | [Help entries][ref090] |
| E22 · [How can I stop someone touching me if I don’t want them to?][ref018] | On | Test the help route for readers seeking support after unwanted touching. | [Help entries][ref090] |
| E23 · [A guy touched me in a sexual way. It didn’t feel right, why?][ref019] | On | Confirm that the support destination is suitable for a child disclosing unwanted sexual contact. | [Help entries][ref090] |
| E24 · [What should I do if I’m being sexually harassed?][ref020] | On | Ensure the harassment referral points to a working service in the target region. | [Help entries][ref090] |
| E25 · [A guy has asked for private photos. Should I send them?][ref021] | On | Verify a safe reporting route for pressure to share private images. | [Help entries][ref090] |
| E26 · [What do I do if a guy threatens to share my private photos?][ref022] | On | Verify a confidential reporting route for threats to distribute private images. | [Help entries][ref090] |

### Quizzes (3)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| E27 · [A bit of blood between periods (called spotting) is normal. 🔴][ref271] | On | Review the answer key and both feedback messages together. Avoid blanket reassurance about bleeding between periods. | [NHS][ref181] |
| E28 · [How many days are there in a menstrual cycle? 🗓][ref272] | On | Clarify the target age group before using a single correct cycle-length range. Align with item 200. | [AAP][ref183] · [NHS][ref105] |
| E29 · [If you feel sad now and again, you've got depression. 😭][ref273] | On | The key rejects occasional sadness as a diagnosis. Revise both explanations that require uninterrupted symptoms. | [WHO][ref087] |

### Cards (3)

| ID and English record | Flag | Finding and suggested action | References |
|---|---|---|---|
| E30 · [In regular cycles, ovulation happens 10–15 days before your next period. 📆][ref274] | On | Present timing as an estimate and align with items 197 and 201. | [NHS][ref105] · [CDC][ref148] |
| E31 · [The menstrual cycle can be between 21–35 days — everyone is different! 👑][ref275] | Off | Reconcile the 21–35 day range with adolescent guidance and the related quiz E28. | [AAP][ref183] · [NHS][ref105] |
| E32 · [The contraceptive injection is 99% effective at preventing pregnancy. 💉][ref276] | On | Specify typical versus perfect use and the reference period. Use the same source as article 74. | [NHS][ref046] |

## Import checks

The following checks used synthetic rows locally at commit `c549b96fb6ad`. They exercised the mapping and SQL value functions in memory. No SQL was executed and no CMS was contacted.

### Article publication flag

1. Map a valid article row with `live: false` using [fromEncyclopedia](https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/packages/core/src/mappers/encyclopedia.ts#L75-L90).
2. Inspect `articles.byId[id]`. The mapped object lacks the flag.
3. Pass the result with a locale to [getEncyclopedia](https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/scripts/generateSQL.ts#L95-L110). The generated article value for `live` is `1`. Explicitly restoring the boolean false before conversion produces `0`.

**Expected behaviour.** An explicit draft should remain a draft. Preserve the boolean and test both states. Decide separately how missing flags should be handled. This check does not establish that content was published.

### Numeric quiz answer keys

1. Create three valid quiz rows with numeric answer keys 1, 2 and 3. Repeat with text cells. The [CMS reader](https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/packages/cms/src/controller/DataController.ts#L542-L565) passes worksheet values to the mapper.
2. Run [fromQuizzes](https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/packages/core/src/mappers/quiz.ts#L31-L42) on each set. Each numeric row produces zero correct options. Each text row produces exactly one.
3. The [SQL quiz extractor](https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/scripts/generateSQL.ts#L141-L163) rejects the numeric cases because it cannot find a correct answer.

**Expected behaviour.** Accept equivalent valid numeric and text keys or reject invalid cell types with a clear row-level message before conversion. Test that only the intended option is selected.

[ref001]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2150-L2158>
[ref002]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2696-L2704>
[ref003]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2714-L2722>
[ref004]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3220-L3228>
[ref005]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3783-L3791>
[ref006]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3846-L3854>
[ref007]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3882-L3890>
[ref008]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2024-L2032>
[ref009]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2051-L2059>
[ref010]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2660-L2668>
[ref011]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2669-L2677>
[ref012]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2678-L2686>
[ref013]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2705-L2713>
[ref014]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2831-L2839>
[ref015]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3157-L3165>
[ref016]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3175-L3183>
[ref017]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3891-L3899>
[ref018]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3900-L3908>
[ref019]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3918-L3926>
[ref020]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3927-L3935>
[ref021]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3945-L3953>
[ref022]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3954-L3962>
[ref023]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L973-L981>
[ref024]: <https://www.who.int/news-room/fact-sheets/detail/coronavirus-disease-(covid-19)>
[ref025]: <https://www.who.int/docs/default-source/coronaviruse/situation-reports/20200121-sitrep-1-2019-ncov.pdf>
[ref026]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1027-L1035>
[ref027]: <https://www.cdc.gov/respiratory-viruses/prevention/precautions-when-sick.html>
[ref028]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1081-L1089>
[ref029]: <https://www.nhs.uk/contraception/methods-of-contraception/combined-pill/how-to-take-it/>
[ref030]: <https://www.nhs.uk/contraception/methods-of-contraception/progestogen-only-pill/how-to-take-it/>
[ref031]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1126-L1134>
[ref032]: <https://www.cdc.gov/contraception/hcp/usspr/intrauterine-contraception.html>
[ref033]: <https://www.who.int/news-room/fact-sheets/detail/intrauterine-devices>
[ref034]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1207-L1215>
[ref035]: <https://www.who.int/news-room/fact-sheets/detail/oral-contraceptives>
[ref036]: <https://www.who.int/news-room/fact-sheets/detail/emergency-contraception>
[ref037]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1342-L1350>
[ref038]: <https://www.nhs.uk/contraception/methods-of-contraception/ius-hormonal-coil/getting-it-fitted-or-removed/>
[ref039]: <https://www.kentcht.nhs.uk/leaflet/intrauterine-coil-fitting-guidance/>
[ref040]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1369-L1377>
[ref041]: <https://www.cdc.gov/contraception/hcp/usspr/permanent-contraception.html>
[ref042]: <https://my.clevelandclinic.org/health/body/9117-male-reproductive-system>
[ref043]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1432-L1440>
[ref044]: <https://www.who.int/news-room/fact-sheets/detail/condoms>
[ref045]: <https://www.cdc.gov/hiv/prevention/condoms.html>
[ref046]: <https://www.nhs.uk/contraception/choosing-contraception/how-well-it-works-at-preventing-pregnancy/>
[ref047]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1441-L1449>
[ref048]: <https://www.cdc.gov/contraception/hcp/usspr/injectables.html>
[ref049]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1450-L1458>
[ref050]: <https://fphandbook.org/chapter-4-progestin-only-injectables>
[ref051]: <https://hsgm.saglik.gov.tr/depo/birimler/kadin-ve-ureme-sagligi-db/Rehberler/Evlilik_Oncesi_Danismanlik_Rehberi.pdf#page=37>
[ref052]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1531-L1539>
[ref053]: <https://www.cdc.gov/contraception/hcp/usmec/progestin-only-contraceptives.html>
[ref054]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1594-L1602>
[ref055]: <https://cosrh.org/Common/Uploaded%20files/documents/fsrh-guideline-emergency-contraception03dec2020-amendedjuly2023-11jul.pdf#page=12>
[ref056]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1639-L1647>
[ref057]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1648-L1656>
[ref058]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1765-L1773>
[ref059]: <https://www.cdc.gov/contraception/hcp/usmec/lactational-amenorrhea-method.html>
[ref060]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1828-L1836>
[ref061]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1927-L1934>
[ref062]: <https://www.msdmanuals.com/home/women-s-health-issues/normal-pregnancy/stages-of-fetal-development>
[ref063]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1961-L1969>
[ref064]: <https://www.nhs.uk/pregnancy/trying-for-a-baby/doing-a-pregnancy-test/>
[ref065]: <https://www.nhs.uk/pregnancy/trying-for-a-baby/signs-and-symptoms-that-might-mean-youre-pregnant/>
[ref066]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1979-L1987>
[ref067]: <https://www.nhs.uk/conditions/ectopic-pregnancy/>
[ref068]: <https://www.nhs.uk/conditions/ectopic-pregnancy/treatment/>
[ref069]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2078-L2086>
[ref070]: <https://www.nhs.uk/conditions/iron-deficiency-anaemia/>
[ref071]: <https://ods.od.nih.gov/factsheets/iron-HealthProfessional/>
[ref072]: <https://ods.od.nih.gov/pubs/usdandb/iron-content.pdf#page=211>
[ref073]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2114-L2122>
[ref074]: <https://www.fda.gov/cosmetics/cosmetic-ingredients/parabens-cosmetics>
[ref075]: <https://www.fda.gov/cosmetics/resources-consumers-cosmetics/using-cosmetics-safely>
[ref076]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2159-L2167>
[ref077]: <https://www.fda.gov/consumers/health-fraud-scams/fda-warns-consumers-skin-products-containing-mercury-andor-hydroquinone>
[ref078]: <https://my.clevelandclinic.org/health/diseases/phytophotodermatitis>
[ref079]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2276-L2284>
[ref080]: <https://www.fda.gov/drugs/safe-use-over-counter-pain-relievers-and-fever-reducers/acetaminophen>
[ref081]: <https://www.nhs.uk/conditions/period-pain/>
[ref082]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2285-L2293>
[ref083]: <https://www.nhs.uk/conditions/fainting/>
[ref084]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2464-L2472>
[ref085]: <https://www.nhs.uk/conditions/heavy-periods/>
[ref086]: <https://www.cdc.gov/female-blood-disorders/about/heavy-menstrual-bleeding.html>
[ref087]: <https://www.who.int/news-room/fact-sheets/detail/depression>
[ref088]: <https://www.nimh.nih.gov/health/publications/teen-depression>
[ref089]: <https://www.nhs.uk/mental-health/children-and-young-adults/advice-for-parents/anxiety-in-children/>
[ref090]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5787-L5805>
[ref091]: <https://www.unicef.org/protection/child-marriage>
[ref092]: <https://www.gov.uk/government/publications/the-right-to-choose-government-guidance-on-forced-marriage/multi-agency-statutory-guidance-for-dealing-with-forced-marriage-and-multi-agency-practice-guidelines-handling-cases-of-forced-marriage-accessible>
[ref093]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2732-L2740>
[ref094]: <https://www.unicef.org/press-releases/115-million-boys-and-men-around-world-married-children-unicef>
[ref095]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2750-L2758>
[ref096]: <https://www.unicef.org/child-rights-convention/children-human-rights-explained>
[ref097]: <https://www.unicef.org/child-rights-convention/how-convention-works>
[ref098]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2759-L2767>
[ref099]: <https://legal.un.org/avl/ha/udhr/udhr.html>
[ref100]: <https://www.un.org/en/about-us/universal-declaration-of-human-rights>
[ref101]: <https://www.unicef.org/child-rights-convention/convention-text>
[ref102]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2786-L2794>
[ref103]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2897-L2906>
[ref104]: <https://collingwoodsurgery.nhs.uk/new-york/common-questions/pregnancycan-i-get-pregnant-just-after-my-period-has-finished>
[ref105]: <https://www.nhs.uk/conditions/periods/fertility-in-the-menstrual-cycle/>
[ref106]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3166-L3174>
[ref107]: <https://www.nhs.uk/conditions/differences-in-sex-development/>
[ref108]: <https://www.who.int/news-room/questions-and-answers/item/gender-and-health>
[ref109]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3238-L3246>
[ref110]: <https://www.pewresearch.org/religion/fact-sheet/same-sex-marriage-around-the-world/>
[ref111]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3256-L3264>
[ref112]: <https://my.clevelandclinic.org/health/body/9118-female-reproductive-system>
[ref113]: <https://my.clevelandclinic.org/health/articles/11585-conception>
[ref114]: <https://my.clevelandclinic.org/health/body/semen>
[ref115]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3549-L3557>
[ref116]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3567-L3575>
[ref117]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/screens/SettingsScreen/index.tsx#L32-L74>
[ref118]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/features/settings/LogOutPopup.tsx#L7-L16>
[ref119]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/i18n/en.json#L92-L114>
[ref120]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3603-L3611>
[ref121]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/core/accounts/types.ts#L1-L36>
[ref122]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/screens/EditProfileScreen/EditSecretModal.tsx#L106-L137>
[ref123]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/screens/AuthScreen/components/ForgotPassword.tsx#L68-L115>
[ref124]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3639-L3647>
[ref125]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/features/settings/SettingsScreen.tsx#L45-L145>
[ref126]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/features/onboarding/WhosUsingOkyScreen.tsx#L61-L111>
[ref127]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3675-L3683>
[ref128]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/services/userMetadata/registry.ts#L39-L68>
[ref129]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3702-L3710>
[ref130]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/prediction/PredictionEngine.ts#L20-L25>
[ref131]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/prediction/PredictionEngine.ts#L1020-L1051>
[ref132]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3801-L3809>
[ref133]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/core/articles/articles.ts#L33-L59>
[ref134]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/features/encyclopedia/EncyclopediaContext.tsx#L15-L30>
[ref135]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3819-L3827>
[ref136]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L802-L810>
[ref137]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L937-L945>
[ref138]: <https://www.cdc.gov/covid/hcp/clinical-care/underlying-conditions.html>
[ref139]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1009-L1017>
[ref140]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1036-L1044>
[ref141]: <https://www.who.int/news-room/questions-and-answers/item/coronavirus-disease-COVID-19-ventilation-and-air-conditioning>
[ref142]: <https://www.who.int/news-room/questions-and-answers/item/coronavirus-disease-covid-19-masks/>
[ref143]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1063-L1071>
[ref144]: <https://fphandbook.org/sites/default/files/JHU%20HBk22%20-%20Chapter%2012.pdf#page=2>
[ref145]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1180-L1188>
[ref146]: <https://www.who.int/news-room/fact-sheets/detail/adolescent-pregnancy>
[ref147]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1306-L1314>
[ref148]: <https://www.cdc.gov/contraception/hcp/usspr/standard-days-method.html>
[ref149]: <https://www.cdc.gov/contraception/about/>
[ref150]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1360-L1368>
[ref151]: <https://www.cdc.gov/mmwr/volumes/70/rr/rr7004a1.htm>
[ref152]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1405-L1413>
[ref153]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1495-L1503>
[ref154]: <https://fphandbook.org/side-effects-health-benefits-and-health-risks-13>
[ref155]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1504-L1512>
[ref156]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1513-L1521>
[ref157]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1540-L1548>
[ref158]: <https://www.nhs.uk/contraception/methods-of-contraception/combined-pill/side-effects/>
[ref159]: <https://www.nhs.uk/contraception/methods-of-contraception/progestogen-only-pill/side-effects-and-risks/>
[ref160]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1612-L1620>
[ref161]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1666-L1674>
[ref162]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1711-L1719>
[ref163]: <https://www.cdc.gov/contraception/hcp/usspr/emergency-contraception.html>
[ref164]: <https://www.nhs.uk/contraception/methods-of-contraception/emergency-contraceptive-pill-morning-after-pill/how-to-take-it/>
[ref165]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1729-L1737>
[ref166]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1747-L1755>
[ref167]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1909-L1917>
[ref168]: <https://www.unicef.org/eca/media/24066/file/12%20questions%20and%20answers%20about%20sexual%20and%20reproductive%20health%20and%20rights.pdf#page=20>
[ref169]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1944-L1951>
[ref170]: <https://my.clevelandclinic.org/health/diagnostics/22052-due-date-calculator>
[ref171]: <https://www.nhs.uk/pregnancy/finding-out/due-date-calculator/>
[ref172]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1988-L1996>
[ref173]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1997-L2005>
[ref174]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2033-L2041>
[ref175]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2087-L2095>
[ref176]: <https://health.clevelandclinic.org/do-you-gain-weight-when-on-your-period>
[ref177]: <https://www.nhs.uk/mental-health/conditions/body-dysmorphia/>
[ref178]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2204-L2212>
[ref179]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2473-L2482>
[ref180]: <https://www.nhs.uk/conditions/periods/>
[ref181]: <https://www.nhs.uk/symptoms/vaginal-bleeding-between-periods-or-after-sex/>
[ref182]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2528-L2536>
[ref183]: <https://www.healthychildren.org/English/health-issues/conditions/genitourinary-tract/Pages/Menstrual-Disorders.aspx>
[ref184]: <https://www.nhs.uk/symptoms/missed-or-late-periods/>
[ref185]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2572-L2580>
[ref186]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2581-L2589>
[ref187]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2643-L2651>
[ref188]: <https://www.nhs.uk/conditions/periods/starting-periods/>
[ref189]: <https://www.nhs.uk/conditions/menopause/>
[ref190]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2723-L2731>
[ref191]: <https://www.unicef.org/media/reporting-guidelines>
[ref192]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2741-L2749>
[ref193]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2768-L2776>
[ref194]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2777-L2785>
[ref195]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3121-L3129>
[ref196]: <https://www.apa.org/topics/lgbt/transgender.aspx>
[ref197]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3130-L3138>
[ref198]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3139-L3147>
[ref199]: <https://www.apa.org/topics/lgbtq/orientation>
[ref200]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3148-L3156>
[ref201]: <https://www.who.int/standards/classifications/frequently-asked-questions/gender-incongruence-and-transgender-health-in-the-icd>
[ref202]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3202-L3210>
[ref203]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3265-L3273>
[ref204]: <https://www.who.int/news-room/detail/17-10-2018-united-nations-agencies-call-for-ban-on-virginity-testing>
[ref205]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3283-L3291>
[ref206]: <https://www.healthychildren.org/English/ages-stages/gradeschool/puberty/Pages/Physical-Development-Boys-What-to-Expect.aspx>
[ref207]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3540-L3548>
[ref208]: <https://medlineplus.gov/genetics/understanding/basics/howmanychromosomes/>
[ref209]: <https://medlineplus.gov/genetics/condition/swyer-syndrome/>
[ref210]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3612-L3620>
[ref211]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/features/settings/MyProfileScreen.tsx#L52-L94>
[ref212]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/core/accounts/types.ts#L46-L85>
[ref213]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3630-L3638>
[ref214]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/screens/EditProfileScreen/EditPasswordModal.tsx#L17-L68>
[ref215]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3657-L3665>
[ref216]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3684-L3692>
[ref217]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/components/DayModal.tsx#L221-L297>
[ref218]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3693-L3701>
[ref219]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3738-L3746>
[ref220]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3756-L3764>
[ref221]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/components/DayModal.tsx#L170-L201>
[ref222]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3837-L3845>
[ref223]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/redux/sagas/smartPredictionSaga.ts#L20-L45>
[ref224]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/features/onboarding/WelcomeScreen.tsx#L23-L58>
[ref225]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3864-L3872>
[ref226]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/prediction/PredictionEngine.ts#L1080-L1097>
[ref227]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L982-L990>
[ref228]: <https://www.unicef.org/reports/key-messages-and-actions-coronavirus-disease-covid-19-prevention-and-control-schools>
[ref229]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1970-L1978>
[ref230]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2123-L2131>
[ref231]: <https://www.niddk.nih.gov/health-information/weight-management/take-charge-health-guide-teenagers>
[ref232]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2132-L2140>
[ref233]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2546-L2554>
[ref234]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3292-L3300>
[ref235]: <https://www.healthychildren.org/English/ages-stages/gradeschool/puberty/Pages/Concerns-Boys-Have-About-Puberty.aspx>
[ref236]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3390-L3398>
[ref237]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3469-L3477>
[ref238]: <https://medlineplus.gov/lab-tests/semen-analysis/>
[ref239]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3576-L3584>
[ref240]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/i18n/en.json#L25-L34>
[ref241]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3585-L3593>
[ref242]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/core/accounts/accountService.ts#L327-L361>
[ref243]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3594-L3602>
[ref244]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/app/src/services/migration/legacyMigration.ts#L1-L24>
[ref245]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3648-L3656>
[ref246]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/core/articles/articleService.ts#L1-L12>
[ref247]: <https://github.com/Oky-period-tracker/periodtracker/blob/c549b96fb6ad173a823ddd71307d8bd1fdb4a450/mobile/src/core/downloads/downloadService.ts#L45-L79>
[ref248]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3666-L3674>
[ref249]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3810-L3818>
[ref250]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L955-L963>
[ref251]: <https://www.who.int/news-room/questions-and-answers/item/coronavirus-disease-COVID-19>
[ref252]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L964-L972>
[ref253]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L991-L999>
[ref254]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1018-L1026>
[ref255]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L946-L954>
[ref256]: <https://www.cdc.gov/covid/hcp/vaccine-considerations/immunocompromised.html>
[ref257]: <https://www.cdc.gov/covid/treatment/index.html>
[ref258]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1108-L1116>
[ref259]: <https://www.cdc.gov/contraception/hcp/usspr/implants.html>
[ref260]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1171-L1179>
[ref261]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1549-L1557>
[ref262]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1585-L1593>
[ref263]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L1756-L1764>
[ref264]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2356-L2364>
[ref265]: <https://www.fda.gov/medical-devices/menstrual-product-options-facts-and-safe-use/menstrual-cups>
[ref266]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2365-L2373>
[ref267]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2510-L2518>
[ref268]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L2519-L2527>
[ref269]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L3058-L3066>
[ref270]: <https://www.cdc.gov/sleep/about/index.html>
[ref271]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L4776-L4793>
[ref272]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L4865-L4882>
[ref273]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L4901-L4918>
[ref274]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5316-L5322>
[ref275]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5346-L5352>
[ref276]: <https://github.com/Oky-period-tracker/periodtracker_resources-whitelabelled/blob/aad58ddf6d845945ef9d4191481f88c199280989/translations/content/en.ts#L5644-L5650>
