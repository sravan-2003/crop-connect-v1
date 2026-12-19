# 🌾 Crop Connect

Crop Connect is a full-stack agricultural e-commerce and decision-support platform built with React, Node.js, Express, MongoDB, FastAPI, and external weather, AI, image-detection, and messaging services.

Users can browse seeds, fertilizers, and farming tools, manage a shopping cart, complete checkout, receive WhatsApp order confirmations, view weather forecasts, detect plant diseases from images, and ask agriculture-related questions through an AI chatbot.

**Live Demo:** [Crop Connect](https://crop-connect-v1-git-main-crop-connects-projects.vercel.app/)

---

## 1. Overview

Crop Connect combines a retail workflow with practical farming assistance:

- Search and browse agricultural products by category.
- View product details and similar products.
- Maintain a persistent shopping cart.
- Register and sign in using email/password or Google OAuth.
- Enter a delivery address and place an order.
- Select a payment category and receive order confirmation.
- Check a three-day weather forecast.
- Upload plant images for disease detection.
- Ask agriculture-related questions through an AI chatbot.

The application consists of three main services:

- React frontend: `crop-connect-fe/`
- Express backend: `crop-connect-be/`
- FastAPI chatbot: `crop-connect-be/uploads/chat.py`

Crop Connect is a functional prototype with scope for further development into a production-ready agricultural marketplace.

## 2. Problem Statement

Farmers and agricultural consumers often rely on multiple platforms for purchasing farming supplies, checking weather conditions, identifying plant diseases, obtaining treatment guidance, and managing orders.

Crop Connect addresses this fragmentation by providing:

- A centralized agricultural product catalog.
- An integrated cart and checkout workflow.
- Weather-based farming assistance.
- Image-based plant disease identification.
- Basic disease treatment guidance.
- An agriculture-specific AI conversational assistant.
- WhatsApp order confirmations.

## 3. Objectives

- Develop a user-friendly agricultural e-commerce platform.
- Organize products into seeds, fertilizers, and farming tools.
- Implement persistent cart and quantity management.
- Support email/password and Google authentication.
- Implement a multi-step checkout workflow.
- Send order confirmations through WhatsApp.
- Integrate real-time weather forecast services.
- Provide AI-assisted plant disease detection.
- Develop an agriculture-specific conversational assistant.
- Maintain a modular frontend and backend architecture.
- Establish a foundation for a scalable agricultural marketplace.

## 4. Key Features

### 🛒 Agricultural E-Commerce

- Agricultural product catalog.
- Dedicated categories for seeds, fertilizers, and tools.
- Best-selling product recommendations.
- Detailed product pages.
- Similar product recommendations.
- Shopping cart with quantity management.
- Persistent cart storage using browser localStorage.

### 🔐 User Authentication

- Email and password registration.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Google OAuth login.
- Shared React authentication state.

### 📦 Checkout and Order Management

- Multi-step checkout process.
- Delivery address collection.
- HERE API-based address autocomplete.
- Mobile number and pincode validation.
- Payment-method selection interface.
- Order review and confirmation.
- Automatic order-number generation.
- Estimated delivery date calculation.
- MongoDB-based order storage.
- WhatsApp order notifications using Twilio.

### 🌦️ Weather Forecast

- City-based weather search.
- Three-day weather forecast.
- Maximum and minimum temperature.
- Weather conditions and icons.
- WeatherAPI integration.

### 🌱 Plant Disease Detection

- Plant image upload and preview.
- Roboflow-hosted disease inference.
- Automated disease identification.
- Disease-specific treatment guidance.
- Basic pesticide recommendations.

### 🤖 AI Agricultural Chatbot

- Agriculture-specific conversational assistant.
- Agricultural question validation.
- Groq-powered LLaMA 3.1 8B Instant model.
- FastAPI-based chatbot backend.
- Markdown-formatted responses.
- Rejection of unrelated questions.

## 5. Screenshots & Demo

**Live Demo:** [Launch Crop Connect](https://crop-connect-v1-git-main-crop-connects-projects.vercel.app/)

### Home Page

The landing page presents the Crop Connect brand, navigation, shopping cart, user controls, and farming services.

<!-- ![Home Page](docs/screenshots/01-home-hero.png) -->

### Product Categories

Products are organized into seeds, fertilizers, and agricultural tools, along with featured best-selling products.

<!-- ![Product Categories](docs/screenshots/02-product-categories.png) -->

### Seeds Catalog

The seeds catalog displays products with descriptions, prices, and add-to-cart functionality.

<!-- ![Seeds Catalog](docs/screenshots/03-seeds-catalog.png) -->

### Shipping and Order Summary

The checkout interface collects delivery information and displays product quantities, prices, delivery charges, and the total amount.

<!-- ![Checkout](docs/screenshots/04-checkout-shipping.png) -->

### Order Review

Users can review their selected products, payment method, estimated delivery date, and total amount before placing an order.

<!-- ![Order Review](docs/screenshots/05-order-review.png) -->

### Order Confirmation

The confirmation page displays the order number, order date, estimated delivery date, and a continue-shopping action.

<!-- ![Order Confirmation](docs/screenshots/06-order-confirmed.png) -->

> Add the screenshot files to `docs/screenshots/` and uncomment the image references to display them.

## 6. System Architecture

```mermaid
flowchart TD
    A[React Frontend] --> B[Node.js and Express API]
    A --> C[External APIs]
    A --> D[AI Services]

    B --> E[Authentication]
    B --> F[Product Management]
    B --> G[Order Management]
    B --> H[Twilio WhatsApp]

    E --> I[(MongoDB)]
    F --> I
    G --> I

    C --> J[WeatherAPI]
    C --> K[HERE Address API]
    C --> L[Google OAuth]

    D --> M[Roboflow Disease Detection]
    D --> N[FastAPI Chatbot]
    N --> O[Groq LLM API]
```

### Main Components

| Component | Responsibility |
|---|---|
| React Application | UI rendering, routing, and frontend state management |
| CartContext | Cart operations and localStorage persistence |
| AuthContext | Frontend authentication state |
| Express API | Backend REST API and route management |
| Mongoose | MongoDB data modeling |
| Product Routes | Product CRUD operations |
| Authentication Routes | Signup, login, and Google authentication |
| Order Routes | Customer order storage |
| Twilio | WhatsApp order notifications |
| WeatherAPI | City-based weather forecasts |
| HERE API | Address autocomplete |
| Roboflow | Plant disease detection |
| FastAPI | Agricultural chatbot service |
| Groq | LLM-powered response generation |

## 7. Technology Stack

### Frontend

- React 18
- JavaScript
- HTML5
- CSS3
- Bootstrap 5
- React Bootstrap
- React Router
- Axios
- Font Awesome

### Backend

- Node.js
- Express.js
- FastAPI
- Python
- Uvicorn
- REST APIs

### Database

- MongoDB
- Mongoose
- Browser localStorage

### Authentication

- JSON Web Tokens (JWT)
- bcryptjs
- Google OAuth

### Artificial Intelligence

- LLaMA 3.1 8B Instant
- Groq LLM API
- Roboflow
- Prompt-based question validation

### External Integrations

- WeatherAPI
- HERE Search API
- Twilio WhatsApp API
- Google OAuth
- Roboflow API
- Groq API

### Development Tools

- Git
- GitHub
- npm
- Vercel
- Jest
- React Testing Library

## 8. Project Structure

```text
crop-connect-v1/
├── README.md
├── docs/
│   └── screenshots/
│       ├── 01-home-hero.png
│       ├── 02-product-categories.png
│       ├── 03-seeds-catalog.png
│       ├── 04-checkout-shipping.png
│       ├── 05-order-review.png
│       └── 06-order-confirmed.png
│
├── crop-connect-fe/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Checkout/
│   │   │   ├── Commons/
│   │   │   ├── Fertilizers/
│   │   │   ├── Home/
│   │   │   ├── Login/
│   │   │   ├── NoPage/
│   │   │   ├── Seeds/
│   │   │   ├── Tools/
│   │   │   ├── Weather/
│   │   │   ├── detais/
│   │   │   └── pred/
│   │   ├── context/
│   │   ├── App.js
│   │   ├── index.js
│   │   └── Images.jsx
│   ├── package.json
│   └── package-lock.json
│
└── crop-connect-be/
    ├── config/
    │   └── db.js
    ├── models/
    │   ├── Order.js
    │   ├── Product.js
    │   └── User.js
    ├── routes/
    │   ├── auth.js
    │   ├── orderRoutes.js
    │   ├── productRoutes.js
    │   └── whatRoutes.js
    ├── uploads/
    │   ├── chat.py
    │   └── requirements.txt
    ├── app.js
    ├── server.js
    ├── package.json
    └── package-lock.json
```

### Important Files

| File | Purpose |
|---|---|
| `src/App.js` | Frontend route definitions |
| `src/context/CartContext.js` | Cart state management |
| `src/context/AuthContext.js` | Authentication state |
| `Checkout/Check.jsx` | Checkout and order workflow |
| `pred/det.jsx` | Plant disease detection |
| `pred/chatbot.jsx` | Chatbot interface |
| `app.js` | Express middleware and routes |
| `config/db.js` | MongoDB connection |
| `routes/auth.js` | Authentication API |
| `routes/productRoutes.js` | Product management API |
| `routes/orderRoutes.js` | Order creation API |
| `routes/whatRoutes.js` | WhatsApp notification API |
| `uploads/chat.py` | FastAPI chatbot service |

## 9. Installation & Setup

### Prerequisites

Ensure the following are installed:

- Node.js
- npm
- Python 3.11 or a compatible version
- MongoDB or MongoDB Atlas
- Git

API credentials are required for the external services you intend to use.

### Frontend Setup

```bash
cd crop-connect-fe
npm install
npm start
```

The frontend runs at:

```text
http://localhost:3000
```

### Backend Setup

```bash
cd crop-connect-be
npm install
npm start
```

The backend runs at:

```text
http://localhost:5000
```

Ensure MongoDB is connected successfully before using the application.

### FastAPI Chatbot Setup

For Windows PowerShell:

```powershell
cd crop-connect-be/uploads
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn chat:app --host 0.0.0.0 --port 8000
```

The chatbot API runs at:

```text
http://localhost:8000
```

## 10. Environment Configuration

Create a `.env` file inside the backend directory:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
GROQ_API_KEY=your_groq_api_key
```

Create a `.env` file inside the frontend directory:

```env
REACT_APP_API_BASE_URL=http://localhost:5000
```

### Security Considerations

- Never commit API keys or credentials to GitHub.
- Add `.env` files to `.gitignore`.
- Rotate credentials that have previously been exposed.
- Move JWT secrets into secure environment configuration.
- Verify Google OAuth tokens on the backend.
- Restrict CORS to approved frontend origins.
- Use secure backend endpoints for private third-party API credentials.

## 11. Running the Application

Start the services in separate terminals.

### Terminal 1: Backend

```bash
cd crop-connect-be
npm start
```

### Terminal 2: Frontend

```bash
cd crop-connect-fe
npm start
```

### Terminal 3: Chatbot

```bash
cd crop-connect-be/uploads
uvicorn chat:app --port 8000
```

Open the application at:

```text
http://localhost:3000
```

### Typical User Workflow

1. Open the home page.
2. Browse agricultural products.
3. View product details.
4. Add products to the cart.
5. Register or sign in.
6. Proceed to checkout.
7. Enter delivery information.
8. Select a payment category.
9. Review and place the order.
10. Receive order confirmation.
11. Explore weather forecasting and plant disease detection.
12. Interact with the AI agricultural chatbot.

## 12. API Documentation

### Express API

Base URL:

```text
http://localhost:5000
```

### Authentication Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a new user |
| POST | `/api/auth/login` | Authenticate user and return JWT |
| POST | `/api/auth/google` | Google authentication |

### Product Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Retrieve all products |
| GET | `/api/products/:id` | Retrieve a specific product |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |
| POST | `/api/products/bulk_import` | Bulk import products |

### Order Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/orders` | Create an order |

### WhatsApp Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/twilio/send-whatsapp` | Send order confirmation |

### FastAPI Chatbot

Base URL:

```text
http://localhost:8000
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Root or health response |
| POST | `/ask` | Generate an agriculture-related response |

#### Example Request

```json
{
  "text": "How can I prevent tomato leaf blight?"
}
```

#### Example Response

```json
{
  "question": "How can I prevent tomato leaf blight?",
  "answer": "Use disease-resistant varieties, improve air circulation, avoid overhead watering, and follow local agricultural guidance."
}
```

## 13. Dataset & Data Sources

### Product Data

The repository includes a local product catalog containing 37 entries.

```text
crop-connect-fe/src/components/data/products.json
```

The main product catalog is retrieved from MongoDB through the Express backend.

### Application Data

MongoDB stores:

- User accounts.
- Product information.
- Customer orders.

Browser localStorage stores:

- Cart items.
- Authentication token.
- Logged-in user email.

### External Data Sources

| Source | Purpose |
|---|---|
| WeatherAPI | Weather forecasting |
| HERE API | Address suggestions |
| Google OAuth | User identity |
| Roboflow | Plant disease predictions |
| Groq | AI chatbot responses |
| Twilio | WhatsApp message delivery |

No formal plant disease training dataset or benchmark dataset is currently included in the repository.

## 14. Methodology & Implementation

### Step 1: Product Catalog Retrieval

The React frontend retrieves agricultural products from the Express backend and filters products according to their categories and tags.

### Step 2: Application State Management

React Context API manages authentication, cart items, quantities, and shopping cart persistence.

### Step 3: User Authentication

User credentials are submitted to the Express backend. Passwords are hashed using bcrypt before storage. Successful login returns a JWT with a one-hour expiration.

Google OAuth provides an alternative authentication mechanism.

### Step 4: Cart and Price Calculation

Product prices are extracted from their stored string values. The application calculates quantity-adjusted totals and applicable delivery charges.

### Step 5: Checkout and Order Processing

The checkout workflow validates delivery information, collects the payment category, and stores the order in MongoDB.

Twilio is used to send WhatsApp order confirmations.

### Step 6: Weather Forecasting

The application communicates with WeatherAPI to retrieve three-day forecasts based on the selected city.

### Step 7: Plant Disease Detection

Users upload plant images through the frontend. The images are transmitted to the Roboflow inference endpoint using multipart/form-data.

The application identifies the returned disease class and maps it to available treatment guidance.

### Step 8: AI Chatbot Response Generation

The FastAPI chatbot uses the Groq API to validate whether a question is related to agriculture.

Valid questions are forwarded to the LLaMA model for response generation.

Chatbot configuration:

- Model: LLaMA 3.1 8B Instant
- Validation temperature: 0
- Generation temperature: 0.5
- Maximum response tokens: 700

## 15. Results & Evaluation

### Implemented System Measurements

| Metric | Value |
|---|---|
| Frontend Routes | 10, including fallback |
| Express Route Groups | 4 |
| MongoDB Data Models | 3 |
| Local Product Entries | 37 |
| Weather Forecast Duration | 3 days |
| Estimated Delivery | 3 days |
| Free Delivery Threshold | ₹1,000 |
| Standard Delivery Charge | ₹50 |
| JWT Lifetime | 1 hour |
| Chatbot Response Limit | 700 tokens |

### Build Validation

The React production build completed successfully.

| Build Component | Gzip Size |
|---|---|
| Main JavaScript Bundle | 177.08 KB |
| Main CSS Bundle | 57.65 KB |
| Additional JavaScript Chunk | 1.78 KB |

Backend JavaScript syntax checks also completed successfully.

Known build warnings include placeholder links and a missing iframe title.

Formal evaluation of disease prediction accuracy, precision, recall, F1-score, chatbot relevance, API latency, usability, and concurrent-user capacity remains future work.

## 16. Limitations

- Real payment gateway integration is not currently implemented.
- Server-side authentication and authorization require further development.
- Google OAuth tokens require stronger backend verification.
- Product prices are currently stored as strings.
- Inventory management is not implemented.
- Seller and administrator dashboards are unavailable.
- Order tracking and order history require further development.
- Product recommendations are category-based rather than AI-driven.
- Plant disease recommendations use static mappings.
- Disease predictions require confidence-based evaluation.
- AI-generated agricultural responses may contain inaccuracies.
- Automated testing coverage is limited.
- External API failure handling requires improvement.
- Production security and CORS configurations require further hardening.

Plant disease predictions and treatment recommendations should not replace qualified agricultural expert advice.

## 17. Future Scope

- Real payment gateway integration using Razorpay or Stripe.
- Role-based authentication and authorization.
- Farmer, seller, and administrator dashboards.
- Inventory and stock management.
- Real-time order tracking.
- Personalized product recommendations.
- AI-assisted crop recommendations.
- Multilingual agricultural chatbot.
- Voice-based agricultural assistance.
- Advanced plant disease classification.
- Confidence-based disease prediction.
- Retrieval-Augmented Generation (RAG) for grounded agricultural responses.
- Integration with soil and IoT sensor data.
- Agricultural market price integration.
- Mobile application development.
- Docker-based deployment.
- CI/CD pipeline implementation.
- Automated unit, integration, and end-to-end testing.
- Improved accessibility and mobile responsiveness.

## 18. Contributing

Contributions are welcome after contribution rules and security requirements are formally established.

Recommended contribution workflow:

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Test the affected functionality.
5. Run the frontend production build.
6. Run relevant backend checks.
7. Update documentation if necessary.
8. Submit a pull request.

```bash
git checkout -b feature/your-feature-name
git add .
git commit -m "Add new feature"
git push origin feature/your-feature-name
```

Ensure that credentials, API keys, authentication tokens, and sensitive information are never included in commits.

## 19. License

No license file is currently included in this repository.

An appropriate open-source license may be added in the future. Until then, redistribution and reuse are subject to the repository owner's permission and applicable law.

## 20. Author & Acknowledgements

### Developer

**P. Sravan**

Integrated M.Tech in Computer Science and Engineering

Vellore Institute of Technology, Vellore

- GitHub: [sravan-2003](https://github.com/sravan-2003)

### Project Motivation

Growing up in an agricultural family, I observed the difficulties farmers face in accessing agricultural supplies, identifying crop diseases, and obtaining reliable farming information.

Crop Connect was developed to bring agricultural commerce, weather intelligence, plant disease detection, and AI-powered assistance together into a single accessible platform.

### Acknowledgements

- React
- Node.js
- Express.js
- MongoDB
- FastAPI
- Groq
- Roboflow
- WeatherAPI
- HERE Technologies
- Google OAuth
- Twilio
- Open-source developer community

---

**Crop Connect — Connecting Farmers, Technology, and Smarter Agriculture.**
