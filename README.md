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

[Problem Statement](#1-problem-statement) · [Our Solution](#2-our-solution) · [Core Features](#3-core-features) · [Risk Engine](#4-connection-risk-engine--worked-example) · [AWS Architecture](#5-aws-cloud--serverless-architecture) · [DynamoDB Model](#6-amazon-dynamodb-data-model-6-tables) · [Project Structure](#7-organized-repository-structure) · [API Reference](#8-backend-api-reference) · [Team & Roles](#9-team-sukhad-yatra--roles--achievements) · [Quick Start](#10-quick-start-local-development) · [Deployment](#11-aws-cloud-deployment-sam--amplify) · [License](#14-license)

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
- **Rail Sewak AI Assistant (`POST /ai/rail-sewak`)**: Floating bottom-right assistant grounded strictly in Sukhad Yatra workflows and active trip context in **English, Hindi, and Hinglish**.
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

Sukhad Yatra runs on an event-driven, pay-per-request **AWS Serverless** stack declared in [template.yaml](./template.yaml) (`ap-south-1` Mumbai), fronted by **AWS Amplify Hosting** ([https://sukhad-yatra.amplifyapp.com](https://sukhad-yatra.amplifyapp.com)), routed through **Amazon API Gateway** ([https://7u9ckc3pl7.execute-api.ap-south-1.amazonaws.com](https://7u9ckc3pl7.execute-api.ap-south-1.amazonaws.com)), and automated via **GitHub Actions CI/CD** ([deploy-sam.yml](./.github/workflows/deploy-sam.yml)).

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
        SM["Amazon SageMaker Runtime\nInvokeEndpointCommand\n(Delay Prediction, Plan B & AI)"]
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
