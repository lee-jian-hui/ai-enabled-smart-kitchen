# Food Tracker - Design Document

**Component Name:** Food Inventory Tracker
**Version:** 1.0 - POC Phase
**Date:** October 2025
**Document Status:** Draft for Review
**Parent System:** Smart Kitchen LLM System

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Overview](#2-system-overview)
3. [Architecture Design](#3-architecture-design)
4. [Data Models](#4-data-models)
5. [User Flows](#5-user-flows)
6. [API Specifications](#6-api-specifications)
7. [Implementation Roadmap](#7-implementation-roadmap)

---

## 1. Executive Summary

### 1.1 Purpose

A focused component to help users track their food inventory and expiry dates, reducing food waste and enabling better meal planning.

### 1.2 Core Features

**MVP (Minimum Viable Product):**
1. **Manual image upload** - User takes photo of food items with phone
2. **LLM-powered extraction** - Automatically identify food items, quantities, and expiry dates from images
3. **Inventory management** - View, edit, and delete food items
4. **Expiry tracking** - Track expiry dates for all items
5. **Expiry alerts** - Daily check for expiring/expired items

**Out of Scope for POC:**
- Voice input
- Automatic camera scanning
- Recipe suggestions
- Smart fridge hardware
- Cooking guidance

### 1.3 Success Metrics

- User can add 5+ items via photo in < 2 minutes
- LLM accuracy: >80% correct identification of food items
- Expiry date detection: >60% accuracy from labels
- User engagement: Check inventory at least 2x per week

### 1.4 Target Users

- Individuals/families who want to reduce food waste
- People who forget what's in their fridge
- Users comfortable with mobile apps

---

## 2. System Overview

### 2.1 High-Level Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        A[Mobile App / Web Interface]
    end

    subgraph Backend["Backend Services"]
        B[API Gateway]
        C[Image Processing Service]
        D[LLM Service]
        E[Inventory Manager]
        F[Expiry Tracker]
    end

    subgraph Storage["Data Layer"]
        G[(SQLite/PostgreSQL<br/>Food Items)]
        H[Redis Cache<br/>Session Data]
    end

    A -->|HTTP/REST| B
    B --> C
    C --> D
    D --> E
    E --> G
    E --> H
    F --> G
    F --> A
```

### 2.2 Technology Stack

**Frontend:**
- Web: React + TypeScript (or simple HTML/JS for POC)
- Mobile: React Native / PWA (Progressive Web App)

**Backend:**
- Language: Python 3.10+
- Framework: FastAPI (async, modern, auto-docs)
- LLM: LLaVA 1.6 13B (vision + language) via Ollama

**Database:**
- Primary: SQLite (POC) → PostgreSQL (production)
- Cache: Redis (optional for POC)

**Infrastructure:**
- Development: Local machine or single cloud VM
- LLM Hosting: Local GPU machine or cloud instance with GPU

---

## 3. Architecture Design

### 3.1 Component Breakdown

#### 3.1.1 Frontend (Mobile/Web App)

**Responsibilities:**
- Display food inventory list
- Camera interface for taking/uploading photos
- Confirmation UI for detected items
- Edit/delete item functionality
- Show expiry alerts

**Key Screens:**
1. **Inventory List** - All food items with expiry indicators
2. **Add Item (Camera)** - Take/upload photo → show detected items → confirm
3. **Item Detail** - Edit name, quantity, expiry, category, notes
4. **Expiry Dashboard** - Items expiring soon/expired

#### 3.1.2 API Gateway

**Responsibilities:**
- Route requests to appropriate services
- Authentication (future)
- Rate limiting
- Request/response validation

**Endpoints:**
```
POST   /api/items/analyze-image    - Upload image for analysis
GET    /api/items                  - Get all inventory items
POST   /api/items                  - Create new item manually
GET    /api/items/:id              - Get item details
PUT    /api/items/:id              - Update item
DELETE /api/items/:id              - Delete item
GET    /api/items/expiring         - Get items expiring soon
```

#### 3.1.3 Image Processing Service

**Responsibilities:**
- Receive uploaded images
- Resize/optimize for LLM (max 1024x1024)
- Convert to base64 if needed
- Pass to LLM service

**Processing Steps:**
1. Validate image format (JPEG, PNG)
2. Resize to optimal dimensions
3. Enhance image quality (brightness, contrast)
4. Send to LLM

#### 3.1.4 LLM Service

**Responsibilities:**
- Run vision-language model (LLaVA)
- Extract food items from images
- Parse expiry dates from labels
- Return structured JSON

**Model Setup:**
```bash
# Using Ollama
ollama pull llava:13b

# Or specific version
ollama pull llava:v1.6-mistral-7b
```

**Prompt Template:**
```
Analyze this image of food items.

Task: Identify all visible food items with maximum accuracy.

For each item, extract:
1. name: Specific product name (read labels if visible)
2. quantity: Count visible items or estimate volume
3. unit: pieces, lbs, oz, gallons, containers, etc.
4. expiry_date: Read label carefully (format YYYY-MM-DD), or null if not visible
5. category: dairy, meat, vegetable, fruit, grain, condiment, beverage, other
6. confidence: Your confidence score (0.0-1.0)

Return as JSON array:
[
  {
    "name": "Whole Milk",
    "quantity": 1,
    "unit": "gallon",
    "expiry_date": "2025-10-28",
    "category": "dairy",
    "confidence": 0.92
  }
]

If no food items visible, return empty array [].
```

#### 3.1.5 Inventory Manager

**Responsibilities:**
- CRUD operations on food items
- Validate data before saving
- Manage inventory state
- Track item history (optional)

**Business Logic:**
- Prevent duplicate items (warn user)
- Auto-calculate days until expiry
- Flag items as expired when past date

#### 3.1.6 Expiry Tracker

**Responsibilities:**
- Daily scheduled check for expiring items
- Categorize: expired (≤0 days), urgent (≤1 day), expiring_soon (≤3 days)
- Generate alerts/notifications

**Schedule:**
- Run every day at 8:00 AM
- Send push notification or email
- Display alert banner in app

---

## 4. Data Models

### 4.1 FoodItem

**SQLite/PostgreSQL Schema:**

```sql
CREATE TABLE food_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    quantity DECIMAL(10,2),
    unit VARCHAR(50),
    category VARCHAR(50) NOT NULL,
    expiry_date DATE,
    purchase_date DATE DEFAULT CURRENT_DATE,
    location VARCHAR(100) DEFAULT 'fridge',
    notes TEXT,
    image_url VARCHAR(500),
    confidence DECIMAL(3,2),
    source VARCHAR(50) DEFAULT 'manual',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CHECK (category IN ('dairy', 'meat', 'vegetable', 'fruit', 'grain',
                        'condiment', 'beverage', 'other'))
);

CREATE INDEX idx_expiry_date ON food_items(expiry_date);
CREATE INDEX idx_category ON food_items(category);
```

**JSON Representation:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Whole Milk",
  "quantity": 1,
  "unit": "gallon",
  "category": "dairy",
  "expiry_date": "2025-10-28",
  "purchase_date": "2025-10-19",
  "location": "fridge",
  "notes": null,
  "image_url": "/uploads/images/abc123.jpg",
  "confidence": 0.92,
  "source": "image_upload",
  "days_until_expiry": 9,
  "status": "fresh",
  "created_at": "2025-10-19T10:30:00Z",
  "updated_at": "2025-10-19T10:30:00Z"
}
```

**Computed Fields:**
- `days_until_expiry`: `expiry_date - current_date`
- `status`:
  - "expired" if `days_until_expiry < 0`
  - "urgent" if `days_until_expiry <= 1`
  - "expiring_soon" if `days_until_expiry <= 3`
  - "fresh" otherwise

### 4.2 Categories

**Predefined Categories:**

```python
FOOD_CATEGORIES = {
    "dairy": ["milk", "cheese", "yogurt", "butter", "cream"],
    "meat": ["chicken", "beef", "pork", "fish", "turkey"],
    "vegetable": ["lettuce", "tomato", "carrot", "broccoli", "onion"],
    "fruit": ["apple", "banana", "orange", "strawberry", "grape"],
    "grain": ["bread", "rice", "pasta", "cereal", "oats"],
    "condiment": ["ketchup", "mustard", "mayo", "sauce", "dressing"],
    "beverage": ["juice", "soda", "water", "tea", "coffee"],
    "other": ["eggs", "leftovers", "prepared meals"]
}
```

---

## 5. User Flows

### 5.1 Primary Flow: Add Items via Photo

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant API as Backend API
    participant LLM as LLM Service
    participant DB as Database

    U->>A: Opens app, taps "Add Items"
    A->>U: Show camera interface
    U->>A: Takes photo of groceries
    A->>U: Show photo preview
    U->>A: Taps "Analyze"
    A->>API: POST /api/items/analyze-image
    Note over API: Upload image (base64)
    API->>LLM: Send image + prompt
    Note over LLM: Process with LLaVA
    LLM->>API: Return JSON array of detected items
    API->>A: Return detected items
    A->>U: Show detected items for confirmation
    Note over U: Reviews list:<br/>- Chicken breast (2 lbs) ✓<br/>- Milk (1 gal) - Expires Oct 28 ✓<br/>- Strawberries (1 container) ✓
    U->>A: Taps "Confirm" (or Edit/Retake)
    A->>API: POST /api/items (bulk create)
    API->>DB: Insert items
    DB->>API: Success
    API->>A: Items saved
    A->>U: Show success + updated inventory count
```

### 5.2 Secondary Flow: View Inventory

```mermaid
flowchart TD
    A[User opens app] --> B[Display Inventory List]
    B --> C{Items exist?}
    C -->|Yes| D[Show items grouped by status:<br/>Expired, Expiring Soon, Fresh]
    C -->|No| E[Show empty state:<br/>'No items yet. Add some!']
    D --> F{User action}
    F -->|Tap item| G[Show item details]
    F -->|Pull to refresh| B
    F -->|Tap Add| H[Go to Add Items flow]
    G --> I{User action}
    I -->|Edit| J[Update item details]
    I -->|Delete| K[Confirm deletion]
    I -->|Back| D
    J --> L[Save changes]
    K --> M[Remove from inventory]
    L --> D
    M --> D
```

### 5.3 Tertiary Flow: Expiry Alert

```mermaid
flowchart TD
    A[Scheduled Task: Daily 8:00 AM] --> B[Expiry Tracker runs]
    B --> C[Query items where expiry_date <= today + 3 days]
    C --> D{Items found?}
    D -->|No| E[No action]
    D -->|Yes| F[Categorize items:<br/>Expired, Urgent, Expiring Soon]
    F --> G[Generate notification message]
    G --> H[Send push notification]
    H --> I[Update app badge count]
    I --> J{User opens app}
    J -->|Yes| K[Show alert banner at top:<br/>'⚠️ 3 items expiring soon']
    K --> L{User taps banner}
    L -->|Yes| M[Navigate to Expiry Dashboard]
    M --> N[Show filtered list of expiring items]
    N --> O[User can take action:<br/>- Use item<br/>- Extend expiry<br/>- Mark as discarded]
```

---

## 6. API Specifications

### 6.1 Analyze Image

**Endpoint:** `POST /api/items/analyze-image`

**Request:**
```json
{
  "image": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
  "hint": "groceries just bought"
}
```

**Response:**
```json
{
  "success": true,
  "detected_items": [
    {
      "name": "Whole Milk",
      "quantity": 1,
      "unit": "gallon",
      "category": "dairy",
      "expiry_date": "2025-10-28",
      "confidence": 0.92
    },
    {
      "name": "Chicken Breast",
      "quantity": 2,
      "unit": "lbs",
      "category": "meat",
      "expiry_date": null,
      "confidence": 0.87
    }
  ],
  "processing_time_ms": 3420
}
```

### 6.2 Get All Items

**Endpoint:** `GET /api/items?status=all&sort=expiry_asc`

**Query Parameters:**
- `status`: all | fresh | expiring_soon | urgent | expired
- `category`: dairy | meat | vegetable | etc.
- `sort`: expiry_asc | expiry_desc | name_asc | added_desc

**Response:**
```json
{
  "success": true,
  "items": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "Whole Milk",
      "quantity": 1,
      "unit": "gallon",
      "category": "dairy",
      "expiry_date": "2025-10-28",
      "days_until_expiry": 9,
      "status": "fresh",
      "created_at": "2025-10-19T10:30:00Z"
    }
  ],
  "total_count": 12,
  "summary": {
    "expired": 1,
    "urgent": 2,
    "expiring_soon": 3,
    "fresh": 6
  }
}
```

### 6.3 Create Item

**Endpoint:** `POST /api/items`

**Request:**
```json
{
  "name": "Eggs",
  "quantity": 12,
  "unit": "pieces",
  "category": "other",
  "expiry_date": "2025-10-30",
  "notes": "Large brown eggs"
}
```

**Response:**
```json
{
  "success": true,
  "item": {
    "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "name": "Eggs",
    "quantity": 12,
    "unit": "pieces",
    "category": "other",
    "expiry_date": "2025-10-30",
    "days_until_expiry": 11,
    "status": "fresh",
    "created_at": "2025-10-19T11:00:00Z"
  }
}
```

### 6.4 Update Item

**Endpoint:** `PUT /api/items/:id`

**Request:**
```json
{
  "quantity": 10,
  "notes": "Used 2 eggs for breakfast"
}
```

### 6.5 Delete Item

**Endpoint:** `DELETE /api/items/:id`

**Response:**
```json
{
  "success": true,
  "message": "Item deleted successfully"
}
```

### 6.6 Get Expiring Items

**Endpoint:** `GET /api/items/expiring?days=3`

**Response:**
```json
{
  "success": true,
  "expiring_items": [
    {
      "id": "abc123",
      "name": "Chicken Breast",
      "expiry_date": "2025-10-20",
      "days_until_expiry": 1,
      "status": "urgent"
    }
  ],
  "summary": {
    "expired": 1,
    "urgent": 2,
    "expiring_soon": 3
  }
}
```

---

## 7. Implementation Roadmap

### 7.1 Phase 1: Core Backend (Week 1)

**Goal:** Get the backend API working locally

**Tasks:**
1. Set up FastAPI project structure
2. Implement database schema (SQLite)
3. Create API endpoints (CRUD for items)
4. Set up Ollama + LLaVA model locally
5. Implement image analysis endpoint
6. Write basic tests

**Deliverable:** Working REST API that can analyze images and store items

**Tech Stack:**
```bash
# Install dependencies
pip install fastapi uvicorn sqlalchemy pillow ollama-python

# Start Ollama
ollama serve
ollama pull llava:13b

# Run API
uvicorn main:app --reload
```

### 7.2 Phase 2: Simple Frontend (Week 2)

**Goal:** Basic web interface to interact with API

**Tasks:**
1. Create simple HTML/CSS/JavaScript interface
2. Camera input using HTML5 `<input type="file" capture="camera">`
3. Display inventory list
4. Item detail view with edit/delete
5. Show expiry warnings

**Deliverable:** Working web app (can be mobile PWA)

**Tech Stack:**
```html
<!-- Minimal, no framework needed for POC -->
- Vanilla JavaScript
- Fetch API for HTTP requests
- LocalStorage for basic caching
- CSS Grid/Flexbox for layout
```

### 7.3 Phase 3: Expiry Tracking (Week 3)

**Goal:** Automated expiry alerts

**Tasks:**
1. Implement scheduled job (cron or APScheduler)
2. Expiry checking logic
3. Notification system (in-app banner for POC)
4. Expiry dashboard view

**Deliverable:** Daily expiry checks with alerts

### 7.4 Phase 4: Polish & Testing (Week 4)

**Goal:** Production-ready POC

**Tasks:**
1. Improve LLM prompt for better accuracy
2. Add image preprocessing (auto-rotate, enhance)
3. Error handling and validation
4. User testing with 5-10 real users
5. Documentation

**Deliverable:** Deployable POC ready for user testing

---

## 8. UI Mockups

### 8.1 Inventory List Screen

```plantuml
@startsalt
{+
  {* Food Tracker | Settings }
  ==
  {T
    + My Inventory (12 items)
    ++ ⚠️ Expiring Soon (3)
    +++ Chicken Breast | 2 lbs | Exp: Oct 20 (1 day)
    +++ Milk | 1 gal | Exp: Oct 21 (2 days)
    +++ Strawberries | 1 container | Exp: Oct 22 (3 days)
    ++ ✅ Fresh (8)
    +++ Eggs | 12 pieces | Exp: Oct 30
    +++ Cheddar Cheese | 8 oz | Exp: Nov 5
    +++ Yogurt | 32 oz | Exp: Oct 28
    +++ ... (5 more)
    ++ 🗑️ Expired (1)
    +++ Lettuce | 1 head | Expired 2 days ago
  }
  ==
  [ + Add Items ]
}
@endsalt
```

### 8.2 Add Items - Camera Screen

```plantuml
@startsalt
{+
  {* < Back | Add Items | }
  ==
  {
    "                               "
    "                               "
    "    [ CAMERA PREVIEW ]         "
    "                               "
    "    [Take photo of your        "
    "     groceries]                "
    "                               "
    "                               "
  }
  ==
  {
    [ 📷 Take Photo ] | [ 🖼️ Upload from Gallery ]
  }
}
@endsalt
```

### 8.3 Confirm Detected Items Screen

```plantuml
@startsalt
{+
  {* < Back | Confirm Items | }
  ==
  {
    I found these items:
    .
    {SI
      [ ] | Chicken Breast | 2 lbs | Exp: Oct 25 | [✏️] [🗑️]
      [ ] | Whole Milk | 1 gallon | Exp: Oct 28 | [✏️] [🗑️]
      [ ] | Strawberries | 1 container | Not detected | [✏️] [🗑️]
    }
  }
  ==
  {
    [ ✓ Add All Items (3) ] | [ Retake Photo ]
  }
}
@endsalt
```

### 8.4 Item Detail Screen

```plantuml
@startsalt
{+
  {* < Back | Edit Item | Save }
  ==
  {
    Photo:
    "  [ Image preview ]  "
    .
    Name:
    { Chicken Breast                    }
    .
    Quantity:
    { 2                  } | ^Pounds^
    .
    Category:
    ^Meat^
    .
    Expiry Date:
    { 2025-10-25 } | [📅]
    .
    Purchase Date:
    { 2025-10-19 } | [📅]
    .
    Location:
    ^Fridge^
    .
    Notes:
    {
      "Organic, free-range      "
      "                          "
    }
    .
    [ ] Mark as consumed/discarded
  }
  ==
  [ Delete Item ] | [ Save Changes ]
}
@endsalt
```

### 8.5 Expiry Alert Banner

```plantuml
@startsalt
{+
  {* Food Tracker | Settings }
  ==
  {#FFEB3B
    ⚠️ 3 items expiring soon! | [ View > ]
  }
  ==
  {T
    + My Inventory (12 items)
    ++ ⚠️ Expiring Soon (3)
    +++ Chicken Breast | 2 lbs | Exp: Oct 20
  }
}
@endsalt
```

### 8.6 Expiry Dashboard

```plantuml
@startsalt
{+
  {* < Back | Expiring Items | }
  ==
  {/ Filter: | ^All^ | Expired | Urgent | Soon }
  ==
  {
    {#FF5252
      **Expired (1 item)**
      .
      Lettuce | 1 head
      Expired: 2 days ago
      [ Mark as Discarded ] [ Extend Expiry ]
    }
    .
    {#FF9800
      **Urgent - Expires Today/Tomorrow (2 items)**
      .
      Chicken Breast | 2 lbs
      Expires: Tomorrow (Oct 20)
      [ Use Now ] [ Extend Expiry ]
      .
      Milk | 1 gallon
      Expires: Oct 21 (2 days)
      [ Use Now ] [ Extend Expiry ]
    }
    .
    {#FFC107
      **Expiring Soon - Within 3 days (1 item)**
      .
      Strawberries | 1 container
      Expires: Oct 22 (3 days)
      [ OK ] [ Extend Expiry ]
    }
  }
}
@endsalt
```

### 8.7 Empty State

```plantuml
@startsalt
{+
  {* Food Tracker | Settings }
  ==
  {
    "                               "
    "                               "
    "      🍎 🥛 🥗                 "
    "                               "
    "   No items in your inventory  "
    "                               "
    "   Start tracking your food by "
    "   adding items!               "
    "                               "
    "                               "
  }
  ==
  [ + Add Your First Item ]
}
@endsalt
```

### 8.8 Add Item Manually Screen

```plantuml
@startsalt
{+
  {* < Back | Add Item Manually | Save }
  ==
  {
    Name: *
    { Chicken Breast                    }
    .
    Quantity:
    { 2                  } | ^Pounds^
    .
    Category: *
    ^Meat^
    | Dairy
    | Vegetable
    | Fruit
    | Grain
    | Condiment
    | Beverage
    | Other
    .
    Expiry Date:
    { 2025-10-25 } | [📅]
    .
    Location:
    ^Fridge^
    | Freezer
    | Pantry
    .
    Notes (optional):
    {
      "                             "
      "                             "
    }
  }
  ==
  [ Cancel ] | [ Save Item ]
}
@endsalt
```

### 8.9 Settings Screen

```plantuml
@startsalt
{+
  {* < Back | Settings | }
  ==
  {
    **Notifications**
    .
    [X] Enable expiry alerts
    [X] Daily reminder (8:00 AM)
    [ ] Alert 3 days before expiry
    [X] Alert 1 day before expiry
    [X] Alert on expiry day
    .
    --
    .
    **Display**
    .
    Default view:
    ^Group by status^
    .
    Sort items by:
    ^Expiry date (ascending)^
    .
    --
    .
    **Data**
    .
    [ Export Inventory (CSV) ]
    [ Clear All Expired Items ]
    [ Reset App ]
    .
    --
    .
    **About**
    .
    Version: 1.0.0 (POC)
    [ View Documentation ]
    [ Send Feedback ]
  }
}
@endsalt
```

### 8.10 Mobile Navigation Flow

```plantuml
@startuml
!define RECTANGLE class

RECTANGLE "Inventory List\n(Home)" as home {
  + View all items
  + Grouped by status
  + Quick actions
}

RECTANGLE "Add Items\n(Camera)" as add {
  + Take photo
  + Upload image
  + Analyze with LLM
}

RECTANGLE "Confirm Items" as confirm {
  + Review detected
  + Edit details
  + Add to inventory
}

RECTANGLE "Item Detail" as detail {
  + View/Edit item
  + Update expiry
  + Delete item
}

RECTANGLE "Expiry Dashboard" as expiry {
  + Filter by status
  + Take action
  + Extend dates
}

RECTANGLE "Settings" as settings {
  + Notifications
  + Preferences
  + Export data
}

home --> add : Tap "Add Items"
add --> confirm : After analysis
confirm --> home : Confirm all
home --> detail : Tap item
detail --> home : Back
home --> expiry : Tap alert banner
expiry --> home : Back
home --> settings : Tap settings
settings --> home : Back

@enduml
```

---

## 9. File Structure

```
food-tracker/
├── backend/
│   ├── main.py                 # FastAPI app entry point
│   ├── requirements.txt        # Python dependencies
│   ├── config.py              # Configuration settings
│   ├── database.py            # Database connection & models
│   ├── models/
│   │   └── food_item.py       # SQLAlchemy models
│   ├── services/
│   │   ├── llm_service.py     # LLM integration (Ollama)
│   │   ├── image_service.py   # Image processing
│   │   └── expiry_service.py  # Expiry tracking logic
│   ├── routes/
│   │   └── items.py           # API route handlers
│   └── tests/
│       └── test_items.py      # Unit tests
├── frontend/
│   ├── index.html             # Main app page
│   ├── app.js                 # JavaScript logic
│   ├── styles.css             # Styling
│   └── assets/
│       └── icons/             # App icons
├── uploads/                   # Uploaded images (local dev)
├── database/
│   └── food_tracker.db        # SQLite database file
└── README.md                  # Project documentation
```

---

## 9. Next Steps

### Immediate Actions:
1. ✅ Review and approve this focused design
2. Set up development environment
3. Start with Phase 1: Backend API
4. Test LLM accuracy with sample food images

### Questions to Answer:
- Should we use SQLite or PostgreSQL for POC?
- Deploy locally first or use cloud VM with GPU?
- Mobile app or web-first?

---

**End of Food Tracker Design Document**

This focused scope makes the POC achievable in 3-4 weeks while demonstrating the core value proposition of AI-powered food inventory tracking.