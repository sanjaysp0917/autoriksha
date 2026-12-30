# Shivamogga Smart Auto Management System

Backend MVP for the passenger booking and driver trip lifecycle, with a
local-only interactive ride demo.

## Landing page preview

The Phase 11 landing experience is a dependency-free, responsive static frontend
under `frontend/public`. It adds dedicated `/government`, `/citizen`, and
`/driver` entry pages without replacing the original prototype. The citizen
portal links to the interactive demo at `/demo`, served from
`frontend/public/demo.html`. The hero uses
`frontend/public/images/shivamogga-auto-city-banner.jpg` as concept artwork; its
embedded feature labels are illustrative and do not indicate live services.
The language selector lists the 22 languages in India's Eighth Schedule plus
English. Static translations are currently enabled for English and Kannada;
other language options remain disabled until reviewed translations are added.

Run it with:

```powershell
npm run start:frontend
```

Open `http://localhost:5500`. The preview server binds to `127.0.0.1`; set
`SAA_FRONTEND_PORT` to use another port. Government authentication, driver
registration, passenger APIs, live location, emergency dispatch, and official
integrations are not connected in these pages. The demo uses anonymous sample
data, does not expose personal phone numbers, and labels live services as
unavailable.

## Included

- NestJS REST API with versioned `/api/v1` routes and OpenAPI docs in development.
- PostgreSQL/PostGIS schema with stand queues, vehicles, fare routes, bookings,
  trips, and trip location samples.
- Server-side FIFO reservation, passenger/driver ownership checks, short-lived
  ride-start OTPs, limited OTP attempts, and transactional trip completion.
- Development-only sample accounts and token generation for local testing.

SMS/WhatsApp delivery, external identity-provider integration, GPS ingestion,
RTO/police portals, emergency dispatch, and production migrations are not
implemented in this first slice.

## Local development

Requirements: Node.js 22.18+ and Docker Compose.

1. Copy `.env.example` to `.env`. Replace both local secrets with separate
   random values of at least 32 bytes; never use these sample values in a
   shared environment.
2. Start the local PostGIS database with `docker compose up -d`.
3. Install packages with `npm install`.
4. Start the API with `npm run start:dev`.
5. In another terminal, generate a one-hour local passenger or driver token:

   ```powershell
   npm run token:dev -- passenger
   npm run token:dev -- driver
   ```

The local database seeds one synthetic passenger, driver, verified vehicle,
stand, and demo fare routes. Initialization SQL only runs when the database
volume is first created. Do not mount the development seed in a production
environment.

API health: `GET http://localhost:3000/api/v1/health`<br>
OpenAPI UI: `http://localhost:3000/api/docs`

## MVP workflow

1. `GET /api/v1/stands`, then `GET /api/v1/stands/{standId}/routes`.
2. Passenger bearer token: `POST /api/v1/bookings` with `standId`, `routeId`,
   `pickup`, `dropoff`, `fareType` (`full` or `shared`), and `passengers`.
   The response includes a six-digit ride-start OTP; keep it private and show
   it only to the passenger.
3. Driver bearer token: `GET /api/v1/bookings/driver/assigned`, then
   `POST /api/v1/bookings/{id}/accept`.
4. Driver submits the passenger's OTP to `POST /api/v1/bookings/{id}/start`.
   Five incorrect OTP attempts or an expired OTP cancel the booking and release
   the reserved auto.
5. Driver completes with `POST /api/v1/trips/{tripId}/complete` and a JSON body
   such as `{"paymentMethod":"upi"}`. Final fare is the fare snapshot recorded
   at booking time.

All protected routes require a JWT signed with `JWT_SECRET`, using HS256,
issuer `JWT_ISSUER`, audience `JWT_AUDIENCE`, a UUID `sub`, and a `role` claim
of `passenger` or `driver`. In production, issue these tokens from an approved
identity provider; the built-in token script refuses to run outside development.

## Configuration and deployment notes

- `DATABASE_URL`: PostgreSQL connection string.
- `JWT_SECRET`: at least 32 bytes; keep in a secret manager in hosted environments.
- `OTP_PEPPER`: separate secret used to hash ride-start OTPs.
- `CORS_ORIGINS`: comma-separated allowed web origins. Mobile clients do not need CORS.
- Database init SQL is a local bootstrap, not a production migration runner.
  Add versioned migration execution and a managed PostgreSQL/PostGIS service
  before a real pilot.
- Keep demo seed accounts and secrets out of deployed environments. Require
  verified RTO status before adding vehicles to an operational queue.
