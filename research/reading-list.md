# Список литературы

Статьи для изучения. Каждую разбираем **вместе с Сулейманом**: Claude не читает и не конспектирует статью заранее.

Статусы: `не прочитано` → `разбираем` → `прочитано` → `подходит` / `не подходит`.
Разбор каждой статьи лежит в своей папке `research/papers/NN-автор-год/` (как работаем: `research/README.md`).

## ⭐ Главные (ядро идеи Saqbol)

| # | Статья | Зачем она нам | Статус |
|---|--------|---------------|--------|
| 1 | Inoculation theory против imposter scams, RCT (Robb & Wendel) — [PMC9786522](https://pmc.ncbi.nlm.nih.gov/articles/PMC9786522) | Научное обоснование «тренировки на фейках» | подходит (B) → [разбор](papers/01-robb-wendel-2023/) |
| 2 | Training Users to Recognize Persuasion Techniques in Vishing Calls (CHI 2023) — [PDF](https://web.lums.edu.pk/~mobin/publications/2023/vishing-CHI23.pdf) | Ближайший аналог: обучение именно против звонков | прочитано (C) → [разбор](papers/02-hashmi-javed-2023/) |
| 3 | How social engineers use persuasion principles during vishing attacks (Jones et al., 2021) — [PDF](https://par.nsf.gov/servlets/purl/10281805) | Какие приёмы мошенники используют в звонках → основа сценариев | прочитано (C) → [разбор](papers/03-jones-2021/) |
| 1b | What does trust have to do with it? Training consumers to detect digital imposter scams (DeLiema, Robb & Wendel, 2024) — [EconPapers](https://econpapers.repec.org/RePEc:eme:jfcpps:jfc-12-2023-0314) | Продолжение статьи №1: тренировка и доверие | не прочитано |


## Почему пожилые попадаются

| # | Статья | Зачем она нам | Статус |
|---|--------|---------------|--------|
| 4 | The psychology of the internet fraud victimization of older adults: a systematic review — [PMC9484557](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9484557/) | Обзор всех факторов уязвимости | не прочитано |
| 5 | Editorial: Age differences in trust and fraud — [PMC11338844](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11338844/) | Факторы риска и защиты с возрастом | не прочитано |
| 6 | Psychological predictors of scam susceptibility among Malaysian older adults (2026) — [UCL](https://discovery.ucl.ac.uk/id/eprint/10220255/) | Азиатский контекст | не прочитано |
| 7 | Simulating well-being and literacy interventions to reduce elder scam susceptibility (DeLiema & Sur) — [PMC9765817](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9765817/) | Что помогает сильнее: благополучие или грамотность | не прочитано |

## Работают ли программы для пожилых

| # | Статья | Зачем она нам | Статус |
|---|--------|---------------|--------|
| 8 | A fraud awareness mail campaign significantly reduces rates of revictimization among older victims (RCT) — [PMC11689558](https://pmc.ncbi.nlm.nih.gov/articles/PMC11689558) | Пример измеримого эффекта на пожилых | не прочитано |

## Дизайн для пожилых

| # | Статья | Зачем она нам | Статус |
|---|--------|---------------|--------|
| 9 | Design Guidelines of Mobile Apps for Older Adults (JMIR 2023) — [ссылка](https://mhealth.jmir.org/2023/1/e43186) | 27 правил дизайна по итогам юзабилити-тестов | не прочитано |
| 10 | Optimizing mobile app design for older adults (2025) — [PMC12350549](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12350549/) | Более свежий обзор дизайна | не прочитано |

## На будущее (версия с ИИ-мошенником)

| # | Статья | Зачем она нам | Статус |
|---|--------|---------------|--------|
| 11 | ViKing: AI-powered vishing system — [arXiv 2409.13793](https://www.arxiv.org/pdf/2409.13793) | ИИ, который звонит как мошенник | не прочитано |

## 🛡️ Sense: детекция мошенничества во время звонка (добавлено 01.12, ADR 0004)

| # | Статья | Зачем она нам | Статус |
|---|--------|---------------|--------|
| G1 | "It Warned Me Just at the Right Moment": LLM-based Real-time Detection of Phone Scams (2025) — [arXiv 2502.03964](https://arxiv.org/abs/2502.03964) | Ближайший аналог Sense: LLM в реальном времени + предупреждение пользователю | ✅ разобрано 03.12 → `papers/04-shen-2025/` (уровень C, нижняя граница) |
| G2 | Combating Phone Scams with LLM-based Detection: Where Do We Stand? (2024) — [arXiv 2409.11643](https://arxiv.org/abs/2409.11643) | Ловушки: предвзятые датасеты, ложные тревоги, обход детектора | ✅ разобрано 03.12 → `papers/05-shen-2024/` (уровень C, слабый) |
| G3 | TeleAntiFraud-28k: Audio-Text Dataset for Telecom Fraud Detection (2025) — [arXiv 2503.24115](https://arxiv.org/abs/2503.24115) | Как собирают аудио+текст данные о мошеннических звонках | не прочитано |
| G4 | AI-in-the-Loop: Privacy Preserving Real-Time Scam Detection (PoPETs 2026) — [arXiv 2509.05362](https://arxiv.org/abs/2509.05362) | Приватность при детекции в реальном времени | не прочитано |

Если времени мало — только G1 и G2.

### Существующие решения (не статьи)
- Google Scam Detection для звонков (on-device, Pixel → Samsung) — [блог Google, фев 2026](https://blog.google/security/staying-one-step-ahead-strengthening-androids-lead-in-scam-protection/)
- Антифрод операторов KZ: более 77 млн звонков заблокировано до абонентов (МЦРИАП) — [digitalbusiness.kz, янв 2026](https://digitalbusiness.kz/2026-01-26/kazahstantsam-rasskazali-kak-perehvativayut-zvonki-ot-moshennikov/)

## Данные по Казахстану (не статьи)

- Предупреждения Нацбанка о телефонном мошенничестве: [сентябрь 2025](https://nationalbank.kz/file/download/112201), [май 2026](https://nationalbank.kz/file/download/127703), [пожилые, июль 2025](https://nationalbank.kz/file/download/111248)
- Рост звонков от «лжебанков» в 2025 году (Первое кредитное бюро), Павлодарская обл. среди лидеров — [Azattyq Rýhy](https://rus.azattyq-ruhy.kz/news/93203-vdvoe-vyroslo-chislo-bankovskikh-telefonnykh-moshennichestv-v-kazakhstane)
- АРРФР о схемах против пенсионеров — [Zakon.kz](https://www.zakon.kz/obshestvo/6484583-zvonki-ot-banka-i-politsii-pochemu-moshenniki-vybirayut-pozhilykh-lyudey.html)

### Видеосюжеты СМИ (разобраны → `cases/` C01–C08, выводы в `SYNTHESIS.md`)

- Первый канал «Евразия»: «Миллиарды в руках мошенников: как обычные люди становятся жертвами и соучастниками» — [YouTube](https://youtu.be/g0OGc7RN9nE) → C04, C05, C06
- Khabar NEWS: «Мошенники придумали новый способ обмана» — [YouTube](https://youtu.be/V6bo6FUcqq0) → C07
- KURSIV MEDIA: «Моя мать отдала им всё!..» Эпизод I — [YouTube](https://youtu.be/thtYJ2dgsV0) → C01
- SREDA: «Потеряли деньги и жильё / Кто сливает наши данные мошенникам» — [YouTube](https://youtu.be/UO3HOX2h4Jc) → C02, C03, C08

### Видео из других стран и записи звонков (02–05.12 → `cases/` C09–C33)

Исследование глобальное (проект идёт на международные конкурсы): случаи из любых стран идут в `cases/`, страна указана в шапке. В утверждения «про Казахстан» (топ-5 схем KZ, цифры KZ) идут только случаи из KZ.

- «Why Phone Scammers Wait Exactly 3 Seconds Before Speaking» (объясняющий ролик, не новости) — [YouTube](https://youtu.be/j16_OPRTT4g) → C09, C14. Ещё в ролике (не проверено, ссылается на СМИ и отчёты): «тихие» звонки проверяют, что номер живой, и могут записать голос; McAfee (2023): 3 секунд речи хватает для клона с 85% совпадения; «списки простаков» (люди, которые уже попадались) продаются; Consumer Reports (2025): 4 из 6 сервисов клонирования голоса без реальной проверки согласия; пожилая итальянка перевела 30 000 € «дочери» после «аварии зятя».
- «SCAM ALERT! The SCARIEST Scams… 1-Hour Marathon» (сборник новостных сюжетов США) — [YouTube](https://youtu.be/l5QdgxekuwI) → C10, C11, C12. Короткие сюжеты без отдельного случая: «отдел безопасности банка» с подменным номером просит прочитать код → минус 15 000 $; «Wells Fargo» с настоящим номером на экране → счёт обнулён; бухгалтер распознала поддельную страницу банка по мелочи в вёрстке; пожилому велели «вернуть ошибочно зачисленные 9 000 $» наличными по почте; «страховое агентство вкладов» → перевод 35 000 $; лжеинвестиции через мессенджер у 80-летней (725 000 $, «учитель», фейковое приложение с растущим балансом); романтические мошенники ищут недавно овдовевших («никому обо мне не говори», видеосвязь только в одну сторону); город потерял 1,1 млн $ после звонка «из банка» сотруднику.
- «I Snuck Into a Scam Call Center» (Scammer Payback) — [YouTube](https://youtu.be/x5Iz9dSWeeg) → отдельного случая нет. Устройство колл-центра «поддержки принтеров»: жертвы звонят сами по рекламе в поисковике, удалённый доступ, обычные системные данные выдают за «взлом», «разовая оплата» 149 $; ~16 000 $ выручки за 4 дня; лиды раздаёт «чат-бот», за которым сидит человек.
- «Police officer scams an IRS scammer with return phone call» — [YouTube](https://youtu.be/n6Rwc8lNn0k) → C13 (запись разговора: как мошенник отвечает на встречные вопросы).
- Адвокат по банкротству (Россия), «Мошенники больше НЕ ЗВОНЯТ! Новая схема развода через СМС» — [YouTube](https://youtu.be/TDTrFWOyntg) → C15. Схемы из видео (пересказ, без отдельных случаев): SMS «от госуслуг/банка/маркетплейса» с кодом или ссылкой на сайт-двойник; PDF-файлы с вирусом в домовых и школьных чатах («объявление управляющей компании»); SMS «смена пароля» → через время звонит «помощник» → код или «безопасный счёт»; «Visa/Mastercard возвращаются в РФ — подтвердите карту»; лжефорумы «помощи пострадавшим от мошенников»; микрозаймы на утёкшие паспортные данные. Совет адвоката: самозапрет на кредиты через госуслуги.

#### Разобрано 03.12 → C16–C21
- 60 Minutes, «Cyber scammers target parents, grandparents for digital theft» — [YouTube](https://youtu.be/U2r1MJk85Zo) → C16
- «Scammers Targeted a 100-Year-Old Woman for $10,000 — The Bank Teller Saw Everything» — [YouTube](https://youtu.be/hFc_H2WM6OU) → C17
- Scammer Payback, «77-Year-Old Woman takes $25,000 to Bitcoin ATM» — [YouTube](https://youtu.be/GsJigfdl8F8) → C18
- «Курьер мошенников приехал за 81 тысячей. Деньги ему вынес полицейский» — [YouTube](https://youtu.be/CUT7yGkXb88) → C19
- «Звонили со "службы безопасности Сбербанка"» — [YouTube](https://youtu.be/pyehHxouMjQ) → C20
- CNN-News18, «Elderly IIT Graduate, Doctor Wife Duped of ₹14 Crore in Digital Arrest Scam» (Индия, хинди) — [YouTube](https://youtu.be/EwMdcOwI8vM) → C21

#### Казахоязычные сюжеты: автоматически не расшифровываются
У YouTube нет автосубтитров на казахском — расшифровка выходит пустой или на «турецком». Проверено на двух сюжетах «Кезекші бөлім» (24kz): [13 млн ₸](https://youtu.be/gf-leFwfGRc), [Қарағанды](https://youtu.be/nuzSxNPaN6E). Казахоязычные видео смотрит Сулейман сам (или ищем текстовые новости на казахском). Найдены, не разобраны:
- КТК, «Алматылық зейнеткер алаяқтарға алданған» — [YouTube](https://youtu.be/0l8I0pXL3FU)
- РИКА ТВ, «Алаяқ әйелге алданған зейнеткер 45 мың АҚШ долларынан қағылды» — [YouTube](https://youtu.be/HYIa8dEsa_Y)
- 7 канал, «Алаяқтардан алданып, баспанасыз қалатын түрі бар» — [YouTube](https://youtu.be/GiGeJOhl-hg)

#### Разобрано 04.12 → C22–C29
- NDTV, «Alert SBI Staff Save Senior Citizen From 13-Lakh 'Digital Arrest' Scam» (Индия) — [YouTube](https://youtu.be/zuzSbFucXUs) → C22
- «Пенсионерка вынуждена жить в хостеле: квартиру отобрали мошенники» — [YouTube](https://youtu.be/BSaiV2uVJF8) → C23
- Полиция Канагавы, «これがサギの電話だ！ オレオレ詐欺編» (Япония, реальная запись звонка) — [YouTube](https://youtu.be/c1484ZDzGpc) → C24
- TNC Фукуока, «これが犯人の音声だ！» (Япония, робот-звонок + запись) — [YouTube](https://youtu.be/MJxfzymcaaQ) → C25
- HTB Хоккайдо, «"ニセ警察官"の詐欺電話の音声公開» (Япония, «полицейская рация») — [YouTube](https://youtu.be/lARm-5tPSus) → C26
- «Police Bodycam Footage Shows Elderly Woman Being Scammed Out of $40,000 in Bitcoin Scheme» (США) — [YouTube](https://youtu.be/lfHuSkQnBLk) → C27
- «Bank Employee REFUSES to Let Elderly Woman Send Money to Scammer» (США) — [YouTube](https://youtu.be/PmsCCf6mG-0) → C28
- КÓПАНЦЕВ, «Как меня обманули мошенники на 2,3 миллиона рублей» (Россия, интервью) — [YouTube](https://youtu.be/yFEYquEwtXY) → C29

Японские сюжеты расшифровываются (автосубтитры), но с ошибками; цитаты переведены по смыслу.

#### Разобрано 05.12 (под этап 2: сценарии и тестовый набор Sense) → C30–C33
- «Звонок от мошенников. ФСБ, Центробанк, госизмена… звонок по Maxу» (полная запись, 52 мин; схема №1) — [YouTube](https://youtu.be/8aj14R5cyOQ) → C30
- «Мошенники из лжеЭнергосбыта… замену счётчиков через госуслуги» (3 записи; схема №2) — [YouTube](https://youtu.be/edc644gt70I) → C31
- «Схема "Мама, я попала в аварию"…» (речь жертвы сразу после передачи курьеру; подлинность не подтверждена) — [YouTube](https://youtu.be/dXWPjtHubuM) → C32
- «Ваш сын попался на нар… Разговор с лжеполицейским» (схема №3, контрольный вопрос) — [YouTube](https://youtu.be/TshfPBfEoto) → C33
- Пропущено: «Покажите экран смартфона в Skype или Zoom…» — [YouTube](https://youtu.be/1geHm8T7l-c) — советы без записи разговора.
- Не найдено в лимите: записи для схемы №4 (инвестиции) и №5 («установите приложение»); обычные (не мошеннические) звонки для тестового набора на YouTube не искали — их проще записать/озвучить самим.

#### Найдено, но ещё не разобрано
- «Пенсионеры и телефонные мошенники. Кто кого» — [YouTube](https://youtu.be/ucz7uxgOjzg)
- ANI, «Elderly Couple Duped of ₹14 Crore…» — [YouTube](https://youtu.be/UradxvVZXsE) (тот же случай, что C21)
- Полиция Фукуоки, «実録　犯人の声　ニセ電話詐欺（オレオレ詐欺）» (реальная запись) — [YouTube](https://youtu.be/PHjmPLzTPUo)
- Полиция Сиги, «これは実際にあった詐欺電話です！（警察官騙り）» — [YouTube](https://youtu.be/6dlIOu6ki2c)
- MRT Миядзаки, бывший полицейский притворяется человеком с деменцией — [YouTube](https://youtu.be/xT4fO5VpLRc)
- «Мошенники думали, что развели пенсионерку на 4,5 млн» (скамбейтинг, 1 ч 18 мин) — [YouTube](https://youtu.be/zAcYXdB45-E)
- «Мошенники 40 минут без остановки названивают бабушке» (скамбейтинг) — [YouTube](https://youtu.be/jJEgoCiaarM)
- Вологда.рф, «"Мама, я в беде". Вологжан обманули на 6 млн» (новости) — [YouTube](https://youtu.be/fgs54tpCEcE)
