# Kumis — компоненттер

Файл: Kumis Design System, fileKey `tehasYa30hyCUJn4lLzNI1`, бет `Components` (id `1:2`).
Node id — осы файл ішінде `getNodeByIdAsync`; Key — кітапхана жарияланғанда `importComponentByKeyAsync` / `importComponentSetByKeyAsync`.

| Компонент | Түрі | Node id | Key | Қасиеттер |
|---|---|---|---|---|
| Button | SET (18) | 2:185 | 24e2fe10affaf68a32d27392043f8f873d8cd963 | Variant: Primary/Secondary/Ghost · Size: M/L · State: Default/Pressed/Disabled · Label · Show Icon Left · Icon Left |
| Input | SET (8) | 2:252 | 850408f00efa6e67791447253ce2ce054e36ec24 | Size: M/L · State: Default/Focus/Error/Disabled · Label · Value · Helper · Show Helper · Show Icon Right · Icon Right |
| Checkbox | SET (4) | 2:271 | 2bbfde118cc8cceb96266322bc2a420f9d7b61e5 | Checked: true/false · State: Default/Disabled · Label |
| Switch | SET (2) | 2:278 | d8f09b6277f29954d95ddcc0d538a8cbbaa1e6f2 | On: true/false |
| Badge | SET (4) | 2:289 | 4c31fb1d8928af16eb4a120276f6fe397a3acb18 | Tone: Success/Neutral/Warning/Error · Text |
| Avatar | SET (2) | 2:296 | aba0d2e7d192ed37364bbab4fb3843592ba5c4d4 | Size: S(40)/L(72) · Initials |
| Chip | SET (2) | 2:303 | 4b7c6f68a69e04ddd495d5bb90a90de279f69f7f | Selected: true/false · Label |
| Tabs | SET (3) | 2:327 | ac8a6bc2e7a137cff52bb454a01aaa76a9bc540b | Active: 1/2/3 · Label 1/2/3 |
| Divider | COMPONENT | 2:330 | a6361b9c6c7e11251c3402220a0a34910c6b6fc9 | — |
| ListItem | COMPONENT | 2:334 | f63e5c3e1bfdd1282ca1a0c71167505bc84e5d7a | Title · Subtitle · Show Subtitle · Value · Show Value · Icon · Show Leading · Show Chevron |
| Toast | SET (3) | 2:359 | 022603e1ea9c9b7c1485b39e66cc97e805a41f48 | Tone: Success/Error/Info · Message |
| Heading | SET (2) | 3:15 | 3816b7700eaadce2fa62539af623ae5b27929e39 | Variant: Screen/Section · Title · Subtitle · Show Subtitle · Action · Show Action |
| AppBar | SET (2) | 3:31 | d4154c5366ab79e67883484d5f28089609dfd0a8 | Variant: Title/Back · Title · Show Action · Action Icon |
| TabBar | SET (4) | 3:114 | 9ae2370596da895f55d38c7567916a0b1cab423e | Active: Home/Cards/Payments/Profile |
| BalanceCard | SET (2) | 3:134 | 7b1b6dbf2d1533872b64de27d10bb534de081fb8 | Hidden: false/true · Account · Amount · Note |
| BankCard | SET (2) | 3:158 | 84ad2dcb6d400e68783660f02c4a90491eda254f | Variant: Blue/Dark · Number · Holder · Expiry · Type |
| QuickAction | COMPONENT | 3:161 | aa78dbff7ae9eaa59bf841eabceefd68e86490c8 | Label · Icon |
| TransactionItem | SET (4) | 3:204 | 24b792228b34cd75b430962520f8436eee5a1b36 | Type: Income/Expense/Pending/Failed · Title · Meta · Amount · Icon |
| DetailRow | COMPONENT | 3:207 | 49bd2cb8414e52184ea45bdf5a30273a5c67a4ff | Label · Value |
| ProgressBar | SET (5) | 3:231 | 989420f893a5032e4efdcbfe7f0616b51f85fa77 | Value: 0/25/50/75/100 |
| GoalCard | COMPONENT | 3:234 | ac562a8a6f722d11e7155af2e0b4cf06a95f3dc5 | Title · Meta · Percent · Saved · Icon; ішкі `bar` (ProgressBar) |
| AmountDisplay | COMPONENT | 4:60 | f7c1e9bf0e821ec5c2558d204253e2e73e00bd63 | Label · Amount · Note |
| Key | SET (3) | 4:74 | 8f254a610d8f2b301ac3539237519808dba76f3e | Type: Digit/Backspace/Empty · Digit |
| Keypad | COMPONENT | 4:77 | b5527b0183267bde942b13eb82cec8fc0b2a0b1c | 4×3 Key инстанстары |
| PinDots | SET (5) | 4:135 | 36c234d83e3af204ff522c9386c1c024fbae71f3 | Filled: 0–4 |
| Dialog | COMPONENT | 4:138 | 502ec175a28f1f0d974d473b75327a4ed83d0181 | Title · Body; ішкі `primary`, `secondary` (Button) |
| ConfirmSheet | COMPONENT | 4:155 | f340b0c53eb90a040876d5e0643915cc93703eaa | Title; ішкі `details` (DetailRow ×4), `primary`, `secondary` |
| EmptyState | COMPONENT | 4:182 | f81f49a77f394c8467e7f8b087b95dcfdb3506d3 | Title · Text · Icon |
| Skeleton | SET (2) | 4:200 | 1a2c4d95e608e96806eddf2ab3916d05e17c0dc3 | Type: Transaction/Balance |

## Үлгі экрандар (бет `Key screens`, id `1:3`)

| Экран | Node id |
|---|---|
| 01 PIN кіру | 5:2 |
| 02 Басты | 5:65 |
| 03 Аударым | 5:195 |
| 04 Аударымды растау | 5:270 |
| 05 Сәтті аударым | 5:345 |
| 06 Қаражат жеткіліксіз | 5:377 |
| 07 Тарих | 5:462 |
| 08 Телефонмен кіру | 6:420 |
| 09 Операция деталы | 6:452 |
| 10 Карталар | 6:491 |
| 11 Төлемдер | 6:589 |
| 12 Жинақ | 6:720 |
| 13 Профиль | 6:786 |
| 14 Жүктелу | 6:872 |
| 15 Тарих · бос | 6:927 |
