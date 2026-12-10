# 💊 Medicine Finder

A web platform that brings **medicine search, pharmacy price comparison, nearby-pharmacy lookup, and drug interaction checks** into one place for users in Saudi Arabia.

Developed as a graduation project for the B.Sc. in Software Engineering at the University of Jeddah.

---

## ✨ Features

- **Price comparison across Saudi online pharmacies**: one search queries Nahdi, Al-Dawaa, and United Pharmacy and returns the product name, price, and image from each store.
- **Drug interaction checker**: enter a list of medicines and get each interaction with its severity and a short description.
- **Nearby pharmacies**: uses the Google Maps Places API to list pharmacies within 5 km of the user's location.
- **User accounts**: sign-up, login, and account settings (email, password, profile details).
- **Premium tier**: subscription-based access to professional-level interaction results.
- **Contact form** for user feedback.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Node.js, Express |
| Views | EJS, HTML, CSS, JavaScript |
| Accounts & subscriptions | PHP, MySQL |
| Data collection | Puppeteer (headless browser automation) |
| External services | Google Maps Places API |

---

## 📁 Project Structure

```
├── server.js              # Express app setup and route registration
├── scraper.js             # Pharmacy price scraper (Nahdi, Al-Dawaa, United Pharmacy)
├── routes/
│   ├── index.js           # Page routes
│   ├── API.js             # Nearby-pharmacy and price-comparison endpoints
│   └── interactions.js    # Drug interaction checker endpoint
└── views/
    ├── *.ejs              # Page templates
    ├── css/  js/  media/  # Front-end assets
    └── php/               # Account, login, sign-up and subscription handlers
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/API/pharmacies?lat=&lng=` | Pharmacies within 5 km of the given location |
| GET | `/API/scrape?name=` | Product prices from the three pharmacies |
| POST | `/check-interactions` | Interactions for `drugs` (comma-separated list) |

---

## 🚀 Getting Started

```bash
npm install
cp .env.example .env     # then add your Google Maps API key to .env
npm run devStart         # starts the Express server on port 2000
```

- A Google Maps API key with the Places API enabled is required for the nearby-pharmacy feature. Keep it in `.env`, which is excluded from Git.
- Account and subscription features run on a local PHP server with a MySQL database named `pharmacyweb`.

---

## 📐 System Design

Requirements, user flows, and backend processes were modeled with:

- UML Use Case Diagrams
- UML Sequence Diagrams
- UML Class Diagram

---

## 🧭 Known Limitations & Roadmap

This project was built as an academic prototype. Planned improvements:

- [x] Move the Google Maps API key to environment variables (`.env`)
- [ ] Move database credentials in the PHP handlers to environment variables
- [ ] Hash passwords (bcrypt) and use prepared statements to prevent SQL injection
- [ ] Replace stored card details with a payment provider (e.g. Stripe Checkout)
- [ ] Unify the backend by moving account features from PHP/MySQL to Express with a single database
- [ ] Use official data sources or APIs where available, and cache results
- [ ] Make scrapers resilient: they depend on third-party page layouts and can break when those sites change

---

## 📄 License

Released under the MIT License. See [LICENSE](LICENSE).

© 2026 Bader Altalhi
