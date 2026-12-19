Crop Connect
Crop Connect is a full-stack agricultural e-commerce and decision-support platform built with React, Node.js, Express, MongoDB, FastAPI, and external weather, AI, image-detection, and messaging services.

Users can browse seeds, fertilizers, and farming tools; manage a cart; create an account; complete checkout; receive WhatsApp order notifications; view weather forecasts; detect plant diseases from images; and ask agriculture-related questions through an AI chatbot.

Project type: React | Node.js | Express | MongoDB | FastAPI | E-Commerce | Agricultural Technology

Live demo: https://crop-connect-v1-git-main-crop-connects-projects.vercel.app/

1. Overview
Crop Connect combines a retail workflow with practical farming assistance:

Search and browse agricultural products by category.
View product details and similar products.
Maintain a persistent browser cart.
Register and sign in with a form or Google OAuth.
Enter a delivery address and place an order.
Select a displayed payment category and receive an order confirmation.
Check a three-day weather forecast.
Upload a plant image for disease detection.
Ask the chatbot agriculture-related questions.
The application is divided into a React frontend, an Express/MongoDB API, and a FastAPI chatbot service:

React frontend: crop-connect-fe/
Express backend: crop-connect-be/
Plant chatbot API: crop-connect-be/uploads/chat.py
Crop Connect is primarily a working prototype and learning project. It is not yet a production-ready agricultural marketplace.

2. Problem Statement
Farmers and agricultural consumers often need to use separate systems for purchasing farming supplies, checking weather, identifying plant diseases, obtaining treatment guidance, and keeping track of orders.

Crop Connect addresses this fragmentation by providing:

A centralized agricultural product catalog.
A cart and checkout workflow.
Basic weather planning data.
Remote plant-disease image analysis.
A mapping of detected diseases to basic treatments and pesticide guidance.
An agriculture-specific conversational assistant.
WhatsApp order confirmation.
Research gaps
The repository does not include formal user research or a published evaluation study. It does not provide:

User-adoption or usability measurements.
Disease-model training details or accuracy measurements.
Comparative benchmarks against existing marketplaces or diagnosis models.
API, database, or concurrent-user performance results.
A complete real-payment or inventory-management workflow.
A formal agricultural advisory safety policy.
Automated test evidence for all user flows.
3. Objectives
The main objectives of Crop Connect are:

Build a usable agricultural e-commerce interface.
Organize products into seeds, fertilizers, and tools.
Implement cart persistence and quantity management.
Support email/password and Google authentication.
Create a multi-step checkout and order-confirmation workflow.
Send order confirmations through WhatsApp.
Integrate a three-day weather forecast.
Provide image-based plant-disease detection.
Provide agriculture-related chatbot assistance.
Keep frontend and backend responsibilities separated.
Provide a foundation that can be extended into a production marketplace.
4. Key Features
Shopping and catalog
Home page with best-seller products.
Separate seeds, fertilizer, and tools categories.
Product detail pages.
Category-based similar-product recommendations.
Randomized similar-product selection.
Cart modal with quantity and item controls.
Persistent cart storage in browser localStorage.
Authentication
Email/password signup.
Password hashing with bcrypt.
Email/password login.
JWT generation.
Google OAuth login.
Shared React authentication state.
Checkout
Delivery name, mobile, address, area, town, state, and pincode fields.
Client-side address, mobile, pincode, and required-field validation.
HERE address autocomplete.
Payment-method selection UI.
Order review.
Random order-number generation.
Estimated delivery date three days after checkout.
MongoDB order storage.
WhatsApp order confirmation.
Weather
City-based WeatherAPI forecast.
Three-day forecast.
Maximum and minimum temperature.
Weather condition and icon.
Plant disease detection
Plant-image upload and preview.
Roboflow remote inference.
Detected disease-name display.
Local treatment guidance.
Pesticide recommendation or default recommendation.
AI chatbot
A fixed chat panel on the plant-detection page.
Agriculture-related question validation.
Groq-hosted llama-3.1-8b-instant response generation.
Markdown-formatted answers.
Rejection of unrelated questions.
5. Screenshots & Demo
Live demo: https://crop-connect-v1-git-main-crop-connects-projects.vercel.app/

The screenshots below show the implemented home, catalog, and checkout flows.

Home page
The landing page presents the Crop Connect brand, main navigation, cart controls, user controls, and the primary farming-services call to action.

Crop Connect home page with a farming hero image

Product categories and best sellers
The home page groups the catalog into seeds, chemicals/fertilizers, and farming tools. It also highlights the best-seller collection.

Crop Connect product categories and best sellers

Seeds catalog
The seeds page displays the available seed products with descriptions, prices, and add-to-cart actions.

Crop Connect seeds catalog

Shipping and order summary
The first checkout step collects the delivery address and displays a live order summary with quantity, price, subtotal, delivery charge, and total amount.

Crop Connect shipping information and order summary

Order review
The review step summarizes the selected products, payment method, estimated delivery date, and total amount before confirmation.

Crop Connect order review

Order confirmation
After confirming the order, Crop Connect displays the order number, order date, estimated delivery date, and a continue-shopping action.

Crop Connect order confirmation

6. System Architecture
                         ┌──────────────────────┐
                         │      React SPA       │
                         │  Crop Connect UI     │
                         │  Cart, Auth, Routes  │
                         └──────────┬───────────┘
                                    │ REST/HTTP
                 ┌──────────────────┼───────────────────┐
                 │                  │                   │
                 v                  v                   v
       ┌─────────────────┐  ┌─────────────────┐ ┌────────────────┐
       │ Express API     │  │ External APIs   │ │ AI/Detection   │
       │ Auth, Products  │  │ Weather, HERE   │ │ Roboflow       │
       │ Orders, Twilio  │  │ Google OAuth    │ │ Groq/FastAPI   │
       └────────┬────────┘  └─────────────────┘ └────────────────┘
                │
                v
       ┌─────────────────┐
       │ MongoDB         │
       │ Users, Products │
       │ Orders          │
       └─────────────────┘
Main components
Component	Responsibility
React application	Page routing, UI rendering, shared cart and authentication state
CartContext	Add, remove, update, and persist cart items
AuthContext	Track the frontend authenticated state
Express application	Start the API and register route groups
Mongoose models	Define user, product, and order structures
Product routes	CRUD operations and bulk product import
Auth routes	Signup, login, and Google login
Order route	Save customer orders
Twilio route	Send order notifications through WhatsApp
WeatherAPI integration	Return city-based weather forecasts
HERE integration	Provide address autocomplete
Roboflow integration	Detect diseases from uploaded plant images
FastAPI chatbot	Validate agriculture questions and generate answers
7. Technology Stack
Area	Technology
Frontend framework	React 18
Frontend build tooling	Create React App / react-scripts
Routing	React Router 6
UI	Bootstrap 5, React Bootstrap, Font Awesome
HTTP client	Axios
Authentication UI	Google OAuth React
Markdown rendering	react-markdown
Backend runtime	Node.js
Backend framework	Express
Database	MongoDB
ODM	Mongoose
Password hashing	bcryptjs
Tokens	JSON Web Token
Messaging	Twilio WhatsApp
Weather	WeatherAPI
Address autocomplete	HERE Search API
Disease detection	Roboflow hosted inference
Chatbot API	FastAPI, Uvicorn
Language model	Groq LLM API
Python dependencies	Groq SDK, python-dotenv
Testing libraries	React Testing Library, Jest
8. Project Structure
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
Important files
File	Purpose
crop-connect-fe/src/App.js	Frontend route definitions
crop-connect-fe/src/context/CartContext.js	Cart state and localStorage persistence
crop-connect-fe/src/context/AuthContext.js	Frontend authentication state
crop-connect-fe/src/components/Checkout/Check.jsx	Checkout and order workflow
crop-connect-fe/src/components/pred/det.jsx	Plant-disease detection
crop-connect-fe/src/components/pred/chatbot.jsx	Chatbot UI
crop-connect-be/app.js	Express middleware and route registration
crop-connect-be/config/db.js	MongoDB connection
crop-connect-be/routes/auth.js	Authentication routes
crop-connect-be/routes/productRoutes.js	Product CRUD API
crop-connect-be/routes/orderRoutes.js	Order creation API
crop-connect-be/routes/whatRoutes.js	WhatsApp notification API
crop-connect-be/uploads/chat.py	FastAPI chatbot service
9. Installation & Setup
Prerequisites
Node.js and npm
MongoDB or a MongoDB Atlas connection
Python 3.11 recommended for the chatbot
API accounts for any external service you intend to use:
WeatherAPI
HERE
Google OAuth
Roboflow
Twilio
Groq
Frontend
cd crop-connect-fe
npm install
npm start
The development server normally runs at:

http://localhost:3000
Backend
cd crop-connect-be
npm install
npm start
The Express server normally runs at:

http://localhost:5000
Wait for MongoDB connected and Server running on port 5000 before using the frontend. If the browser reports ERR_CONNECTION_REFUSED on port 5000, check the backend terminal for a startup error. Verify that http://localhost:5000/api/products/ returns the catalog before retrying checkout.

Chatbot API
cd crop-connect-be/uploads
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn chat:app --host 0.0.0.0 --port 8000
10. Environment Configuration
Create or update crop-connect-be/.env:

MONGO_URI=your_mongodb_connection_string
PORT=5000
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
GROQ_API_KEY=your_groq_api_key
Set REACT_APP_API_BASE_URL in crop-connect-fe/.env. The checked-in setting uses the hosted API. To run against your local backend, use the setting below and restart the frontend:

REACT_APP_API_BASE_URL=http://localhost:5000
Before deployment, move frontend-visible third-party keys out of source code and replace them with backend proxy endpoints or secure deployment settings.

Important current-security items:

Existing API keys and credentials must be revoked and replaced if they were ever committed or shared.
The JWT secret should be moved into environment configuration.
Google OAuth tokens should be cryptographically verified.
The chatbot CORS policy should be restricted to approved frontend origins.
The MongoDB and Twilio credentials should never be committed to Git.
11. Running the Application
Start the services in separate terminals:

Start MongoDB or configure MongoDB Atlas.
Start the Express backend.
Start the React frontend.
Optionally start the FastAPI chatbot service.
For a typical local flow:

Terminal 1: MongoDB/Atlas connection
Terminal 2: cd crop-connect-be && npm start
Terminal 3: cd crop-connect-fe && npm start
Terminal 4: cd crop-connect-be/uploads && uvicorn chat:app --port 8000
Open http://localhost:3000 and navigate through the application.

Typical user flow:

Open the home page.
Browse a product category.
View product details.
Add products to the cart.
Sign in or register.
Proceed to checkout.
Enter delivery details and select a payment category.
Review and place the order.
Visit the weather or plant-detection feature.
12. API Documentation
Crop Connect currently exposes REST endpoints through Express and a FastAPI chatbot endpoint.

Express API
Base URL:

http://localhost:5000
Authentication
Method	Endpoint	Purpose
POST	/api/auth/signup	Create a user
POST	/api/auth/login	Authenticate and return a JWT
POST	/api/auth/google	Authenticate or create a Google user
Products
Method	Endpoint	Purpose
POST	/api/products	Create a product
GET	/api/products	List products
GET	/api/products/:id	Get a product
PUT	/api/products/:id	Update a product
DELETE	/api/products/:id	Delete a product
POST	/api/products/bulk_import	Bulk import products
Orders
Method	Endpoint	Purpose
POST	/api/orders	Create an order
WhatsApp
Method	Endpoint	Purpose
POST	/api/twilio/send-whatsapp	Send an order confirmation through WhatsApp
FastAPI chatbot
Default URL:

http://localhost:8000
Method	Endpoint	Purpose
GET	/	Health/root response
POST	/ask	Validate an agriculture question and generate an answer
Example request:

{
  "text": "How can I prevent tomato leaf blight?"
}
Example response:

{
  "question": "How can I prevent tomato leaf blight?",
  "answer": "Use disease-resistant varieties, improve air circulation, avoid overhead watering, and follow local agricultural guidance."
}
13. Dataset & Data Sources
Product data
The repository contains a local product catalog with 37 entries in:

crop-connect-fe/src/components/data/products.json
This file is not the active source for every frontend screen. Category pages and the home page fetch products from MongoDB through the Express API.

Application data
MongoDB stores:

Users.
Products.
Orders.
Browser localStorage stores:

Cart items.
Authentication token.
Logged-in email address.
External data sources
WeatherAPI provides forecast data.
HERE provides address suggestions.
Google OAuth provides authentication identity data.
Roboflow provides plant-disease inference.
Groq provides chatbot language-model responses.
Twilio provides WhatsApp message delivery.
No formal plant-disease training dataset or benchmark dataset is stored in this repository.

14. Methodology & Implementation
Step 1: Load product catalog
The frontend calls the Express product endpoint and filters returned records by category or tag.

Step 2: Manage application state
React contexts manage:

Authentication state.
Cart items.
Quantity changes.
Cart persistence.
Step 3: Authenticate users
The signup and login flows send credentials to Express.

Passwords are hashed with bcrypt before storage. Login returns a JWT with a one-hour expiration.

Google OAuth is handled by the frontend and the backend creates or retrieves a matching user.

Step 4: Process cart totals
Product prices are parsed from strings such as "₹150 per kg".

The cart calculates quantity-adjusted totals and an optional delivery fee.

Step 5: Complete checkout
Checkout validates the delivery fields and mobile/pincode formats.

Customers enter the delivery address directly in the shipping form.

The backend creates an order and Twilio sends a WhatsApp notification.

Step 6: Retrieve weather
WeatherAPI is queried with the selected city and a three-day forecast horizon.

Step 7: Detect plant disease
An uploaded image is encoded as multipart/form-data and sent to a Roboflow endpoint.

The first returned prediction is treated as the detected disease class. The application maps that class to local treatment and pesticide recommendations.

Step 8: Generate chatbot responses
The FastAPI chatbot sends the question to Groq with:

A validation prompt for agricultural relevance.
An agriculture-expert response prompt.
Temperature 0 for validation.
Temperature 0.5 for response generation.
A response token limit of 700.
15. Results & Evaluation
Implemented measurements
The current project implements or defines the following measurable values:

Metric	Value
Frontend routes	10 including fallback
Express route groups	4
MongoDB data models	3
Local product JSON entries	37
Weather forecast horizon	3 days
Estimated delivery	3 days after order
Free delivery threshold	₹1,000
Standard delivery charge	₹50
JWT lifetime	1 hour
Chatbot response token limit	700
Build validation
The React frontend production build was verified and completed successfully.

Produced bundle sizes:

Bundle	Size
Main JavaScript	177.08 KB gzip
Main CSS	57.65 KB gzip
Additional JavaScript chunk	1.78 KB gzip
The build reports:

Placeholder or invalid anchor warnings.
A missing iframe title warning.
No compilation failure.
Backend JavaScript syntax checks also completed successfully.

Evaluation not yet implemented
The repository does not currently report:

Plant-disease accuracy.
Precision or recall.
F1-score.
Confusion matrices.
Chatbot relevance accuracy.
Checkout completion rate.
API latency.
Database latency.
WhatsApp delivery success rate.
Concurrent-user capacity.
Lighthouse performance or accessibility score.
16. Limitations
Payment methods are displayed as UI choices; no real payment gateway is integrated.
Protected Express routes do not currently use authentication middleware.
The JWT secret is not environment-based.
Google OAuth tokens require stronger server-side verification.
API keys must not remain in frontend source code or committed environment files.
Product prices are stored as strings instead of numeric price fields.
There is no inventory or stock-management subsystem.
There is no seller or administrator dashboard.
There is no discount, tax, refund, or inventory reservation workflow.
Similar products are selected randomly rather than through a recommendation model.
Disease recommendations are static mappings and are not medically validated.
The chatbot may produce inaccurate or hallucinated agriculture information.
The chatbot has no persistent conversation history or confidence reporting.
The disease API uses the first prediction only.
External API failures do not have fully centralized retry and fallback mechanisms.
CORS is broad on the Express and FastAPI services.
Order status is stored only as a basic status string.
There is no order-history API or user order-history page.
Frontend checkout can be reached only if the React authentication state is true.
Backend endpoints do not independently enforce the same frontend authentication rules.
Automated test coverage is limited.
The crop-connect-be test script is currently a placeholder.
No license file is present.
No hosted demo or screenshots are committed.
17. Future Scope
Potential improvements include:

Integrate Razorpay, Stripe, or another real payment provider.
Add server-side authentication middleware and role-based authorization.
Move all secrets and API keys to secure environment or secret-manager configuration.
Convert product prices to numeric fields with currency and unit metadata.
Add stock quantities and inventory reservation.
Add seller and administrator management.
Add order history and order-status tracking.
Improve address validation and delivery-cost calculation.
Add taxes, discounts, coupons, refunds, and invoices.
Implement a labeled disease-classification dataset and publish model metrics.
Add confidence thresholds to plant-disease predictions.
Add expert-reviewed agricultural safety guidance.
Add citations or retrieval grounding to chatbot responses.
Add conversation history and rate limiting.
Add retry, timeout, and fallback handling for external APIs.
Restrict CORS and configure explicit production origins.
Centralize environment configuration and API base URLs.
Add unit tests for reducers and utility functions.
Add API integration tests using a test MongoDB database.
Add Playwright or Cypress end-to-end tests.
Add CI/CD for build, test, and deployment.
Add Docker and deployment documentation.
Improve mobile responsiveness and accessibility.
Replace placeholder links and add missing iframe titles.
Add screenshots and a hosted demo.
Add a project license and contributor policy.
18. Contributing
Contributions are welcome after contribution rules and security requirements are formally established.

Recommended workflow:

Fork or clone the repository.
Create a focused feature or fix branch.
Install frontend and backend dependencies.
Configure environment variables locally.
Keep third-party credentials out of commits.
Make a small, focused code change.
Run the frontend production build.
Run backend syntax checks or relevant tests.
Manually test the affected user flow.
Run git diff --check.
Update this README if setup, APIs, dependencies, or behavior change.
Submit a pull request with validation and limitations.
Change guidelines
For authentication or order changes:

Verify server-side authorization.
Protect sensitive data.
Test success and failure paths.
Avoid logging credentials or tokens.
For product or cart changes:

Test quantity updates.
Test empty carts.
Test price calculation.
Test cart persistence.
For disease-detection changes:

Test image upload failures.
Test API failures.
Test unknown classes.
Add confidence handling.
Do not present static pesticide guidance as a substitute for local expert advice.
For chatbot changes:

Test agricultural and non-agricultural prompts.
Test API timeout and error responses.
Keep prompts narrowly focused.
Avoid sending secrets or personal data to the model.
19. License
No license file is currently included in this repository.

Until a license is added, users should not assume that the code may be redistributed, modified, or included in another project.

The project maintainers should add an appropriate license, such as MIT or Apache-2.0, before public redistribution.

20. Authors & Acknowledgements
Authors
The repository does not currently include formal author or maintainer metadata.

Contributors should be credited through Git history and a future contributor or maintainer section.

Acknowledgements
This project uses concepts and services from:

React and Create React App.
Node.js and Express.
MongoDB and Mongoose.
Groq and FastAPI.
Roboflow plant-disease inference.
WeatherAPI.
HERE Maps Search and Autocomplete.
Google OAuth.
Twilio WhatsApp messaging.
Bootstrap and Font Awesome.
Open-source JavaScript and Python package ecosystems.
