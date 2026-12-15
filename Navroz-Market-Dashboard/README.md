# Navro'z Market — supermarketlar tarmog'i tahlili (Power BI)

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

**Muallif:** Ravshanbekov Xojiakbar · Data Analyst · [Telegram](https://t.me/xwauss) · Bekoff.x@gmail.com

🇷🇺 Rus tilidagi versiya: [Power-BI-Portfolio-RU](https://github.com/xwausse/Power-BI-Portfolio-RU)
