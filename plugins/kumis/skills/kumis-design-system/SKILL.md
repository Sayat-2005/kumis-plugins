---
name: kumis-design-system
description: "v1.0.0 — Kumis дизайн-жүйесінде Figma-да мобильді банк макеттерін жинау: баланс, карта, аударым, растау, төлем, тарих, жинақ экрандары; компоненттер каталогы, токендер, сома форматы, қаржылық UX ережелері. Use when building any banking or fintech screen, transfer or payment flow, transaction list, card screen or PIN/keypad layout in the Kumis Figma file or a product file that uses it; when choosing a Kumis component, color, size or token; when reviewing a banking mockup for consistency."
---

# Kumis дизайн-жүйесі — мобильді банк макеттерін қалай жинау керек

Дереккөз файл: **Kumis Design System**, fileKey `tehasYa30hyCUJn4lLzNI1`
https://www.figma.com/design/tehasYa30hyCUJn4lLzNI1

Беттер: `Foundations` · `Components` (id `1:2`) · `Key screens` (id `1:3`).
Өнім: жеке тұлғаларға арналған мобильді банк. Экран 375×812, тіл — қазақша, валюта ₸, тема Light.

## Анықтамалықтар

| Файл | Ішінде | Қашан ашу керек |
|---|---|---|
| references/keys.md | компоненттердің id, кілттері, қасиеттері; экрандар | құрастыру скриптін жазғанда |
| references/tokens.md | айнымалылар, мәтін және эффект стильдері | бояғанда, шегініс қойғанда |
| references/icons.md | иконкалар id мен кілттері | иконка керек болғанда |
| references/changelog.md | нұсқалар | жаңа нұсқа шығарғанда |

## Темір ережелер

1. **Тек жүйе компоненттері, детачсыз.** Жетпесе — айт, өзің салма.
2. **Шикі мән жоқ.** Түс, шегініс, радиус, биіктік — айнымалылар; мәтін — стильдер; көлеңке — `Shadow/Elevated`, `Shadow/Card`.
3. **Экранда бір Primary батырма.**
4. **Ақша операциясы әрқашан расталады:** аударым, төлем, толтыру алдында `ConfirmSheet` (DetailRow-лармен: алушы, сома, комиссия, шот). Нәтиже — бөлек экранда `EmptyState` (сәтті) не `Dialog` (қате).
5. **Сома форматы:** `125 000 ₸` — мыңдықтар бос орынмен, ₸ соңында бос орын арқылы. Кіріс: `+ 250 000 ₸`, `status/success`. Шығыс: `− 4 500 ₸` (U+2212), `text/primary`. Күтуде: `status/warning`. Қабылданбады: сызылған, `text/disabled`.
6. **Деректерді жасыр:** карта нөмірі `4400 4301 •••• 2741`, телефон `+7 701 ••• 56 78`. Баланс жасыру — `BalanceCard` Hidden=true.
7. **Мобильді формалар — Size=L (52, radius/16).** Бір жолда бір өлшем.
8. **Мобильде hover жоқ:** Default / Pressed / Disabled.
9. Иконкалар тек жинақтан (outline 1.5).

## Экран қаңқасы

```
Frame 375×812, VERTICAL, fill surface/page, clipsContent
├── AppBar (Title — түбірлік; Back — ішкі)                  FILL
├── content: padding space/24 × space/16, gap space/16       FILL × FILL
│   └── инстанстар (layoutSizingHorizontal = FILL)
└── TabBar (Active=Home|Cards|Payments|Profile) — тек түбірлік экрандарда
```
- Батырмаларды төменге ығыстыру — `spacer` фрейм (fills=[], layoutSizingVertical=FILL).
- Модал: `overlay` тіктөртбұрышы (fill `text/primary`, node opacity 0.45, ABSOLUTE 375×812) + `ConfirmSheet` (y = 812 − биіктік) не `Dialog` (x=24, ортада).
- Баптау жолы мәтін + Switch: auto layout фрейм (padding space/16 × space/12, fill surface/card) ішінде Body/M + Caption және `Switch` инстансы.

## Каталог

| Тапсырма | Компонент |
|---|---|
| Басты әрекет / қосалқы / үшінші | Button Primary / Secondary / Ghost, Size=L |
| Мәтін, телефон, іздеу | Input Size=L (Icon Right: Search, User) |
| Баланс | BalanceCard (Hidden) |
| Банк картасы | BankCard (Blue — дебет, Dark — кредит) |
| Жылдам әрекеттер, төлем санаттары | QuickAction, қатарда 4, SPACE_BETWEEN |
| Операция жолы | TransactionItem (Income / Expense / Pending / Failed) |
| Операция мәртебесі | Badge (Success / Warning / Error / Neutral) |
| Сома енгізу | AmountDisplay + Chip (жылдам сомалар) + Keypad |
| PIN | PinDots (Filled 0–4) + Keypad |
| Растау | ConfirmSheet |
| Деталь «атау — мән» | DetailRow |
| Қате, маңызды шешім | Dialog |
| Сәтті нәтиже, бос тізім | EmptyState (Icon ауыстырылады) |
| Жинақ мақсаты | GoalCard (ішкі bar → ProgressBar Value) |
| Кіріс / шығыс сүзгісі | Tabs |
| Баптаулар, реквизиттер | ListItem (Value, Show Value, Show Chevron) |
| Қысқа хабар | Toast |
| Жүктелу | Skeleton (Transaction / Balance) |
| Тақырыптар | Heading Screen / Section |

## Өлшемдер

| | Мән | Айнымалы |
|---|---|---|
| Size M | 40 | size/control-m |
| Size L | 52 | size/control-l |
| Тач-аймақ | 44 | size/touch-min |
| Шегіністер | 4 · 8 · 12 · 16 · 24 · 32 · 48 | space/* |
| Радиус | 8 контрол · 16 карточка, L батырма · 24 банк картасы, шит · full | radius/* |

## Инстанспен жұмыс (Plugin API)

```js
const set = await figma.getNodeByIdAsync('3:204');           // TransactionItem
const tx = set.children.find(v => v.name === 'Type=Income').createInstance();
const key = n => Object.keys(tx.componentProperties).find(k => k.split('#')[0] === n);
tx.setProperties({ [key('Title')]: 'Жалақы', [key('Amount')]: '+ 250 000 ₸' });
content.appendChild(tx); tx.layoutSizingHorizontal = 'FILL';
```
Auto layout фреймде `resize()` hug режимін FIXED етеді — алдымен `resize()`, содан кейін `*AxisSizingMode = 'AUTO'`.

## Жүйеде не жоқ

Графиктер (аналитика), чат, карта (геолокация), құжат сканері, валюта айырбастау кестесі. Бұларды фреймдерден жинама — не жетпейтінін айт.

## Жұмыс реті

1. Ережелер мен каталог — осы жерден; id — references/keys.md.
2. Қаңқа бойынша жина; ақша операциясына растау мен нәтиже экранын қос.
3. Скриншотпен тексер: детач жоқ, шикі түс жоқ, бір Primary, сома форматы дұрыс, мәтін кесілмеген.
