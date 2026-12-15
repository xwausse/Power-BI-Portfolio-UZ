# Xwausse — savdo va marketing tahlili (Power BI)

**O'zbekcha** · [Русский](#русский)

Xwausse demo kompaniyasining savdo, mahsulotlar, marketing va mijozlar ko'rsatkichlarini bitta joyda ko'rsatadigan interaktiv Power BI hisobot. Dashboard 3 tilda ishlaydi (o'zbek, rus, ingliz), til bitta tugma bilan almashtiriladi.

> Barcha ma'lumotlar demo uchun Power Query'da sun'iy yaratilgan. Haqiqiy kompaniya ma'lumotlari ishlatilmagan.

![Bosh sahifa](screenshots/01-bosh-sahifa.png)

## Skrinshotlar

| Umumiy ko'rinish | Mahsulotlar |
| --- | --- |
| ![Umumiy ko'rinish](screenshots/02-umumiy-korinish.png) | ![Mahsulotlar](screenshots/03-mahsulotlar.png) |
| **Marketing** | **Mijozlar** |
| ![Marketing](screenshots/04-marketing.png) | ![Mijozlar](screenshots/05-mijozlar.png) |

**Rus tilidagi ko'rinish** (til bitta tugma bilan almashadi):

![Rus tilida](screenshots/06-rus-tilida.png)

## Dashboard nimani ko'rsatadi

| Sahifa | Nimani ko'rsatadi |
| --- | --- |
| Bosh sahifa | Navigatsiya, asosiy KPI'lar va til tanlash |
| Umumiy ko'rinish | Daromad, foyda, marja, o'tgan yil bilan taqqoslash, oylar bo'yicha dinamika |
| Mahsulotlar | Kategoriya va mahsulotlar bo'yicha savdo, sotilgan dona, foyda |
| Marketing | Reklama xarajati, lidlar, konversiya, lid narxi, ROMI (Instagram, Telegram, Google Ads, TV, bilbord) |
| Mijozlar | Segmentlar (jismoniy shaxs, kichik biznes, korporativ), shaharlar, takroriy mijozlar, mijozga daromad |

## Ma'lumotlar modeli

- **Yulduz sxemasi:** `Sotuvlar` va `Marketing` fakt jadvallari; `Mahsulotlar`, `Mijozlar`, `Kanallar`, `Reklama kanallari`, `Kalendar` o'lchov jadvallari
- **18 ta bog'lanish**, 2024–2025 yillar uchun alohida kalendar jadvali
- 24 ta mahsulot, 6 ta kategoriya, 180 ta mijoz, 9 ta shahar, 3 ta savdo kanali

## Asosiy DAX o'lchovlari

- Daromad, tannarx, foyda, **foyda marjasi**
- **O'tgan yil daromadi va o'sish %** (time intelligence)
- Buyurtmalar, sotilgan dona, **o'rtacha chek**
- Mijozlar soni, **takroriy mijozlar**, mijozga daromad
- Marketing: xarajat, lidlar, konversiya darajasi, **lid narxi**, **ROMI**

## Texnik yechimlar

- **Ko'p tilli hisobot:** Field parameters va til jadvali orqali barcha sarlavhalar, o'qlar va jadval ustunlari o'zbek, rus va ingliz tiliga o'zgaradi
- **Power Query:** ma'lumotlar generatsiyasi, tozalash va tarjima ustunlari
- **Maxsus dizayn:** o'z mavzusi (theme) va har bir sahifa uchun SVG fon

## Ishlatilgan vositalar

Power BI Desktop · DAX · Power Query (M) · Field parameters

## Dashboard'ni ko'rish

Power BI fayli muallifning shaxsiy ishi bo'lgani uchun ochiq joylashtirilmagan. Dashboard'ni jonli namoyish qilib berishim mumkin: onlayn qo'ng'iroqda ekranni ulashib ko'rsataman. Bog'lanish uchun pastdagi kontaktlardan foydalaning.

---

## Русский

Интерактивный отчёт Power BI, объединяющий показатели продаж, товаров, маркетинга и клиентов демо-компании Xwausse. Дашборд работает на 3 языках (узбекский, русский, английский), язык переключается одной кнопкой.

> Все данные сгенерированы в Power Query для демонстрации. Реальные данные компаний не использовались.

### Что показывает дашборд

| Страница | Содержание |
| --- | --- |
| Главная | Навигация, ключевые KPI и выбор языка |
| Общий обзор | Выручка, прибыль, маржа, сравнение с прошлым годом, динамика по месяцам |
| Товары | Продажи по категориям и товарам, проданные единицы, прибыль |
| Маркетинг | Расходы на рекламу, лиды, конверсия, стоимость лида, ROMI (Instagram, Telegram, Google Ads, ТВ, билборды) |
| Клиенты | Сегменты (физлица, малый бизнес, корпоративные), города, повторные клиенты, выручка на клиента |

### Модель данных

- **Схема «звезда»:** таблицы фактов `Sotuvlar` и `Marketing`; справочники товаров, клиентов, каналов, рекламных каналов и календаря
- **18 связей**, отдельная таблица календаря за 2024–2025 годы
- 24 товара, 6 категорий, 180 клиентов, 9 городов, 3 канала продаж

### Ключевые меры DAX

- Выручка, себестоимость, прибыль, **маржинальность**
- **Выручка прошлого года и рост %** (time intelligence)
- Заказы, проданные единицы, **средний чек**
- Количество клиентов, **повторные клиенты**, выручка на клиента
- Маркетинг: расходы, лиды, конверсия, **стоимость лида**, **ROMI**

### Технические решения

- **Мультиязычный отчёт:** через field parameters и таблицу языков все заголовки, оси и столбцы переключаются на узбекский, русский и английский
- **Power Query:** генерация данных, очистка и столбцы перевода
- **Собственный дизайн:** своя тема и SVG-фон для каждой страницы

### Инструменты

Power BI Desktop · DAX · Power Query (M) · Field parameters

### Просмотр дашборда

Файл Power BI является личной работой автора и не публикуется в открытом доступе. Могу провести живую демонстрацию дашборда по видеосвязи с показом экрана. Для связи используйте контакты ниже.

---

**Muallif / Автор:** Ravshanbekov Xojiakbar · Data Analyst · [Telegram](https://t.me/xwauss) · Bekoff.x@gmail.com
