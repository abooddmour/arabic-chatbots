<p align="center">
  <a href="https://abooddmour.github.io/arabic-chatbots/"><img src="assets/og.jpg" alt="Arabic Chatbots by Abood Dmour" width="100%"></a>
</p>

<h1 align="center">Arabic Chatbots · بوتات محادثة عربية</h1>

<p align="center">
  Customer-service chatbots that understand <b>Modern Standard Arabic</b> and the <b>Jordanian dialect</b>.<br>
  Running entirely in the browser: no backend, no paid API, no monthly cost.
</p>

<p align="center">
  <a href="https://abooddmour.github.io/arabic-chatbots/"><img src="https://img.shields.io/badge/Live%20demo-open-f5c76a?style=for-the-badge" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/HTML5-e34f26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-2965f1?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-f7df1e?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-All%20rights%20reserved-8e1b2c?style=for-the-badge" alt="All rights reserved">
</p>

---

## Live demos

| | Demo | What it does |
| --- | --- | --- |
| 🍽️ | **[Restaurant ordering bot](https://abooddmour.github.io/arabic-chatbots/restaurant/)** | Menu and prices, adds items to the order, calculates the bill and delivery, prepares the order message for the restaurant, books a table step by step |
| ✂️ | **[Barber booking bot](https://abooddmour.github.io/arabic-chatbots/barber/)** | Reads service, day, time and barber from one sentence, checks free slots, suggests the nearest time, saves and cancels bookings |

<table>
  <tr>
    <td width="50%"><a href="https://abooddmour.github.io/arabic-chatbots/restaurant/"><img src="assets/restaurant.jpg" alt="Restaurant ordering bot"></a></td>
    <td width="50%"><a href="https://abooddmour.github.io/arabic-chatbots/barber/"><img src="assets/barber.jpg" alt="Barber booking bot"></a></td>
  </tr>
</table>

## Try saying

```text
قديش المنسف؟
بدي ٢ منسف وكنافة
بدي شعر ودقن بكرا الساعة ٥ عند سامر
أقرب دور؟
```

## How it works

| Stage | Description |
| --- | --- |
| **1. Normalisation** | Strips diacritics, unifies hamza, alef and taa marbuta forms, converts Arabic-Indic digits, so «قدّيش» and «قديش» are the same word |
| **2. Intent matching** | Rules per intent (menu, price, order, booking, hours, delivery, cancel) with dialect and MSA variants |
| **3. Entity extraction** | Items and quantities, or service, day, time and barber, all from a single message |
| **4. Conversation state** | A small state machine asks for one missing detail at a time; unknown messages get quick-reply buttons instead of a dead end |

**Privacy:** barber bookings are stored only in the visitor's own browser (`localStorage`). Nothing is sent to a server.

## Highlights

- Arabic-first, right-to-left, responsive layout that works on any phone
- Light and dark mode on every demo
- Interactive engine playground on the home page
- Zero dependencies, zero build step, loads instantly
- Keyboard friendly, visible focus, respects reduced motion

## Project structure

```text
index.html             portfolio home page
restaurant/index.html  restaurant ordering bot
barber/index.html      barber booking bot
404.html               not-found page
assets/                screenshots, icon and social preview image
```

<div dir="rtl">

## بالعربي

بوتات عربية لخدمة العملاء تفهم الفصحى واللهجة الأردنية:

- **بوت طلبات لمطعم:** يعرض قائمة الطعام والأسعار، ويضيف الأصناف إلى الطلب، ويحسب الفاتورة والتوصيل، ويحجز طاولة.
- **بوت حجز مواعيد لصالون:** يفهم الخدمة واليوم والساعة والحلاق من جملة واحدة، ويقترح أقرب موعد متاح.

جرّب النماذج مباشرة: **[abooddmour.github.io/arabic-chatbots](https://abooddmour.github.io/arabic-chatbots/)**

جميع أسماء المحلات والأسعار والعناوين في النماذج وهمية وللعرض فقط.

</div>

---

<p align="center">
  <b>© 2026 Abood Dmour. All rights reserved.</b><br>
  This is not open-source software. No part of this repository may be copied, modified or reused without written permission.<br>
  See <a href="LICENSE">LICENSE</a> · جميع الحقوق محفوظة
</p>
