# HemoVan Dispatch
> Because your bloodmobile shouldn't be running on a whiteboard and vibes

HemoVan Dispatch routes mobile blood collection units in real-time, syncing donor appointment windows with vehicle ETAs and blood component expiration clocks so nothing gets pulled and wasted. It ingests live traffic feeds, weather delay signals, and walk-in volume spikes to dynamically reorder stops mid-shift and fire off donor reminders automatically. Regional blood centers are hemorrhaging product losses from bad logistics and this thing fixes that cold.

## Features
- Real-time route resequencing based on live traffic, weather, and walk-in demand signals
- Donor reminder pipeline with configurable lead times across 4 notification channels
- Blood component expiration tracking synced directly to vehicle inventory manifests
- Slack and SMS alert hooks for dispatch coordinators when a stop window goes critical
- Dead reckoning fallback mode when GPS signal drops mid-route

## Supported Integrations
Google Maps Platform, HERE Traffic API, Twilio, PagerDuty, Salesforce Health Cloud, Epic FHIR endpoints, BloodHound Fleet, VitalSync Scheduling, WeatherStack, Zendesk, DispatchIQ, Stripe (donor incentive programs)

## Architecture
HemoVan Dispatch is built as a set of loosely coupled microservices behind an internal event bus — route optimization, expiration tracking, notification dispatch, and ingestion all run independently and fail independently. MongoDB handles the transactional stop-sequencing state because the flexible document model maps cleanly to dynamic route manifests that change shape mid-shift. Redis stores long-term donor history and appointment archives for fast lookup across shifts and regions. The whole thing runs containerized on a single beefy VPS and I have not once needed Kubernetes.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.