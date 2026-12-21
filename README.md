# Vector Remote Connect

> An Angular web portal for Siemens that lets rail operators monitor a fleet of locomotives in real time and start or stop them remotely, from one screen.

**Stack:** Angular (standalone components) · NgRx · WebSocket · REST APIs · Facade pattern · OpenStreetMap / Google Maps

![Vehicles page](image.png)

An interactive version of this case study, with the architecture diagram and annotated screens, is in [`index.html`](index.html). Download the repo and open the file in a browser.

---

## Problem

Running a locomotive fleet meant switching between separate tools for:

- Vehicle status monitoring
- Diagnostics
- Crew communication
- Notes and operational information
- Remote command execution
- Location and vehicle configuration

This led to constant context switching, slower operational decisions, limited real-time visibility and inconsistent user experiences.

**Goal:** one unified, real-time platform that speeds up operational decisions, on a frontend that stays scalable and maintainable.

---

## Modules

### Home
- List of vehicles alongside a map
- Configurable map provider: OpenStreetMap or Google Maps
- Online, offline and alert states visible across the fleet

### Vehicles
- Searchable, filterable vehicle list (master–detail layout)
- Detail tabs: **Status**, **Consumables**, **Location**, **Vehicle configuration**
- Notes and crew messages
- **Remote start** and **remote stop**

### Authentication and user management
- Secure login and session initialisation
- Role-aware access
- Central profile and settings state (an Administration area sits in the sidebar)

---

## Screens

### Vehicle list

![Vehicles list](image.png)

| Element | Meaning |
|---|---|
| Vehicle number | European Vehicle Numbers such as `91 80 6 192 114-7`. `91` marks an electric locomotive and `80` is Germany. The 192/193 series are Siemens Vectron locomotives. |
| Status badge | Green tick = OK and online · red `!` = alert needing attention · grey cross = offline |
| Row icons | Quick indicators of the locomotive's condition, such as engine, battery and pantograph |
| Search / Refresh / entry count | Filtering runs through NgRx selectors. Refresh dispatches a reload action as a fallback; live changes arrive over WebSocket. |
| Empty state | "No vehicle selected" guides the operator until a row is clicked |

### Remote start dialog

![Remote start dialog](image1.jpeg)

Before a command reaches a real train, the dialog shows the locomotive's last known context:

| Field | Example | Why it matters |
|---|---|---|
| Current mode | In Operation | The state the command starts from |
| Last data update | 2025-12-05 11:40 UTC | Warns the operator about stale data |
| Last active grid | DE; AC 15kV, 16⅔Hz | The German railway power supply it last ran on |
| Last pantograph | 1950mm, position 1 | Which current collector was last raised |
| Last start traction | Electric | How it was started last time |

The operator must choose a **traction type** (electric or diesel) before pressing Start. The Notes panel uses a reactive form with a required note type and a 500-character limit.

---

## Remote start / stop flow

1. **Select vehicle**: click a locomotive; its detail view opens.
2. **Open dialog**: press Remote start; the dialog shows the last known context.
3. **Choose traction**: pick electric or diesel and any other required details.
4. **Send command**: Start dispatches an action; an effect calls the REST API.
5. **Live progress**: WebSocket events update each step of the command in the store.
6. **Result**: success or failure is shown; unexpected or out-of-order states are handled safely.

Remote stop follows the same flow.

---

## Architecture

UI components never talk to the store directly. They only see a facade, effects own every side effect, and two transports feed the same store: REST for requests and WebSocket for live events.

```mermaid
flowchart TB
    subgraph UI["UI layer"]
        FC["Feature components<br/>Home · Vehicles · Administration"]
        SC["Shared components<br/>list rows · status badges · dialogs"]
    end
    F["Facade layer<br/>one facade per feature"]
    subgraph NGRX["NgRx state"]
        A[Actions] --> R[Reducers] --> S[Store] --> SEL[Selectors]
        A -- triggers --> E["Effects<br/>all side effects"]
        E -- "success / failure actions" --> R
    end
    REST["REST services (HTTP)<br/>vehicles · details · login · send command"]
    WS["WebSocket service<br/>live status · command progress"]
    BE[Backend services]

    UI -- "method call" --> F
    F -- "dispatch(action)" --> A
    SEL -- "select(selector)" --> F
    F -- observables --> UI
    E -- "HTTP request" --> REST --> BE
    BE -- "server push" --> WS -- "live events" --> E
```

| Layer | Responsibility |
|---|---|
| UI layer | Feature components render and react; shared components keep the look consistent. No business logic. |
| Facade | A small service per feature (load vehicles, send remote start). Components depend on it, not on NgRx. |
| NgRx | Actions say what happened, reducers update state as pure functions, selectors derive views such as "online vehicles", effects handle API calls and WebSocket messages. |
| Transports | REST for request/response data; WebSocket so status changes and command progress appear instantly without polling. |

---

## Engineering decisions

| Decision | Reason |
|---|---|
| NgRx as the single source of truth | Real-time data is shared across many screens; central state keeps it consistent and makes business logic unit-testable. |
| Facade layer | Decouples components from state management and keeps them simple. |
| Standalone, feature-based structure | Each feature is self-contained, so new features and more developers scale without tangling. |
| Shared component library | Consistent UI and faster delivery of new screens. |
| WebSocket for live events | Near real-time fleet and command updates without polling load. |
| Defensive command state handling | Remote commands affect real trains; out-of-order or unexpected states must never break the UI or mislead the operator. |
| Context shown before every command | Mode, grid, pantograph and data freshness are visible, and traction type is required, so mistakes are less likely. |
| Configurable map provider | OpenStreetMap or Google Maps, chosen by configuration rather than code changes. |

---

## In 30 seconds

> I worked on Vector Remote Connect for Siemens, an Angular portal where rail operators monitor locomotives in real time and control them remotely. It has a Home module with a vehicle list and map, and a Vehicles module with each locomotive's status, consumables, location and configuration. The key feature is remote start and stop: the operator reviews the vehicle's last known context, chooses electric or diesel traction, and sees live step-by-step progress over WebSocket. I built it with standalone components, a facade layer and NgRx, so real-time data stays consistent across the whole app.

*Row icon meanings and the exact command step names are inferred from the screenshots.*
