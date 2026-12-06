# Development Roadmap — DairyTrack

## Purpose

This roadmap turns the DairyTrack vision into testable engineering milestones. It distinguishes work already completed from planned work and future possibilities.

## Status legend

- **Developed:** built as part of the current prototypes.
- **In progress / next:** the next intended engineering stage; not yet complete unless explicitly stated.
- **Planned:** proposed work that still requires implementation and testing.
- **Future:** a longer-term capability dependent on earlier milestones.

## Commercial affordability target — validate before claiming

The founder's initial positioning compares DairyTrack's target investment with an approximate **₹20,000** budget for an entry-level milking machine in Tamil Nadu. The ambition is to deliver a broader digital dairy-management and milk-dispensing ecosystem around a comparable budget.

This is a target to investigate, not a verified market average or a confirmed product cost. Before using it as a public price claim, collect dated local supplier quotations and calculate the full system bill of materials, assembly, enclosure, installation, connectivity, maintenance and support costs. Also compare like-for-like scope carefully: a milking machine extracts milk; DairyTrack is designed to manage records, dispensing and sales.

## Milestone 1 — Digital dairy management application

**Status: Developed**

Delivered capabilities:

- React Native and Expo mobile application.
- Buyer and seller flows.
- Seller-side buyer management.
- Seller ID-based buyer association.
- Milk transaction recording.
- Date/session/quantity records.
- Transaction history and date filtering.
- Bill generation for selected periods.
- Buyer purchase history.
- Profile management.
- Firebase / Cloud Firestore data storage.

**Evidence to add:** screenshots of buyer and seller flows, transaction entry, filtered history and generated bills.

## Milestone 2 — Initial automated dispensing prototype

**Status: Developed separately from the app**

Built around an Arduino Uno with:

- MFRC522 RFID reader.
- 4×3 keypad.
- I²C 16×2 LCD.
- Relay module.
- 12V DC pump.
- IR vessel-detection sensor.

Prototype workflow: card scan, input, confirmation, vessel check, pump control and status display.

**Engineering work still needed:** document wiring, test repeatability, improve enclosure and connections, validate safe pump control, and evaluate dispensing accuracy. Time-based pump operation needs calibration and should not be treated as precise volume measurement without verification.

**Evidence to add:** photographs of the actual assembled prototype, component close-ups and a short operating demonstration if available.

## Milestone 3 — ESP32 controller migration

**Status: Next planned milestone**

Objectives:

- Select and test the ESP32 board.
- Port the machine control workflow.
- Reconnect RFID and required sensors.
- Establish reliable pump-driver control.
- Implement safe startup and pump-off behaviour.
- Add vessel interlock, maximum run-time and emergency-stop handling.
- Test power stability and sensor failure cases.

**Exit criteria:**
- Repeated successful card reads.
- Reliable input and confirmation.
- Pump starts and stops predictably.
- Vessel absence prevents dispensing.
- Faults result in a safe state.
- Test results are documented.

## Milestone 4 — Local browser-based interface

**Status: Planned**

Objectives:

- Build a responsive web interface for phones and computers.
- Serve the interface over the machine's local Wi-Fi network.
- Provide customer and operator views.
- Display machine readiness and transaction status.
- Provide controlled quantity selection and confirmation.
- Add administrator functions with authentication.

**Exit criteria:**
- A phone on the same network can open the local interface.
- Unauthorised users cannot access administrative actions.
- Network interruptions do not cause false success messages.
- The pump cannot be activated through an unvalidated request.

Local IP access is limited to the same network. Remote access needs additional secure backend and internet infrastructure.

## Milestone 5 — Dispensing measurement and machine reliability

**Status: Planned**

Objectives:

- Evaluate a suitable flow meter or other measurement method.
- Calibrate across the intended dispensing range.
- Compare requested and measured quantity.
- Test repeatability over multiple dispensing cycles.
- Detect empty supply, blockage, leakage and sensor faults where practical.
- Improve enclosure, cable management and maintainability.

**Exit criteria:** publish test conditions, calibration method, measurement error and repeatability results. Do not claim accuracy until supported by measured results.

## Milestone 6 — App and machine integration

**Status: Planned**

Objectives:

- Define a shared transaction data model.
- Create a secure backend API.
- Link RFID customer references to authorised customer records.
- Record requested and measured quantity.
- Track transaction status and payment status separately.
- Synchronise machine events with cloud records.
- Display authorised machine transactions in the DairyTrack app or admin view.

**Exit criteria:**
- A test transaction can be traced from customer identification to machine event and authorised application record.
- Duplicate events and retries are handled safely.
- Interrupted transactions are not incorrectly marked successful.
- Access controls are tested.

## Milestone 7 — Digital payments and wallet

**Status: Future planned capability**

Potential work:

- Integrate a compliant UPI/payment gateway.
- Maintain a transaction ledger for customer balances if a wallet model is selected.
- Handle payment pending, success, failure, refund and reconciliation states.
- Prevent dispensing based on an unverified payment status.
- Keep sensitive payment credentials with the payment provider.

This milestone depends on a reliable transaction lifecycle and backend. It is not part of the current prototype.

## Milestone 8 — Controlled field pilot

**Status: Future**

Start with a small number of willing local dairy operators and customers.

Evaluate:

- Ease of use for customers and operators.
- Reliability of RFID and dispensing.
- Quantity measurement accuracy.
- Cleaning and maintenance time.
- Downtime and failure causes.
- Cost of components, installation and maintenance.
- Whether the system fits the daily workflow and budget of small dairy units.

Collect informed feedback and document limitations. Do not scale until the pilot demonstrates acceptable reliability, hygiene and operating economics.

## Milestone 9 — Expansion

**Status: Long-term possibility**

Subject to pilot results:

- Support multiple machines and locations.
- Provide operator-level reporting.
- Improve inventory and milk availability tracking.
- Add selected fault and supply alerts.
- Explore temperature monitoring and quality-control workflows.
- Refine installation, maintenance and training materials.

## Key risks and mitigation

| Risk | Mitigation |
|---|---|
| Inaccurate quantity from time-based pumping | Evaluate flow measurement and calibration |
| Sensor or wiring failure | Fault detection, safe defaults and repeatability tests |
| Power interruption during dispensing | Define transaction recovery and pump-safe behaviour |
| Wi-Fi or internet loss | Separate local operation from cloud synchronisation; queue events safely |
| Unauthorised access | Authentication, role-based permissions and secure backend |
| Payment mismatch | Provider-confirmed payment states and reconciliation |
| Hygiene and contamination | Food-contact-compatible materials, cleaning design and validated procedures |
| High cost for small operators | Track bill of materials and test willingness to pay with target users |

## Evidence and progress tracking

For each milestone, maintain:

- Dated prototype photographs.
- Short demonstration clips where possible.
- Source-code links and release notes.
- Wiring and architecture diagrams.
- Test cases and measured results.
- User feedback and design changes.
- A clear list of completed, ongoing and deferred features.

## Long-term objective

Build and validate a practical, modular dairy-management and milk-dispensing system that small dairy operators can realistically adopt. The project will be judged by reliability, affordability, usability and demonstrated field value — not by the number of advanced features listed on a roadmap.
