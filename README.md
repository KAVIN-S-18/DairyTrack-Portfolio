# DairyTrack — Smart Dairy Management & Automated Milk Distribution

**A practical, low-cost technology platform designed to help small dairy farmers manage local milk sales and explore automated, self-service milk distribution.**

DairyTrack brings together two connected ideas: a digital dairy-management application and an affordable milk-dispensing machine. The long-term vision is to help small dairy units — including farms with around 5–10 cattle — manage customers and transactions digitally, while giving local consumers a convenient way to buy milk directly from nearby suppliers.

> **Project status (transparent snapshot):** The DairyTrack mobile application and the first Arduino Uno-based milk-dispensing prototype have been developed as separate working prototypes. They are **not yet integrated**. An ESP32-based connected machine, browser-based interface, cloud synchronisation and digital payments are planned development stages, not completed features.

---

## 1. The problem

Many small dairy businesses operate with limited access to affordable digital tools. Customer details, daily milk quantities, purchase history and payment calculations may be maintained in notebooks or through manual processes. This can make record keeping time-consuming and make it harder to review transactions or serve a growing customer base.

At the same time, automated milk vending systems can be difficult for a small operator to adopt if they are expensive, complex or designed for larger commercial deployments.

**The opportunity:** build a modular, maintainable and cost-conscious system that combines simple dairy record management with a path towards automated local milk dispensing.

## 2. The affordability proposition

The project is being designed around a practical investment comparison: a small dairy operator who is considering an entry-level milking machine at an approximate budget of **₹20,000** may also want to consider investing in digital dairy operations and local milk distribution infrastructure.

DairyTrack's ambition is to develop a complete dairy-management and automated dispensing system around that same approximate budget — combining customer and transaction management, digital records and a milk-dispensing machine.

**₹20,000 is an initial target-market benchmark supplied by the project founder, not a verified Tamil Nadu market average or a proven system selling price.** The actual price and feasibility must be established through local supplier quotations, a detailed bill of materials, installation and maintenance estimates, and prototype testing.

This is not a claim that a dispensing system replaces a milking machine. The two perform different jobs: one supports milk extraction from cattle; DairyTrack is intended to support dairy record management, customer transactions, dispensing and local sales.

## 3. The proposed solution

DairyTrack is being developed as two complementary modules:

- **DairyTrack App:** digital records and customer/seller management for dairy transactions.
- **Milk ATM:** a physical dispensing prototype that explores RFID-based customer identification and controlled milk dispensing.

The planned next generation will bring these modules together through an ESP32-based controller and a lightweight web application.

## 4. What has been built

### A. DairyTrack mobile application — developed

**Technology:** React Native, Expo, JavaScript and Firebase / Cloud Firestore.

Current application capabilities include:

- Separate buyer and seller registration and login flows.
- Seller-side buyer management.
- Buyer association with a seller using a seller ID.
- Recording milk transactions with date, session and quantity details.
- Viewing and filtering transaction history.
- Generating bills for selected date ranges.
- Buyer-side purchase history.
- Profile management and transaction updates.
- Bill sharing through the phone's messaging/SMS workflow.
- Firebase-backed data storage and synchronisation.

### B. Milk ATM hardware prototype — developed separately

**Controller:** Arduino Uno.

**Prototype components:**
- MFRC522 RFID reader for card identification.
- 4×3 keypad for user input.
- I²C 16×2 LCD for prompts and status.
- Relay module to switch the pump.
- 12V DC pump for milk dispensing.
- IR sensor to detect the presence of a collection vessel.
- Power supplies, wiring and supporting electronics.

**Prototype workflow being explored:**
1. The machine prompts the customer to scan an RFID card.
2. The controller reads the card and identifies the presented card UID.
3. The keypad accepts the requested quantity or amount.
4. The display guides the user through the operation.
5. The IR sensor checks for a vessel before dispensing.
6. The controller operates the pump through the relay and displays the dispensing status.

The current prototype uses pump run-time calibration as an initial dispensing approach. Accurate volume control, repeatability and safety need further engineering validation before real-world deployment.

---

## 5. Next-generation system architecture

The next major milestone is to migrate the machine controller from the initial Arduino Uno prototype to an **ESP32-based connected controller**.

The ESP32 is planned because its integrated Wi-Fi and processing capabilities can support communication between the machine and a lightweight web interface.

### Planned user experience

- The machine connects to a local Wi-Fi network.
- An administrator or customer opens a web interface from a phone or computer.
- The interface is accessed through the machine's local network address.
- RFID remains an option for identifying registered customers.
- The machine controller manages the dispensing workflow and reports transaction events.
- When internet connectivity and a backend are available, records can be synchronised with a cloud service.

**Important network distinction:** access through a local IP address works within the same local network. Remote access, cloud synchronisation and centralised management require an internet connection and a properly secured backend.

### High-level architecture

```text
        CUSTOMER / DAIRY OPERATOR
                   |
          Phone or Computer
                   |
          Local Web Interface
                   |
             Wi-Fi Network
                   |
          ESP32 Machine Controller
             /      |       \
          RFID    Sensors   Relay
                   |         |
                Status    12V Pump
                   |
          Dispensing / Events
                   |
       Secure Backend (planned)
                   |
       Cloud Database (planned)
                   |
        DairyTrack App / Admin
```

---

## 6. Advanced features on the development roadmap

These are proposed capabilities. They should not be interpreted as already implemented.

| Planned capability | Intended value |
|---|---|
| ESP32 + Wi-Fi connectivity | Connect machine hardware to a local web interface |
| Browser-based dashboard | Use machine controls and administration from a phone or computer without requiring a dedicated app |
| RFID customer profiles | Identify registered customers using cards |
| Digital customer wallet | Maintain customer balances and transaction history |
| UPI / online payment integration | Support convenient digital payments through a secure payment provider |
| Cloud synchronisation | Consolidate machine and app records when internet connectivity is available |
| Live transaction dashboard | Review sales, quantities and machine activity |
| Inventory / milk availability tracking | Help operators monitor available quantity and sales |
| Flow-meter-based dispensing | Improve volume measurement and dispensing repeatability |
| Temperature monitoring | Monitor milk storage temperature as part of a future quality-control design |
| Fault and low-supply alerts | Notify operators about selected machine conditions |
| Role-based administration | Separate customer, operator and administrator permissions |
| Transaction audit trail | Maintain traceable records of dispensing and payment events |
| Multi-machine support | Enable a future operator to manage more than one dispensing point |

Features involving payments, cloud services, measurement sensors and quality monitoring will require implementation, security review, calibration and field testing.

## 7. Engineering priorities

The project will progress through measurable engineering milestones:

1. **Controller migration:** build and test the ESP32-based control system.
2. **Dispensing accuracy:** evaluate a suitable flow sensor, calibration method and repeatability.
3. **Web interface:** develop responsive customer and administrator pages for local-network use.
4. **Reliable records:** define transaction identifiers, error handling and recovery for interrupted operations.
5. **App integration:** connect machine transactions with the DairyTrack data model through a secure backend.
6. **Payments:** integrate a compliant payment gateway / UPI workflow; never store sensitive payment credentials on the device.
7. **Safety and hygiene:** design appropriate food-contact materials, cleanability, electrical protection, temperature monitoring and operating procedures.
8. **Pilot testing:** test with a small number of local dairy operators, gather feedback and measure reliability, usability and operating cost.

## 8. Who this is for

The initial target users are small dairy farmers, local milk vendors and small dairy units — especially operators who need practical tools rather than expensive enterprise systems.

The initial field-learning goal is to understand the needs of small dairy units in Tamil Nadu, including farms with approximately 5–10 cattle. This is a target user group, not a claim that the system has already been deployed across farms.

## 9. Expected impact

DairyTrack aims to make digital dairy management and automated local milk distribution more accessible to small operators.

Potential outcomes to validate through field pilots include:

- Less dependence on handwritten transaction records.
- Easier review of customer-wise milk sales and purchase history.
- More transparent billing and transaction records.
- A convenient self-service distribution option for local customers.
- Better visibility into sales and machine activity for dairy operators.
- A modular design that can be adapted to the needs and budgets of small dairy businesses.

The system is not intended to increase milk production by itself or to guarantee milk safety. Those outcomes depend on farming practices, handling, storage, equipment design and validated operating procedures.

## 10. Technology stack

| Layer | Current / planned technology |
|---|---|
| Mobile application | React Native, Expo |
| Application data | Firebase / Cloud Firestore |
| Initial hardware controller | Arduino Uno |
| RFID | MFRC522 |
| User input | 4×3 keypad |
| Display | I²C 16×2 LCD |
| Pump control | Relay module + 12V DC pump |
| Vessel detection | IR sensor |
| Connected controller (planned) | ESP32 with Wi-Fi |
| Machine interface (planned) | Responsive web application |
| Central services (planned) | Secure backend and cloud database |
| Digital payments (planned) | UPI / payment gateway integration |

## 11. Project principles

- **Affordable by design:** prioritise accessible components and practical deployment costs.
- **Useful for small operators:** build around real dairy workflows, not unnecessary complexity.
- **Modular engineering:** develop the app, controller, interface and backend as testable components.
- **Transparent development:** distinguish working features from planned features.
- **Responsible deployment:** validate dispensing accuracy, food hygiene, electrical safety, data security and payment handling before field use.

## 12. Current status at a glance

| Workstream | Status |
|---|---|
| DairyTrack mobile application | Developed |
| Firebase-backed dairy records | Developed |
| Arduino Uno milk dispensing prototype | Developed separately |
| RFID, keypad, LCD and pump control prototype | Implemented in initial hardware |
| App-to-machine integration | Planned |
| ESP32 connected controller | Planned |
| Browser-based machine dashboard | Planned |
| Cloud synchronisation | Planned |
| Digital wallet and UPI | Planned |
| Field pilot with small dairy units | Future milestone |

## 13. About this repository

This repository is the public project portfolio for DairyTrack. It documents the problem, the prototypes, the system architecture and the development roadmap.

The original application source code is maintained separately. This portfolio will progressively include:
- Application screenshots.
- Photographs of the actual hardware prototype.
- Wiring and architecture diagrams.
- Demonstration videos, when available.
- Engineering notes and pilot learnings.

**The long-term vision:** make practical dairy technology accessible to the small farmer — combining digital records, affordable automation and locally useful distribution infrastructure.

---

*Built as an ongoing independent innovation project. The project is under development; roadmap items are proposed and subject to testing and iteration.*


## 14. Explore the project documentation

- [Problem & Solution](docs/PROBLEM_AND_SOLUTION.md) — target users, operational problem, solution concept and expected value.
- [Technical Architecture](docs/TECHNICAL_ARCHITECTURE.md) — current app and hardware design, proposed connected architecture, transaction lifecycle and security considerations.
- [Development Roadmap](docs/DEVELOPMENT_ROADMAP.md) — completed prototypes, next engineering milestones, risks and validation plan.

