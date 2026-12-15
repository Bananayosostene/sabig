# SOFTWARE REQUIREMENTS Y'IKIMINA SABIG (GAP + IDEAS ANALYSIS)

**Ku:** ICT Commission y'Ikimina SABIG (abantu 10: web, finance, hosting, security...)
**Inyandiko isuzumwa:** *3. SOFTWARE REQUIREMENTS – Ibikenewe mu kubaka software izajya ikora imirimo y'Ikimina SABIG* (yateguwe na BoD)
**Itariki:** 15/12/2026 · **Intego:** ToRs zirangiye n'isoko ryatanzwe bitarenze **15/01/2027**

> **Uko wakoresha iyi nyandiko.** Buri gika cya document ya requirements (I.a – I.z, II.1 – II.11, III, Login, Mobile) gifite:
> - **Icyuho** – ibibura cyangwa ibidasobanutse;
> - **Task** – icyo uhawe icyo gika agomba gukora (mu ncamacye, ntabwo ari igisubizo);
> - **Twahindura / Twakongeraho** – igitekerezo n'impamvu yacyo.
>
> Ntabwo twanditse requirements nshya: ibi ni ibyerekezo gusa kugira ngo buri wese yicarane n'igika cye abyitekerereze. Ibyo document isanzwe ivuga ntitwabivuguruje, keretse aho bigaragara ko bivuguruzanya n'izindi nyandiko (Incamake, Excel).
>
> Icyitonderwa: draft ya ToRs (folder `ToRs/`) imaze gukemura bimwe muri ibi byuho. Aho bihari, twanditse "(ToRs §…)" kugira ngo mutazasubiramo akazi kakozwe, ahubwo mubanze mubigenzure.

---

## 0. Incamake: SABIG mu buryo busanzwe → mu ikoranabuhanga

| Mu buryo busanzwe (traditional) | Mu ikoranabuhanga (system) |
|---|---|
| Umunyamigabane atanga imigabane (CYIZERE), amafaranga y'inyongera (PICA), akuzuza amafishi | Accounts 2 zifunguka automatic; deposit yandikwa (cyangwa umunyamigabane akayishyiramo ubwe + inyemezabwishyu), igategereza approval |
| Ifishi SAB006 (kubikuza imigabane), SAB008 (gusaba inguzanyo), SAB010 (kuguriza ikimina), SAB013 (inguzanyo kuri WIN MORE) | Forms za online zifite validation y'amategeko (20%, amezi 3, 85%, 3×, 5×, 10%...) |
| Credit committee (7) yemeza n'amajwi 4, BoD itanga uburenganzira bwo gutanga amafaranga | Workflow: Loan officer → Committee (votes) → BoD → Accountant (contract + disbursement) → Operations Manager |
| Imibare y'inguzanyo, ubukererwe (0.25%/umunsi), ibyiciro (Sain, A–E) bibarirwa muri Excel | Calculator + schedule + penalties + classification + NPL bibarwa na system buri munsi |
| Inyungu z'umwaka zigabanywa 15/10/5/70 hakurikijwe imigabane ya buri kwezi | Dividend engine ikoresha balance ya buri kwezi ya buri munyamigabane |
| Amakayi, inyemezabwishyu z'impapuro, nta gukurikirana uwakoze iki | Transaction reference, QR receipt, logs zidasibwa, maker-checker + "second eye" |

**Icyuho kinini kiri muri document ya requirements:** amategeko y'imikorere (business rules) ari muri *Incamake* ntabwo yahujwe na requirements. Requirements zivuga "buttons" ariko ntizivuga **amategeko system igomba kubahiriza**, kandi ntizivuga ko ayo mategeko agomba guhindurwa muri settings (**not hardcoded**) – nk'uko twabyemeje mu nama.

---

## 1. Ibyemezo rusange twafashe mu nama (bigomba kugaragara muri requirements)

| # | Icyemezo cy'inama | Aho kitari muri document | Igitekerezo |
|---|---|---|---|
| M1 | **Flexibility + control:** loan products zongerwa/zihindurwa muri system bitari hardcoded; admin agena max duration, Flat cyangwa Declining | II.3 ivuga calculator gusa | Ongeramo "Loan Product Configurator" (reba II.3) n'ihame rusange (reba I – ibyongerwaho) |
| M2 | **Email za domain ya SABIG** zitandukanya staff n'abanyamigabane no mu rwego rwa permissions | I.j, I.k birahari ariko ntibivuga ingaruka kuri permissions | Reba I.j–k |
| M3 | **Environments 2** (testing + production) | I.e irahari (uat.sabig.rw) ariko inama yavuze dev.sabig.com/sabig.com | Twemeze domain imwe (.rw cyangwa .com) – reba I.e, I.i |
| M4 | **Second Eye (ijisho rya kabiri):** umuntu ureba buri gikorwa cyose binyuze muri notifications, ashobora kucyemeza cyangwa kugihagarika; buri gikorwa kigaragaza email na ID by'uwagikoze | Ntaho kiri (I.p ivuga Operations Manager gusa) | Reba I.o, I.p na III |
| M5 | **Ubwizigame bwishyizwemo n'umunyamigabane** + inyemezabwishyu → approval gusa | Ntaho kiri | Reba I.z na II.2 |
| M6 | **Reporting** | II.9 irahari ariko ni urutonde gusa | Reba II.9 |
| M7 | **Roles / User management** | I.h na III birahari ariko nta permission matrix | Reba I.h na III |
| M8 | **Ururimi rwo kwandika code** (programming language) | I.c ivuga Python + Java | Reba I.c |
| M9 | **Ururimi rw'inyandiko n'urwa system** (comment ya Eng. Samuel) | Document ivanga Ikinyarwanda n'Icyongereza | Reba igice cya 5 |

---

## 2. Igice I – General conditions (a → z)

### I.a – Izina rya commercial rya system
- **Icyuho:** Ntihavugwa uzafata icyemezo, igihe, n'uko izina rizarindwa (trademark RDB, domain).
- **Task:** Tegura uburyo bwo guhitamo izina (abatanga ibitekerezo, igihe ntarengwa) n'ibigenzurwa (domain irahari? izina ntirikoreshwa n'abandi?).
- **Twakongeraho:** Izina rya product ritandukanye n'irya "SABIG" kuko system izagurishwa ibindi bimina. *Impamvu:* abakiriya ntibagomba kumva ko bagiye muri SABIG.

### I.b – Customization (Logo, Motto, Welcome note, "Powered by…")
- **Icyuho:** Ntihavugwa ibindi bihinduka kuri buri kimina (amabara, header ya receipt, ururimi, amazina y'ibicuruzwa nka CYIZERE/PICA). Amagambo nyayo ya footer ntaremezwa ("Powerd & Developped" – hari amakosa).
- **Task:** Kora urutonde rw'ibintu byose bihinduka kuri buri kimina (branding + amazina y'accounts/products).
- **Twahindura:** Amazina nka "CYIZERE", "PICA", "WIN MORE", "KORA WUNGUKE" abe **labels zihindurwa** muri settings. *Impamvu:* ikindi kimina kizaba gifite amazina yacyo.

### I.c – Online + Python (kinini) + Java (gito) + AI
- **Icyuho:** (1) Ntihasobanurwa impamvu y'indimi 2 za programming – zongera ikiguzi cya maintenance n'abakozi bakenewe. (2) "AI Integration" ntivuga icyo AI izakora. (3) "Not offline" ariko abanyamigabane bamwe bafite internet idahamye.
- **Task:** (abafite skills za web) Mutekereze: ururimi rumwe rw'ibanze? Ni itegeko cyangwa ni icyifuzo? AI izakoreshwa he (help chat, loan risk hints, kumenya transactions zidasanzwe)?
- **Twahindura:** Andika "preferred stack" aho kuba itegeko, usabe uwupiganwa gusobanura impamvu y'ihitamo rye. AI ishyirwe muri phase 2, kandi ibe "advisory" gusa (umuntu niwe ufata icyemezo). *Impamvu:* bituma abapiganwa beza batavaho kubera stack, kandi AI idasobanuye yatuma igiciro kizamuka ku busa.

### I.d – Kwinjira na phone/email + password
- **Icyuho:** Nta 2FA/OTP; ntihavugwa uko umunyamigabane abona password ye bwa mbere, lockout nyuma yo kwibeshya kenshi, guhindura password ku nshuro ya mbere, session timeout.
- **Task:** (security) Sobanura "login lifecycle": guhabwa account → first login → OTP → kwibagirwa password → guhagarikwa.
- **Twakongeraho:** OTP itegetswe kuri staff roles zose; ku banyamigabane ibe option. *Impamvu:* staff bakora ku mafaranga y'abandi.

### I.e – Environments 2: UAT na Live
- **Icyuho:** Inama yavuze `dev.sabig.com` / `sabig.com`, document ivuga `uat.sabig.rw` / `sabig.rw`. Ntihavugwa ko database za UAT na Live zitandukanye, niba UAT izakoresha data nyakuri, n'uwemeza ko version iva kuri UAT ijya kuri Live.
- **Task:** (hosting) Emeza domain n'izina rya buri environment; sobanura release process (UAT → test → sign-off → Live).
- **Twakongeraho:** UAT ikoresha data z'igerageza cyangwa zahinduwe (anonymized), ntizikoreshe data nyakuri z'abanyamigabane. *Impamvu:* data protection (Law N° 058/2021).

### I.f – Staff part & Member part
- **Icyuho:** Abenshi muri staff (BoD, committee) nabo ni abanyamigabane. Ntihavugwa uko umuntu umwe akoresha impande zombi.
- **Task:** Sobanura uko umuntu umwe ahinduranya "member view" na "staff view", n'uko yabuzwa kwemeza ibikorwa bimureba (urugero: kwemeza inguzanyo ye bwite).
- **Twakongeraho:** Ihame rya **"nta wemeza igikorwa cye cyangwa ikimureba"** (segregation of duties).

### I.g – Reset password
- **Icyuho:** Inzira ikoreshwa (email/SMS), igihe link imara, n'uko staff wibagiwe password afashwa.
- **Task:** Bihuze na I.d (ni task imwe).

### I.h – Roles nshya na permissions
- **Icyuho:** Nta permission matrix (role × igikorwa). Ntihavugwa: uwemeza ko umuntu ahabwa role, kumuha role by'agateganyo (delegation) iyo undi ari mu kiruhuko, n'ibihe abagize committee/BoD bamara (manda) – iyo manda irangiye role igomba kuvaho.
- **Task:** (user management) Tegura imbonerahamwe: role × module × (view / create / approve / cancel / export).
- **Twakongeraho:** Guhabwa role cyangwa permission nshya nabyo bigomba approval + log. *Impamvu:* uwahabwa admin rights nta wundi ubizi ashobora kwiha uburenganzira bwose.

### I.i – Domain name (sabig.rw)
- **Icyuho:** .rw (RICTA) cyangwa .com? Ku bimina bizagura system: sub-domain ya SABIG (ikiminaX.sabig.rw) cyangwa domain yabo bwite?
- **Task:** (hosting) Tanga icyifuzo kimwe gifite igiciro n'uburyo bwo kugura/kuvugurura domain.

### I.j / I.k – Email z'abanyamigabane vs email za domain ku bafite roles
- **Icyuho (M2):** Document ivuga ko staff bakoresha webmail ya domain, ariko ntivuga:
  - niba permissions za staff zikora **gusa** iyo winjiye ukoresheje email ya domain;
  - ibikorwa iyo umukozi avuyeho (guhagarika mailbox, kwimurira inshingano undi);
  - mail provider n'igiciro (cPanel webmail, Google Workspace, Zoho…);
  - ku bindi bimina bizagura system, email zabo zizaba ku yihe domain.
- **Task:** (hosting + security) Sobanura "identity model": umuntu 1 = account 1 y'umunyamigabane + (iyo afite role) account ya domain.
- **Twakongeraho:** Email zihuriweho (`admin@`, `accountant@`) zisimburwe na email z'umuntu ku giti cye (`izina@sabig.rw`). *Impamvu:* M4 isaba ko buri gikorwa kigaragaza **umuntu nyawe** wagikoze; email isangiwe ntiyabigaragaza.
- **Icyitonderwa:** Document irimo email z'abantu nyakuri (tphilos2020@…, imansamgis@…, cniyokwizerwa@…). Mbere yo kuyiha abapiganwa, zisimburwe n'ingero (`member@example.com`). *Impamvu:* data protection.

### I.l – Hosting (Dedicated cloud server 16/32GB, SSD 512GB…)
- **Icyuho:** Specs zashyizweho mbere yo kumenya umubare w'abazayikoresha. Ntihavugwa: aho server iri (mu Rwanda cyangwa hanze – Law 058/2021 na NCSA), Windows cyangwa Linux, uzayicunga, backups, monitoring, igiciro cya buri kwezi, n'icyo bizaba iyo hagiyeho ibimina byinshi.
- **Task:** (hosting) Gereranya providers 2–3 (mu Rwanda vs hanze), igiciro, aho data ziba, backup; tanga minimum specs aho kuba specs zidahinduka.
- **Twahindura:** "Minimum specs + uwupiganwa asobanure ingano akeneye (sizing)". *Impamvu:* dedicated server ishobora kuba ihenze bidakenewe mu ntangiriro.

### I.m – "." (igika kirimo akadomo gusa)
- **Icyuho:** Ni igika kirimo ubusa.
- **Task:** Gikurweho cyangwa cyuzuzwe (birashoboka ko hari icyari giteganijwe kwandikwamo – baza uwanditse document).

### I.n – Transaction number yihariye ifite igisobanuro
- **Icyuho:** Isubiramo I.x. Ebyiri zigomba guhurizwa hamwe.
- **Task:** Reba I.x.

### I.o – Logs history (abinjiye, igihe bamazemo, ibyo bakoze)
- **Icyuho (M4):** Ntihavugwa: logs zidashobora gusibwa cyangwa guhindurwa (na admin ntazisiba), igihe zibikwa, IP/device, agaciro kari gahari mbere n'agashya nyuma y'impinduka (old/new values), email na ID by'uwakoze igikorwa.
- **Task:** (security) Sobanura ibigomba kwandikwa kuri buri log, n'igihe bibikwa (urugero: imyaka 10 ku bikorwa by'imari?) – finance igenzure igihe amategeko asaba.
- **Twakongeraho:** Igikorwa cyemejwe (posted) ntigisibwa; gikosorwa na **reversal** ifite reference yayo. *Impamvu:* audit.

### I.p – Approval (Operations Manager agenzura mbere y'uko transaction ijya live)
- **Icyuho (M4):** Ntihavugwa:
  - icyo bigenda iyo Operations Manager adahari (backup approver);
  - niba amafaranga make n'amenshi bikurikiza inzira imwe (approval thresholds);
  - igihe ntarengwa cyo kwemeza;
  - **"Second Eye"** twavuze mu nama: ni Operations Manager ubwe, cyangwa ni undi muntu wa kabiri ureba ibikorwa byose (harimo n'ibyo Operations Manager yemeje)?
- **Task:** (security + finance) Tegura "approval matrix": ubwoko bw'igikorwa × amafaranga → umubare w'abemeza → abo ari bo. Sobanura uruhare rwa Second Eye: notifications zigera kuri nde, ashobora gukora "approve/cancel" ryari, n'uko "cancel" y'igikorwa cyamaze kwemezwa ikorwa (reversal).
- **Twakongeraho:** Approval rules zihindurwa muri settings (si hardcoded). *Impamvu:* ikindi kimina gishobora gushaka abemeza 2 cyangwa 3.

### I.q – Design template forms for all transactions
- **Icyuho:** Ntihavugwa forms izo ari zo.
- **Task:** Kora urutonde rw'amafishi y'impapuro ariho ubu (SAB006, SAB008, SAB010, SAB013, n'ayandi) n'uko buri fishi ihinduka form ya system (fields, uyuzuza, uyemeza).
- **Twakongeraho:** Kopi z'amafishi y'impapuro ziherekeze requirements nk'umugereka. *Impamvu:* uwupiganwa yumva vuba ibikenewe.

### I.r – Suspend account (amafaranga atazwi ba nyirayo)
- **Icyuho:** Izina rikwiye ni **"Suspense account"** (suspend bisobanura guhagarika). Ntihavugwa: igihe amafaranga ashobora kumaramo, uwemeza kuyimurira nyirayo, n'icyo bigenda iyo nyirayo atabonetse.
- **Task:** (finance) Sobanura amategeko ya suspense account.

### I.s – Registration numbers z'imibare 5
- **Icyuho:** Template ya Excel ikoresha Reg No y'imibare 6 (`000003`) na account `100-000003-11`; II.2 ivuga `5000-RegNo-01/02`. Biravuguruzanya. Ku bimina byinshi, Reg No igomba kugira n'ikimenyetso cy'ikimina.
- **Task:** (finance + web) Fata icyemezo kimwe cya format ya Reg No na Account No, ugaragaze impamvu.

### I.t – Password ihishwa (\*\*\*\*\*\*)
- **Icyuho:** Iki ni igika cyonyine kivuga ku mutekano. **Nta gice cy'umutekano kiri muri document** (encryption, data protection, pen test, backups, policy ya password…).
- **Task:** (security) Tegura igice gishya "Security & Data protection" (reba igice cya 4).

### I.u – System yihuta
- **Icyuho:** Ntibipimika. "Yihuta" ni angahe?
- **Task:** Shyiraho intego zipimika (urugero: page ifunguka mu masegonda X, abakoresha Y icyarimwe, report y'imirongo Z mu masegonda W).

### I.v – Raporo y'ishusho y'Ikimina (dashboard)
- **Icyuho:** Ntihavugwa uwemerewe kuyibona (abanyamigabane bose? BoD gusa?).
- **Task:** Bihuze na II.9 (Reporting).

### I.w – Platform y'ibimina byinshi nyuma
- **Icyuho:** Niba multi-tenant izaza nyuma, architecture igomba kubiteganya **kuva mu ntangiriro**, bitabaye ibyo bizasaba kongera kubaka. Ntihavugwa uko data z'ikimina kimwe zitandukanywa n'iz'ikindi.
- **Task:** (web + hosting) Andika interuro 2–3: "system igomba kubakwa ku buryo..." n'icyo dutegereje muri phase 1 na phase 2.
- **Twakongeraho:** Role ya "Platform admin" (ucunga ibimina byose, licenses) itandukanye n'Administrator w'ikimina.

### I.x – Reference numbers (SC_PU, SD_BT, SC_TOT…)
- **Icyuho:**
  - Ingero zivuga imigabane (shares) gusa – nta codes z'inguzanyo, WIN MORE, expenses, dividends, PICA.
  - `TMY` ntisobanuye; `68326012573000SC_US` ntihuye n'izindi format; umurongo umwe wanditswe kabiri; "debuted" → "debited".
  - Ntihavugwa niba counter (`_001`) itangira bushya buri mwaka/kuri buri account.
- **Task:** (finance) Kora imbonerahamwe yuzuye: ubwoko bw'igikorwa × uburyo (cash, bank, MoMo, Airtel, transfer…) → code. Huza na I.n.

### I.y – QR code kuri buri receipt
- **Icyuho:** QR irimo iki? Iyo uyiskanye ijya he (verification page)? Ni public cyangwa bisaba login? Igaragaza amakuru angahe y'umunyamigabane?
- **Task:** (security + web) Sobanura verification flow, ugabanye amakuru y'umuntu agaragara kuri page ya public.

### I.z – Direct payments (Mobile Money, Airtel Money…)
- **Icyuho:** Ntihavugwa: aggregator cyangwa API ya MTN/Airtel ubwazo, uwishyura charges, uko payment ihuzwa n'account (reconciliation), payouts (kubikuza, dividends), na bank (BK statements).
- **Icyuho (M5):** Nta buryo bw'**umunyamigabane wishyiriramo deposit ubwe** + inyemezabwishyu (screenshot ya MoMo, bank slip) → approval.
- **Task:** (finance + web) Sobanura uburyo 2: (a) automatic (MoMo callback) na (b) self-service deposit + upload proof + approval; n'uko buri buryo bunyura muri maker-checker.
- **Twakongeraho M5:** Self-service deposit ishyirwe muri Phase 1 nubwo MoMo API itaraboneka. *Impamvu:* igabanya akazi ka Accountant, umunyamigabane akagira icyizere kuko yabyikoreye akabona approval nyuma.

### Ibibura muri Igice I (ibyongerwaho)
| Ibikenewe | Impamvu |
|---|---|
| **Ihame rya configurability (M1):** amategeko yose (rates, limits, %, fees, iminsi, dates) ahindurwa muri settings, buri mpinduka ikagira approval + log + itariki itangiriraho gukurikizwa | Inama yabyemeje; impinduka y'igipimo ntigomba guhindura inguzanyo zamaze gutangwa |
| **Notifications** (email/SMS/in-app): izihe, zijya kuri nde, uwishyura SMS | Second Eye na self-service byose bishingiye kuri notifications |
| **Ururimi rwa system (i18n)** – Kinyarwanda, English, French | Reba igice cya 5 |
| **Data migration** – kwimura data ziri mu makayi/Excel | Nta gika kibivuga muri requirements |
| **Backup & recovery** | Nta gika kibivuga |
| **Calendar:** iminsi y'ikiruhuko, Gashyantare (itariki 30), fiscal year | Bigira ingaruka ku matariki yo kwishyura n'ubukererwe |
| **Imibare y'amafaranga:** Rwf gusa? rounding (kuzamura/kumanura) | Imibare igomba guhura na Excel "ku ifaranga" |

---

## 3. Igice II – Modules (1 → 11)

### II.1 – Shareholders (Members) management
- **Icyuho:**
  - Nta **lifecycle y'umunyamigabane**: pending → active → suspended → exited → deceased.
  - Nta **next of kin / beneficiaries** (iyo umunyamigabane apfuye, imigabane ihabwa nde?) n'isano n'uwo bashakanye (abashakanye nabo ni abanyamigabane).
  - Ntihavugwa uwemeza umunyamigabane mushya, ikiguzi cyo kwinjira (niba gihari), guhitamo/guhindura category (I–V) n'amateka yabyo.
  - "Deregistration" ntivuga **exit settlement** (imigabane − inguzanyo − ingwate yatanze).
  - Item ya 3 (Registration, deregistration…) ntifite numero.
- **Task:** Tegura member lifecycle (kwinjira, guhindura amakuru, gusohoka, gupfa) n'ibisabwa kuri buri ntambwe.
- **Twakongeraho:** Online self-registration (umuntu yiyandikisha, staff bakemeza). *Impamvu:* bisimbura Google form ikoreshwa ubu.

### II.2 – Shares management (CYIZERE, PICA)
- **Icyuho:**
  - Amategeko yo kubikuza (20%, rimwe mu mezi 3, 5%, nta nguzanyo afite) **ari muri Incamake ariko ntari hano**.
  - Nta gukurikirana **ibirarane by'imigabane** (umuntu yiyemeje 25,000/ukwezi ntiyatanze).
  - "Unfrozen shares" ivugwa muri I.x ariko **gufunga imigabane (freeze)** ntikuvugwa – imigabane y'umwishingizi igomba gufungwa.
  - Itegeko rya 50%/iminsi 30 (imigabane myinshi icyarimwe) ntiriri hano.
  - Account structure ivuga "Account yunguka (WIN MORE)" ariko **nta module ya WIN MORE iriho** (reba hepfo).
  - PICA: iminsi 5 yo gusubiza ubusabe ntiri hano.
- **Task:** (finance) Huza buri buryo (new, withdraw, transfer) n'itegeko ryabwo riri muri Incamake.
- **Twakongeraho M5:** "Self-service deposit + proof upload + approval" muri iyi module.

### ➕ Module ibura: WIN MORE (Kuguriza Ikimina)
- **Icyuho:** Ni igicuruzwa gifite amategeko menshi muri Incamake (B.2.2 – B.2.5): amasezerano y'amezi 3–12, inyungu 1%–1.75%, min 500,000 Rwf, kubikuza igice/byose (iminsi 15/30), inguzanyo ≤ 50% (SAB013), kugenzura amadeni mbere yo gufunga amasezerano. **Nta module iyicunga.** Kandi ni yo itanga amafaranga ya Special loan (KORA WUNGUKE).
- **Task:** (finance) Andika ibyo module ya WIN MORE igomba gukora mu ncamacye (amasezerano, inyungu, kubikuza, inguzanyo kuri WIN MORE).
- **Impamvu:** Iyo itari muri requirements, uwupiganwa ntazayibara mu giciro.

### II.3 – Loans management
- **Icyuho (M1):** Nta **Loan Product Configurator**. Inguzanyo 4 (Quick, Emergency, Regular, Special) zigomba kuba ingero z'ibicuruzwa byakorwa muri settings, aho admin agena: izina, rate, Flat/Declining, max duration, inshuro z'imigabane, fees, abishingizi, iminsi y'ubunyamuryango, inyungu zikurwaho mbere cyangwa oya, penalty rate.
- **Icyuho (amategeko ari muri Incamake atari hano):** abishingizi (consent online + gufunga imigabane yabo); amajwi 4/7 ya committee; **uburenganzira bwa BoD** mbere yo gutanga amafaranga (ntibuvugwa mu ntambwe 1–13); amatariki 5/10/15/20/25/30 na grace period; 0.25%/umunsi; top-up (2/3); kwishyura mbere (50%); kongera ukwezi kuri Quick loan; nta kugereka inguzanyo; 10% ntarengwa; inguzanyo y'itsinda; gahunda yo gukata ubwishyu (penalty → interest → capital?).
- **Icyuho (bivuguruzanya):**
  - Item 5 ivuga "Class F", imbonerahamwe ivuga "E (Radiés)".
  - Ibisobanuro bya NPL (item 6) birasa n'ibicuritse kandi ntibivuga guhera ku minsi ingahe inguzanyo iba NPL (30? 90?).
  - Incamake ivuga amezi 6 ntarengwa, Excel zikoresha tranches 12.
  - Item 9 "Mu gihe uwasabye )" interuro ntirangiye.
- **Icyuho (roles):** Recovery committee iri muri users ariko **nta gikorwa na kimwe** ifite muri module (overdue list, guhamagara, ibyemezo, write-off).
- **Task:** (finance) (1) Kora urutonde rw'ibigize "loan product" byahindurwa muri settings. (2) Shushanya loan workflow yose (kuva gusaba → gufunga inguzanyo) mu ntambwe. (3) Kemura ibivuguruzanya byavuzwe haruguru (bijyanwe kuri BoD).
- **Twakongeraho:** Excel ziri muri folder (amortization, scenario 2) zibe **test cases** system igomba guhuza nazo ku ifaranga. *Impamvu:* ni bwo buryo bworoshye bwo kwemeza ko calculator ari nzima.

### II.4 – Dividends management
- **Icyuho:** Itegeko rya 15% / 10% / 5% / 70% ntiriri hano; uburyo bwo kubara hakurikijwe imigabane ya **buri kwezi**; guhitamo kw'umunyamigabane (gutwara, kwishyura inguzanyo, kongera ku migabane) n'iminsi 30 nyuma; uwemeza dividends mbere yo kuzitanga (BoD? Inteko rusange?); umunyamigabane wavuyemo hagati mu mwaka.
- "Interests from properties" (items 3–4) isa n'iri ahatari ho – birashoboka ko ari iya Property module.
- **Task:** (finance) Andika amategeko ya dividends n'ibyemezo bisabwa mbere yo kuzitanga; baza niba hari umusoro ukatwa ku nyungu z'abanyamigabane (finance igenzure).
- **Twahindura:** Ijanisha (15/10/5/70) rihindurwa muri settings.

### II.5 – Budget management
- **Icyuho:** Uwutegura n'uwemeza budget (BoD? Inteko rusange?); fiscal year itangira ryari. "Income statement" na "Balance sheet" ni iby'**accounting** (II.8), si ibya budget. Items 1 na 4 zirasa ("View Budget … by period in search").
- **Task:** (finance) Sobanura budget cycle (gutegura → kwemeza → gukurikirana → kuvugurura → gufunga) n'abayigiramo uruhare.

### II.6 – Expenses management
- **Icyuho:** Ntihavugwa: icyo bigenda iyo expense irenze budget line (guhagarikwa cyangwa kuburirwa); inyemezabwishyu (attachments); petty cash; approval itandukanye bitewe n'ingano y'amafaranga (Operations Manager wenyine ku mafaranga yose?).
- **Task:** (finance) Huza na approval matrix ya I.p.

### II.7 – Property management
- **Icyuho:** Nta buttons/ibikorwa byanditse (andi modules yose arabifite). Incamake ivuga ko **SABIG LTD** ariyo izakora ishoramari ry'ibibanza – ese izacungirwa muri iyi system (nka entity itandukanye) cyangwa ahandi? Depreciation, kugurisha umutungo, inyandiko z'umutungo (ibyangombwa by'ubutaka).
- **Task:** (finance) Andika ibikorwa by'ibanze bya module (kwandika umutungo, ibyinjira/ibisohoka, kugurisha) no gusubiza ikibazo cya SABIG LTD.

### II.8 – Chart of Accounts
- **Icyuho:** Classes 3 na 7 ntizivugwa (nta class y'ibyinjira/revenue igaragara). Nta sub-accounts. Ntihavugwa ko buri gikorwa gikora **double entry automatic**, nta general ledger, trial balance, bank reconciliation, gufunga ukwezi/umwaka. Ntihavugwa standard ikurikizwa.
- **Task:** (finance) Tegura chart of accounts yuzuye (classes + sub-accounts) n'imbonerahamwe "igikorwa → debit/credit".
- **Impamvu:** Iyi niyo ituma reports z'imari (balance sheet, income statement) ziba nyazo. Itarimo, uwupiganwa azayihimba.

### II.9 – Reporting
- **Icyuho (M6):** Ni urutonde gusa. Ntihavugwa: export (PDF/Excel), uwemerewe kubona buri report, reports zoherezwa automatic (buri kwezi), **account statement** y'umunyamigabane, reports z'inteko rusange, reports zisabwa n'inzego za Leta (niba zihari), report y'**ibikorwa byemejwe/byahagaritswe na Second Eye**, report ya suspense account, contribution arrears.
- **Task:** Kora urutonde rwa reports 10 z'ingenzi: izina, uyikenera, inshuro, n'ibigize buri imwe.

### II.10 – System settings
- **Icyuho:** Hano niho **flexibility (M1)** igomba gutura, ariko igika kivuga permissions, password, chat, logs gusa. Ntihavugwa parameters z'amategeko yose, loan products, approval rules, notification templates, calendar, branding.
- **Task:** Huza na "Ihame rya configurability" (Igice I – ibyongerwaho).

### II.11 – License information
- **Icyuho:** Iyi ireba platform (ubucuruzi bwa system), si ikimina. Ntihavugwa: uyicunga (platform admin), icyo bigenda iyo license irangiye (read-only? guhagarikwa nyuma y'iminsi X?), integuza mbere yo kurangira.
- **Task:** (web) Bihuze na I.w (multi-tenant) na pricing iri muri pptx (slide 11).

---

## 4. Igice III – Users, Login, Mobile

### III – Users (roles 12 + "any other")
- **Icyuho (M7):**
  - Nta bisobanuro by'icyo buri role ikora (permission matrix – reba I.h).
  - **"Second Eye" (M4)** ntiri ku rutonde.
  - Administrator vs IT Officer: itandukaniro ntirisobanuye.
  - Nta **Platform admin** (multi-tenant) n'**Umwishingizi (guarantor)** nk'uruhare rw'umunyamigabane.
  - Inteko rusange / Credit committee: abantu 7 bafite role imwe ariko buri wese atora ku giti cye.
- **Task:** (user management) Buri role: interuro 1 y'inshingano + ibyo itemerewe gukora.

### Proposed Login process
- **Icyuho:** Internet Explorer ntigikoreshwa (Microsoft yarayihagaritse). Ntihavugwa OTP, login na phone number (I.d ivuga ko bishoboka), "login as member/staff" vs login imwe system ikamenya roles.
- **Task:** Bihuze na I.d / I.g (security).
- **Twahindura:** Supported browsers: Chrome, Edge, Firefox, Safari (verisiyo za vuba), na telephone (responsive).

### Mobile application
- **Icyuho:** Igika ni inyandiko y'ubusobanuro rusange (marketing), si requirements. "Remote check deposits" ntibikoreshwa mu Rwanda. Ntihavugwa: Android/iOS, igihe izaza (phase), ibikorwa by'ibanze (MVP), umutekano (PIN/biometrics), uwo store accounts zizaba zanditseho.
- **Task:** (web) Andika ibikorwa 5–8 by'ibanze bya mobile app n'igihe izaza.
- **Twakongeraho:** Gutekereza kuri **USSD/SMS** (kureba balance, kwishyura) ku banyamigabane badafite smartphone. *Impamvu:* bizafasha mu kugurisha system ku bimina byo mu cyaro.

### ➕ Ibice bitari muri document (byongerwaho)
| Igice gishya | Icyo kivuga mu ncamacye | Uwagikora |
|---|---|---|
| **Non-functional requirements** | Performance (I.u), availability, backup & recovery, monitoring | Hosting |
| **Security & data protection** | Encryption, password policy, OTP, pen test mbere ya go-live, Law 058/2021, uwo data ari izabo (ikimina) | Security |
| **Business rules (umugereka)** | Kwerekeza kuri Incamake + "byose bihindurwa muri settings" | Finance |
| **Workflows** | Ibishushanyo by'inzira: deposit, withdrawal, loan, WIN MORE, dividends, expense | Finance + web |
| **Data migration** | Data ziri he, uzitunganya, uko zigenzurwa (reconciliation) | Finance + web |
| **Acceptance tests** | Excel zihari nk'ingero zigomba guhura n'imibare ya system | Finance |
| **Glossary** | CYIZERE, PICA, WIN MORE, KORA WUNGUKE, tranche, grace period, NPL, maker-checker, Second Eye… | Uwo ari we wese |
| **Training, documentation, support (SLA)** | User manual, admin manual, igihe cyo gusubiza ibibazo | Web |

---

## 5. Ururimi rwa system

Hari ibintu 2 bitandukanye:

1. **Ururimi rw'inyandiko ya requirements** – ubu ivanga Ikinyarwanda n'Icyongereza mu nteruro imwe.
   - **Igitekerezo:** Hitamo ururimi **rumwe rw'ibanze** (Icyongereza birahwitse kuko abapiganwa n'aba-developers bazayisoma, kandi ToRs ziri mu Cyongereza), hongerwemo **glossary** isobanura amazina y'Ikinyarwanda (CYIZERE, PICA…) asigara uko ari. Incamake y'Ikinyarwanda ishobora kujyana nayo ku banyamuryango. Ntibikenewe guhindura document yose mu ndimi zose.
2. **Ururimi rwa system** – byaba ari requirement nshya:
   - **Igitekerezo:** System ibe **multilingual**: Kinyarwanda + English (French nka option); umukoresha ahitamo ururimi; amagambo yose ya UI, receipts, SMS na emails aba muri translation files (si hardcoded). *Impamvu:* abanyamigabane bamwe bakoresha Ikinyarwanda gusa, kandi ibindi bimina bizagura system bishobora kuba bikoresha izindi ndimi.

---