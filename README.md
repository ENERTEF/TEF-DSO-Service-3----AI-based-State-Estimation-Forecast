# AI-Based State Estimation Forecast — Technical Manual & Service Specification v1.0

**Author:** gridhound GmbH
**Version:** 1.0
**Last updated:** 24 Feb 2026

---

## 1. Business Context & Definitions

The AI-Based State Estimation Forecast Service provides short- to medium-term predictions (0–48 hours) of the electrical state of the distribution grid. Unlike real-time state estimation which computes a "snapshot" of the present, this service employs predictive intelligence to calculate future values of active/reactive power flows, voltage magnitudes and asset utilisation across all network components.

The service is designed for distribution system operators (DSOs) managing grids with increasing renewable energy penetration, sector coupling and steerable assets. By anticipating grid stress conditions—such as congestion, thermal overloads or voltage violations—before they occur, the service enables DSOs to transition from reactive interventions to proactive planning, validation of flexibility dispatches and day-ahead congestion management.

### Key Terms

- **Predictive State Estimation:** The application of forecasting models combined with physical network solvers to predict the complete electrical state (voltages, currents, flows) of a grid for future time steps.
- **Grid Topology:** The structural definition of the electrical network used as the physical constraint layer for the forecast.
- **Congestion & Thermal Overload:** A predicted state where the future current flow will exceed the physical rating of a line or transformer.
- **Sector Coupling & Flexibility:** The interaction of heat pumps, EV chargers (wallboxes) and battery storage which significantly influences future load/generation profiles.
- **Forecast Horizon:** The time window ahead for which the grid state is predicted (typically 0 to 48 hours, in 15-minute intervals).
- **Planned Schedules:** Time-series active/reactive power plans submitted for steerable assets (e.g. via §14a EnWG or Redispatch 2.0 mechanisms).

### 1.1 DSO Context

This service is intended for distribution system operators (DSOs) managing low-voltage (LV) and medium-voltage (MV) networks. DSOs face increasing complexity due to bidirectional power flows and new regulatory mandates for proactive grid management (e.g. Redispatch 2.0, §14a EnWG in Germany).

To manage flexible assets effectively, DSOs require foresight. Real-time observability is insufficient for scheduling a battery discharge or curtailing a PV park; operators need to know if a voltage violation is likely to occur in 4 hours or if a thermal overload will happen during tomorrow's peak load.

The AI-Based State Estimation Forecast enables DSOs to:

- **Evaluate potential violations:** Check if planned dispatch schedules or unmanaged weather-driven behaviours will cause grid constraints.
- **Optimise Flexibility:** Validate the dispatch of batteries, heat pumps or commercial loads based on predicted dynamic grid capacity rather than static limits.
- **Proactive Reliability:** Shift from reacting to SCADA alarms to preventing them.

---

## 2. Problem Statement

The objective is to deliver a production-grade predictive analytics service that forecasts the operational conditions of the distribution grid for the upcoming 48 hours. The service must predict the load and generation behaviour of prosumers and solve the power flow implications of those predictions to derive the future grid state at all nodes.

The service shall expose an interface to request forecasts based on the latest available initial states, weather predictions and planned asset schedules. It integrates heterogeneous data sources—including static topology, historical load profiles (SLP/RLM), asset metadata and meteorological forecasts.

**Functional Requirements:**

- Compute 48-hour forward-looking grid states with 15-minute resolution.
- Integrate external weather forecasts and scheduled dispatch plans for steerable assets.
- Generate proactive alerts for specific nodes or lines at risk of violating operational limits.
- Adapt dynamically: Use the latest real-time State Estimation snapshot as the initial boundary condition for the forecast.

**Service Boundaries:** The service provides future electrical state estimation and limit-violation alerts. It does NOT include automated direct control or actuation of grid assets.

---

## 3. Data Description

### 3.1 Data Dictionaries

The inputs for this service consist of the static network topology, asset metadata, planned schedules and environmental forecasts.

#### Table 1: Grid Topology & Network Structure (Static Inputs)

*Source formats: SHP, GeoJSON, GeoPackage, XML(CIM). Represents the physical constraints.*

| Variable Category | Variable Name | Type | Unit | Description | Required |
|---|---|---|---|---|---|
| Node Definition | `node_id` | String | - | Unique identifier for grid nodes (busbars, junctions) | ✓ |
| Node Type | `node_type` | Enum | - | Type: busbar, junction, transformer_lv_side, customer_connection | ○ |
| Line Parameters | `line_impedance_R` | Numeric | Ω/km | Resistance per kilometre (defines power flow physics) | ✓* |
| Line Parameters | `line_impedance_X` | Numeric | Ω/km | Reactance per kilometre (defines power flow physics) | ✓* |
| Thermal Limits | `line_max_current` | Numeric | A | Maximum permitted current (for overload alerts) | ✓ |
| Transformer | `trafo_id` | String | - | Unique transformer identifier | ✓ |
| Transformer | `trafo_voltage_ratio` | String | kV/kV | Voltage ratio, e.g. "10/0.4" for MV/LV | ✓ |

> *(Legend: ✓ = Required, ○ = Optional, ✓\* = Provide either R/X OR cable_type)*

#### Table 2: Asset Metadata (for AI Profile Forecasting)

*Source: Utility asset registers, market master data registry (Marktstammdatenregister)*

| Variable Category | Variable Name | Type | Unit | Description | Required |
|---|---|---|---|---|---|
| Asset Identification | `asset_id` | String | - | Unique asset identifier | ✓ |
| Connection Point | `asset_node_id` | String | - | Node where asset is electrically connected | ✓ |
| Asset Classification | `asset_type` | Enum | - | Type: pv, chp, battery, heat_pump, generic_load, wallbox | ✓ |
| Capacity | `installed_power` | Numeric | kW | Nominal installed capacity | ✓ |
| Annual Energy | `annual_consumption` | Numeric | kWh/year | Annual energy consumption (for loads) | ○ |
| Load Profile Type | `profile_type` | Enum | - | Standard profile: H0, G0-G7, L0-L2, or RLM | ○ |

#### Table 3: Dynamic Inputs & Schedules (Forecast Initialisers & Constraints)

*Source: SCADA/EMS (Initial State), Asset Controllers / Aggregators (Schedules)*

| Variable Category | Variable Name | Type | Unit | Description | Role in Forecast |
|---|---|---|---|---|---|
| Initial State | `substation_p_initial` | Numeric | kW | Current active power at feeder | Starting point for forecast |
| Initial State | `storage_soc` | Numeric | % | Current state of charge for batteries | Determines available flex capacity |
| Asset Schedule | `planned_p_active` | Array | kW | Time-series of planned dispatch (15m intervals) | Overrides default AI behaviour |
| Asset Schedule | `planned_q_reactive` | Array | kVAr | Time-series of planned reactive power | Overrides default AI behaviour |

#### Table 4: Exogenous Drivers (Forecast Inputs)

*Source: External Weather Service provider, Calendar logic*

| Variable | Variable Name | Unit | Description | Impact |
|---|---|---|---|---|
| Forecast Irradiance | `fc_global_irradiance` | W/m² | Predicted solar energy for the next 48h. | High (for PV generation forecasting) |
| Forecast Temp | `fc_ambient_temp` | °C | Predicted temperature for the next 48h. | Medium (heat pump/load patterns) |
| Calendar Type | `day_type` | Enum | Workday, Weekend, Holiday | High (shifts SLP baseline behaviours) |

---

## 4. Analytics, Scope & Update Frequency

### Scope

The service operates on the distribution network topology provided by the DSO.

- **Voltage Levels:** Low Voltage (LV) and Medium Voltage (MV)
- **Typical Network Size:** 50-500 nodes, up to 1000 line segments
- **Temporal Scope:** 0 to 48 hours ahead.
- **Resolution:** 15-minute time steps (192 steps per 48h forecast).

### Update Frequency

- **Nominal Periodic Update:** Rolling updates every 15 to 60 minutes.
- **Event-Driven Update:** Triggered automatically when new asset schedules are submitted or massive deviations in the latest weather forecast occur.
- **On-Demand:** Manual API request (e.g. to simulate a "What-If" dispatch scenario).
- **Processing Time:** Typically 10-30 seconds for a full 48h horizon.

### Output Format

For each forecast cycle, the service returns a `ForecastGridState` JSON object containing a time-series array:

```
ForecastGridState
├── forecast_issue_time_utc: ISO-8601 timestamp of forecast creation
├── forecast_horizon_hours: 48
├── TimeSeries: Array [1..192] (15-min intervals)
│   ├── timestamp_utc: Target time of the predicted state
│   ├── NodeForecasts: Array of node-level predictions
│   │   ├── node_id: Node identifier
│   │   ├── predicted_voltage_mag: Estimated voltage (V)
│   │   └── voltage_violation_flag: Boolean (e.g. if V > 1.1 p.u.)
│   ├── BranchForecasts: Array of line segment predictions
│   │   ├── branch_id: Line identifier
│   │   ├── predicted_p_flow: Active power flow (kW)
│   │   ├── predicted_current: Current magnitude (A)
│   │   ├── predicted_loading_percent: Utilisation %
│   │   └── thermal_overload_flag: Boolean (e.g. if > 100%)
└── AlertSummary
    ├── first_predicted_violation_utc: Timestamp of nearest problem
    └── affected_components: Array of node/branch IDs at risk
```

---

## 5. Evaluation Protocols & Metrics

### 5.1 Data Usage & Backtesting Strategy

The purpose of the evaluation is to ensure the predictive intelligence is reliable enough for operational planning and Redispatch validation.

- **Training:** AI load/generation forecast models are trained on 6-12 months of historical measurement data.
- **Inference Protocol:** For a forecast generated at time T, only data available up to T (history/initial states) and exogenous forecasts for T+k (weather predictions) are used. No "future leaking" is permitted.
- **Backtesting:** The model is continuously evaluated by running on past dates as if they were "today," comparing the forecasted output to the actual SCADA/SE records that subsequently occurred.

### 5.2 Service Evaluation Metrics & KPIs

Accuracy metrics are established project-specifically based on network characteristics and measurement density.

- **Accuracy (MAE/MAPE):** Mean Absolute Error of forecasted grid parameters (Voltage Magnitude, Branch Loading %) versus subsequently observed real values. Low MAE ensures operators can trust the "AlertSummary".
- **Event Prediction Recall:** Percentage of actual grid violations (e.g. >100% loading) that were successfully flagged by the forecast >4 hours in advance.
- **Response Time:** Time elapsed between the ingestion of a new flexibility schedule and the availability of the updated 48h forecast.

---

## 6. Deliverables & Submissions

### 6.1 Deliverable Reports

> **IMPORTANT NOTE:** The timelines below reflect gridhound's processing and delivery time once all required data is available. Based on experience from pilot projects (e.g. §14a EnWG deployments), customer data delivery typically requires 6-12 months due to internal processes, data extraction from legacy systems and stakeholder coordination.

**Pre-Service Deliverable — Service Setup & Configuration Report**

- **Submitted:** Prior to service start (after data reception)
- **Content:**
  - Network topology validation report and weather-API integration check.
  - Initial predictive model calibration results using historical backtesting.
  - API documentation for schedule ingestion and forecast retrieval.
- **gridhound Processing Time:** 2-4 weeks from receipt of complete data.
- **Customer Prerequisites:** Validated network topology, 6-12 months of historical data and provisioned IT infrastructure.

**Intermediate Deliverable — Interim Performance & Operations Report**

- **Submitted:** At agreed midpoint of pilot phase (typically 4-8 weeks into operation)
- **Content:**
  - MAE accuracy metrics for the 4h, 12h and 24h forecast horizons.
  - Analysis of specific grid stress events correctly (or incorrectly) predicted by the system.
  - Refinement of sector-coupling profiles (e.g. calibrating heat pump behaviours to local temperature).
  - Operational statistics (processing times, schedule integration success rates).

**Final Deliverable — Final Evaluation & Handover Report**

- **Submitted:** At end of pilot/service period
- **Content:**
  - Final accuracy statistics across the full evaluation period.
  - Recommendations for operational integration into daily congestion management workflows.
  - User documentation and handover procedures for ongoing operation.

### 6.2 Technical Specifications & Submissions

**Service Interface Documentation**
- REST API specification (endpoints for triggering forecasts, submitting schedules and retrieving time-series JSON results).
- Error codes, rate limiting and performance characteristics.

**Deployment Artifacts**
- Docker container or equivalent containerisation (Dockerfile, docker-compose.yml).
- Deployment guide for on-premise or cloud infrastructure.
- Infrastructure requirements specification (CPU, RAM, storage for time-series DB).

**Integration Components**
- **Currently Available:** REST API with JSON payloads.
- **Can be Implemented (Project-Specific):**
  - SCADA/EMS protocol adapters for initial state ingestion (OPC-UA, Modbus TCP).
  - Smart Meter Gateway interfaces (BSI TR-03109 compliant) for historical training.
  - Redispatch 2.0 / §14a Schedule ingestion adapters.
  - Dashboard integration (Grafana templates for forecast visualisation).

**Data & Model Artifacts**
- Topology import/validation scripts.
- Trained AI forecasting weights and hyperparameters.
- Configuration files for baseline SLP assignments.

**Security & Compliance Documentation**
- Data privacy measures (encryption, handling of household load profiles for training).
- Compliance with relevant standards (GDPR, BSI TR-03109).
- Security update and patch management procedures.

---

**Document Control:**
Version: 1.0 | Last updated: 12 Feb 2026 | CTO gridhound GmbH
