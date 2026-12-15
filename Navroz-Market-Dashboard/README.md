# Navro'z Market — supermarketlar tarmog'i tahlili (Power BI)

**O'zbekcha** · [Русский](#русский)

14 ta do'kondan iborat supermarketlar tarmog'i uchun 8 sahifali interaktiv Power BI dashboard. Unda savdo, plan bajarilishi, assortiment, mijozlar oqimi, sodiqlik dasturi, aksiyalar va zaxira tahlil qilingan. Dashboard 3 tilda ishlaydi (o'zbek, rus, ingliz).

> Barcha ma'lumotlar demo uchun Power Query'da sun'iy yaratilgan: mavsumiylik, hafta kunlari, bayramlar va soatlik trafik real retail qonuniyatlariga moslab modellashtirilgan. Haqiqiy kompaniya ma'lumotlari ishlatilmagan.

![Bosh sahifa](screenshots/01-bosh-sahifa.png)

## Skrinshotlar

| Umumiy ko'rinish | Do'konlar |
| --- | --- |
| ![Umumiy ko'rinish](screenshots/02-umumiy-korinish.png) | ![Do'konlar](screenshots/03-dokonlar.png) |
| **Kategoriyalar va ABC** | **Vaqt va trafik** |
| ![Kategoriyalar va ABC](screenshots/04-kategoriyalar-abc.png) | ![Vaqt va trafik](screenshots/05-vaqt-va-trafik.png) |
| **Mijozlar va sodiqlik** | **Aksiyalar** |
| ![Mijozlar va sodiqlik](screenshots/06-mijozlar-sodiqlik.png) | ![Aksiyalar](screenshots/07-aksiyalar.png) |
| **Zaxira va yo'qotish** | |
| ![Zaxira va yo'qotish](screenshots/08-zaxira-yoqotish.png) | |

## Dashboard nimani ko'rsatadi

| Sahifa | Nimani ko'rsatadi |
| --- | --- |
| Bosh sahifa | Navigatsiya, asosiy KPI'lar, til va filtrlar |
| Umumiy ko'rinish | Savdo, yalpi foyda, marja, LFL o'sish, o'tgan yil bilan taqqoslash; format, hudud va bo'limlar kesimida |
| Do'konlar | Plan va fakt, plan bajarilishi %, m² ga savdo, do'konlar reytingi |
| Kategoriyalar va ABC | Kategoriyalar ulushi, ABC tahlil, A guruh ulushi, xususiy brend ulushi, SKU soni |
| Vaqt va trafik | Hafta kunlari va soatlar bo'yicha cheklar, eng band soat, dam olish kunlari ulushi |
| Mijozlar va sodiqlik | RFM segmentlari (Chempionlar, Sodiq, Xavf ostida...), a'zolar cheki, to'lov turlari (Naqd, Uzcard, Humo, Click, Payme, Uzum) |
| Aksiyalar | Aksiya savdosi va ulushi, chegirma %, aksiya va oddiy marja taqqoslash |
| Zaxira va yo'qotish | Zaxira qiymati, zaxira kunlari, yo'qotish %, tokcha bo'shligi (OOS) |

## Ma'lumotlar modeli

- **Yulduz sxemasi:** 6 ta fakt jadvali (`Sotuv`, `Cheklar`, `Tolovlar`, `Plan`, `Zaxira`, `Sodiqlik`) va o'lchov jadvallari (`Dokonlar`, `Mahsulotlar`, `Kategoriyalar`, `Segmentlar`, `Tolov turlari`, `Kalendar`)
- **44 ta bog'lanish**, 2024–2025 yillar (731 kun)
- 14 ta do'kon (gipermarket, supermarket, express), 5 ta hudud, 96 ta mahsulot, 12 ta kategoriya

## Asosiy DAX o'lchovlari (55 ta)

- **Savdo:** savdo, yalpi foyda, marja %, o'tgan yil bilan o'sish, **LFL savdo va LFL o'sish**, m² ga oylik savdo
- **Plan:** savdo plani, plan bajarilishi %, plandan farq
- **Cheklar:** cheklar soni, o'rtacha chek, chekdagi tovarlar, eng band soat
- **Assortiment:** ABC guruhlari, A guruh ulushi, xususiy brend ulushi, faol SKU
- **Aksiyalar:** aksiya ulushi, chegirma %, aksiya marjasi va oddiy marja
- **Zaxira:** o'rtacha zaxira, **zaxira kunlari**, yo'qotish %, tokcha bo'shligi %
- **Sodiqlik:** faol a'zolar, a'zolar daromadi ulushi, chempionlar ulushi, xavfdagi a'zolar

## Texnik yechimlar

- **Ko'p tilli hisobot:** field parameters va til jadvali orqali barcha matnlar 3 tilga o'zgaradi
- **Realistik ma'lumotlar generatsiyasi (Power Query, M):** mavsumiylik koeffitsiyentlari, hafta kunlari profili, Navro'z va Yangi yil bayram effekti, soatlik trafik profillari
- **LFL tahlili:** faqat taqqoslanadigan do'konlar (2024-yilgacha ochilganlar) bo'yicha o'sish
- **Maxsus dizayn:** o'z mavzusi va har bir sahifa uchun SVG fon

## Ishlatilgan vositalar

Power BI Desktop · DAX · Power Query (M) · Field parameters · ABC va RFM tahlil

## Dashboard'ni ko'rish

Power BI fayli muallifning shaxsiy ishi bo'lgani uchun ochiq joylashtirilmagan. Dashboard'ni jonli namoyish qilib berishim mumkin: onlayn qo'ng'iroqda ekranni ulashib ko'rsataman. Bog'lanish uchun pastdagi kontaktlardan foydalaning.

---

## Русский

Интерактивный 8-страничный дашборд Power BI для сети из 14 супермаркетов. В нём анализируются продажи, выполнение плана, ассортимент, поток покупателей, программа лояльности, акции и запасы. Дашборд работает на 3 языках (узбекский, русский, английский).

> Все данные сгенерированы в Power Query для демонстрации: сезонность, дни недели, праздники и почасовой трафик смоделированы по реальным закономерностям ритейла. Реальные данные компаний не использовались.

### Что показывает дашборд

| Страница | Содержание |
| --- | --- |
| Главная | Навигация, ключевые KPI, язык и фильтры |
| Общий обзор | Продажи, валовая прибыль, маржа, LFL-рост, сравнение с прошлым годом; в разрезе форматов, регионов и отделов |
| Магазины | План и факт, % выполнения плана, продажи на м², рейтинг магазинов |
| Категории и ABC | Доли категорий, ABC-анализ, доля группы A, доля собственной марки, количество SKU |
| Время и трафик | Чеки по дням недели и часам, самый загруженный час, доля выходных |
| Клиенты и лояльность | RFM-сегменты (Чемпионы, Лояльные, В зоне риска...), чек участников, способы оплаты (наличные, Uzcard, Humo, Click, Payme, Uzum) |
| Акции | Продажи и доля акций, % скидки, сравнение маржи акционных и обычных продаж |
| Запасы и потери | Стоимость запасов, дни запаса, % потерь, пустые полки (OOS) |

### Модель данных

- **Схема «звезда»:** 6 таблиц фактов (продажи, чеки, оплаты, план, запасы, лояльность) и справочники (магазины, товары, категории, сегменты, способы оплаты, календарь)
- **44 связи**, период 2024–2025 (731 день)
- 14 магазинов (гипермаркет, супермаркет, экспресс), 5 регионов, 96 товаров, 12 категорий

### Ключевые меры DAX (55 мер)

- **Продажи:** продажи, валовая прибыль, маржа %, рост к прошлому году, **LFL-продажи и LFL-рост**, продажи на м² в месяц
- **План:** план продаж, % выполнения, отклонение от плана
- **Чеки:** количество чеков, средний чек, товаров в чеке, самый загруженный час
- **Ассортимент:** ABC-группы, доля группы A, доля собственной марки, активные SKU
- **Акции:** доля акций, % скидки, маржа акционных и обычных продаж
- **Запасы:** средний запас, **дни запаса**, % потерь, % пустых полок
- **Лояльность:** активные участники, доля выручки участников, доля чемпионов, участники в зоне риска

### Технические решения

- **Мультиязычный отчёт:** через field parameters и таблицу языков все тексты переключаются на 3 языка
- **Реалистичная генерация данных (Power Query, M):** коэффициенты сезонности, профиль дней недели, эффект Навруза и Нового года, почасовые профили трафика
- **LFL-анализ:** рост только по сопоставимым магазинам (открытым до 2024 года)
- **Собственный дизайн:** своя тема и SVG-фон для каждой страницы

### Инструменты

Power BI Desktop · DAX · Power Query (M) · Field parameters · ABC и RFM анализ

### Просмотр дашборда

Файл Power BI является личной работой автора и не публикуется в открытом доступе. Могу провести живую демонстрацию дашборда по видеосвязи с показом экрана. Для связи используйте контакты ниже.

---

**Muallif / Автор:** Ravshanbekov Xojiakbar · Data Analyst · [Telegram](https://t.me/xwauss) · Bekoff.x@gmail.com
