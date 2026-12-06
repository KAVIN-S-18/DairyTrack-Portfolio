# Technical Architecture — DairyTrack

## 1. Architecture overview

DairyTrack is planned as a modular system with four main layers:

1. Mobile application for dairy record management.
2. Machine controller and dispensing hardware.
3. Browser-based interface for machine interaction and administration.
4. Secure backend and cloud data services for integrated records.

**Current implementation boundary:** the React Native application and Arduino Uno hardware prototype have been developed separately. End-to-end communication between them is not implemented yet.

## 2. Current mobile application

### Technology

- React Native
- Expo
- JavaScript
- Firebase
- Cloud Firestore

### Main user flows

- Buyer and seller registration/login.
- Seller manages buyer profiles.
- Buyer joins a seller using a seller ID.
- Seller records milk transactions with date, session and quantity.
- Users review and filter transaction history.
- Seller generates bills for a selected date range.
- Buyer reviews purchase history.
- Profiles and transaction records can be updated.

### Current architecture (conceptual)

```text
Buyer / Seller
      |
React Native + Expo App
      |
Firebase Client SDK
      |
Cloud Firestore
      |
Buyer / Seller Records
and Milk Transactions
```

This diagram describes the current app's broad architecture. Authentication and database security rules should be independently reviewed before production use.

## 3. Current hardware prototype

### Controller and peripherals

| Component | Role |
|---|---|
| Arduino Uno | Main controller for the initial prototype |
| MFRC522 | Reads RFID card identifiers |
| 4×3 keypad | Accepts user input |
| I²C 16×2 LCD | Displays prompts and operating status |
| Relay module | Switches the pump circuit |
| 12V DC pump | Moves liquid during dispensing |
| IR sensor | Detects whether a collection vessel is present |

### Prototype workflow

```text
Start
  |
Display scan-card prompt
  |
Read RFID card
  |
Accept quantity / amount input
  |
Confirm user input
  |
Check collection vessel using IR sensor
  |
Operate relay and pump
  |
Display dispensing status
  |
End transaction
```

The initial prototype uses pump run-time calibration as an early dispensing approach. A time-based estimate is not equivalent to a calibrated volume measurement. A suitable flow meter, calibration procedure and repeatability tests are planned before relying on precise quantity dispensing.

## 4. Planned connected machine

### Why ESP32?

The next controller iteration is planned around an ESP32 because it includes Wi-Fi connectivity and can support a local web interface and communication with a future backend.

### Planned machine components

- ESP32 controller.
- RFID reader for customer identification.
- Display and input controls as appropriate to the final user experience.
- Pump driver / relay stage with suitable electrical protection.
- Vessel-presence sensor.
- Optional flow sensor for measured volume.
- Optional temperature sensor for monitoring storage conditions.
- Regulated power supplies and protected wiring.

The final component selection, electrical design and food-contact design remain subject to engineering validation.

## 5. Planned local web interface

The machine is intended to expose a lightweight responsive web interface over a local Wi-Fi network.

Potential screens:

- Customer dispensing screen.
- RFID/card status.
- Quantity selection and confirmation.
- Dispensing progress and completion status.
- Operator login.
- Customer and card management.
- Transaction history.
- Machine status and basic diagnostics.

A device connected to the same local network can access the interface using the machine's local IP address. This is not automatically internet-accessible. Remote administration requires a separate secure architecture.

## 6. Planned end-to-end architecture

```text
             CUSTOMER / OPERATOR
                      |
              Phone / Computer
                      |
          Responsive Web Interface
                      |
               Local Wi-Fi
                      |
                ESP32 Device
             /       |       \
          RFID    Sensors   Pump Driver
                    |          |
              Vessel / Flow   Pump
               / Temperature
                      |
             Transaction Events
                      |
          Secure API / Backend
                      |
             Cloud Database
                      |
             DairyTrack App
             / Admin Dashboard
```

This is the target architecture, not the current deployed architecture.

## 7. Transaction lifecycle (planned)

A transaction should be designed as a stateful operation rather than a simple pump-on command.

Proposed states:

1. Idle.
2. Awaiting customer identification.
3. Customer identified.
4. Awaiting quantity or amount selection.
5. Awaiting confirmation.
6. Checking vessel and machine readiness.
7. Dispensing.
8. Measuring and recording actual dispensed quantity.
9. Completed, cancelled or failed.
10. Synchronisation pending / synchronised.

Each transaction should have a unique identifier and a clear final status. The system should avoid recording a successful sale merely because a pump activation command was issued.

## 8. Data model (proposed)

| Entity | Example fields | Purpose |
|---|---|---|
| User | user ID, role, profile status | Buyer, seller or operator identity |
| Customer card | card reference, user ID, status | Link an RFID credential to a customer |
| Machine | machine ID, owner ID, status | Identify a dispensing unit |
| Transaction | transaction ID, user ID, machine ID, timestamp, status | Audit a sale or dispensing attempt |
| Dispensing record | requested quantity, measured quantity, sensor status | Record requested and actual operation |
| Payment record | payment reference, amount, status, provider reference | Track payment outcome without storing sensitive credentials |
| Sync record | event ID, sync status, retry count | Support offline/retry handling |

The final schema must be designed with privacy, access control, data retention and transaction consistency in mind.

## 9. Reliability and safety engineering

The connected version should include:

- Safe pump-off default state on startup and reset.
- Vessel-presence interlock before dispensing.
- Maximum dispensing duration and quantity limits.
- Emergency stop and operator override.
- Handling for sensor faults and invalid RFID cards.
- Power-loss recovery and incomplete-transaction handling.
- Network-loss handling without falsely confirming cloud synchronisation.
- Electrical isolation/protection appropriate to the pump and controller.
- Food-contact-compatible materials and cleanable fluid paths.
- Cleaning procedures and temperature monitoring where required.
- Calibration and repeatability tests for quantity measurement.

A production-ready design must undergo electrical, mechanical, hygiene and operational testing. The current prototype is not represented as certified or ready for public commercial deployment.

## 10. Security architecture (planned)

- Use authenticated and role-based access for customer and operator functions.
- Apply least-privilege database rules.
- Keep payment processing with a compliant payment provider.
- Do not store UPI PINs, card PINs or payment credentials on the ESP32.
- Use secure transport for internet communication.
- Protect device provisioning and administrator credentials.
- Validate inputs and prevent unauthorised pump activation.
- Maintain auditable transaction events.
- Review Firebase configuration, access rules and exposed credentials before production.

## 11. Integration strategy

The integration should proceed incrementally:

1. Define a stable transaction schema shared by machine and app.
2. Implement and test ESP32 control locally.
3. Build the browser interface and local API.
4. Test RFID identity mapping and dispensing event creation.
5. Add a secure backend API and cloud database.
6. Connect DairyTrack app views to authorised transaction records.
7. Add payment integration only after transaction and failure handling are reliable.
8. Conduct controlled field tests and refine the design.

## 12. Current versus planned components

| Component | Status |
|---|---|
| React Native + Expo application | Developed |
| Firebase / Firestore app data | Implemented in the app |
| Arduino Uno controller prototype | Developed |
| RFID, keypad, LCD, relay, pump and IR sensor prototype | Implemented in initial hardware |
| ESP32 controller | Planned |
| Local browser-based machine interface | Planned |
| Machine-to-app integration | Planned |
| Secure backend for machine events | Planned |
| Flow-meter-based quantity measurement | Planned |
| Digital wallet / UPI | Planned |
| Cloud-connected multi-machine management | Future possibility |
