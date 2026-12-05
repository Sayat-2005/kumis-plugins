# Kumis — токендер

Коллекциялар: **Primitives** (20, жарияланбайды, scopes бос) · **Theme** (23, режим Light) · **Dimensions** (14).
Starter тарифінде бір режим ғана, сондықтан Dark жоқ.

## Theme

| Айнымалы | Мәні | Қайда |
|---|---|---|
| text/primary | gray/900 #0F1626 | негізгі мәтін, шығыс сомасы |
| text/secondary | gray/600 #556179 | мета, лейблдер |
| text/disabled | gray/400 #94A0B4 | белсенді емес, қабылданбаған сома |
| text/on-accent | gray/0 #FFFFFF | accent және brand/* үстінде |
| icon/default | gray/900 | иконка |
| icon/secondary | gray/600 | шеврон, белсенді емес таб, Switch Off |
| icon/on-accent | gray/0 | accent үстінде |
| icon/accent | blue/500 #2457D6 | белсенді иконка |
| surface/page | gray/50 #F4F6FA | экран фоны |
| surface/card | gray/0 | карточкалар, өрістер |
| surface/sunken | gray/100 #EAEEF4 | Secondary, иконка шеңбері, skeleton |
| border/default | gray/200 #D7DDE8 | жиектер, бөлгіш |
| accent/default | blue/500 #2457D6 | Primary, фокус, прогресс |
| accent/pressed | blue/600 #1B45AF | басылған Primary |
| accent/soft | blue/50 #E8EEFD | аватар, мақсат иконкасы |
| brand/card | blue/800 #132F78 | BalanceCard, BankCard Blue |
| brand/card-deep | blue/900 #0E1F4D | BankCard Dark |
| status/success | green/500 #13805B | кіріс, сәтті |
| status/success-soft | green/50 #E0F4EB | сәтті фон |
| status/error | red/500 #C9373A | қате |
| status/error-soft | red/50 #FDECEC | қате фоны |
| status/warning | amber/600 #8C5B00 | күтуде |
| status/warning-soft | amber/50 #FCF1D7 | күтуде фоны |

## Dimensions

space/4 · 8 · 12 · 16 · 24 · 32 · 48 (GAP) · radius/8 · 16 · 24 · full (CORNER_RADIUS) · size/control-m 40 · size/control-l 52 · size/touch-min 44 (WIDTH_HEIGHT).

## Мәтін стильдері (Inter)

| Стиль | Шрифт | Өлшем / жол | Қайда |
|---|---|---|---|
| Display | Bold | 36 / 44 | баланс, үлкен сома |
| Heading/H1 | Bold | 28 / 34 | экран тақырыбы, Keypad сандары |
| Heading/H2 | Semi Bold | 20 / 28 | блок тақырыбы |
| Heading/H3 | Semi Bold | 17 / 24 | карточка тақырыбы |
| Body/M | Regular | 16 / 24 | негізгі мәтін |
| Body/S | Regular | 14 / 20 | қосалқы мәтін |
| Label/L | Semi Bold | 16 / 24 | батырмалар L, сома жолда |
| Label/M | Semi Bold | 14 / 20 | батырмалар M, лейблдер |
| Label/S | Medium | 12 / 16 | бейдждер, таб-бар |
| Caption | Regular | 12 / 16 | мета, күн |
| Mono/Card | Medium | 18 / 24, +8% | карта нөмірі |

## Эффект стильдері

| Стиль | Мәні | Қайда |
|---|---|---|
| Shadow/Elevated | 0 8 24, #0F1626 14% | Dialog, ConfirmSheet, Toast |
| Shadow/Card | 0 12 24 −4, #132F78 25% | BankCard |

Overlay: fill `text/primary`, node opacity 0.45.
