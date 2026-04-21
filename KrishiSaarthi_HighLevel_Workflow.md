# KrishiSaarthi High-Level Workflow

## Mermaid Diagram (Copy-paste to https://mermaid.live/ to generate PNG)

```mermaid
graph TD
    A[User Access<br/>Landing/Login] --> B{Authenticated?}
    B -->|No| C[Auth: Signup/Login<br/>JWT Token<br/>Roles: Farmer/Vendor/Admin]
    B -->|Yes| D[Dashboard<br/>Recent Activity<br/>Stats]
    
    D --> E[Core Modules]
    E --> F[AI Assistant<br/>RAG + Gemini<br/>Ask farming Qs]
    E --> G[Fertilizer Advisor<br/>Soil Upload/OCR<br/>ML Model Predict<br/>N-P-K Dosage]
    E --> H[Marketplace<br/>Browse/Orders<br/>Vendor Dashboard]
    E --> I[Community<br/>Posts/Comments<br/>Trending]
    
    G --> J[AI Reports Saved<br/>MongoDB]
    F --> K[Activity Log<br/>MongoDB]
    H --> L[Products/Orders<br/>MongoDB]
    I --> M[Posts/Interactions<br/>MongoDB]
    
    N[Backend APIs<br/>Django REST<br/>PyMongo] --> O[ML Services<br/>Scikit-Learn<br/>ChromaDB<br/>Tesseract OCR]
    P[Frontend React/Vite<br/>Tailwind] <--> N[REST APIs + CORS]
    
    style A fill:#f9f
    style P fill:#bbf
    style N fill:#bfb
    style O fill:#fbf
```

## How to Generate PNG:
1. Copy the Mermaid code above.
2. Go to https://mermaid.live/
3. Paste → Actions → Download PNG.

## High-Level Data Flow:
1. **Auth**: JWT via MongoDB users.
2. **AI/ML**: Soil image/doc → OCR/Parse → ML Predict → Recs saved.
3. **RAG Assistant**: Query ChromaDB + Gemini → Answer + Log.
4. **Marketplace/Community**: CRUD via APIs → MongoDB.
5. **Dashboard**: Aggregates analytics from all modules.

## Technologies Used

| Technology                  | Purpose |
|-----------------------------|---------|
| React 19 + Vite             | Interactive SPA frontend with fast development/HMR |
| Tailwind CSS v4             | Utility-first styling for responsive, modern UI |
| Django 4.2 + DRF            | RESTful API backend, routing, middleware, serialization |
| PyMongo + MongoDB           | Flexible NoSQL storage for dynamic docs (users/products/reports/logs) |
| JWT (python-jose + bcrypt)  | Stateless auth tokens + secure password hashing |
| Google Gemini 2.0           | Generative AI for natural farming advice in assistant |
| ChromaDB + SentenceTransformers | Local vector store/embeddings enabling RAG retrieval |
| Scikit-Learn (Random Forest)| Core ML for precise fertilizer NPK dosage predictions |
| PyTesseract + OpenCV/Pillow | OCR extraction from soil test images/PDFs |
| CORS Headers (django-cors-headers) | Cross-origin requests from frontend to backend APIs |

## Tech Layers Summary:
- **Frontend** → **Django REST APIs** → **MongoDB + ML/AI Services**
