# Studio Melisa

Online booking for a nail and beauty salon in Struga, North Macedonia. Clients book by themselves at any hour, and the salon runs its day from an admin panel.

**Live:** [studiomelisa.com](https://studiomelisa.com)

![Studio Melisa home page with four services](./screenshots/home.webp)

## Why it exists

The salon used to take bookings over WhatsApp and phone calls. Someone had to answer every message, and it was easy to book two people into the same slot. Now the site shows only the times that are really free.

## What it does

**For clients**

- Book manicure, pedicure, eyebrows or lip blush in a few short steps
- See only times that fit the full length of the chosen service
- Use the site in Albanian, English or Macedonian, and get emails in the same language
- Cancel from a personal link
- Get a warning when an email address looks mistyped

**For the salon**

- Approve, reject and manage bookings in an admin panel
- Block hours or whole days, for one service or all of them
- Get a phone notification for new bookings
- Track deposits: clients get a reminder, and unpaid manicure bookings are released automatically
- See income statistics

![Booking form](./screenshots/booking.webp)

<img src="./screenshots/mobile.webp" alt="Studio Melisa on a phone" width="280">

## Built with

| | |
|---|---|
| Front end | HTML, CSS and vanilla JavaScript, installable as an app |
| Database and login | Supabase (PostgreSQL, row-level security) |
| Server logic | Supabase Edge Functions, scheduled database jobs |
| Email | Resend |
| Hosting | Vercel |

## About this repo

This is a showcase. The source code is private.

Designed, built and maintained by [Rron Tuda](https://github.com/rronnnnn) at [High Level](https://highlevel.mk), a digital studio in North Macedonia. Want something like it? Write to [rron@highlevel.mk](mailto:rron@highlevel.mk).
