# KrishiSaarthi Backend Documentation

## 1. Overview

The backend is built as a Django REST API service that powers the KrishiSaarthi agricultural platform. It exposes JSON APIs under `/api/*`, handles authentication, integrates custom AI/ML features, manages marketplace and community data, and logs user activity.

The backend combines two storage approaches:
- **SQLite**: used by Django for internal app settings and default database configuration, although the app does not use Django ORM models for main user/application data.
- **MongoDB**: used for the main application data store, including users, products, orders, AI reports, soil reports, and activity logs.

## 2. Technology stack and why it was chosen

### Django + Django REST Framework
- **Used in**: full backend framework.
- **Why**: provides a stable, mature web server and API toolkit with built-in request handling, view classes, middleware, and security helpers.
- **Key benefit**: DRF simplifies API development and allows centralized authentication, permissions, and serialization behavior.

### MongoDB with PyMongo
- **Used in**: application data persistence.
- **Why**: flexible document storage fits the app's dynamic user profiles, marketplace listings, AI reports, and soil analysis documents.
- **Key benefit**: easy storage of nested JSON-like documents without fixed schema migrations.

### JWT Authentication with python-jose and bcrypt
- **Used in**: secure user login and auth flow.
- **Why**: JWT tokens are a good fit for stateless API authentication used by the frontend.
- **Key benefit**: token-based auth enables mobile/web clients to authenticate once and reuse a bearer token.
- **Password hashing**: bcrypt is used to safely store passwords.

### CORS headers
- **Used in**: `django-cors-headers`.
- **Why**: frontend and backend are separate, so the browser needs CORS enabled for API calls during development.
- **Key detail**: `CORS_ALLOW_ALL_ORIGINS = True` is configured for development convenience.

### Machine Learning and AI libraries
- **Used in**: ML-powered fertilizer recommendations, soil image prediction, report extraction, and RAG assistant.
- **Packages**: `scikit-learn`, `joblib`, `pandas`, `numpy`, `lightgbm`, `sentence-transformers`, `chromadb`, `google-genai`, `openai`.
- **Why**: these packages support model loading, data transformation, embedding-based retrieval, and LLM integration.

### OCR and document parsing
- **Used in**: `pytesseract`, `opencv-python-headless`, `PyPDF2`, `pdf2image`, `Pillow`.
- **Why**: to read soil lab report images and PDF files and convert them into structured data.

## 3. Core backend architecture

### 3.1 `krishisarthi/settings.py`
- Responsible for project configuration.
- Defines installed apps, middleware, database config, REST framework defaults, and MongoDB connection settings.
- Uses `python-dotenv` to load secrets from `.env`.
- Sets `DEFAULT_AUTHENTICATION_CLASSES` to `accounts.authentication.MongoDBAuthentication`.
- Sets `DEFAULT_PERMISSION_CLASSES` to `IsAuthenticated` by default.

### 3.2 `krishisarthi/urls.py`
- All API endpoints are grouped here.
- Main API routes:
  - `/api/auth/` → accounts authentication routes.
  - `/api/marketplace/` → product and order management.
  - `/api/community/` → posts, comments, trending topics.
  - `/api/assistant/` → AI assistant endpoint.
  - `/api/dashboard/` → analytics and dashboard data.
  - `/api/ai/` → fertilizer recommendation and soil extraction.

### 3.3 Database helper in `krishisarthi/db.py`
- A singleton-style MongoDB client is created with `pymongo.MongoClient`.
- Uses `tlsCAFile=certifi.where()` to ensure secure MongoDB SSL/TLS connection.
- The helper returns a single `db` instance to every view that needs it.

## 4. Authentication and user management

### 4.1 `accounts/views.py`
- `RegisterView` handles user signup.
  - Accepts `email`, `password`, `full_name`, `role`.
  - Supports `vendor` role with additional fields `shop_name` and `location`.
  - Validates unique email and creates a MongoDB user document.
  - Generates a JWT access token and returns it to the frontend.
- `LoginView` handles login.
  - Validates credentials against the `users` MongoDB collection.
  - Returns a fresh JWT with user details.

### 4.2 `accounts/utils.py`
- `hash_password()` uses bcrypt for hashing.
- `verify_password()` checks user-submitted password against the stored hash.
- `create_access_token()` issues JWTs using `python-jose` and the Django secret key.
- `get_user_from_token()` decodes the JWT and loads the user record from MongoDB.

### 4.3 `accounts/authentication.py`
- Provides `MongoDBAuthentication` for DRF.
- Extracts bearer tokens from request headers.
- Uses `get_user_from_token()` to authenticate the user.
- Wraps MongoDB user data inside a `MongoUser` object so DRF can use it like a normal authenticated user.

## 5. AI and assistant functionality

### 5.1 `assistant/views.py`
- Implements the conversational AI assistant endpoint at `/api/assistant/ask/`.
- Uses two layers of response logic:
  1. **RAG engine**: queries a retrieval-augmented generation module for a precise answer.
  2. **Knowledge base fallback**: if RAG fails, it uses hard-coded agricultural advice for fertilizer, soil, pests, crops, irrigation, and markets.
- Maintains a lightweight keyword-matching engine to return quick advice when needed.
- Logs user assistant usage into MongoDB `activity_log`.
- `AssistantStatusView` reports whether the AI engine is ready, loading, or offline.

### 5.2 RAG lazy loading
- The RAG engine is loaded lazily on first use by importing `ml.rag.rag_engine.RAGEngine`.
- This prevents slow startup times at Django boot and keeps the app responsive until the AI is needed.
- A background warmup thread can load the sentence transformer and Chroma vector store without blocking other requests.

## 6. AI engine app (`ai_engine`)

### 6.1 Fertilizer recommendation (`ai_engine/views.py`)
- Endpoint: `POST /api/ai/recommendation/`
- Requires authentication.
- Loads model artifacts from `ml/fertilizer_model (1).pkl`, `ml/feature_encoders.pkl`, and `ml/target_encoder.pkl`.
- Accepts soil and crop parameters from the frontend and transforms them into a DataFrame.
- Adds engineered features such as `NPK_Ratio`, `Moisture_Rain_Interaction`, and `Climate_Stress`.
- Encodes categorical columns using saved encoders.
- Predicts fertilizer choice and confidence using a pre-trained ML model.
- Computes dosage using a formula based on ideal crop NPK requirements and current soil levels.
- Saves the recommendation into MongoDB `ai_reports` and logs into `activity_log`.
- Also attempts to fetch related marketplace products based on fertilizer matching.

### 6.2 Soil image prediction and document extraction (`ai_engine/extraction_views.py`)
- Endpoint: `POST /api/ai/extract-soil-image/`
  - Accepts a soil image file.
  - Uses `soil.soil_predictor.SoilPredictor` to predict soil parameters.
  - Converts results into form values for fertilizer recommendation.
  - Persists a soil report.
- Endpoint: `POST /api/ai/extract-soil-document/`
  - Accepts an image or PDF document.
  - Uses `document_extractor.extractor.DocumentExtractor` for OCR.
  - Uses `soil.soil_report_extractor.parser.SoilReportParser` to parse extracted text.
  - Converts parsed soil data into fertilizer form values.
  - Persists the parsed soil report.
- Endpoint: `GET /api/ai/soil-reports/`
  - Returns saved soil reports for the authenticated user.

## 7. Marketplace app

### 7.1 `marketplace/urls.py`
- Routes for product list, product details, vendor inventory, orders, and vendor analytics.

### 7.2 `marketplace/views.py`
- `ProductListView`
  - Public product browsing with category filtering, full-text search, pagination, and vendor-only posting.
- `VendorInventoryView`
  - Vendor-specific inventory management: listing, updating stock, and deleting products.
- `VendorAnalyticsView`
  - Seller analytics: total products, total orders, revenue, category breakdown, recent activity.
- `VendorOrderListView`
  - Vendor order history and update operations.
- `ProductDetailView`
  - Product detail retrieval.
- `OrderListView`
  - Buyer order history and placing new orders.
- Permissions ensure only vendors/admins can modify listings while buyers can place orders.

## 8. Community app

### 8.1 `community/urls.py`
- Routes include posts, create, trending topics, top contributors, likes, comments, and ping.
- This app provides social engagement features for the farming community.
- The views are built around community-generated content and interactions.

## 9. Dashboard app

- The dashboard app is designed to surface analytics and admin views.
- It is included in `INSTALLED_APPS` and mounted at `/api/dashboard/`.
- It likely aggregates activity and marketplace insights for management or admin users.

## 10. Data flow and request lifecycle

### Example: user login flow
1. User sends credentials to `/api/auth/login/`.
2. Backend verifies the user using `accounts.utils.verify_password()`.
3. Backend issues a JWT using `create_access_token()`.
4. Frontend stores the token and sends it in the `Authorization: Bearer <token>` header.
5. Each secured request passes through `MongoDBAuthentication` which validates the JWT and loads the MongoDB user.

### Example: fertilizer recommendation flow
1. Frontend sends soil/crop data to `/api/ai/recommendation/`.
2. Backend loads ML artifacts and preprocesses the input.
3. The model predicts fertilizer and dosage.
4. The result is saved to `ai_reports` and returned to the client.
5. The frontend can use related marketplace products to complete the farming workflow.

### Example: assistant query flow
1. User asks a farming question at `/api/assistant/ask/`.
2. Backend first tries the retrieval-based RAG engine.
3. If RAG is unavailable or returns nothing, the fallback knowledge base answers the query.
4. The backend logs the query in `activity_log`.

## 11. Why this architecture matters

### Separation of concerns
- Django handles request management, routing, middleware, authentication, and API plumbing.
- MongoDB stores flexible business data without forcing rigid SQL schema changes.
- ML modules are kept separate in `ml/` to isolate experimental code from the API layer.
- The assistant app is decoupled from the fertilizer recommendation engine but can share user activity context.

### Scalability and flexibility
- MongoDB allows product, report, and activity schemas to evolve quickly.
- JWT authentication scales well for frontend clients and mobile apps.
- Lazy loading the RAG engine avoids high startup cost and only loads expensive AI dependencies when needed.

### Real-world tradeoffs
- Using MongoDB over Django ORM gives flexibility but requires explicit ObjectId handling.
- HTTP-based REST APIs are easy for the React frontend to consume and debug.
- The backend is optimized for development and proof-of-concept deployment; production would need stricter CORS, better secret management, and stronger CSRF/HTTPS controls.

## 12. Key files to remember

- `backend/krishisarthi/settings.py`
- `backend/krishisarthi/urls.py`
- `backend/krishisarthi/db.py`
- `backend/accounts/views.py`
- `backend/accounts/authentication.py`
- `backend/accounts/utils.py`
- `backend/assistant/views.py`
- `backend/ai_engine/views.py`
- `backend/ai_engine/extraction_views.py`
- `backend/marketplace/views.py`
- `backend/marketplace/urls.py`
- `backend/requirements.txt`

## 13. Mentoring talking points

When explaining this backend, emphasize:
- It is a **Django REST API** with **JWT auth** and **custom MongoDB user storage**.
- It uses **PyMongo** instead of Django ORM for the main application data.
- The platform integrates **AI/ML features** for fertilizer recommendation and soil analysis.
- The assistant uses a **RAG model** plus a fallback **keyword knowledge base**.
- The marketplace supports **vendors** and **buyers**, while the community app supports **social engagement**.
- It is designed for developer agility, not hardened production; that means easier feature development but extra care is needed before deployment.
'@
Set-Content -Path 'e:\krishiplan-main\krishiplan-main\backend\BACKEND_DOCUMENTATION.md' -Value $content -Encoding utf8