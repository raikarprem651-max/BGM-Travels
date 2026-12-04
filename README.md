# BGM Travels

BGM Travels is a local demonstration of an end-to-end coach booking website for Belgaum (Belagavi) and Bengaluru (Bangalore). It supports both directions and round trips in a single React application.

## Run locally

Use Node.js 20.19+ on the Node 20 line, or Node.js 22.12+ on a newer line. In the project folder, run:

```sh
npm install
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173/). Vite binds to the loopback address and requires port 5173 to be free.

```sh
npm run typecheck
npm run build
npm run preview
```

The production build is written to `dist/`. The preview command prints its own local URL.

## Try a booking

1. Search for a departure, open **View Seats**, and choose one seat per passenger plus the boarding and dropping points for each leg.
2. Use sample contact details such as `9876543210` and `traveller@example.com`, then accept the demo terms.
3. Choose a simulated payment method. The failure and cancellation controls let you test retrying with the same passenger details. The success control creates the ticket and reserves the seats.
4. Download or print the ticket, or track the demo bus. The route completes in about 42 seconds. The map uses OpenStreetMap with an offline route schematic and timeline.
5. Use **My Bookings** to find the booking by its ID or mobile number. Confirming cancellation releases the seats for those dates and directions.

## Demo configuration

`src/data/config.ts` contains the demo schedules and fares, booking fee, seat count and seeded inventory, sample stops, tracking waypoints, amenities, and editable contact placeholders. The original supplied image is included at `public/images/bgm-bus.png`. Booking UI, payments, ticketing and tracking live in separate component folders under `src/components/`.

The illustrated fare is ₹899 plus a ₹29 demo fee per passenger per leg, with one to six passengers per booking. Schedules, stops, seats, fares, and coach specifications are demonstration data. The demo requires no server database, payment credentials, real money, GPS connection, or API keys. Booking records are stored in LocalStorage for the current browser profile and origin. Clear this site's browser data to reset the demo.

The interface takes broad inspiration from [IntrCity SmartBus](https://www.intrcity.com/), [FlixBus India](https://www.flixbus.in/), and [VRL Travels](https://www.vrlbus.in/). BGM uses its own layout, identity and provided photo.
