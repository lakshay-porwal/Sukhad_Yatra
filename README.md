<div align="center">

# Sukhad Yatra

### **Smarter Journeys. Safer Connections.**

**Built for Winter Hacks — In Collaboration with AWS Builder Center**

*An Event-Driven Serverless Railway Intelligence, Connection-Protection & Backup Recovery Platform for Indian Railways*

[![Built for Winter Hacks](https://img.shields.io/badge/Winter%20Hacks-AWS%20Builder%20Center-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-176B52?style=flat-square)](./LICENSE)
[![Frontend](https://img.shields.io/badge/Frontend-React%2019%20%7C%20TypeScript%20%7C%20Vite%208-1B5698?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![3D Visuals](https://img.shields.io/badge/3D%20Engine-Three.js%20%2B%20React%20Three%20Fiber-14231D?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![AWS Amplify](https://img.shields.io/badge/AWS-Amplify%20Hosting-FF9900?style=flat-square&logo=awsamplify&logoColor=white)](#aws-amplify-frontend-hosting--spa-routing)
[![AWS API Gateway](https://img.shields.io/badge/AWS-API%20Gateway-C62828?style=flat-square&logo=amazonaws&logoColor=white)](./template.yaml)
[![AWS Lambda](https://img.shields.io/badge/AWS-Lambda%20(Node%2020)-D98218?style=flat-square&logo=awslambda&logoColor=white)](./backend/src/lambdas/)
[![Amazon DynamoDB](https://img.shields.io/badge/AWS-DynamoDB%20(6%20Tables)-1B5698?style=flat-square&logo=amazondynamodb&logoColor=white)](./template.yaml)
[![Amazon EventBridge](https://img.shields.io/badge/AWS-EventBridge-C62828?style=flat-square&logo=amazonaws&logoColor=white)](./template.yaml)
[![Amazon SNS](https://img.shields.io/badge/AWS-SNS%20Alerts-6D28D9?style=flat-square&logo=amazonaws&logoColor=white)](./backend/src/lambdas/pollTrains.ts)
[![Amazon SageMaker](https://img.shields.io/badge/AWS-SageMaker-176B52?style=flat-square&logo=amazonaws&logoColor=white)](./backend/src/lambdas/predictDelay.ts)
[![Tests](https://img.shields.io/badge/Vitest-29%2F29%20Passing-16865D?style=flat-square)](./tests)

[Live Deployments](#live-deployments) · [Problem Statement](#1-problem-statement) · [Our Solution](#2-our-solution) · [Core Features](#3-core-features) · [Risk Engine](#4-connection-risk-engine--worked-example) · [AWS Architecture](#5-aws-cloud--serverless-architecture) · [DynamoDB Model](#6-amazon-dynamodb-data-model-6-tables) · [Project Structure](#7-organized-repository-structure) · [API Reference](#8-backend-api-reference) · [Team & Roles](#9-team-sukhad-yatra--roles--achievements) · [Quick Start](#10-quick-start-local-development) · [Deployment](#11-aws-cloud-deployment-sam--amplify) · [License](#14-license)

</div>

---

## Live Deployments

- **Frontend (AWS Amplify):** https://sukhad-yatra.amplifyapp.com
- **Backend API Gateway (`aws-fogmode`, `ap-south-1`):** https://7u9ckc3pl7.execute-api.ap-south-1.amazonaws.com

---

## Executive Summary

**Sukhad Yatra** is a cloud-native, serverless web platform engineered to protect Indian Railways passengers travelling across **multi-train connections**—especially during North Indian winter fog disruptions. Instead of tracking individual trains in isolation, Sukhad Yatra evaluates the complete **Train A → Interchange Station → Train B** transfer window in real time using deterministic risk math, **AWS Serverless microservices**, **automated EventBridge monitoring**, **bilingual Amazon SNS alerts**, **Amazon SageMaker inference**, **3D Three.js station/train visualizations**, and an application-scoped **Rail Sewak** AI travel companion.

---

## 1. Problem Statement

Every winter across Indian Railways corridors, thousands of passengers travel on connecting trains through major interchange hubs such as **New Delhi (`NDLS`)**, **Kanpur Central (`CNB`)**, **Itarsi (`ET`)**, **Patna (`PNBE`)**, and **Jodhpur (`JU`)**—often holding **separate PNRs**.

Existing railway tracking tools fail connecting travellers in four critical ways:

1. **Isolated Single-Train Tracking**: Apps only display each train separately, leaving passengers to manually calculate transfer windows in the middle of stressful delays.
2. **Late Discovery & Missed Recovery**: Passengers routinely discover a broken connection only **after** Train A arrives late—after onward Plan B trains have departed or filled up, and after **IRCTC TDR (Ticket Deposit Receipt)** filing deadlines expire.
3. **Zero Personal Transfer Context**: Static schedules ignore walking pace (elderly travellers, families with kids, heavy luggage, wheelchair assistance), foot-overbridge (`FOB`) crossing distances, and seasonal winter fog cushions.
4. **False Confidence from Stale Telemetry**: Many tools display outdated delay timestamps as live status without warning passengers when railway data feeds have gone silent.

---

## 2. Our Solution

**Sukhad Yatra** transforms fragmented train tracking into proactive **End-to-End Connection Protection**:

- **Unified Two-Leg Risk Intelligence**: Evaluates `Train A Expected Arrival + Personal Transfer & Fog Buffers` directly against `Train B Expected Departure` to classify every trip into four transparent states: **`SAFE`**, **`RISKY`**, **`MISSED`**, or **`UNCERTAIN`**.
- **Proactive Background Monitoring**: Uses **Amazon EventBridge** scheduled polling + **Amazon SNS** bilingual notifications (`English + Hindi`) so risk alerts arrive *before* the passenger reaches the interchange junction—even when mobile data is patchy.
- **Instant Actionable Recovery**: Automatically unlocks ranked onward **Plan B trains**, multi-modal road/metro/cab **Escape Plans**, and a live **3-hour IRCTC TDR countdown assistant**.
- **Honest Data Freshness**: Never fabricates live timings—telemetry older than **15 minutes** or unavailable API feeds explicitly transition to **`UNCERTAIN`** with visible age timestamps.
- **Effortless Planning & 3D Clarity**: Combines optional **PNR Auto-Fill**, **Smart City Route Finder (Cheapest vs. Fastest)**, **Find Trains**, **3D Coach & Platform Guide**, **Privacy-Safe Family Pickup Links (`/share/:token`)**, and **Rail Sewak AI**.

| Existing Railway Apps | Sukhad Yatra Advantage |
| :--- | :--- |
| Track one train independently | Monitors **Train A + Interchange Walk + Train B** as one unified connection |
| Reactive delay display after arrival | Proactive **Decision Cutoff** alert before arrival + automatic **Plan B** ranking |
| Generic walking assumptions | Tailored **6 Transfer Profiles** (Luggage, Elderly/Kids, Wheelchair, Fast/Normal, Custom) |
| Masks missing or outdated feeds | Explicit **`UNCERTAIN`** state with live data-age badge (`> 15m` staleness guard) |
| Text-only station tables | Interactive **3D Startup Express**, **3D Train Twin** & **3D Coach/Platform Navigator** |

---

## 3. Core Features

### Flexible Three-Way Journey Planning (`/add-connection`, `/trains`)
- **PNR Auto-Fill (Optional)**: Enter 1 or 2 ten-digit PNRs (`POST /pnr`) to populate train numbers, interchange stations, schedules, and platforms directly into the editable planner form.
- **AI Smart Route Finder (`POST /ai/find-trips`)**: Enter any origin and destination city (e.g., *Agra Cantt → Chandigarh*) to receive both the **Cheapest Option** and **Fastest Option**, and load either into the form in one click.
- **Find Trains (`/trains`)**: IRCTC-style direct station-to-station train search (`GET /trains/between/:from/:to`) backed by a **24-hour Amazon DynamoDB timetable cache**.

### Live Connection Check & Visual Orientation (`/protection`, `/my-journey`, `/coach-3d`)
- **My Journeys Dashboard (`/my-journey`)**: Filter trips (`All`, `Upcoming`, `Past`, `Cancelled`), inspect summary metrics, and launch trip-specific **Plan B** or **Escape Plan** directly from each journey card.
- **3D Experience (`StartupSplash`, `TrainTwin3D`, `/coach-3d`)**: Cinematic Three.js Indian Railways express train startup sequence (respecting `prefers-reduced-motion`), live 3D Train Twin connection monitor, and interactive 3D Station/Coach boarding guide.

### Recovery, AI Companion & Accessibility (`/plan-b`, `/escape-plan`, `/refund`, `/pickup`)
- **Plan B Next Trains (`/plan-b`)**: Ranks non-cancelled onward trains departing after `Train A Predicted Arrival + Transfer Time`, paired with plain-language English & Hindi explanations.
- **Escape Plan (`/escape-plan`)**: Multi-modal cab, state bus, and metro fallback options with estimated INR fares (OpenRouteService distances + DynamoDB `FareRules`).
- **IRCTC TDR Refund Assistant (`/refund`)**: Step-by-step single-PNR vs. separate-ticket claim guidance with an interactive **3-hour surrender timer**.
- **Rail Sewak AI Assistant (`POST /ai/rail-sewak`)**: Floating bottom-right assistant powered by **Amazon SageMaker**, grounded strictly in Sukhad Yatra workflows and active trip context in **English, Hindi, and Hinglish**.
- **Privacy-Safe Family Pickup (`/pickup`, `/share/:token`)**: Shareable read-only ETA tracker for family at the station—strictly strips email and PNR PII.
- **Safety & Localization Suite**: **Platform Watch (`/platform-watch`)**, **Live Alerts (`/alerts`)**, **Night Safety (`/night-safety`)**, **Winter Buffer (`/winter-buffer`)**, **Delay History (`/delay-history`)**, **Fog Replay Simulator (`/fog-replay`)**, and **10 Indian Languages (`/settings`)**.

---

## 4. Connection Risk Engine & Worked Example

Deterministic risk calculations execute identically in both [connectionEngine.ts](./src/utils/connectionEngine.ts) and [connectionLogic.ts](./backend/src/shared/connectionLogic.ts):

$$\text{Total Transfer Time} = \text{Walk Pace} + \text{Platform Walk} + \text{Footbridge} + \text{Winter Fog Buffer} + \text{Safety Margin}$$

$$\text{Available Slack} = \text{Train B Expected Departure} - \left(\text{Train A Expected Arrival} + \text{Total Transfer Time}\right)$$

| Status | Visual Indicator | Trigger Rule | Passenger Action |
| :--- | :--- | :--- | :--- |
| **SAFE** | `#16865D` Forest Green | `Available Slack >= 20m` (fresh feed `<= 15m`) | Proceed normally to the connecting platform |
| **RISKY** | `#D98218` Amber | `0m <= Available Slack < 20m` (fresh feed `<= 15m`) | Watch Decision Deadline & preview Plan B options |
| **MISSED** | `#C62828` Crimson | `Available Slack < 0m` or Train B cancelled | Switch to ranked Plan B train, Escape Plan, or TDR claim |
| **UNCERTAIN** | `#1B5698` Sapphire | Missing timing, offline API, or update `> 15m` old | Never guesses — verify station boards directly |

### Worked Example: Agra Cantt (`AGC`) → Chandigarh (`CDG`) via New Delhi (`NDLS`)
- **Train A (`12002` Bhopal Shatabdi)**: Scheduled `NDLS` arrival `07:30`
- **Train B (`12011` Kalka Shatabdi)**: Scheduled `NDLS` departure `08:25`
- **Required Transfer Time**: `15m` (`Normal Walk`) → **Latest Safe Arrival Cutoff**: `08:10`

| Scenario | Train A Delay | Predicted Arrival | Slack Left | Risk State | Automated System Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **On Time** | `+0m` | `07:30` | `+40m` | **SAFE** | Confirms green status & platform walk guide |
| **Moderate Delay** | `+30m` | `08:00` | `+10m` | **RISKY** | Publishes EN/HI alert with `08:10` cutoff & readies Plan B |
| **Heavy Fog Delay** | `+55m` | `08:25` | `-15m` | **MISSED** | Surfaces ranked Plan B trains, cab/bus Escape options & 3h TDR timer |
| **Feed Silence** | *No update for 22m* | *Last known* | `UNCERTAIN` | **UNCERTAIN** | Flags `22m ago (stale)` transparently instead of false safety |

---

## 5. AWS Cloud & Serverless Architecture

Sukhad Yatra runs on an event-driven, pay-per-request **AWS Serverless** stack declared in [template.yaml](./template.yaml) (`ap-south-1` Mumbai), fronted by **AWS Amplify Hosting** and automated via **GitHub Actions CI/CD** ([deploy-sam.yml](./.github/workflows/deploy-sam.yml)).

```mermaid
flowchart TB
    subgraph Client["Frontend Delivery (AWS Amplify Hosting)"]
        AMP["AWS Amplify SPA\nReact 19 · Vite 8 · Tailwind v4 · Three.js\n(200 Rewrite SPA Routing)"]
    end

    subgraph Ingress["AWS API Layer"]
        APIGW["Amazon API Gateway (HTTP API)\nFogModeApi · CORS Enabled · $default Stage"]
    end

    subgraph Compute["AWS Lambda Microservices (13 SAM Functions · Node.js 20.x · esbuild)"]
        direction LR
        L_CORE["Trips & Sharing\ncreateTrip · getStatus\ntripManagement · shareView"]
        L_TRAIN["Trains & PNR\nsearchTrains · getTrainInfo\npnrLookup · simulate"]
        L_ML["Recovery & Forecast\nplanB · escapePlan\npredictDelay"]
        L_AI["AI Assistant & Search\nrailSewak · tripFinder"]
        L_POLL["Background Poller\npollTrains"]
    end

    subgraph Async["AWS Scheduling & Messaging"]
        EB["Amazon EventBridge\nPollSchedule (rate: 5 minutes)"]
        SNS["Amazon SNS Topic\nFogMode-Alerts (Email + App)"]
    end

    subgraph Storage["AWS Persistence & Machine Learning"]
        DDB[("Amazon DynamoDB (6 Tables)\nPAY_PER_REQUEST · TTL Enabled")]
        SM["Amazon SageMaker Runtime\nInvokeEndpointCommand\n(Delay Prediction, Plan B & Rail Sewak AI)"]
    end

    subgraph External["External Railway & Road APIs"]
        RR["RailRadar API v1\n(Multi-Key Rotation + Caching)"]
        ORS["OpenRouteService API\n(Road Distances)"]
    end

    AMP -->|HTTPS JSON| APIGW
    APIGW --> L_CORE & L_TRAIN & L_ML & L_AI
    EB -->|Scheduled Trigger| L_POLL

    L_CORE & L_TRAIN & L_ML & L_POLL <--> DDB
    L_CORE -->|sns:Subscribe| SNS
    L_POLL -->|sns:Publish EN/HI| SNS
    L_ML & L_AI -->|sagemaker:InvokeEndpoint| SM

    L_TRAIN & L_ML & L_POLL & L_AI --> RR
    L_ML --> ORS
```

### Complete AWS Services Deep Dive (8 AWS Tools)

| # | AWS Service | SAM Resource / Config | Architectural Purpose & Implementation Details | Source Files |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **AWS Amplify Hosting** | Static SPA Hosting (`dist/`) | Hosts the React + Vite frontend over CloudFront CDN with custom domain/SSL and `200 (Rewrite)` SPA rules so deep links (`/settings`, `/protection`, `/share/:token`) resolve seamlessly | [src/App.tsx](./src/App.tsx) |
| **2** | **Amazon API Gateway** | `FogModeApi` (`AWS::Serverless::HttpApi`) | Low-latency HTTP API gateway with CORS (`GET`, `POST`, `OPTIONS`) routing client traffic to serverless Lambda functions | [template.yaml](./template.yaml#L47-L60) |
| **3** | **AWS Lambda** | `13` SAM Functions (`14` handler modules + `httpHelpers.ts`, Node.js `20.x`, `256 MB`, `15s` timeout) | Stateless microservice execution for trips, risk evaluation, 24h cached train search, PNR lookup, Plan B ranking, Escape Plan, sharing, simulation, polling & AI | [backend/src/lambdas/](./backend/src/lambdas/) |
| **4** | **Amazon DynamoDB** | `6` `PAY_PER_REQUEST` Tables (`Trips`, `TrainStatus`, `Timetable`, `AlertLog`, `DelayHistory`, `FareRules`) | Single-digit millisecond persistence with automatic **TTL** expiration, `3m` live telemetry caching, and `24h` timetable caching to protect external API quotas | [dynamoClient.ts](./backend/src/shared/dynamoClient.ts) |
| **5** | **Amazon EventBridge** | `PollSchedule` (`Schedule: rate(5 minutes)`) | Periodically triggers `PollTrainsFunction` to evaluate active unmuted trips continuously—even when passenger devices go offline | [template.yaml](./template.yaml#L333-L339), [pollTrains.ts](./backend/src/lambdas/pollTrains.ts) |
| **6** | **Amazon SNS** | `FogModeAlertsTopic` (`FogMode-Alerts`) | Subscribes opt-in passenger emails (`sns:Subscribe`) in `createTrip.ts` and publishes bilingual English + Hindi alerts (`sns:Publish`) on connection risk transitions | [createTrip.ts](./backend/src/lambdas/createTrip.ts), [pollTrains.ts](./backend/src/lambdas/pollTrains.ts) |
| **7** | **Amazon SageMaker** | `SageMakerRuntimeClient` + `InvokeEndpointCommand` (`@aws-sdk/client-sagemaker-runtime`) | Invokes configured SageMaker endpoint (`SAGEMAKER_ENDPOINT_NAME`) with IAM `sagemaker:InvokeEndpoint` permission for winter fog delay prediction (`predictDelay.ts`), Plan B summaries (`planB.ts`), and Rail Sewak AI assistance | [predictDelay.ts](./backend/src/lambdas/predictDelay.ts), [planB.ts](./backend/src/lambdas/planB.ts) |
| **8** | **AWS SAM & IAM** | `template.yaml` (`AWS::Serverless-2016-10-31`) | Infrastructure-as-Code provisioning all DynamoDB CRUD/Read policies, SNS subscribe/publish permissions, SageMaker invoke policies, and API triggers via CloudFormation | [template.yaml](./template.yaml), [deploy-sam.yml](./.github/workflows/deploy-sam.yml) |

> **Local AWS Simulation Parity**: [server.ts](./backend/src/server.ts) mirrors all API Gateway HTTP routes on Express `:4000`, runs a background EventBridge-equivalent polling interval (`POLL_INTERVAL_MS`), connects to **Amazon DynamoDB Local** (`amazon/dynamodb-local:latest` on `:8000`), and falls back automatically to an in-memory store when offline.

---

## 6. Amazon DynamoDB Data Model (6 Tables)

All tables use `PAY_PER_REQUEST` capacity and are automatically verified/created locally via `ensureLocalTables()` in [dynamoClient.ts](./backend/src/shared/dynamoClient.ts):

| Table Name | SAM Resource | Partition Key (`HASH`) | Sort Key (`RANGE`) | TTL Attribute | Role & Caching Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `FogMode-Trips` | `TripsTable` | `trip_id` (`S`) | — | — | Protected journeys, Train A/B timings, walk buffers, `ticket_type`, `share_token`, alert mute state & `simulation_scenario` |
| `FogMode-TrainStatus` | `TrainStatusTable` | `train_date` (`S`) | — | `ttl` *(Enabled)* | **3-minute** live running-status cache (`RAILRADAR_LIVE` → `DYNAMODB_CACHE`) cutting redundant API calls |
| `FogMode-Timetable` | `TimetableTable` | `station_dest` (`S`) | — | — | **24-hour** station-to-station timetable cache backing `/trains/between/:from/:to` and Plan B |
| `FogMode-AlertLog` | `AlertLogTable` | `trip_id` (`S`) | `timestamp` (`S`) | `ttl` *(Enabled · 7d)* | Stores bilingual alert history (`message` + `message_hi`), delivery channel (`SNS_EMAIL` / `IN_APP`), and read state |
| `FogMode-DelayHistory` | `DelayHistoryTable` | `train_no` (`S`) | `date_stn` (`S`) | — | Historical arrival delays tagged with `WINTER_FOG` vs `NORMAL` weather flags for Amazon SageMaker `predictDelay` |
| `FogMode-FareRules` | `FareRulesTable` | `city_mode` (`S`) | — | — | Reference bus, metro, and cab fare calculation rules used by `escapePlan.ts` |

---

## 7. Organized Repository Structure

```text
Sukhad_Yatra/
├── .github/workflows/
│   └── deploy-sam.yml             # CI/CD pipeline: esbuild Lambda bundling -> AWS SAM deploy
├── backend/src/
│   ├── lambdas/
│   │   ├── createTrip.ts          # Save trip to DynamoDB & subscribe email to Amazon SNS
│   │   ├── tripManagement.ts      # Station search, patch/delete trip, alerts & demo seed
│   │   ├── getStatus.ts           # Fetch cached/live status + evaluate connection slack
│   │   ├── getTrainInfo.ts        # Single train timetable & halts lookup
│   │   ├── searchTrains.ts        # Direct station-to-station search + 24h DynamoDB cache
│   │   ├── planB.ts               # Rank onward trains + Amazon SageMaker / EN-HI guidance
│   │   ├── escapePlan.ts          # Cab, bus & metro recovery options + OpenRouteService
│   │   ├── pnrLookup.ts           # Privacy-safe PNR lookup (strips names; honest fallback)
│   │   ├── predictDelay.ts        # Amazon SageMaker + DelayHistory winter fog forecasting
│   │   ├── shareView.ts           # Read-only sanitized Family Pickup link endpoint
│   │   ├── pollTrains.ts          # EventBridge scheduled poller + Amazon SNS publisher
│   │   ├── simulate.ts            # Fog delay scenario injector persisted in DynamoDB
│   │   ├── railSewak.ts           # Application-scoped passenger AI assistant (Amazon SageMaker)
│   │   ├── tripFinder.ts          # City-based Cheapest & Fastest trip finder
│   │   └── httpHelpers.ts         # Shared API Gateway event parser & JSON response helper
│   ├── shared/
│   │   ├── dynamoClient.ts        # AWS SDK v3 DynamoDB client + local in-memory fallback
│   │   ├── railRadarAdapter.ts    # Multi-key RailRadar v1 adapter + 3-min TrainStatus cache
│   │   └── connectionLogic.ts     # Authoritative shared backend connection evaluation math
│   └── server.ts                  # Local Express API Gateway (:4000) + EventBridge interval
├── src/
│   ├── components/
│   │   ├── home/                  # HeroSection.tsx, SmartToolsGrid.tsx
│   │   ├── planner/               # PnrAutofillPanel.tsx, LocationTripFinderPanel.tsx
│   │   ├── protection/            # ConnectionSummaryMetrics, ConnectionTimeline, DelayTestControls
│   │   ├── Layout/AppShell.tsx    # Top bar, branded Team Sukhad Yatra footer & mobile nav
│   │   ├── ui/                    # Reusable Button, Card, Badge, Modal, Input, Dropdown, Tooltip, Skeleton
│   │   ├── StartupSplash.tsx      # 3D Three.js sunrise express train opening scene
│   │   ├── RailSewakWidget.tsx    # Floating passenger AI chat widget
│   │   ├── TrainTwin3D.tsx        # Real-time 3D/2D connection risk monitor
│   │   └── TrainCoach3DViewer.tsx # Interactive 3D coach & platform orientation viewer
│   ├── pages/                     # 20 screens (Home, AddConnection, FindTrains, MyJourney,
│   │                              # ConnectionProtection, PlanB, EscapePlan, PnrAssistant, RefundAssistant,
│   │                              # PickupMode, PlatformWatch, NightSafety, WinterBuffer, DelayHistory, etc.)
│   ├── services/                  # fogApiClient.ts, railSewakService.ts, alertService.ts, pickupApiService.ts
│   ├── store/                     # useFogModeStore.ts (Zustand persistence + API sync)
│   ├── i18n/                      # 10 Indian languages (translations.ts)
│   └── utils/                     # connectionEngine.ts (deterministic client risk math)
├── database/                      # Relational SQL schema & seed data reference
├── deployment/                    # Docker Compose, frontend Dockerfile & Nginx SPA routing
├── docs/                          # API.md, architecture.md, DEPLOY.md, STATUS.md
├── tests/                         # 4 Vitest suites (29/29 passing unit tests)
├── template.yaml                  # AWS SAM template (API Gateway, 13 Lambdas, 6 DDB, SNS, EventBridge)
├── docker-compose.yml             # Local Amazon DynamoDB Docker container (:8000)
├── LICENSE                        # MIT License (Copyright 2026 Team Sukhad Yatra)
└── package.json                   # Unified frontend, backend & test scripts
```

    subgraph External["External Railway & Road APIs"]
        RR["RailRadar API v1\n(Multi-Key Rotation + Caching)"]
        ORS["OpenRouteService API\n(Road Distances)"]
    end

## 8. Backend API Reference

| Group | Method & Route | Handler | AWS & External Services Used | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **System** | `GET /health` | `server.ts` | DynamoDB check | Service status, `railradarConfigured`, `aiConfigured`, DynamoDB mode |
| **System** | `GET /stations?q=` | `tripManagement.ts` | Station directory | Indian Railways station name & code autocomplete |
| **Trains** | `GET /trains/between/:from/:to` | `searchTrains.ts` | **DynamoDB (`Timetable`)** + RailRadar | Direct train search with 24-hour timetable caching |
| **Trains** | `GET /trains/:trainNumber` | `getTrainInfo.ts` | RailRadar API | Full train timetable, platforms, and intermediate stops |
| **Trains** | `POST /pnr` | `pnrLookup.ts` | RailRadar API | Privacy-safe PNR auto-fill & ticket relationship check |
| **Trips** | `POST /trips` | `createTrip.ts` | **DynamoDB (`Trips`)** + **Amazon SNS** | Create protected journey, `share_token`, and opt-in email subscription |
| **Trips** | `GET /trips/:id/status` | `getStatus.ts` | **DynamoDB (`Trips`, `TrainStatus`)** + RailRadar | Authoritative risk status, slack, decision cutoff & data age |
| **Trips** | `PATCH /trips/:id` · `DELETE` | `tripManagement.ts` | **DynamoDB (`Trips`)** | Update buffers, walk profile, alert muting, or delete journey |
| **Recovery** | `GET /trips/:id/planb` | `planB.ts` | **DynamoDB** + RailRadar + **Amazon SageMaker** | Ranked backup trains + bilingual EN/HI plain-language advice |
| **Recovery** | `GET /trips/:id/escape` | `escapePlan.ts` | **DynamoDB (`Trips`, `FareRules`)** + OpenRouteService | Cab, state bus & metro fallback routes with INR fares |
| **Forecast** | `GET /trips/:id/predict` | `predictDelay.ts` | **DynamoDB (`DelayHistory`)** + **Amazon SageMaker** | Seasonal winter fog delay forecast |
| **AI** | `POST /ai/rail-sewak` | `railSewak.ts` | **Amazon SageMaker** *(server-side)* | Application-scoped passenger chat assistant |
| **AI** | `POST /ai/find-trips` | `tripFinder.ts` | **Amazon SageMaker** + RailRadar hints | City-to-city Cheapest & Fastest two-leg trip discovery |
| **Share** | `GET /share/:token` | `shareView.ts` | **DynamoDB (`Trips`, `TrainStatus`)** | Sanitized Family Pickup read-only arrival view |
| **Alerts** | `GET /alerts` · `POST /alerts/:id/read` | `tripManagement.ts` | **DynamoDB (`AlertLog`)** | Retrieve bilingual alert log & mark alerts read |
| **Ops / Demo** | `POST /admin/simulate` · `/admin/poll` | `simulate.ts` / `pollTrains.ts` | **DynamoDB** + **EventBridge / SNS** | Run scripted fog scenarios or manual poll cycle |

---

## 9. Team Sukhad Yatra — Roles & Achievements

| Team Member | Role in Sukhad Yatra | Achievements & Credentials | Key Hackathon Contributions | Profiles |
| :--- | :--- | :--- | :--- | :--- |
| **Lakshay Porwal** *(Team Leader)* | **System Architecture, Full-Stack Lead & Risk Engine Integration** | **CS Departmental Rank Holder** · **AIR 128 Nationwide** *(Naukri Campus Competition)* · **Hackathon Finalist** · **Full-Stack & Blockchain Developer** | Coordinated overall product execution across the team; defined system architecture and core product features; engineered the connection-risk engine, backend/frontend integration, UI workflows, cloud deployment, debugging & end-to-end testing | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lakshay-porwal) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/lakshay-porwal) |
| **Hardik Mathur** | **Backend Engineering & AWS Cloud Infrastructure** | **Hackathon Winner** · **Finalist in 10+ Hackathons** · **Open-Source Contributor** · **CSE Departmental Rank Holder** | Led backend microservices and AWS integration across serverless Lambda components, API Gateway connectivity, Amazon DynamoDB modeling, EventBridge/SNS pipelines, and resilient frontend–backend service communication | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hardik-mathur-5a80a82ba) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/HardikMathur11) |
| **Siddharth Raut** | **Frontend Engineering, UI/UX Design & Domain Research** | **Hackathon Winner** · **Hackathon Finalist** · **Web Designer, QA Tester & Cybersecurity Enthusiast** | Built responsive frontend UI components and passenger user experience flows while conducting deep research on Indian Railways connection challenges, transfer edge cases, and supporting web technologies | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddharth-raut-177771286) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/rautsiddharth82-crypto) |
| **Abhyuday Jain** | **Technical Documentation, QA Validation & Security** | **Hackathon Winner** · **Hackathon Finalist** · **Tech Researcher, QA Tester & Cybersecurity Enthusiast** | Authored architecture and implementation documentation; drove thorough application testing, edge-case bug discovery, security checks, and end-to-end user experience validation | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhyuday-jain/) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Avalanche2825) |

---

## 10. Quick Start (Local Development)

### Prerequisites
- **Node.js 20+** and **npm**
- **Docker** *(optional — if Amazon DynamoDB Local on `:8000` is not running, the backend automatically uses its built-in in-memory fallback)*

### 1. Install Dependencies
```powershell
npm install --legacy-peer-deps
```

### 2. Configure Environment (`.env`)
Copy [.env.example](./.env.example) to `.env` (`.env*` files are gitignored via [.gitignore](./.gitignore)):

| Variable | Side | Purpose |
| :--- | :--- | :--- |
| `PORT` | Backend | Express API Gateway port (`4000`) |
| `VITE_API_BASE_URL` | Frontend | Backend base URL (`http://localhost:4000` locally or AWS API Gateway `ApiUrl`) |
| `DATA_ADAPTER_MODE` | Backend | `HYBRID` (live RailRadar + 3m DynamoDB cache + safe fallback), `LIVE`, or `SIMULATED` |
| `RAILRADAR_API_KEY` | Backend | Primary RailRadar v1 key *(supports comma-separated `RAILRADAR_API_KEYS` fallback rotation)* |
| `ORS_API_KEY` | Backend | Optional OpenRouteService key for live cab distance calculation |
| `DYNAMODB_ENDPOINT` | Backend | `http://localhost:8000` for Docker DynamoDB Local *(unset in AWS Lambda)* |
| `AWS_REGION` | Backend | AWS region (`ap-south-1`) |
| `ALERTS_TOPIC_ARN` | Backend | Amazon SNS Topic ARN for bilingual email notifications |
| `SAGEMAKER_ENDPOINT_NAME` | Backend | Amazon SageMaker Runtime endpoint name for delay prediction, Plan B summaries & Rail Sewak AI |

### 3. Run Locally
```powershell
# Terminal 1 (optional): Start Amazon DynamoDB Local on :8000
docker compose up -d

# Terminal 2: Start local API Gateway (:4000) + EventBridge-style polling interval
npm run dev:api

# Terminal 3: Start React 19 + Vite Frontend (:3000)
npm run dev
```
Open **http://localhost:3000** in your browser.

---

## 11. AWS Cloud Deployment (SAM & Amplify)

### Backend Serverless Deployment (AWS SAM CLI)
```powershell
# 1. Bundle all AWS Lambda handlers with esbuild
npm run build:backend

# 2. Validate & build AWS SAM CloudFormation artifacts
sam validate --region ap-south-1
sam build

# 3. Deploy API Gateway, 13 Lambdas, 6 DynamoDB tables, SNS Topic & EventBridge Schedule
sam deploy --guided --region ap-south-1 --capabilities CAPABILITY_IAM
```
Provide `RailRadarApiKey`, `RailRadarApiKeys`, and optional `SageMakerEndpointName` when prompted, and note the output `ApiUrl` (`https://7u9ckc3pl7.execute-api.ap-south-1.amazonaws.com`). Or trigger automated CI/CD deployment via GitHub Actions in [.github/workflows/deploy-sam.yml](./.github/workflows/deploy-sam.yml).

### AWS Amplify Frontend Hosting & SPA Routing
1. Connect the repository to **AWS Amplify Hosting** (`npm run build` → artifact folder `dist`).
2. Add environment variable `VITE_API_BASE_URL` pointing to the deployed API Gateway `ApiUrl`.
3. Configure **SPA Client-Side Routing** so refreshing any deep route (`/settings`, `/protection`, `/my-journey`, `/share/:token`) works without `404 Not Found`:
   - In **AWS Amplify Console → Settings → Rewrites and redirects** *(or Command palette `Ctrl+K` → `Rewrites and redirects`)*, add:
     - **Source address:** `</^[^.]+$|\.(?!(css|gif|ico|jpg|js|png|txt|svg|woff|woff2|ttf|map|json|webp)$)([^.]+$)+/>`
     - **Target address:** `/index.html`
     - **Type:** `200 (Rewrite)`

### Containerized Docker & Nginx Option
See [deployment/README.md](./deployment/README.md), [deployment/docker/docker-compose.yml](./deployment/docker/docker-compose.yml), and [deployment/nginx/default.conf](./deployment/nginx/default.conf) (`try_files $uri $uri/ /index.html;` pre-configured).

---

## 12. Verification & Automated Test Suite

```powershell
npm run lint          # TypeScript compiler type-check (tsc --noEmit)
npm test              # Vitest unit suites (4 files, 29 tests)
npm run build         # Production Vite bundle -> dist/
npm run build:backend # Bundle Lambda handlers -> backend/dist/lambdas/
```

| Test Suite | Tests | Scope Verified |
| :--- | :---: | :--- |
| [connectionEngine.test.ts](./tests/connectionEngine.test.ts) | `15` | `SAFE` / `RISKY` / `MISSED` / `UNCERTAIN`, 15m staleness guard, midnight wraparound, winter cushions & cancellations |
| [smartAlertsAndPlanB.test.ts](./tests/smartAlertsAndPlanB.test.ts) | `6` | Alert de-duplication, severity escalation, cooldown intervals & Plan B ranking |
| [pickupWinterAndReplay.test.ts](./tests/pickupWinterAndReplay.test.ts) | `6` | Sanitized Family Pickup payloads, seasonal winter buffers & scripted fog replay transitions |
| [railSewakContext.test.ts](./tests/railSewakContext.test.ts) | `2` | Context builder accuracy & strict application-scoped prompt boundaries |

---

## 13. Security, Privacy & Reliability Guarantees

- **Zero Fabricated Telemetry**: Missing or `> 15 minute` old railway feeds always surface as `UNCERTAIN` with explicit data timestamps.
- **No Personal PII Stored**: Passenger names and phone numbers are never stored; `/share/:token` Family Pickup responses strip `email` and `pnr`.
- **Server-Side Secret Hygiene**: All external API and Amazon SageMaker endpoint credentials stay strictly server-side in backend environment variables (`.env*` excluded via [.gitignore](./.gitignore), zero `VITE_` secret exposure).

---

## 14. License

This project is open-source under the **MIT License** — see [LICENSE](./LICENSE) for complete terms.

---

<div align="center">

**Built with ❤️ by Team Sukhad Yatra**

*Smarter Journeys. Safer Connections · Winter Hacks × AWS Builder Center*

</div>
