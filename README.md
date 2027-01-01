# BusinessLite Flutter

Software for small businesses with a Flutter/GetX Windows desktop and Android mobile app. Both clients use the same live shop data via one authoritative API and database. Both local Wi-Fi (without public internet) and secure remote internet access are required. Proposed V1: one always-on shop Windows host running the API and its local database; no duplicate cloud DB or independent financial writes. Remote use requires the shop host and internet to be available.

## Branches

- `main`: stable, reviewed baseline.
- `development`: design, implementation and testing.

## Initial validation

Start with a small working prototype: Product Master, simple unit selection and packaging conversion, point of sale, and 80 mm receipt printing. Verify financial and stock consistency, keyboard operation and performance before expanding scope.

The existing BusinessLite WPF project remains separate and unchanged. No existing customer database is to be overwritten or imported by this prototype. Use synthetic test data and preserve the existing business rules where applicable.

## Development design baseline

1. [Roadmap and architecture (Flutter + GetX)](docs/01-ROADMAP.md)
2. [Database and business rules](docs/02-DATABASE-AND-BUSINESS-RULES.md)
3. [Screens and UX](docs/03-SCREENS-AND-UX.md)
4. [Testing and release](docs/04-TESTING-AND-RELEASE.md)
5. [Local Wi-Fi and secure remote connectivity](docs/05-CONNECTIVITY.md)
6. [UI/UX audit V2 and 68 acceptance scenarios](docs/06-UI-UX-AUDIT.md)

Planning only. No runnable Flutter application or completed tests yet. Next: review the documents, then implement Windows and Android feasibility proofs.
