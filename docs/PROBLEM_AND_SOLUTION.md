# Problem & Solution — DairyTrack

## 1. The problem we want to solve

Small dairy operators play an important role in supplying milk to nearby households. Yet many small businesses have limited access to affordable digital tools for managing everyday sales and customer records.

Common operational challenges that this project is designed to investigate include:

- Recording daily milk quantities and transactions manually.
- Finding a customer's purchase history across notebooks or scattered records.
- Preparing bills for a selected period.
- Managing customer relationships and seller-side records.
- Offering a convenient local milk purchase experience without adopting an expensive commercial vending setup.

These are the problem areas DairyTrack is designed to address. Their frequency, cost and severity must be validated through conversations and pilot testing with local dairy operators; they are not presented as measured survey findings.

## 2. The affordability proposition

The founder's initial market hypothesis is that an entry-level milking machine in Tamil Nadu may be considered at an approximate budget of **₹20,000**. DairyTrack aims to develop a complete digital dairy-management and automated milk-dispensing ecosystem around a comparable investment level.

The intended package would combine dairy records, customer management, transaction and billing workflows, and a physical milk-dispensing system. The aim is to give a small dairy operator a broader digital business capability for a similar equipment-investment budget.

This is an initial affordability target, not a verified market average, confirmed competitor price or proven DairyTrack selling price. It must be validated using current local supplier quotations and a detailed bill of materials, including installation, maintenance, connectivity and operating costs.

A milking machine and a milk-dispensing system perform different functions. DairyTrack is not presented as a replacement for equipment used to extract milk from cattle; it is a proposed investment alternative focused on managing, dispensing and selling milk.

## 3. Who we are designing for

The initial intended users are:

- Small dairy farmers and dairy units.
- Local milk sellers and vendors.
- Customers who regularly purchase milk from a local supplier.
- Small operators who need straightforward records and practical tools.

An early target segment is small farms with approximately 5–10 cattle. This is a design focus, not a claim that the product has already been deployed with this group.

## 4. The solution: two complementary modules

DairyTrack combines a digital record-management application with a physical milk-dispensing prototype.

### Module A — DairyTrack mobile application

The application is built using React Native and Expo, with Firebase / Cloud Firestore for data storage.

Implemented capabilities include:

- Buyer and seller registration and login flows.
- Seller-side buyer management.
- Buyer association with a seller using a seller ID.
- Recording milk transactions with date, session and quantity.
- Viewing and filtering transaction history.
- Generating bills for selected date ranges.
- Buyer-side purchase history.
- Profile management and transaction updates.
- Sharing bills through the phone's messaging/SMS workflow.

### Module B — Milk ATM prototype

The first hardware prototype uses an Arduino Uno and the following components:

- MFRC522 RFID reader.
- 4×3 keypad.
- I²C 16×2 LCD.
- Relay module.
- 12V DC pump.
- IR sensor for detecting a collection vessel.

The prototype explores customer identification using an RFID card, quantity or amount input, display-guided operation, vessel detection and pump control.

The application and the Arduino prototype currently operate as separate prototypes. They have not yet been integrated into one connected product.

## 5. Why combine software and hardware?

A digital application can organise records, but it does not by itself automate the physical dispensing process. A dispensing machine can automate a physical operation, but without reliable records it may be harder for an operator to review customer activity and transactions.

The project explores how these two capabilities could work together:

- Customer identity can be associated with a transaction.
- Dispensing activity can eventually be recorded digitally.
- Operators can review customer-wise sales and transaction history.
- A web interface can make machine administration accessible from a phone or computer.

These are integration goals. They depend on the next engineering stages and have not yet been demonstrated as one end-to-end system.

## 6. Next-stage solution

The next major milestone is an ESP32-based machine controller with Wi-Fi connectivity and a lightweight browser-based interface.

The intended flow is:

1. The machine connects to a local Wi-Fi network.
2. A user or operator opens the web interface from a device on that network.
3. The machine uses RFID and the interface to support the dispensing workflow.
4. The controller operates the dispensing hardware and reports transaction events.
5. A future secure backend synchronises records with the wider DairyTrack system when internet connectivity is available.

Local IP access is limited to the local network. Remote access and cloud synchronisation require additional internet connectivity, backend services, authentication and security controls.

## 7. Expected value to validate

The project aims to test whether an affordable, modular system can:

- Reduce dependence on handwritten transaction records.
- Make customer purchase history easier to review.
- Simplify billing and transaction tracking.
- Offer a convenient self-service distribution option.
- Give small operators better visibility into sales and machine activity.

The project does not claim to increase milk production or guarantee milk safety. Food safety depends on sourcing, handling, storage, equipment materials, cleaning and validated operating procedures.

## 8. How we will learn from users

Before wider deployment, the project should be evaluated with a small number of local dairy operators and customers.

Key questions include:

- How are milk sales and customer balances currently recorded?
- Which tasks consume the most time?
- What price would make a machine affordable to a small operator?
- Would customers prefer RFID, a browser interface, UPI or a combination?
- What cleaning, storage and operating procedures are practical?
- What happens during power loss, network loss or a dispensing error?

The answers should shape the product rather than assuming one design will suit every dairy business.

## 9. Guiding principle

**Useful technology should be accessible to the people who need it most.**

DairyTrack is being developed around the idea that small dairy businesses should be able to explore digital records and practical automation without needing a complex enterprise system.
