# Arabic Chatbots · بوتات محادثة عربية

Two working Arabic customer-service chatbots that understand Modern Standard Arabic and the Jordanian dialect. Both run entirely in the browser: no backend, no paid API.

**Live demos:** https://abooddmour.github.io/arabic-chatbots/

| Demo | What it does | Live |
| --- | --- | --- |
| Restaurant ordering (`restaurant/`) | Menu and prices, adds items to an order, calculates the bill and prepares the order message, books a table step by step | [Open](https://abooddmour.github.io/arabic-chatbots/restaurant/) |
| Barber booking (`barber/`) | Parses service, day, time and barber from one sentence, checks free slots, suggests the nearest time, saves and cancels bookings | [Open](https://abooddmour.github.io/arabic-chatbots/barber/) |

![Restaurant bot](assets/restaurant.jpg)

## How it works

- **Arabic normalization:** strips diacritics and unifies hamza and alef forms, so "قديش" and "قدّيش" match the same intent.
- **Intent matching:** keyword and pattern rules per intent (menu, price, order, booking, hours, delivery), with dialect and MSA variants.
- **Stateful flows:** ordering and booking keep a small state machine, so the bot can ask for missing details one at a time.
- **Fallback:** when it doesn't understand, it shows quick-reply buttons instead of a dead end.
- **Storage:** barber bookings are kept in the visitor's own browser (`localStorage`) only. Nothing is sent to a server.

## Run locally

No build step. Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

## Structure

```
index.html            portfolio landing page
restaurant/index.html restaurant ordering bot
barber/index.html     barber booking bot
assets/               screenshots
```

## Notes

All shop names, prices and addresses in the demos are fictional, for demonstration only.

---

Built by **Abood Dmour**. Available for custom Arabic bots for restaurants, salons, clinics and shops.
