# ShowingPro – Book a Las Vegas Home Showing in a Few Taps

A clickable mobile app prototype, designed with **Figma Make** (Figma's AI design tool), that lets home buyers browse listings and book a showing instantly, with no calls or texts.

**[▶ Try the live prototype](https://debug-yield-94379918.figma.site)** (best on a phone)

![ShowingPro screens: Browse, Listing Detail, Confirmation](cover.png)

*All listings, agents and addresses are fictional. Home photos are AI-generated.*

---

## The problem

Booking a home showing usually means calling or texting an agent, waiting for a reply, and going back and forth to find a time that works.

## The solution

ShowingPro shows each agent's open times, so a buyer can book a showing in a few taps and keep track of it in one place.

## Features

- **Browse and search** homes by address or neighborhood
- **Filters** for price, bedrooms and neighborhood that combine correctly, with a friendly empty state and "Clear filters"
- **Listing details:** a 5-photo gallery, description, and home facts (property type, year built, lot size or floor, garage, HOA, estimated monthly payment)
- **Booking:** pick a day and an open time slot, then get an instant confirmation
- **Scheduling rules:** past time slots and slots less than 1 hour away are blocked, to respect the agent's schedule
- **Showings tab:** see, reschedule or cancel booked showings, plus a reminder banner on the home screen
- **Saved homes** and a **Meet your agents** screen
- **Add to Calendar** with confirmation feedback

## Design process

1. **AI first draft:** described the app idea to Figma Make, which generated the first screens.
2. **Made it my own:** added saved homes, the Showings tab, home facts with an estimated payment, photo galleries, and a new headline.
3. **Tested it like a user:** tapped through every screen and fixed what didn't work.

## What I found and fixed while testing

| Issue | Fix |
|---|---|
| Header text hidden behind the phone's camera notch | Added a fixed header with a safe area |
| Active filters didn't look selected | Gave active filters a clear filled style |
| "1 homes" grammar | Singular and plural result counts |
| Users could book time slots that had already passed | Disabled past slots, with 1 hour of notice |
| Dates far in the future, with the wrong weekday | Dates relative to today, with correct weekdays |
| "Add to Calendar" button did nothing | Added confirmation feedback |
| No way to see a booking after confirming it | Added the Showings tab and a reminder banner |
| An agent on a listing wasn't in the agents list | Made agent names consistent everywhere |
| Condo showed "Lot size" and didn't match its photo | Replaced it with "Floor: 4th (top floor)" |
| A later change undid an earlier fix (regression) | Re-tested the whole flow after every change |

## What I learned

- AI tools create a strong first draft fast, but **careful review and testing** turn it into a real product.
- **Edge cases matter:** empty results, past times, and data that has to match across every screen.
- **Re-test everything after each change,** because new changes can break old fixes.

## Tools

Figma Make (AI-assisted design and prototyping) · Figma

---

Built by **Elena Khoshnam**, Computer Science, UNLV · Submitted to the Handshake × Figma AI Skills Challenge (November 2026)
