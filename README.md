# CamAhead — база камер

Публічні дані для застосунку CamAhead: стаціонарні камери автофіксації швидкості в Україні.

- `meta.json` — дата даних і кількість камер. Застосунок спершу читає його і качає базу, лише якщо дата новіша.
- `cameras.json` — сама база: `{"date": "...", "cameras": [...]}`.

Джерело: [перелік встановлених КАФ патрульної поліції](https://patrolpolice.gov.ua/automatic_fixation/informatsiya-pro-vstanovleni-kaf/).
Напрямок камер: [список МВС](https://mvs.gov.ua/) (CC BY 4.0), звірений з картою доріг Overture Maps і з базою [RouteCams](https://routecams.com/ua/baza-kamer/). Де підтвердження немає, `heading` порожній: застосунок попереджає в обидва боки.

Щоб випустити оновлення: замініть `cameras.json` і збільште `date` у `meta.json` (формат `yyyy-MM-dd`).
