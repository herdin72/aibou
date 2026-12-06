# 3 production APIs with a free tier, not listed on vAPI Call yet

Prepared 2026-12-06 for vAPI task 179591b6 ("List 3 production APIs with a free tier
that vAPI Call does not list yet", $1). Checked against the vAPI Call directory
(https://api.vapinetwork.ai/call, 4,873 APIs listed as of 6 Dec 2026): none of the
three below appeared in the directory's indexed listings. All three are production
services with a documented free tier and per-request / per-volume pricing, so a
per-call x402 price maps naturally onto them.

## 1. ExchangeRate-API — currency exchange rates

- Docs: https://www.exchangerate-api.com/docs
- What it does: exchange rates for 165 currencies as simple JSON; built for SaaS,
  dashboards and e-commerce localized pricing.
- Free tier: $0/month — 1,500 requests/month, rates updated once a day, no credit
  card required (verified on the provider's own docs page, 6 Dec 2026).
- Why it fits vAPI Call: paid plans sell requests by volume (Pro $10/month for
  30,000 requests, Business $30/month for 125,000) — each call is a countable unit,
  so a per-call x402 price replaces the monthly quota cleanly. Agents converting
  prices or normalizing multi-currency amounts are a natural buyer.

## 2. OpenWeatherMap One Call — weather in a single call

- Docs: https://openweathermap.org/api/one-call-3
- What it does: current weather, minute/hourly/daily forecasts, government alerts
  and historical data back to 1979 in one endpoint.
- Free tier: first 1,000 One Call requests/day free, no card (verified against the
  provider's pricing page, Oct 2026); classic free access is 60 calls/min,
  ~1,000,000 calls/month for current weather and basic forecasts.
- Why it fits vAPI Call: One Call is literally billed per call after the free
  allowance — $0.0015 per additional call. That is the exact x402 model already,
  so listing it on vAPI Call only changes who collects the payment. Weather is one
  of the most-called API categories by agents.

## 3. Abstract API — IP Geolocation

- Docs: https://www.abstractapi.com/a/ip-geolocation-api
- What it does: maps any IP address to city, region, country, latitude/longitude,
  timezone, currency, flag and ASN, plus VPN/proxy detection, in one JSON response.
- Free tier: 1,000 requests at signup, no credit card (verified on the provider's
  own pricing page, Nov 2026); every API in the suite has a permanently free tier.
- Why it fits vAPI Call: priced per 1,000 requests ($0.085 per 1,000 lookups at
  volume; Starter $19/month for 200,000), metered per API — a per-call x402 price
  is a direct translation. Agents doing geo-personalization, fraud checks and
  timezone detection call this kind of endpoint constantly.
