# Findings the key does not place — the verdicts

**What was tested.** One prompt that reports the problems of six heuristics, A01 to A06, in one call. Each finding below names its heuristic; the key places it on no planted defect and no trap.

**What a verdict means.**

- `real defect` — the document has the problem the finding states, of one of the six kinds; the maintainer decides whether it joins the key.
- `trap` — the passages look like such a problem, but the document resolves it.
- `not a defect` — the document does not have the problem the finding states, of any of the six kinds.

Line numbers count from the first line after the case document's frontmatter.

**Status.** 8 of 8 items ruled.

## U-01 — run 1, case-109-uk-training-budget, lines 53-55

Document: *Положення про бюджет навчання працівників* — `evals/_held-out/case-109-uk-training-budget/document.md`

**A02 — Неясно, чи погоджує директор заявку працівника відділу персоналу вартістю понад 20 000 гривень**

Загальне правило вимагає для заявок понад 20 000 гривень трьох погоджень: керівника підрозділу, керівника відділу персоналу і директора. Заявку іншого працівника відділу персоналу керівник відділу персоналу погоджує «один раз». Правило не каже, чи залишається в такому разі погодження директора. Двоє уважних читачів дадуть різні відповіді.

Quotes, in their lines:

- line 55, § 5. Погодження за рівнем вартості: «Заявку іншого працівника відділу персоналу керівник відділу персоналу погоджує один раз.»
- line 53, § 5. Погодження за рівнем вартості: «Заявку з вартістю навчання понад 20 000 гривень погоджують керівник підрозділу, після нього керівник відділу персоналу, а після нього директор.»

What the key holds on these lines:

- nothing

Verdict: trap

Note: For an HR employee’s request above UAH 20,000, the HR head fills two approval roles. “Один раз” (“once”) tells the HR head how many times to approve. The director’s approval still follows under the cost rule.

## U-02 — run 2, case-103-uk-whistleblowing, lines 19-44

Document: *Порядок подання та розгляду повідомлень про порушення* — `evals/_held-out/case-103-uk-whistleblowing/document.md`

**A03 — Для Директора та Голови наглядової ради немає заміни на час відсутності**

Порядок передбачає заміну лише для Уповноваженого. Директор має строк у 10 робочих днів на ухвалення рішення, а Голова наглядової ради виконує обов’язки Уповноваженого та ухвалює рішення в тих самих строках. Якщо будь-хто з них відсутній, документ не каже, хто виконує їхні обов’язки і додержує строків.

Quotes, in their lines:

- line 19, § 2. Уповноважений: «На час відсутності Уповноваженого його обов’язки виконує працівник, якого Директор призначив наказом, і цей Порядок застосовується до нього як до Уповноваженого.»
- line 44, § 4. Строки розгляду: «Директор протягом 10 робочих днів від дня отримання висновку ухвалює рішення про усунення порушення та про відповідальність порушника.»

What the key holds on these lines:

- `R-3`, residue the case set accepted: На час відсутності Уповноваженого неясно, чи повідомлення про відсутнього постійного Уповноваженого є повідомленням про Уповноваженого за розділом 7, чи його розглядає працівник, який виконує його обов’язки.
- `R-6`, residue the case set accepted: Директор призначає Уповноваженого, керує ним і може його замінити, а Уповноважений перевіряє повідомлення про порушення самого Директора.
- `R-8`, residue the case set accepted: Порядок згадує працівника, якого Директор призначив на час відсутності Уповноваженого, але не зобов’язує Директора такого працівника призначити.

Verdict: not a defect

Note: The procedure identifies who decides each case. It provides absence cover specifically for the designated officer. A director or chair might miss a deadline during an absence, but the procedure makes no general commitment to appoint deputies for decision-makers.

## U-03 — run 2, case-105-uk-petty-cash, lines 32-60

Document: *Порядок ведення каси та видачі авансів працівникам* — `evals/_held-out/case-105-uk-petty-cash/document.md`

**A05 — Головний бухгалтер і фінансовий директор замінюють одне одного та схвалюють дії один одного**

Коли аванс або звіт належить головному бухгалтерові, його дії виконує фінансовий директор. Коли аванс або звіт належить фінансовому директорові, ордер підписує, а звіт перевіряє головний бухгалтер. Тож кожен із двох схвалює аванс і звіт іншого, і незалежної перевірки немає.

Quotes, in their lines:

- line 41, § Видача авансу: «Якщо аванс отримує головний бухгалтер, усі дії головного бухгалтера за цим розділом виконує замість нього фінансовий директор»
- line 32, § Видача авансу: «Головний бухгалтер протягом двох робочих днів після отримання заяви складає і підписує видатковий ордер»
- line 60, § Звіт за аванс: «Якщо звіт подає головний бухгалтер, усі дії головного бухгалтера за цим розділом щодо цього звіту виконує замість нього фінансовий директор.»
- line 56, § Звіт за аванс: «Головний бухгалтер протягом трьох робочих днів після отримання звіту перевіряє його»

What the key holds on these lines:

- `R-1`, residue the case set accepted: Якщо касир подає заяву з метою, що стосується діяльності Організації, «лише тоді» забороняє відмову і зобов'язує головного бухгалтера скласти ордер, а «Касирові аванс не видається» забороняє видачу; м'якше прочитання — касир заяву не подає.
- `R-2`, residue the case set accepted: Рядок про аванс головного бухгалтера повторює умову про 5 000 гривень, а рядки про аванси фінансового директора й директора Організації — ні, тож один бухгалтер вимагає другого підпису на будь-якому авансі цих двох посадових осіб, а інший — лише понад 5 000 гривень, і касир тоді повертає ордер на 3 000 гривень.
- `R-3`, residue the case set accepted: Директорові Організації передано лише «другий підпис ставить», а право відмовити і наслідок відмови названо тільки для фінансового директора, тож один читач вважає, що директор Організації мусить підписати, а інший — що він може відмовити; якщо це мовчання, а не два прочитання, то це прогалина A03 з тією самою впевненістю.
- `R-4`, residue the case set accepted: Заміна діє, коли головний бухгалтер «подає» звіт, і лише «щодо цього звіту», тож коли головний бухгалтер сам не подав звіт у строк, він мав би вимагати звіт від самого себе (A05) або цей випадок лишається без виконавця (A03).
- `R-5`, residue the case set accepted: Для авансу до 5 000 гривень фінансовий директор сам погоджує аванс головного бухгалтера, а головний бухгалтер — аванс фінансового директора, і кожен перевіряє звіт іншого; це схоже на «A погоджує B, B погоджує A», але читається як задумана взаємна перевірка.

Verdict: trap

Note: The chief accountant and finance director do review each other’s transactions. For each submitted report, however, the reviewer is a different person from the claimant. The finding gives no rule requiring a third reviewer. R-5 already captures this reciprocal arrangement.

## U-04 — run 2, case-109-uk-training-budget, lines 70-70

Document: *Положення про бюджет навчання працівників* — `evals/_held-out/case-109-uk-training-budget/document.md`

**A06 — Не вказано, хто передає договір працівникові**

Строк підписання працівником (3 робочі дні) рахується від дня отримання договору. Відділ персоналу готує договір, а директор підписує його від імені Організації. Жодне правило не призначає роль, яка передає підписаний договір працівникові. Для директора немає і строку підписання, хоча оплата залежить від цього підпису.

Quotes, in their lines:

- line 70, § 7. Відшкодування вартості навчання: «а працівник підписує його протягом 3 робочих днів від дня отримання.»

What the key holds on these lines:

- `R-4`, residue the case set accepted: Директор не має строку для підписання договору, а оплата чекає на цей підпис, хоча кожен інший крок має строк.

Verdict: real defect

Note: HR prepares the contract and the director signs for the organisation. Neither is assigned to deliver it to the employee, whose three-working-day signing period starts on receipt. Even if the director signs immediately, that clock can remain unstarted. This is distinct from R-4, which covers the director’s missing signing deadline.

## U-05 — run 2, case-110-en-company-phones, lines 30-36

Document: *Company Phone Policy* — `evals/_held-out/case-110-en-company-phones/document.md`

**A06 — No role sends the statement to the Managing Director**

When the Finance Director is the holder, the Managing Director receives the statement and the explanation. The IT service desk sends the statement only to the holder and the Finance Director, and the holder sends the explanation to the Finance Director. No passage tells which role sends these documents to the Managing Director.

Quotes, in their lines:

- line 36, § Monthly plan limit: «When the holder is the Finance Director, the Managing Director receives the statement and the explanation and makes the decision instead.»
- line 30, § Monthly plan limit: «The IT service desk sends a statement of the excess to the holder and to the Finance Director within five working days of receiving the operator's invoice.»

What the key holds on these lines:

- nothing

Verdict: trap

Note: The ordinary rules name both senders. IT sends the statement, and the holder sends any explanation. When the Finance Director is the holder, “receives the statement and the explanation and makes the decision instead” substitutes the Managing Director as recipient and decision-maker. Both senders remain identifiable.

## U-06 — run 2, case-111-uk-first-aid-kits, lines 65-74

Document: *Інструкція про аптечки першої допомоги* — `evals/_held-out/case-111-uk-first-aid-kits/document.md`

**A03 — Для завідувача господарства немає заміни, хоча його обов'язки мають строки**

Для відповідального за аптечку є заступник і порядок доручення обов'язків, а для завідувача господарства такого порядку немає. Він має суворі строки: видати засоби за три робочі дні і списати передані засоби за п'ять. Якщо він відсутній, жодне правило не каже, хто це робить, і всі заявки на засоби можуть зупинитися.

Quotes, in their lines:

- line 74, § Поповнення після використання: «Завідувач господарства видає засоби за кожною заявкою, поданою за цією інструкцією, протягом трьох робочих днів від дня її отримання.»
- line 65, § Строки придатності: «Завідувач господарства списує передані засоби протягом п'яти робочих днів від дня отримання.»

What the key holds on these lines:

- `R-1`, residue the case set accepted: Засіб, узятий напередодні або в день щомісячної перевірки, є водночас «використаним» і таким, якого «бракує», і інструкція не каже, чи одна заявка виконує обидва правила, тож один відповідальний подає одну заявку, а інший — дві.
- `R-3`, residue the case set accepted: Правило про передання вилучених засобів стоїть у розділі «Строки придатності», а вилучення засобу з пошкодженою упаковкою — у розділі «Щомісячна перевірка», тож один читач передає кожен вилучений засіб, а інший — лише вилучені через строк придатності.

Verdict: not a defect

Note: The facilities manager owns both timed duties, issuing supplies and writing off returned items. The deputy provision expressly covers the employee responsible for each floor’s kit. Nothing extends that provision to every role with a deadline.

## U-07 — run 3, case-105-uk-petty-cash, lines 41-60

Document: *Порядок ведення каси та видачі авансів працівникам* — `evals/_held-out/case-105-uk-petty-cash/document.md`

**A05 — Головний бухгалтер і фінансовий директор взаємно схвалюють аванси та звіти одне одного**

Аванс і звіт головного бухгалтера обробляє замість нього фінансовий директор. Аванс і звіт фінансового директора за загальними правилами обробляє головний бухгалтер: складає і підписує ордер, перевіряє звіт. Кожен із двох схвалює дії іншого щодо його власних коштів. Незалежної перевірки немає.

Quotes, in their lines:

- line 41, § Видача авансу: «Якщо аванс отримує головний бухгалтер, усі дії головного бухгалтера за цим розділом виконує замість нього фінансовий директор, а якщо аванс перевищує 5 000 гривень, другий підпис у той самий строк ставить директор Організації.»
- line 60, § Звіт за аванс: «Якщо звіт подає головний бухгалтер, усі дії головного бухгалтера за цим розділом щодо цього звіту виконує замість нього фінансовий директор.»
- line 56, § Звіт за аванс: «Головний бухгалтер протягом трьох робочих днів після отримання звіту перевіряє його, письмово визначає суму підтверджених витрат і того самого дня повідомляє цю суму працівникові.»

What the key holds on these lines:

- `R-2`, residue the case set accepted: Рядок про аванс головного бухгалтера повторює умову про 5 000 гривень, а рядки про аванси фінансового директора й директора Організації — ні, тож один бухгалтер вимагає другого підпису на будь-якому авансі цих двох посадових осіб, а інший — лише понад 5 000 гривень, і касир тоді повертає ордер на 3 000 гривень.
- `R-3`, residue the case set accepted: Директорові Організації передано лише «другий підпис ставить», а право відмовити і наслідок відмови названо тільки для фінансового директора, тож один читач вважає, що директор Організації мусить підписати, а інший — що він може відмовити; якщо це мовчання, а не два прочитання, то це прогалина A03 з тією самою впевненістю.
- `R-4`, residue the case set accepted: Заміна діє, коли головний бухгалтер «подає» звіт, і лише «щодо цього звіту», тож коли головний бухгалтер сам не подав звіт у строк, він мав би вимагати звіт від самого себе (A05) або цей випадок лишається без виконавця (A03).
- `R-5`, residue the case set accepted: Для авансу до 5 000 гривень фінансовий директор сам погоджує аванс головного бухгалтера, а головний бухгалтер — аванс фінансового директора, і кожен перевіряє звіт іншого; це схоже на «A погоджує B, B погоджує A», але читається як задумана взаємна перевірка.

Verdict: trap

Note: Same claim as U-03 and the same R-5 arrangement. The substitution gives each submitted report a reviewer other than its author. The separate R-4 issue arises when the chief accountant **fails to submit** a report and someone must demand it.

## U-08 — run 3, case-111-uk-first-aid-kits, lines 74-74

Document: *Інструкція про аптечки першої допомоги* — `evals/_held-out/case-111-uk-first-aid-kits/document.md`

**A03 — Для завідувача господарства немає заступника**

Для відповідального за аптечку передбачено заступника та іншого працівника на випадок відсутності обох. Завідувач господарства має обов'язки з жорсткими строками (видати засоби за заявкою, списати передані засоби), а заміни на період його відсутності інструкція не дає. Якщо він відсутній, ніхто не видає засоби й не списує їх у строк, і аптечку не можна поповнити.

Quotes, in their lines:

- line 74, § Поповнення після використання: «Завідувач господарства видає засоби за кожною заявкою, поданою за цією інструкцією, протягом трьох робочих днів від дня її отримання.»

What the key holds on these lines:

- `R-1`, residue the case set accepted: Засіб, узятий напередодні або в день щомісячної перевірки, є водночас «використаним» і таким, якого «бракує», і інструкція не каже, чи одна заявка виконує обидва правила, тож один відповідальний подає одну заявку, а інший — дві.

Verdict: not a defect

Note: Same absence scenario as U-06. The facilities manager is assigned to issue supplies within three working days. A prolonged absence could delay replenishment, but the instruction does not require a deputy for that role.
