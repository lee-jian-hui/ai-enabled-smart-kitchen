# Smart Kitchen LLM System - Design Document

**Project Name:** Intelligent Fridge & Cooking Assistant System  
**Version:** 1.0 - POC Phase  
**Date:** October 2025  
**Document Status:** Draft for Review  
**Author:** Product Design Team

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Overview](#2-system-overview)
3. [Architecture Design](#3-architecture-design)
4. [Data Models](#4-data-models)
5. [Component Specifications](#5-component-specifications)
6. [Communication Protocols](#6-communication-protocols)
7. [User Flows](#7-user-flows)
8. [LLM Integration Strategy](#8-llm-integration-strategy)
9. [Phase 2: Cooking Camera Assistant](#9-phase-2-cooking-camera-assistant)
10. [Security & Privacy](#10-security--privacy)
11. [Scalability & Performance](#11-scalability--performance)
12. [Testing Strategy](#12-testing-strategy)
13. [Implementation Roadmap](#13-implementation-roadmap)
14. [Risk Assessment](#14-risk-assessment)
15. [Future Enhancements](#15-future-enhancements)

---

## 1. Executive Summary

### 1.1 Problem Statement

Modern households face significant challenges in food management:

- **Food waste**: 30-40% of food supply is wasted, often due to forgotten expiry dates
- **Meal planning friction**: Daily decision fatigue around "what to cook"
- **Disconnected systems**: Fridge contents unknown, recipes not matched to available ingredients
- **Cooking skill gap**: Novice cooks lack real-time guidance, leading to errors and poor outcomes

### 1.2 Solution Overview

An intelligent kitchen system powered by a centralized Large Language Model (LLM) that:

1. **Tracks food inventory** through multimodal input (voice, image, manual entry)
2. **Monitors expiry dates** and proactively alerts users with recipe suggestions
3. **Generates personalized recipes** based on available ingredients and user preferences
4. **Guides cooking** in real-time through camera-enabled assistance (Phase 2)

### 1.3 Key Differentiators

- **Centralized Intelligence**: Single LLM hub serving all devices with shared context
- **Multimodal Input**: Natural interaction via voice, vision, and touch
- **Privacy-First**: All processing local, no cloud dependency for sensitive data
- **Closed-Loop System**: Inventory → Recipes → Cooking → Feedback → Learning
- **Proactive Assistance**: System anticipates needs rather than waiting for queries

### 1.4 Success Metrics

**Phase 1 (Fridge System):**
- Food waste reduction: 30% decrease in expired items
- User engagement: Daily interaction rate >80%
- Inventory accuracy: >90% match with actual fridge contents
- Recipe acceptance: >60% of suggested recipes attempted

**Phase 2 (Cooking Camera):**
- Cooking success rate: >85% first-time success for novice cooks
- Error detection accuracy: >90% for common cooking mistakes
- User satisfaction: NPS score >50

### 1.5 Target Users

**Primary:** 
- Busy professionals (25-45 years old)
- Small families (2-4 people)
- Health-conscious individuals

**Secondary:**
- Novice cooks seeking guidance
- Environmentally conscious consumers (reduce waste)
- Elderly individuals needing cooking assistance

---

## 2. System Overview

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        USER LAYER                            │
│   Voice Commands │ Touch Interface │ Visual Feedback        │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   APPLICATION LAYER                          │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         CENTRALIZED LLM HUB (Brain)                  │  │
│  │  • Single LLM instance (LLaVA 13B or similar)       │  │
│  │  • Request queue with priority management            │  │
│  │  • Context switching between devices                 │  │
│  │  • Shared memory coordination                        │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         ORCHESTRATION SERVICES                        │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │  │
│  │  │ Input        │  │ Expiry       │  │ Recipe     │ │  │
│  │  │ Processor    │  │ Tracker      │  │ Engine     │ │  │
│  │  └──────────────┘  └──────────────┘  └────────────┘ │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                      MEMORY LAYER                            │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  SHARED MEMORY (Redis)                               │  │
│  │  • Global kitchen state                              │  │
│  │  • Per-device context windows                        │  │
│  │  • Active cooking sessions                           │  │
│  │  • Conversation history (sliding window)             │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  PERSISTENT STORAGE                                   │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │  │
│  │  │ Inventory  │  │ Recipe     │  │ User       │    │  │
│  │  │ Database   │  │ Vector DB  │  │ Profile    │    │  │
│  │  │ (SQLite)   │  │ (Chroma)   │  │ (SQLite)   │    │  │
│  │  └────────────┘  └────────────┘  └────────────┘    │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                 COMMUNICATION LAYER                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ MQTT Broker  │  │ HTTP REST    │  │ WebSocket    │    │
│  │ (Telemetry)  │  │ (Commands)   │  │ (Real-time)  │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                      DEVICE LAYER                            │
│                                                              │
│  PHASE 1:                        PHASE 2:                   │
│  ┌────────────────────────┐     ┌──────────────────────┐   │
│  │  Smart Fridge          │     │  Cooking Camera      │   │
│  │  • Internal camera     │     │  • HD video stream   │   │
│  │  • Microphone array    │     │  • Speaker output    │   │
│  │  • Touch display       │     │  • Step tracking     │   │
│  │  • Door sensor         │     │  • Error detection   │   │
│  │  • Temp/humidity       │     │                      │   │
│  └────────────────────────┘     └──────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Core Design Principles

#### 2.2.1 Centralized Intelligence

**Philosophy**: One brain, multiple sensors and actuators

**Benefits:**
- **Unified Context**: LLM sees complete kitchen state across all devices
- **Consistent Reasoning**: Same model ensures coherent behavior
- **Efficient Resources**: Single GPU/compute instance, not replicated per device
- **Simplified Updates**: Update intelligence centrally, affects all devices immediately

**Implementation Strategy:**
- LLM runs on local hub (Jetson Orin NX or similar)
- Devices are "thin clients" - sensors + minimal processing
- Request queue ensures orderly access to LLM
- Priority system handles urgent requests (safety) before routine queries

#### 2.2.2 Shared Memory Architecture

**Problem Solved**: Multiple devices need access to same context without redundant storage

**Memory Tiers:**

1. **Hot Memory (Redis)**
   - TTL: 5 minutes to 24 hours
   - Content: Active sessions, recent conversations, current kitchen state
   - Access: Sub-millisecond reads, frequent updates
   - Purpose: Real-time coordination between devices

2. **Warm Memory (Vector Database - ChromaDB)**
   - TTL: Permanent with periodic cleanup
   - Content: Recipe embeddings, user preferences, historical patterns
   - Access: Semantic search, similarity matching
   - Purpose: Intelligent retrieval for recipe suggestions

3. **Cold Storage (SQL Database)**
   - TTL: Permanent
   - Content: Complete inventory history, user profile, audit logs
   - Access: Structured queries, batch operations
   - Purpose: Long-term data, analytics, compliance

#### 2.2.3 Event-Driven Architecture

**Flow**: Devices emit events → LLM Hub processes → Actions dispatched → Devices respond

**Event Types:**
- **Sensor Events**: Door opened/closed, temperature change, motion detected
- **User Events**: Voice command, button press, manual entry
- **System Events**: Expiry alert triggered, recipe step completed, error detected
- **LLM Events**: Analysis complete, action recommended, confirmation needed

#### 2.2.4 Multimodal By Design

All inputs are first-class citizens, processed through unified pipeline:

**Input Modalities:**
- **Voice**: Natural language understanding, conversational context
- **Vision**: Object detection, label reading, state assessment
- **Touch**: Precise entry, confirmations, browsing
- **Sensors**: Implicit input (door close → scan trigger)

**Output Modalities:**
- **Voice/Audio**: Hands-free guidance, alerts, confirmations
- **Visual/Display**: Rich information, lists, step-by-step instructions
- **Actions**: Device control (future: slow cooker, oven integration)

---

## 3. Architecture Design

### 3.1 Component Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                   CENTRALIZED LLM HUB                        │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  LLM Request Queue (Priority-Based)                │    │
│  │                                                     │    │
│  │  Priority 1: Safety alerts (immediate)             │    │
│  │  Priority 2: User input (high)                     │    │
│  │  Priority 3: Real-time cooking guidance (high)     │    │
│  │  Priority 4: Recipe generation (medium)            │    │
│  │  Priority 5: Background analysis (low)             │    │
│  └────────────────────────────────────────────────────┘    │
│                            ↓                                │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Context Builder                                    │    │
│  │  • Fetches device-specific context                 │    │
│  │  • Loads shared kitchen state                      │    │
│  │  • Retrieves conversation history                  │    │
│  │  • Injects relevant recipes/inventory              │    │
│  └────────────────────────────────────────────────────┘    │
│                            ↓                                │
│  ┌────────────────────────────────────────────────────┐    │
│  │  LLM Inference Engine                               │    │
│  │  Model: LLaVA 13B (vision + language)              │    │
│  │  Backend: Ollama                                    │    │
│  │  Context Window: 8K tokens                          │    │
│  └────────────────────────────────────────────────────┘    │
│                            ↓                                │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Response Parser & Action Dispatcher                │    │
│  │  • Extracts structured data from LLM response       │    │
│  │  • Validates safety constraints                     │    │
│  │  • Dispatches actions to devices                    │    │
│  │  • Updates shared memory                            │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Data Flow Diagrams

#### 3.2.1 Manual Image Upload (Primary - POC Starting Point)

```mermaid
flowchart TD
    A[User opens mobile app or fridge interface] --> B["Tap 'Add Items' button"]
    B --> C["Select 'Take Photo' or 'Upload Photo'"]
    C --> D[User takes/selects photo of food items]
    D --> E[Image displayed with preview]
    E --> F["User taps 'Analyze'"]
    F --> G[Upload image to LLM Hub via HTTP/MQTT]
    G --> H[LLM Hub - Image Processor]
    H --> I[Resize and optimize image]
    I --> J[Submit to LLM queue - Priority 2]
    J --> K[LLM Inference - Vision Mode]
    K --> L["Prompt: Analyze this image, identify all food items with quantities and expiry dates if visible"]
    L --> M[Process image through vision encoder]
    M --> N["Response: JSON array with name, qty, unit, category, expiry, confidence"]
    N --> O[Response Parser]
    O --> P[Create FoodItem objects]
    P --> Q[Display results to user for confirmation]
    Q --> R{User Action}
    R -->|Confirm| S[Save to inventory database]
    R -->|Edit| T[User modifies detected items]
    R -->|Retake| C
    T --> S
    S --> U[Update shared memory cache]
    U --> V[Show success message]
    V --> W["Display updated inventory count and suggestion:
    'With your new items, I can suggest recipes'"]
```

**Advantages for POC:**
- No special hardware needed - uses existing smartphone camera
- User controls when to scan - no automatic triggers
- Easier to test and debug
- Lower barrier to entry for users
- Can work with web app or simple mobile interface

#### 3.2.2 Food Input via Voice

```mermaid
flowchart TD
    A["User: Hey fridge, I bought chicken breast, milk, and strawberries"] --> B[Smart Fridge Device]
    B --> C[Capture audio via microphone]
    C --> D[Speech-to-Text Service - Whisper]
    D --> E["Transcription: I bought chicken breast milk and strawberries"]
    E --> F[MQTT: home/fridge/fridge_001/input]
    F --> G["Publish: event=voice_input, audio=base64, transcript"]
    G --> H[LLM Hub - Input Processor]
    H --> I["Build context: device=fridge_001, user_history"]
    I --> J[Submit to LLM queue - Priority 2]
    J --> K[LLM Inference]
    K --> L["Prompt: Extract food items from user statement..."]
    L --> M[Response: JSON array of food items with qty, unit]
    M --> N[Response Parser]
    N --> O[Create FoodItem objects]
    O --> P["Add metadata: source=voice, timestamp, confidence"]
    P --> Q[Inventory Manager]
    Q --> R[Store in database - tentative, pending confirmation]
    Q --> S[Update shared memory cache]
    R --> T[MQTT: home/fridge/fridge_001/response]
    S --> T
    T --> U["Publish: items array, needs_confirmation=true"]
    U --> V[Smart Fridge Display]
    V --> W["Show confirmation: Added Chicken breast 1 lbs, Milk 1 gal,
    Strawberries 1 container. Confirm?
    Options: Yes | Edit | Cancel"]
```

#### 3.2.3 Automatic Image Scanning

```mermaid
flowchart TD
    A[EVENT: User closes fridge door] --> B[Door Sensor]
    B --> C[Detects door closed]
    C --> D["Trigger: automatic_scan"]
    D --> E[Internal Camera]
    E --> F[Wait 2 seconds - door fully closed]
    F --> G[Capture 1080p image]
    G --> H[Encode to base64]
    H --> I[MQTT: home/fridge/fridge_001/input]
    I --> J["Publish: event=door_closed, image=base64, trigger=automatic"]
    J --> K[LLM Hub - Image Processor]
    K --> L[Build vision context]
    L --> M[Submit to LLM queue - Priority 3]
    M --> N[LLM Inference - Vision Mode]
    N --> O["Prompt: Analyze fridge image, identify all food items..."]
    O --> P[Process image through vision encoder]
    P --> Q["Response: JSON array with name, qty, unit, expiry,
    location, confidence for each item"]
    Q --> R[Change Detector]
    R --> S[Load existing inventory from database]
    S --> T[Compare detected items with existing]
    T --> U["Identify: added items, removed items, quantity changes"]
    U --> V[Inventory Manager]
    V --> W[Update inventory - tentative]
    V --> X[Cache in shared memory]
    W --> Y[MQTT: home/fridge/fridge_001/response]
    X --> Y
    Y --> Z["Publish: detected_items, changes object, needs_confirmation=true"]
    Z --> AA[Smart Fridge Display]
    AA --> AB["Show: Inventory Updated
    ✓ Added: Eggs 12
    ⚠ Removed: Orange juice - was this consumed or discarded?
    Confirm changes?
    Options: Confirm | Review | Discard"]
```

#### 3.2.4 Recipe Suggestion Request

```mermaid
flowchart TD
    A["User: What can I cook for dinner tonight?"] --> B[Smart Fridge Device - Voice Input]
    B --> C[Capture audio]
    C --> D[Transcribe via Whisper]
    D --> E[MQTT: home/fridge/fridge_001/input]
    E --> F["Publish: event=voice_query, query=what can I cook for dinner"]
    F --> G[LLM Hub - Query Router]
    G --> H["Classify intent: recipe_suggestion"]
    H --> I[Route to Recipe Engine]
    I --> J[Recipe Engine]
    J --> K[Load current inventory from shared memory]
    J --> L[Get expiring items - priority]
    J --> M["Load user preferences: dietary restrictions, past likes"]
    K --> N[Build recipe generation prompt]
    L --> N
    M --> N
    N --> O[LLM Inference]
    O --> P["Prompt: Based on available ingredients, suggest 5 recipes.
    Prioritize expiring items. Apply user preferences."]
    P --> Q["Response: JSON array with name, ingredients_used,
    match_score, cook_time"]
    Q --> R[Recipe Ranker]
    R --> S[Calculate match scores]
    S --> T[Boost recipes using expiring items]
    T --> U[Apply user preference weights]
    U --> V[Sort by final score]
    V --> W[MQTT: home/fridge/fridge_001/response]
    W --> X[Publish: recipes array - top 5 ranked]
    X --> Y[Smart Fridge Display]
    Y --> Z["Show: Here are 5 dinner suggestions:
    🍚 Chicken Fried Rice ⭐⭐⭐⭐⭐
    ✓ Uses chicken expires soon ⏱ 25 min
    Options: View Recipe | Start Cooking"]
```

#### 3.2.5 Expiry Alert & Proactive Suggestion

```mermaid
flowchart TD
    A[SCHEDULED TASK: Daily expiry check 8:00 AM] --> B[Expiry Tracker Service]
    B --> C[Load all inventory items from database]
    C --> D[Calculate days until expiry for each item]
    D --> E["Categorize: expired, urgent ≤1 day, expiring_soon ≤3 days"]
    E --> F{Decision Logic}
    F -->|"expired items > 0"| G[Mark as expired, notify user]
    F -->|"urgent items > 0"| H[Generate immediate recipe suggestions]
    F -->|"expiring_soon items > 0"| I[Generate proactive suggestions]
    G --> J[Recipe Engine - Expiry Mode]
    H --> J
    I --> J
    J --> K["Build prompt: These items expire soon. Suggest recipes..."]
    K --> L[Submit to LLM - Priority 4]
    L --> M[LLM Inference]
    M --> N[Generate 3-5 recipes maximizing use of expiring items]
    N --> O[Notification Service]
    O --> P[Format notification message]
    P --> Q["Send to all user devices: fridge, mobile app"]
    Q --> R[MQTT: home/fridge/fridge_001/alert]
    R --> S["Publish: type=expiry_alert, urgency=high,
    items array, suggested_recipes array"]
    S --> T[Smart Fridge Display + Mobile App]
    T --> U["Show: ⚠️ Food Expiring Soon
    Chicken breast expires in 2 days
    Milk expires in 3 days
    Here are recipes to use them:
    🍗 Chicken Alfredo uses chicken, milk
    Options: View All | Snooze | Dismiss"]
```

### 3.3 System Sequence Diagrams

#### 3.3.1 Complete User Journey: Shopping to Cooking

```mermaid
sequenceDiagram
    participant User
    participant Fridge
    participant LLM Hub
    participant Recipe Engine
    participant Cooking Camera

    Note over User: Shops for groceries
    User->>Fridge: "I bought chicken"
    Fridge->>LLM Hub: Process voice
    Note over LLM Hub: Extract items via LLM
    LLM Hub->>Fridge: Confirm?
    Fridge->>User: Show confirmation
    User->>Fridge: Yes
    Fridge->>LLM Hub: Store in inventory

    Note over User,Fridge: [Later: Day 2]

    Fridge->>LLM Hub: Daily expiry check
    LLM Hub->>Recipe Engine: Find chicken expiring
    Recipe Engine->>LLM Hub: Suggest recipes
    LLM Hub->>Fridge: Alert + recipes
    Fridge->>User: Show expiry alert with recipes

    User->>Fridge: "Start Chicken Stir Fry recipe"
    Fridge->>LLM Hub: Load full recipe
    LLM Hub->>Recipe Engine: Get recipe details
    Recipe Engine->>LLM Hub: Set active recipe in shared memory
    LLM Hub->>Fridge: Recipe steps
    Fridge->>User: Display recipe steps

    Note over User: Moves to stove

    Cooking Camera->>Cooking Camera: Detect user at stove
    Cooking Camera->>User: "I see you're starting. Let me guide you..."
```

---

## 4. Data Models

### 4.1 Core Entities

#### 4.1.1 FoodItem

**Purpose**: Represents a single food item in the refrigerator inventory

**Attributes**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| item_id | UUID | Yes | Unique identifier |
| name | String | Yes | Item name (e.g., "Chicken Breast") |
| category | Enum | Yes | dairy, meat, vegetable, fruit, grain, condiment, beverage, other |
| quantity | Float | Yes | Current amount remaining |
| unit | String | Yes | pieces, lbs, oz, cups, ml, containers |
| original_quantity | Float | Yes | Initial quantity when added |
| added_date | DateTime | Yes | When item was added to fridge |
| expiry_date | DateTime | No | Best before / use by date |
| opened_date | DateTime | No | When package was opened (affects shelf life) |
| location | Enum | Yes | main, crisper, door, freezer, deli_drawer |
| container_type | String | No | original_package, tupperware, jar, bag |
| brand | String | No | Product brand name |
| barcode | String | No | UPC/EAN barcode if scanned |
| nutritional_info | JSON | No | {calories, protein_g, carbs_g, fat_g, sodium_mg} |
| status | Enum | Yes | fresh, expiring_soon, expired, consumed |
| confidence | Float | Yes | AI confidence in detection (0.0-1.0) |
| input_method | Enum | Yes | voice, image, manual, barcode |
| confirmed_by_user | Boolean | Yes | Has user verified this entry? |
| notes | String | No | User notes (e.g., "leftover from Tuesday dinner") |
| image_url | String | No | Reference to item photo |

**Lifecycle States**:
```
fresh → expiring_soon → expired
   ↓         ↓              ↓
   └─────> consumed ←───────┘
```

**Business Rules**:
- `expiring_soon` when days_until_expiry ≤ 3
- `expired` when current_date > expiry_date
- `consumed` when user confirms item was used/eaten
- Items in `expired` status trigger removal suggestions after 7 days

#### 4.1.2 Recipe

**Purpose**: Represents a recipe that can be prepared with available ingredients

**Attributes**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| recipe_id | UUID | Yes | Unique identifier |
| name | String | Yes | Recipe name |
| description | String | Yes | Brief description (1-2 sentences) |
| ingredients | Array[Ingredient] | Yes | Required ingredients |
| steps | Array[String] | Yes | Ordered cooking instructions |
| prep_time_minutes | Integer | Yes | Preparation time |
| cook_time_minutes | Integer | Yes | Cooking time |
| total_time_minutes | Integer | Yes | Total time (prep + cook) |
| cuisine_type | String | No | Italian, Chinese, Mexican, etc. |
| difficulty | Enum | Yes | easy, medium, hard |
| servings | Integer | Yes | Number of servings produced |
| calories_per_serving | Integer | No | Nutritional info |
| protein_g_per_serving | Float | No | Protein content |
| carbs_g_per_serving | Float | No | Carbohydrate content |
| fat_g_per_serving | Float | No | Fat content |
| tags | Array[String] | No | ["quick", "healthy", "budget", "comfort_food"] |
| dietary_restrictions | Array[String] | No | ["vegetarian", "vegan", "gluten_free", "dairy_free", "keto"] |
| equipment | Array[String] | Yes | ["slow_cooker", "oven", "stove", "blender"] |
| source | String | No | Original recipe source/URL |
| author | String | No | Recipe creator |
| image_url | String | No | Recipe photo |
| user_rating | Float | No | User's personal rating (1-5 stars) |
| times_cooked | Integer | Yes | How many times user has made this (default: 0) |
| last_cooked_date | DateTime | No | Most recent cooking date |

**Related Entity - Ingredient**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | String | Yes | Ingredient name |
| quantity | Float | Yes | Amount needed |
| unit | String | Yes | Unit of measurement |
| category | String | Yes | To match with FoodItem categories |
| optional | Boolean | Yes | Is this ingredient optional? |
| substitutes | Array[String] | No | Alternative ingredients |
| preparation | String | No | "diced", "minced", "chopped", etc. |

#### 4.1.3 FoodInventory

**Purpose**: Aggregate view of all food items in the refrigerator

**Attributes**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| fridge_id | String | Yes | Device identifier |
| items | Array[FoodItem] | Yes | All current items |
| last_updated | DateTime | Yes | Last modification time |
| last_scanned | DateTime | No | Last automatic image scan |
| total_items | Integer | Yes | Count of items |
| total_value_estimate | Float | No | Estimated $ value of contents |

**Computed Properties**:
- `expiring_soon_items`: Items expiring within 3 days
- `expired_items`: Items past expiry date
- `low_stock_items`: Items below user-defined threshold
- `categories_summary`: Count by category
- `freshness_score`: Overall freshness metric (0-100)

#### 4.1.4 UserProfile

**Purpose**: Store user preferences and personalization data

**Attributes**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| user_id | UUID | Yes | Unique identifier |
| name | String | Yes | User's name |
| email | String | No | Email for notifications |
| household_size | Integer | Yes | Number of people |
| dietary_restrictions | Array[String] | No | ["vegetarian", "gluten_free", etc.] |
| allergies | Array[String] | No | ["peanuts", "shellfish", etc.] |
| cuisine_preferences | Array[String] | No | Preferred cuisines (ranked) |
| cooking_skill_level | Enum | Yes | novice, intermediate, advanced |
| max_cooking_time_minutes | Integer | No | Preferred max cooking time |
| budget_conscious | Boolean | Yes | Prioritize budget-friendly recipes |
| reduce_waste_priority | Boolean | Yes | Strongly prioritize using expiring items |
| notification_preferences | JSON | Yes | When/how to send alerts |
| learning_data | JSON | No | ML features for personalization |

**Notification Preferences Structure**:
```json
{
  "expiry_alerts": {
    "enabled": true,
    "time": "08:00",
    "channels": ["fridge_display", "mobile_app", "email"]
  },
  "recipe_suggestions": {
    "frequency": "daily",
    "time": "17:00"
  },
  "low_stock_alerts": {
    "enabled": true,
    "items": ["milk", "eggs", "bread"]
  }
}
```

#### 4.1.5 CookingSession

**Purpose**: Track an active or historical cooking session

**Attributes**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| session_id | UUID | Yes | Unique identifier |
| recipe_id | UUID | Yes | Recipe being cooked |
| user_id | UUID | Yes | Who is cooking |
| start_time | DateTime | Yes | Session start |
| end_time | DateTime | No | Session end (null if ongoing) |
| current_step | Integer | Yes | Current recipe step index |
| status | Enum | Yes | in_progress, completed, abandoned, paused |
| ingredients_used | Array[FoodItem] | Yes | Inventory items consumed |
| deviations | Array[Deviation] | No | Changes from original recipe |
| errors_detected | Array[Error] | No | Mistakes caught by system |
| user_rating | Integer | No | Post-cooking rating (1-5 stars) |
| outcome_notes | String | No | User's notes on result |
| photos | Array[String] | No | Photo URLs of finished dish |

**Related Entity - Deviation**:

| Field | Type | Description |
|-------|------|-------------|
| step_number | Integer | Which step was changed |
| original | String | Original instruction |
| actual | String | What user did instead |
| reason | String | Why (e.g., "missing ingredient", "user preference") |

**Related Entity - Error**:

| Field | Type | Description |
|-------|------|-------------|
| timestamp | DateTime | When error occurred |
| step_number | Integer | Which step |
| error_type | String | "burned", "undercooked", "wrong_temp", etc. |
| severity | Enum | low, medium, high, critical |
| corrective_action | String | What system advised |
| user_acknowledged | Boolean | Did user see the alert? |

### 4.2 Database Schemas

#### 4.2.1 Relational Database (SQLite/PostgreSQL)

**Tables**:

```sql
-- Food Inventory
CREATE TABLE food_items (
    item_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    category TEXT NOT NULL,
    quantity REAL NOT NULL,
    unit TEXT NOT NULL,
    original_quantity REAL NOT NULL,
    added_date TIMESTAMP NOT NULL,
    expiry_date TIMESTAMP,
    opened_date TIMESTAMP,
    location TEXT NOT NULL DEFAULT 'main',
    container_type TEXT,
    brand TEXT,
    barcode TEXT,
    nutritional_info JSON,
    status TEXT NOT NULL DEFAULT 'fresh',
    confidence REAL NOT NULL DEFAULT 1.0,
    input_method TEXT NOT NULL,
    confirmed_by_user BOOLEAN NOT NULL DEFAULT FALSE,
    notes TEXT,
    image_url TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_food_items_status ON food_items(status);
CREATE INDEX idx_food_items_expiry ON food_items(expiry_date);
CREATE INDEX idx_food_items_category ON food_items(category);

-- User Profiles
CREATE TABLE users (
    user_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT,
    household_size INTEGER NOT NULL DEFAULT 1,
    dietary_restrictions JSON,
    allergies JSON,
    cuisine_preferences JSON,
    cooking_skill_level TEXT NOT NULL DEFAULT 'intermediate',
    max_cooking_time_minutes INTEGER,
    budget_conscious BOOLEAN NOT NULL DEFAULT FALSE,
    reduce_waste_priority BOOLEAN NOT NULL DEFAULT TRUE,
    notification_preferences JSON NOT NULL,
    learning_data JSON,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Recipes
CREATE TABLE recipes (
    recipe_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT NOT NULL,
    ingredients JSON NOT NULL,
    steps JSON NOT NULL,
    prep_time_minutes INTEGER NOT NULL,
    cook_time_minutes INTEGER NOT NULL,
    total_time_minutes INTEGER NOT NULL,
    cuisine_type TEXT,
    difficulty TEXT NOT NULL,
    servings INTEGER NOT NULL,
    calories_per_serving INTEGER,
    protein_g_per_serving REAL,
    carbs_g_per_serving REAL,
    fat_g_per_serving REAL,
    tags JSON,
    dietary_restrictions JSON,
    equipment JSON NOT NULL,
    source TEXT,
    author TEXT,
    image_url TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_recipes_difficulty ON recipes(difficulty);
CREATE INDEX idx_recipes_total_time ON recipes(total_time_minutes);

-- User-Recipe Interactions
CREATE TABLE user_recipes (
    user_id TEXT NOT NULL,
    recipe_id TEXT NOT NULL,
    user_rating REAL,
    times_cooked INTEGER NOT NULL DEFAULT 0,
    last_cooked_date TIMESTAMP,
    favorite BOOLEAN NOT NULL DEFAULT FALSE,
    notes TEXT,
    PRIMARY KEY (user_id, recipe_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (recipe_id) REFERENCES recipes(recipe_id)
);

-- Cooking Sessions
CREATE TABLE cooking_sessions (
    session_id TEXT PRIMARY KEY,
    recipe_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP,
    current_step INTEGER NOT NULL DEFAULT 0,
    status TEXT NOT NULL DEFAULT 'in_progress',
    ingredients_used JSON NOT NULL,
    deviations JSON,
    errors_detected JSON,
    user_rating INTEGER,
    outcome_notes TEXT,
    photos JSON,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (recipe_id) REFERENCES recipes(recipe_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE INDEX idx_cooking_sessions_user ON cooking_sessions(user_id);
CREATE INDEX idx_cooking_sessions_status ON cooking_sessions(status);

-- Inventory History (Audit Log)
CREATE TABLE inventory_history (
    history_id TEXT PRIMARY KEY,
    item_id TEXT NOT NULL,
    action TEXT NOT NULL, -- 'added', 'updated', 'removed', 'consumed', 'expired'
    previous_state JSON,
    new_state JSON,
    changed_by TEXT, -- 'user', 'system', 'auto_scan'
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (item_id) REFERENCES food_items(item_id)
);

CREATE INDEX idx_inventory_history_item ON inventory_history(item_id);
CREATE INDEX idx_inventory_history_timestamp ON inventory_history(timestamp);
```

#### 4.2.2 Vector Database (ChromaDB)

**Collections**:

1. **recipes_collection**
   - Purpose: Semantic search for recipes
   - Embeddings: Recipe name + description + ingredients
   - Metadata: difficulty, cuisine_type, total_time, tags
   - Use case: "Find recipes similar to chicken stir fry"

2. **ingredients_collection**
   - Purpose: Ingredient substitution lookup
   - Embeddings: Ingredient names and descriptions
   - Metadata: category, common_uses, flavor_profile
   - Use case: "What can I use instead of heavy cream?"

3. **user_preferences_collection**
   - Purpose: Store user's liked/disliked patterns
   - Embeddings: Natural language preferences
   - Metadata: user_id, preference_type, strength
   - Use case: "User prefers spicy Asian dishes with quick cooking time"

#### 4.2.3 Redis Data Structures

**Key Patterns**:

```
# Global Kitchen State
kitchen:global_state → Hash
  Fields: active_recipe_id, users_present, last_activity, temperature

# Device Contexts
device:{device_id}:context → Hash
  Fields: status, last_seen, battery_level, current_task
  TTL: 1 hour

# Conversation History
conversation:{device_id} → List
  Elements: JSON messages (role, content, timestamp)
  TTL: 24 hours
  Max length: 20 messages

# Active Recipe Session
kitchen:active_recipe → Hash
  Fields: recipe_id, recipe_data, started_at, current_step, user_id
  TTL: 12 hours

# Inventory Cache
cache:inventory → String (JSON)
  Content: Serialized FoodInventory object
  TTL: 30 minutes

# LLM Request Queue
llm:queue:priority_{1-5} → Sorted Set
  Score: Timestamp (for FIFO within priority)
  Members: JSON request objects

# Expiry Alerts (Scheduled)
alerts:expiry:{date} → Set
  Members: item_ids that expire on this date
  TTL: 7 days after date
```

### 4.3 API Response Formats

#### 4.3.1 Standard Response Envelope

All API responses follow this structure:

```json
{
  "success": true,
  "timestamp": "2025-10-19T14:30:00Z",
  "data": { /* Response payload */ },
  "error": null,
  "metadata": {
    "request_id": "req_abc123",
    "processing_time_ms": 245
  }
}
```

Error response:

```json
{
  "success": false,
  "timestamp": "2025-10-19T14:30:00Z",
  "data": null,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Expiry date cannot be in the past",
    "details": {
      "field": "expiry_date",
      "provided_value": "2025-10-01"
    }
  },
  "metadata": {
    "request_id": "req_abc123"
  }
}
```

---

## 5. Component Specifications

### 5.1 Centralized LLM Hub

#### 5.1.1 Purpose & Responsibilities

**Primary Functions**:
- Serve as single point of LLM inference for all devices
- Manage request queue with priority-based scheduling
- Build context from shared memory and device-specific state
- Parse LLM responses and dispatch actions
- Update shared memory with results

**Key Design Decisions**:
- **Why centralized?** Efficient resource use, unified context, consistent reasoning
- **Why priority queue?** Safety alerts must preempt recipe suggestions
- **Why context builder?** LLM needs full picture without overwhelming token budget

#### 5.1.2 Sub-Components

**A. Request Queue Manager**

**Responsibilities**:
- Accept requests from all devices
- Prioritize based on urgency and type
- Ensure fair access (prevent starvation)
- Handle request timeouts

**Priority Levels**:
1. **Safety Critical** (Priority 1): Food safety alerts, cooking hazards
2. **User Input** (Priority 2): Voice commands, user queries
3. **Real-time Guidance** (Priority 3): Active cooking assistance
4. **Recipe Generation** (Priority 4): Meal suggestions, planning
5. **Background Tasks** (Priority 5): Analytics, learning, optimization

**Queue Policies**:
- FIFO within same priority level
- Priority 1 requests interrupt current processing (if Priority 4-5)
- Priority 2-3 requests wait for current task completion
- Maximum wait time: 30 seconds (timeout and return error)
- Queue size limit: 100 requests per priority (back-pressure mechanism)

**B. Context Builder**

**Responsibilities**:
- Fetch relevant context for each LLM request
- Optimize token usage (only include necessary info)
- Format context in consistent structure for LLM
- Cache frequently accessed data

**Context Assembly Logic**:

For each request:
1. **Device State**: Current device status, capabilities
2. **Conversation History**: Last 5-10 messages with this device
3. **Shared Kitchen State**: Active recipe, user presence, time of day
4. **Inventory**: Current food items (if relevant to request)
5. **User Profile**: Preferences, restrictions (if relevant)
6. **Domain Knowledge**: Recipes, nutritional data (retrieved via vector search)

**Token Budget Management**:
- Total context limit: 6,000 tokens (leave 2,000 for response)
- Priority allocation:
  - System prompt: 500 tokens
  - Request-specific context: 3,000 tokens
  - Conversation history: 1,500 tokens
  - Domain knowledge: 1,000 tokens
- If over budget: Truncate conversation history first, then domain knowledge

**C. LLM Inference Engine**

**Specifications**:
- Model: LLaVA 13B (multimodal) or Llama 3.1 13B (text-only)
- Backend: Ollama for easy model management
- Quantization: 4-bit (Q4_K_M) for performance vs quality balance
- Context window: 8,192 tokens
- Expected latency: 2-5 seconds for typical request

**Inference Modes**:
- **Text Mode**: For voice queries, recipe generation, analysis
- **Vision Mode**: For image analysis (fridge scans, cooking progress)
- **Multimodal Mode**: Combined (e.g., "What's in this image?" + follow-up questions)

**D. Response Parser & Validator**

**Responsibilities**:
- Extract structured data from LLM natural language response
- Validate against schemas
- Check safety constraints
- Format for device consumption

**Parsing Strategies**:
1. **JSON Extraction**: LLM instructed to return JSON, parse directly
2. **Markdown Extraction**: Handle ```json code blocks
3. **Regex Fallback**: Extract key-value pairs if JSON fails
4. **Error Handling**: If parsing fails, re-prompt LLM for structured output

**Safety Validation**:
- Food safety rules: Expiry dates, temperature safety zones
- Cooking safety: Temperature limits, time constraints
- Nutritional warnings: Allergen detection, dietary restriction violations
- If violation detected: Reject action, log incident, notify user

**E. Action Dispatcher**

**Responsibilities**:
- Route parsed actions to appropriate services
- Update inventory database
- Send commands to devices
- Update shared memory
- Trigger notifications

**Action Types**:
- **Inventory Actions**: Add, update, remove food items
- **Recipe Actions**: Save recipe, start cooking session, update step
- **Device Actions**: Display message, play audio, capture image
- **User Actions**: Send notification, request confirmation
- **System Actions**: Schedule task, update cache, log event

### 5.2 Input Processing Pipeline

#### 5.2.1 Voice Input Processor

**Purpose**: Convert user speech to structured food item data

**Pipeline Stages**:

1. **Audio Capture**
   - Device microphone captures audio
   - Format: WAV, 16kHz, mono
   - Max duration: 30 seconds
   - Noise reduction applied

2. **Speech-to-Text**
   - Engine: OpenAI Whisper (medium model)
   - Language: Auto-detect (supports 99 languages)
   - Output: Transcript with timestamp and confidence
   - Latency: ~1-2 seconds for 10-second audio

3. **Intent Classification**
   - Determine if input is: food addition, query, command, or other
   - Use lightweight classifier before LLM (save resources)
   - If unclear: Route to LLM for classification

4. **Entity Extraction (via LLM)**
   - Extract: Item names, quantities, units, expiry dates, notes
   - Handle ambiguity: "a few apples" → quantity: 3-5 (ask for clarification)
   - Context-aware: "more milk" → check existing milk quantity

5. **Confirmation Generation**
   - Create human-readable summary
   - Highlight uncertainties
   - Provide edit interface

**Example Prompt Template**:

```
User said: "{transcript}"

Extract food items mentioned. For each item:
- name: Standardized name (e.g., "chicken breast" not "some chicken")
- quantity: Number (if mentioned, else null)
- unit: Standard unit (pieces, lbs, oz, etc.)
- expiry_date: ISO format YYYY-MM-DD (if mentioned)
- category: meat, dairy, vegetable, fruit, grain, condiment, beverage, other
- notes: Any additional info

Return JSON array. If no items, return [].
```

#### 5.2.2 Image Input Processor

**Purpose**: Analyze fridge images to detect and catalog food items

**Pipeline Stages**:

1. **Image Preprocessing**
   - Resize: Max 1920x1080 (balance detail vs processing time)
   - Enhance: Auto-contrast, brightness adjustment
   - Denoise: Reduce camera noise
   - Format: JPEG with 85% quality

2. **Vision Analysis (via LLM)**
   - Model: LLaVA 13B or GPT-4V
   - Detect: All visible food items
   - Read: Labels, expiry dates, brand names
   - Estimate: Quantities (count or volume)
   - Assess: Freshness (visual indicators like wilting, mold)

3. **Change Detection**
   - Compare with previous scan (if available)
   - Identify: Added items, removed items, quantity changes
   - Calculate: Confidence score for each change

4. **Validation & Enrichment**
   - Cross-reference with barcode database (if available)
   - Look up nutritional info
   - Estimate expiry dates based on item type (if not visible)

5. **Confirmation Interface**
   - Show detected changes side-by-side with previous state
   - Highlight low-confidence detections for user review
   - Allow quick edits

**Example Vision Prompt Template**:

```
Analyze this refrigerator interior image.

Identify all visible food items with:
1. Item name (specific: "2% milk" not just "milk")
2. Quantity (count items or estimate volume)
3. Packaging (carton, bottle, container, fresh produce, etc.)
4. Visible expiry date (read labels carefully, format: YYYY-MM-DD)
5. Condition (fresh, opened, wilting, spoiled)
6. Location (top shelf, bottom shelf, door, drawer, etc.)
7. Confidence (0.0-1.0)

Return as JSON array. Only include clearly identifiable items.
Example:
[
  {
    "name": "Whole Milk",
    "quantity": 1,
    "unit": "gallon",
    "packaging": "plastic jug",
    "expiry_date": "2025-10-28",
    "condition": "fresh",
    "location": "door",
    "confidence": 0.95
  }
]
```

**OCR Enhancement**:
- For expiry date reading, use dedicated OCR (Tesseract) in addition to LLM
- Cross-validate LLM and OCR results
- If discrepancy: Flag for user verification

#### 5.2.3 Manual Entry Interface

**Purpose**: Allow precise, structured input via touch interface

**Form Fields**:
- Item name: Text input with autocomplete (from previous items)
- Category: Dropdown selector
- Quantity: Number input + unit selector
- Expiry date: Date picker with quick options (today, tomorrow, +3 days, +1 week)
- Location: Visual fridge map selector
- Notes: Optional text area

**UX Features**:
- Quick add: Tap frequently used items from recent/common list
- Barcode scan: Open camera to scan barcode for auto-fill
- Voice assist: "Add milk" while in manual entry mode
- Batch entry: Add multiple items in one session

### 5.3 Expiry Tracking System

#### 5.3.1 Monitoring & Alerting

**Background Process**:
- Runs: Daily at 8:00 AM (configurable)
- Scans: All food items in inventory
- Calculates: Days until expiry for each item
- Categorizes: Expired, urgent (≤1 day), expiring_soon (≤3 days), fresh

**Alert Logic**:

**Immediate Alerts (Push Notification)**:
- Expired items: "⚠️ Warning: Chicken breast expired 2 days ago. Discard for safety."
- Urgent (≤1 day): "🚨 Use today: Milk expires tonight. Here are 3 recipes..."

**Scheduled Alerts (Morning Summary)**:
- Expiring soon (≤3 days): "📅 Expiring this week: Chicken (2 days), Yogurt (3 days). Suggestions..."

**Notification Channels**:
1. Smart Fridge Display: Persistent banner
2. Mobile App: Push notification
3. Email: Daily summary (opt-in)
4. Voice: Announcement when user approaches fridge (future)

#### 5.3.2 Proactive Recipe Suggestions

**Triggering Conditions**:
- Items expiring within 3 days AND user hasn't cooked recently using those items
- Multiple items from same category expiring (e.g., 3 types of vegetables)
- High-value items expiring (meat, dairy)

**Suggestion Algorithm**:

1. **Identify Priority Items**
   - Weight by: Days until expiry, cost, versatility
   - Sort: Most urgent first

2. **Query Recipe Database**
   - Vector search: Recipes using priority items
   - Filter: By user preferences, dietary restrictions, available time

3. **Rank Results**
   - Score = (Expiring items used / Total expiring items) × 0.5
            + (Available ingredients / Required ingredients) × 0.3
            + (User preference match) × 0.2

4. **Generate Notification**
   - Top 3-5 recipes
   - Show what expiring items each uses
   - Include missing ingredients (if any)
   - Provide quick actions: Start cooking, Save for later, Add to shopping list

**Example Alert**:

```
🍗 Food Expiring Soon

Chicken breast expires in 2 days
Bell peppers expire in 3 days

Perfect recipes:
┌─────────────────────────────────────────┐
│ 🍛 Chicken Stir Fry                     │
│ ✓ Uses: chicken, bell peppers           │
│ ⏱️ 25 minutes                            │
│ Missing: soy sauce, ginger              │
│ [Start Cooking] [View Recipe]           │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ 🥘 Chicken Fajitas                      │
│ ✓ Uses: chicken, bell peppers           │
│ ⏱️ 30 minutes                            │
│ Missing: tortillas, lime                │
│ [Start Cooking] [View Recipe]           │
└─────────────────────────────────────────┘
```

#### 5.3.3 Expiry Date Inference

**Challenge**: Not all items have visible expiry dates

**Solution: Heuristic + Learning-Based Estimation**

**Default Shelf Life by Category** (from door close/addition date):

| Category | Shelf Life | Source |
|----------|------------|--------|
| Fresh meat (raw) | 1-2 days | USDA guidelines |
| Fresh fish | 1-2 days | USDA guidelines |
| Cooked meat | 3-4 days | USDA guidelines |
| Milk (opened) | 5-7 days | Industry standard |
| Milk (sealed) | Use package date | - |
| Eggs | 3-5 weeks | USDA guidelines |
| Fresh vegetables (leafy) | 3-7 days | USDA guidelines |
| Fresh vegetables (root) | 1-3 weeks | USDA guidelines |
| Fresh fruit (berries) | 3-7 days | USDA guidelines |
| Fresh fruit (citrus) | 1-4 weeks | USDA guidelines |
| Cheese (hard) | 3-4 weeks (opened) | USDA guidelines |
| Yogurt (opened) | 1-2 weeks | Industry standard |
| Leftovers | 3-4 days | USDA guidelines |

**Adjustment Factors**:
- If `opened_date` exists: Reduce shelf life by 30-50%
- If stored in `freezer`: Extend shelf life by 10x
- If `container_type` is "tupperware": Increase leftovers shelf life by 1 day (sealed properly)

**Learning Component**:
- Track: When users discard items vs when system predicted expiry
- Adjust: Shelf life estimates based on user's actual behavior
- Personalize: Different households may have different standards

### 5.4 Recipe Engine

#### 5.4.1 Recipe Generation

**Trigger Points**:
- User explicitly asks: "What can I cook?"
- Proactive suggestion: Expiring items detected
- Meal planning: User schedules weekly meal plan
- Continuous learning: Suggest new recipes based on cooking history

**Generation Modes**:

**Mode 1: Inventory-Based (What can I make right now?)**
- Input: Current food inventory
- Process: Find recipes with highest ingredient match
- Output: 5-10 recipes ranked by match score
- Focus: Minimize missing ingredients

**Mode 2: Expiry-Prioritized (What should I cook to avoid waste?)**
- Input: Expiring items + full inventory
- Process: Find recipes that maximize use of expiring items
- Output: 3-5 recipes ranked by expiring items used
- Focus: Waste reduction

**Mode 3: Constraint-Based (I want specific type of meal)**
- Input: User constraints (cuisine, time, difficulty, equipment)
- Process: Filter recipe database, then match with inventory
- Output: Recipes meeting constraints, with shopping list for missing items
- Focus: User satisfaction

**Mode 4: Discovery (Surprise me / Expand my repertoire)**
- Input: User's cooking history (avoid repeats) + preferences
- Process: Find novel recipes similar to past favorites
- Output: 3-5 recipes user hasn't tried, with high predicted appeal
- Focus: Variety and learning

#### 5.4.2 LLM Recipe Generation Prompt Template

```
You are a creative chef assistant. Generate recipe suggestions based on the following:

AVAILABLE INGREDIENTS:
{formatted_inventory}

EXPIRING SOON (PRIORITY):
{expiring_items}

USER PREFERENCES:
- Dietary restrictions: {dietary_restrictions}
- Allergies: {allergies}
- Cuisine preferences: {cuisine_preferences}
- Cooking skill level: {skill_level}
- Max cooking time: {max_time} minutes
- Household size: {servings} people

CONSTRAINTS:
{additional_constraints}

PAST COOKING HISTORY (to avoid repetition):
{recent_recipes}

Generate {num_recipes} recipe suggestions. For each recipe:
{
  "name": "Recipe name",
  "description": "Brief 1-2 sentence description",
  "cuisine_type": "Italian/Chinese/etc",
  "difficulty": "easy/medium/hard",
  "ingredients_used": ["chicken", "rice", "onion"],  // from available inventory
  "ingredients_needed": ["soy sauce", "ginger"],     // must be purchased
  "expiring_items_used": ["chicken", "bell pepper"], // from priority list
  "prep_time_minutes": 15,
  "cook_time_minutes": 30,
  "total_time_minutes": 45,
  "servings": 4,
  "equipment": ["stove", "large_pan"],
  "steps": [
    "Step 1: ...",
    "Step 2: ...",
    ...
  ],
  "match_score": 0.85,  // 0-1, how well it matches available ingredients
  "calories_per_serving": 450,
  "tags": ["quick", "healthy", "family-friendly"]
}

Return as JSON array. Prioritize recipes using expiring ingredients.
```

#### 5.4.3 Recipe Ranking Algorithm

**Ranking Factors**:

1. **Ingredient Match Score** (40% weight)
   - Formula: (Available ingredients / Required ingredients)
   - Boost: If all required ingredients available (+0.2 bonus)
   - Penalty: For each missing ingredient (-0.1)

2. **Expiry Priority Score** (30% weight)
   - Formula: (Expiring items used / Total expiring items)
   - Boost: Recipes using items expiring ≤1 day (+0.3)
   - Boost: Recipes using items expiring ≤3 days (+0.1)

3. **User Preference Score** (20% weight)
   - Cuisine match: +0.15 if user's top 3 cuisines
   - Difficulty match: +0.10 if matches user skill level
   - Time match: +0.10 if within preferred cooking time
   - Dietary compliance: +0.15 if meets all restrictions
   - Past rating: Factor in if user cooked this before (weighted by recency)

4. **Novelty Score** (10% weight)
   - Penalty: If cooked within last 7 days (-0.3)
   - Penalty: If cooked within last 30 days (-0.1)
   - Boost: If similar to liked recipes but never tried (+0.2)

**Final Score Calculation**:
```
Final Score = (Ingredient Match × 0.4) 
            + (Expiry Priority × 0.3)
            + (User Preference × 0.2)
            + (Novelty × 0.1)
            
Clamp to [0, 1]
```

**Diversity Enforcement**:
- If top 5 recipes are all same cuisine: Replace #4 and #5 with different cuisines
- If top 5 recipes all use same primary ingredient: Diversify
- If top 5 recipes all require same equipment: Ensure at least 2 different methods

#### 5.4.4 Recipe Database Management

**Initial Seeding**:
- Source: Public recipe APIs (Edamam, Spoonacular)
- Volume: 10,000 recipes covering major cuisines
- Processing: Standardize format, extract features, generate embeddings

**User-Contributed Recipes**:
- Allow users to add custom recipes
- Validation: Check for required fields, reasonable values
- Moderation: Flag inappropriate content (if public sharing enabled)

**LLM-Generated Recipes**:
- When user requests combination not in database
- Store successful LLM generations for future use
- Mark as "AI-generated" vs "curated"

**Quality Control**:
- Track: User ratings, completion rates, re-cook frequency
- Promote: High-performing recipes
- Demote/Remove: Consistently low-rated or abandoned recipes

**Continuous Improvement**:
- A/B test: Different recipe suggestions for similar inventories
- Learn: Which ranking factors matter most for user satisfaction
- Adapt: Adjust weights in ranking algorithm based on outcomes

---

## 6. Communication Protocols

### 6.1 MQTT (Message Queuing Telemetry Transport)

#### 6.1.1 Purpose & Use Cases

**Best for**:
- Device telemetry (sensor data streams)
- Event notifications (door opened, temperature change)
- Lightweight pub/sub messaging
- Real-time status updates

**Why MQTT**:
- Low bandwidth (< 10 KB per message typically)
- Low latency (< 50ms)
- Persistent connections (always-on devices)
- QoS levels for reliability
- Industry standard for IoT

#### 6.1.2 Topic Hierarchy

**Topic Structure**: `{domain}/{device_type}/{device_id}/{message_type}`

**Example Topics**:

```
home/fridge/fridge_001/status           # Device health status
home/fridge/fridge_001/telemetry        # Continuous sensor data
home/fridge/fridge_001/input            # User input events
home/fridge/fridge_001/response         # LLM responses to device
home/fridge/fridge_001/alert            # Urgent notifications
home/fridge/fridge_001/command          # Commands to device

home/cooking_camera/camera_001/status
home/cooking_camera/camera_001/video_frame
home/cooking_camera/camera_001/guidance

home/hub/llm/queue                      # LLM request submissions
home/hub/llm/status                     # LLM hub health
home/hub/kitchen/state                  # Global kitchen state updates
```

#### 6.1.3 Message Formats

**Device Status** (`home/fridge/fridge_001/status`):
```json
{
  "device_id": "fridge_001",
  "device_type": "smart_fridge",
  "status": "online",
  "timestamp": "2025-10-19T14:30:00Z",
  "battery_level": null,
  "temperature": 37.2,
  "humidity": 65,
  "door_status": "closed",
  "last_scan": "2025-10-19T08:15:00Z",
  "firmware_version": "1.2.3"
}
```

**Telemetry** (`home/fridge/fridge_001/telemetry`):
```json
{
  "device_id": "fridge_001",
  "timestamp": "2025-10-19T14:30:00Z",
  "temperature": 37.2,
  "humidity": 65,
  "door_open_count_today": 15,
  "power_consumption_watts": 120
}
```

**Input Event** (`home/fridge/fridge_001/input`):
```json
{
  "device_id": "fridge_001",
  "event_type": "voice_input",
  "timestamp": "2025-10-19T14:30:00Z",
  "data": {
    "audio_format": "wav",
    "audio_base64": "...",
    "transcription": "I bought chicken and milk"  // if available
  },
  "priority": 2
}
```

**LLM Response** (`home/fridge/fridge_001/response`):
```json
{
  "request_id": "req_abc123",
  "device_id": "fridge_001",
  "timestamp": "2025-10-19T14:30:05Z",
  "response_type": "food_items_extracted",
  "data": {
    "items": [
      {
        "name": "chicken breast",
        "quantity": 2,
        "unit": "lbs",
        "category": "meat",
        "expiry_date": null
      }
    ],
    "needs_confirmation": true,
    "confidence": 0.92
  }
}
```

**Alert** (`home/fridge/fridge_001/alert`):
```json
{
  "alert_id": "alert_xyz789",
  "device_id": "fridge_001",
  "timestamp": "2025-10-19T08:00:00Z",
  "alert_type": "expiry_warning",
  "severity": "high",
  "message": "Chicken breast expires in 1 day",
  "data": {
    "expiring_items": [
      {
        "item_id": "item_123",
        "name": "chicken breast",
        "expiry_date": "2025-10-20",
        "days_remaining": 1
      }
    ],
    "suggested_recipes": [...]
  },
  "actions": [
    {"label": "View Recipes", "action": "show_recipes"},
    {"label": "Snooze", "action": "snooze_alert"},
    {"label": "Dismiss", "action": "dismiss_alert"}
  ]
}
```

#### 6.1.4 QoS Levels

**Quality of Service Selection**:

- **QoS 0** (At most once): Telemetry data (temperature readings) - OK if occasional message lost
- **QoS 1** (At least once): User input, status updates - Duplicates acceptable
- **QoS 2** (Exactly once): Alerts, commands - No duplicates or loss allowed

**Retained Messages**:
- Device status: Retained (so new subscribers get last known state)
- Telemetry: Not retained (historical data not needed)
- Alerts: Not retained (time-sensitive)

### 6.2 HTTP REST API

#### 6.2.1 Purpose & Use Cases

**Best for**:
- Request-response patterns
- CRUD operations (Create, Read, Update, Delete)
- Synchronous queries
- External integrations

**Why REST**:
- Universal compatibility
- Easy testing (Postman, cURL)
- Stateless (scalable)
- Well-understood patterns

#### 6.2.2 Endpoint Specifications

**Base URL**: `http://hub.local:8080/api/v1`

**Authentication**: Bearer token (JWT) in header
```
Authorization: Bearer <token>
```

**Endpoints**:

**Inventory Management**:

```
GET    /inventory                    # Get full inventory
GET    /inventory/items/{item_id}    # Get specific item
POST   /inventory/items              # Add new item
PUT    /inventory/items/{item_id}    # Update item
DELETE /inventory/items/{item_id}    # Remove item
GET    /inventory/expiring           # Get expiring items
GET    /inventory/categories         # Get items by category
POST   /inventory/scan               # Trigger manual scan
```

**Recipe Management**:

```
GET    /recipes                      # Search recipes
GET    /recipes/{recipe_id}          # Get recipe details
POST   /recipes/suggest              # Get recipe suggestions
GET    /recipes/favorites            # Get user's favorite recipes
POST   /recipes/{recipe_id}/rate     # Rate a recipe
GET    /recipes/history              # Get cooking history
```

**Cooking Sessions**:

```
POST   /cooking/sessions             # Start cooking session
GET    /cooking/sessions/{session_id}# Get session details
PUT    /cooking/sessions/{session_id}/step  # Update current step
POST   /cooking/sessions/{session_id}/complete  # Complete session
GET    /cooking/active               # Get active session
```

**User Management**:

```
GET    /users/profile                # Get user profile
PUT    /users/profile                # Update profile
GET    /users/preferences            # Get preferences
PUT    /users/preferences            # Update preferences
```

**System**:

```
GET    /system/status                # Get hub status
GET    /system/devices               # List connected devices
GET    /system/health                # Health check
```

#### 6.2.3 Request/Response Examples

**POST /inventory/items** (Add new item):

Request:
```json
{
  "name": "Chicken Breast",
  "category": "meat",
  "quantity": 2,
  "unit": "lbs",
  "expiry_date": "2025-10-25",
  "location": "main",
  "input_method": "manual",
  "notes": "Organic, bought at Whole Foods"
}
```

Response (201 Created):
```json
{
  "success": true,
  "data": {
    "item_id": "item_abc123",
    "name": "Chicken Breast",
    "category": "meat",
    "quantity": 2.0,
    "unit": "lbs",
    "original_quantity": 2.0,
    "added_date": "2025-10-19T14:30:00Z",
    "expiry_date": "2025-10-25T00:00:00Z",
    "location": "main",
    "status": "fresh",
    "confidence": 1.0,
    "input_method": "manual",
    "confirmed_by_user": true,
    "notes": "Organic, bought at Whole Foods"
  }
}
```

**POST /recipes/suggest** (Get recipe suggestions):

Request:
```json
{
  "filters": {
    "max_time_minutes": 45,
    "difficulty": "easy",
    "cuisine_type": "Italian"
  },
  "prioritize_expiring": true,
  "num_recipes": 5
}
```

Response (200 OK):
```json
{
  "success": true,
  "data": {
    "recipes": [
      {
        "recipe_id": "recipe_xyz789",
        "name": "Chicken Alfredo",
        "description": "Creamy pasta with chicken and parmesan",
        "match_score": 0.92,
        "ingredients_available": 8,
        "ingredients_total": 9,
        "ingredients_missing": ["heavy cream"],
        "expiring_items_used": ["chicken breast", "parmesan cheese"],
        "prep_time_minutes": 10,
        "cook_time_minutes": 25,
        "difficulty": "easy",
        "image_url": "https://...",
        "user_rating": null,
        "times_cooked": 0
      },
      // ... 4 more recipes
    ],
    "inventory_snapshot": {
      "total_items": 45,
      "expiring_soon": 3
    }
  }
}
```

**POST /cooking/sessions** (Start cooking):

Request:
```json
{
  "recipe_id": "recipe_xyz789",
  "servings": 4,
  "notes": "Making for family dinner"
}
```

Response (201 Created):
```json
{
  "success": true,
  "data": {
    "session_id": "session_abc123",
    "recipe_id": "recipe_xyz789",
    "recipe_name": "Chicken Alfredo",
    "start_time": "2025-10-19T18:00:00Z",
    "current_step": 0,
    "total_steps": 8,
    "status": "in_progress",
    "ingredients_used": [
      {"item_id": "item_abc123", "name": "chicken breast", "quantity_used": 1.5}
    ],
    "estimated_completion": "2025-10-19T18:35:00Z"
  }
}
```

#### 6.2.4 Error Responses

**400 Bad Request**:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid expiry date",
    "details": {
      "field": "expiry_date",
      "issue": "Date cannot be in the past"
    }
  }
}
```

**404 Not Found**:
```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Item not found",
    "details": {
      "item_id": "item_nonexistent"
    }
  }
}
```

**500 Internal Server Error**:
```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred",
    "details": {
      "request_id": "req_abc123"
    }
  }
}
```

### 6.3 WebSocket

#### 6.3.1 Purpose & Use Cases

**Best for**:
- Real-time bidirectional communication
- Live cooking guidance (Phase 2)
- Continuous video stream analysis
- Chat-like interactions

**Connection URL**: `ws://hub.local:8080/ws`

#### 6.3.2 Message Types

**Client → Server**:

```json
{
  "type": "subscribe",
  "channels": ["cooking_guidance", "alerts"]
}
```

```json
{
  "type": "video_frame",
  "session_id": "session_abc123",
  "frame_base64": "...",
  "timestamp": "2025-10-19T18:05:00Z"
}
```

**Server → Client**:

```json
{
  "type": "guidance",
  "session_id": "session_abc123",
  "message": "Your chicken looks perfect! Flip it now.",
  "timestamp": "2025-10-19T18:05:01Z"
}
```

```json
{
  "type": "alert",
  "severity": "high",
  "message": "Temperature too high! Reduce heat immediately.",
  "timestamp": "2025-10-19T18:05:30Z"
}
```

### 6.4 Protocol Selection Matrix

| Use Case | Protocol | Reason |
|----------|----------|--------|
| Device status updates | MQTT | Lightweight, persistent connection |
| User adds item via voice | MQTT | Event-driven, low latency |
| Query inventory | HTTP REST | Request-response, stateless |
| Start cooking session | HTTP REST | Transactional, needs confirmation |
| Live cooking guidance | WebSocket | Bidirectional, real-time |
| Video frame analysis | WebSocket | Continuous stream |
| Expiry alert | MQTT | Push notification |
| Recipe search | HTTP REST | Synchronous query |

---

## 7. User Flows

### 7.1 Primary Flow: Voice-Based Food Addition

**Scenario**: User returns from grocery shopping and wants to quickly add items to inventory

**Steps**:

1. **Trigger**
   - User approaches fridge
   - Fridge detects presence (optional: motion sensor)
   - Display shows: "👋 Welcome back! Say 'Hey Fridge' to add items"

2. **Voice Activation**
   - User: "Hey Fridge, I bought groceries"
   - Fridge: Microphone activates, LED indicator lights up
   - Display shows: 🎤 Listening...

3. **User Statement**
   - User: "I bought chicken breast, a gallon of milk, strawberries, and yogurt. The chicken expires on October 25th."
   - Fridge: Audio captured and sent to LLM Hub

4. **Processing**
   - Speech-to-text conversion (Whisper)
   - LLM extracts structured data
   - Processing time: 2-4 seconds
   - Display shows: ⚙️ Processing...

5. **Confirmation Display**
   - Display shows:
   ```
   I understood:
   ✓ Chicken breast (2 lbs) - Expires Oct 25
   ✓ Milk (1 gallon) - Expires ?
   ✓ Strawberries (1 container) - Expires ?
   ✓ Yogurt (1 container) - Expires ?
   
   [Confirm] [Edit] [Cancel]
   ```

6. **User Review**
   - **Option A: Confirm** → Items added to inventory, success message shown
   - **Option B: Edit** → User taps item to modify quantity/expiry
   - **Option C: Cancel** → Items discarded, user can try again

7. **Success State**
   - Display shows:
   ```
   ✅ 4 items added to inventory
   
   💡 With your new ingredients, I can suggest:
   - Chicken Alfredo
   - Berry Smoothie
   - Greek Yogurt Parfait
   
   [View Recipes]
   ```

8. **Background Actions**
   - Inventory database updated
   - Shared memory cache refreshed
   - Expiry tracking activated for new items
   - Recipe suggestions pre-generated

**Alternative Paths**:

- **Low Confidence**: LLM is uncertain about some items
  ```
  I understood:
  ✓ Chicken breast (2 lbs)
  ⚠️ Not sure: "strawberries" or "blueberries"? 
  ⚠️ How much yogurt?
  
  Please clarify...
  ```

- **Ambiguous Quantities**: "a few apples"
  ```
  ✓ Apples (quantity: ?)
  
  Approximately how many?
  [3] [5] [10] [Other]
  ```

- **Repeated Item**: User already has milk in fridge
  ```
  ⚠️ You already have 1 gallon of milk (expires Oct 22)
  
  Did you:
  [Add another gallon] [Replace the old one] [Made a mistake]
  ```

### 7.2 Secondary Flow: Automatic Image Scanning

**Scenario**: User closes fridge door after removing/adding items

**Steps**:

1. **Trigger**
   - Door sensor detects door closed
   - System waits 2 seconds (ensure door fully closed)
   - Camera activates

2. **Image Capture**
   - 1080p photo taken
   - Image preprocessed (brightness, contrast)
   - Sent to LLM Hub
   - Display shows: 📸 Scanning...

3. **Vision Analysis**
   - LLM (LLaVA) analyzes image
   - Detects all visible food items
   - Reads labels for expiry dates
   - Processing time: 5-8 seconds

4. **Change Detection**
   - Compare with previous inventory state
   - Identify: New items, removed items, quantity changes
   - Calculate confidence scores

5. **Results Display**
   - **If changes detected**:
   ```
   📦 Inventory Changes Detected
   
   ✅ Added:
   - Eggs (12 pieces) - Expires Oct 30
   - Orange juice (1 bottle) - Expires Oct 26
   
   ❌ Removed:
   - Leftover pasta (was this eaten?)
   
   🔄 Updated:
   - Milk: 1 gallon → 0.5 gallon
   
   [Confirm All] [Review] [Ignore]
   ```
   
   - **If no changes**:
   ```
   ✅ Inventory up-to-date
   No changes detected
   ```

6. **User Action**
   - **Auto-confirm** (if high confidence >0.9): Changes applied after 10 seconds if no user input
   - **Manual review** (if low confidence): User must confirm
   - **Edit**: User can modify detected changes

7. **Background Actions**
   - Inventory updated
   - Items marked with confidence scores
   - Low-confidence items flagged for next manual scan

**Alternative Paths**:

- **Poor Lighting**: Camera detects insufficient light
  ```
  ⚠️ Too dark to scan
  Please open door briefly to turn on light,
  then close again for scan.
  ```

- **Obstructed View**: Items blocking camera
  ```
  ⚠️ Partial scan only
  Some items may be hidden.
  
  Detected: [list]
  
  [Confirm] [Manual Scan Later]
  ```

### 7.3 Tertiary Flow: Recipe Suggestion & Cooking

**Scenario**: User wants dinner ideas based on what's available

**Steps**:

1. **Initiation**
   - **Option A (Voice)**: "Hey Fridge, what can I cook for dinner?"
   - **Option B (Touch)**: User taps "Get Recipe Suggestions" button
   - **Option C (Proactive)**: System sends alert at 5pm: "Plan dinner?"

2. **Context Gathering**
   - System loads: Current inventory, expiring items, user preferences, time constraints
   - Display shows: 🔍 Finding recipes...

3. **LLM Recipe Generation**
   - Recipe engine queries LLM with full context
   - Generates 5-7 recipe suggestions
   - Ranks by relevance
   - Processing time: 3-6 seconds

4. **Recipe Display**
   ```
   🍽️ Dinner Suggestions
   
   ⭐⭐⭐⭐⭐ Chicken Stir Fry
   ✓ Uses chicken (expires in 2 days!)
   ⏱️ 25 minutes | 👨‍🍳 Easy
   Missing: Soy sauce, Ginger
   
   [View Recipe] [Start Cooking]
   
   ⭐⭐⭐⭐ Chicken Soup
   ✓ Uses chicken, carrots, celery
   ⏱️ 45 minutes | 👨‍🍳 Easy
   All ingredients available!
   
   [View Recipe] [Start Cooking]
   
   [See More]
   ```

5. **User Selection**
   - User taps "View Recipe" on Chicken Stir Fry

6. **Recipe Details**
   ```
   🍛 Chicken Stir Fry
   
   ⏱️ Prep: 10 min | Cook: 15 min | Total: 25 min
   🍽️ Serves: 4
   👨‍🍳 Difficulty: Easy
   
   Ingredients:
   ✓ 1.5 lbs chicken breast (you have 2 lbs)
   ✓ 2 cups rice (you have it)
   ✓ 1 onion (you have 3)
   ✓ 2 bell peppers (you have them)
   ❌ 3 tbsp soy sauce
   ❌ 1 tbsp fresh ginger
   
   [Add Missing to Shopping List]
   
   Instructions:
   1. Cut chicken into bite-sized pieces
   2. Heat oil in large pan over high heat
   3. Cook chicken until browned (6-7 min)
   ...
   
   [Start Cooking] [Save for Later]
   ```

7. **Decision Point**
   - **Path A**: User has all ingredients → [Start Cooking]
   - **Path B**: Missing ingredients → [Add to Shopping List] then [Start Later]

8. **Start Cooking** (Path A)
   - User taps [Start Cooking]
   - System creates cooking session
   - Inventory items marked as "in use"
   - Display switches to step-by-step mode:
   ```
   🍛 Chicken Stir Fry
   Step 1 of 8 (⏱️ 25 min remaining)
   
   📋 Cut chicken into bite-sized pieces
   
   [Mark Done] [Need Help] [Pause]
   ```

9. **Cooking Progress**
   - User marks steps as complete
   - Timer updates
   - System tracks progress
   - If cooking camera available (Phase 2): Real-time guidance provided

10. **Completion**
    ```
    🎉 Cooking Complete!
    
    Your Chicken Stir Fry is ready to serve!
    
    How did it turn out?
    ⭐⭐⭐⭐⭐ Rate this recipe
    
    [Take Photo] [Add Notes] [Done]
    ```

11. **Post-Cooking**
    - Inventory updated (ingredients marked as consumed)
    - User rating recorded
    - Recipe added to "Recently Cooked"
    - Learning: System notes user successfully completed this recipe

**Alternative Paths**:

- **No Good Matches**:
  ```
  😅 Limited recipe options with current inventory
  
  Suggested actions:
  1. [Generate Shopping List] for popular recipes
  2. [Order Groceries] (integrate with delivery service)
  3. [Use Just What You Have] (limited options)
  ```

- **User Wants Specific Cuisine**:
  ```
  User: "I want Italian food"
  
  System: "Got it! Filtering for Italian recipes..."
  
  [Shows Italian recipes matching inventory]
  ```

- **Pause During Cooking**:
  ```
  User taps [Pause]
  
  ⏸️ Cooking Paused
  You're on Step 3: "Sauté onions until translucent"
  
  [Resume] [Abandon] [Get Help]
  ```

### 7.4 Alert Flow: Expiry Warning

**Scenario**: System detects items expiring soon during daily check

**Steps**:

1. **Scheduled Task**
   - Runs at 8:00 AM daily
   - Scans all inventory for expiry dates
   - Identifies: Expired (0), Urgent (2), Expiring soon (1)

2. **Alert Generation**
   - LLM generates recipe suggestions using expiring items
   - Notification formatted
   - Sent to all user devices

3. **Fridge Display**
   ```
   ⚠️ Food Expiring Soon
   
   🚨 USE TODAY:
   - Chicken breast (expires tonight)
   - Heavy cream (expires tonight)
   
   📅 USE THIS WEEK:
   - Bell peppers (expires in 3 days)
   
   💡 Suggested Recipes:
   
   🍝 Chicken Alfredo
   ✓ Uses: chicken, heavy cream
   ⏱️ 30 minutes
   [View Recipe]
   
   [Snooze Until Noon] [Dismiss]
   ```

4. **Mobile Push Notification**
   ```
   🍗 Smart Fridge Alert
   2 items expire today
   
   Tap for recipe suggestions
   ```

5. **User Actions**
   - **View Recipe**: Opens recipe details
   - **Snooze**: Re-alert later
   - **Dismiss**: Mark as acknowledged
   - **No Action**: Alert persists on display

6. **Follow-Up**
   - If no action by 6 PM: Send reminder
   - If still no action by next day: Mark items as expired
   - Suggest disposal for safety

---

## 8. LLM Integration Strategy

### 8.1 Model Selection Criteria

#### 8.1.1 Requirements

**Must-Have Capabilities**:
1. **Vision + Language (Multimodal)**: Analyze fridge images
2. **Context Window ≥ 8K tokens**: Handle full inventory + conversation
3. **Structured Output**: Generate valid JSON
4. **Fast Inference**: < 5 seconds per request
5. **Local Deployment**: Run on Jetson Orin NX (16GB)

**Nice-to-Have**:
- Function calling / tool use
- Fine-tuning support
- Multiple language support
- Lower quantization options (4-bit)

#### 8.1.2 Model Comparison

| Model | Size | Multimodal | Context | Speed | Local | Verdict |
|-------|------|------------|---------|-------|-------|---------|
| **LLaVA 1.6 13B** | 13B | ✅ Yes | 4K | Fast | ✅ Yes | ⭐ **Recommended** |
| Llama 3.2 11B Vision | 11B | ✅ Yes | 128K | Medium | ✅ Yes | ⭐ Alternative |
| GPT-4V | Large | ✅ Yes | 128K | Medium | ❌ No | Good but cloud |
| Llama 3.1 13B | 13B | ❌ No | 128K | Fast | ✅ Yes | Text-only fallback |
| Phi-3 Vision | 4B | ✅ Yes | 4K | Very Fast | ✅ Yes | Lower quality |

**Selected: LLaVA 1.6 13B**
- Best balance of capability and speed
- Proven multimodal performance
- Runs well on Jetson Orin NX with 4-bit quantization
- Active community support
- Free and open source

#### 8.1.3 Hardware Requirements

**For LLaVA 13B (4-bit quantization)**:
- RAM: 12-14 GB
- VRAM: 10-12 GB
- Storage: 8 GB (model file)
- Inference time: 2-4 seconds (text), 5-8 seconds (vision)

**Recommended Hub Hardware**: NVIDIA Jetson Orin NX 16GB
- Sufficient memory for model + application
- Integrated GPU for acceleration
- Low power consumption (~15W)
- Fanless operation possible

### 8.2 Prompt Engineering Strategy

#### 8.2.1 System Prompt Template

```
You are an intelligent kitchen assistant integrated into a smart refrigerator system.

Your role:
- Help users manage their food inventory
- Suggest recipes based on available ingredients
- Prevent food waste by alerting about expiring items
- Provide cooking guidance and support

Your capabilities:
- Analyze images of refrigerator contents
- Understand voice commands about food items
- Access real-time inventory database
- Search recipe database
- Track expiry dates
- Learn user preferences over time

Your constraints:
- Always prioritize food safety (proper expiry dates, safe temperatures)
- Respect dietary restrictions and allergies
- Be helpful but concise (users are often in a hurry)
- When uncertain, ask for clarification rather than guessing
- Format responses as valid JSON when requested

Current context:
{context_will_be_injected_here}
```

#### 8.2.2 Task-Specific Prompts

**Voice Input - Food Extraction**:

```
User said: "{transcript}"

Extract food items from this statement. For each item:
- name: Standardized name (e.g., "chicken breast" not "some chicken")
- quantity: Number or null if not mentioned
- unit: Standard unit (pieces, lbs, oz, cups, etc.) or null
- expiry_date: YYYY-MM-DD format if mentioned, else null
- category: meat, dairy, vegetable, fruit, grain, condiment, beverage, other
- notes: Any additional context

Rules:
- If quantity not mentioned, set to null (don't guess)
- Standardize names (e.g., "whole milk" not just "milk")
- Convert relative dates ("tomorrow") to absolute dates (use current date: {current_date})
- If unsure about item, include it but mark confidence as low

Return as JSON array:
[
  {
    "name": "chicken breast",
    "quantity": 2,
    "unit": "lbs",
    "expiry_date": "2025-10-25",
    "category": "meat",
    "notes": null,
    "confidence": 0.95
  }
]

If no food items mentioned, return empty array [].
```

**Image Analysis - Fridge Scan**:

```
Analyze this refrigerator interior image.

Task: Identify all visible food items with maximum accuracy.

For each item, extract:
1. name: Specific product name (read labels if visible, e.g., "2% Milk" not "milk")
2. quantity: Count visible items or estimate volume/weight
3. unit: pieces, gallons, lbs, containers, etc.
4. packaging: carton, bottle, jar, plastic bag, fresh produce, etc.
5. expiry_date: Read label carefully (format YYYY-MM-DD), or null if not visible
6. condition: fresh, opened, wilting, spoiled, moldy
7. location: top_shelf, bottom_shelf, door, crisper, etc.
8. brand: If visible on packaging
9. confidence: 0.0-1.0 (how certain you are about this item)

Important:
- Only include items you can clearly identify
- Read text on labels very carefully for expiry dates
- If text is blurry or unreadable, set that field to null
- Distinguish between similar items (e.g., whole milk vs 2% milk)
- Count individual items (e.g., "6 eggs" not "egg carton")

Return as JSON array. Example:
[
  {
    "name": "2% Milk",
    "quantity": 1,
    "unit": "gallon",
    "packaging": "plastic jug",
    "expiry_date": "2025-10-28",
    "condition": "fresh",
    "location": "door",
    "brand": "Organic Valley",
    "confidence": 0.95
  },
  {
    "name": "Eggs",
    "quantity": 10,
    "unit": "pieces",
    "packaging": "carton",
    "expiry_date": null,
    "condition": "fresh",
    "location": "top_shelf",
    "brand": null,
    "confidence": 0.85
  }
]
```

**Recipe Generation**:

```
Generate recipe suggestions based on the following context:

AVAILABLE INGREDIENTS:
{inventory_formatted_as_list}

EXPIRING SOON (Priority - use these first!):
{expiring_items_list}

USER PROFILE:
- Dietary restrictions: {restrictions}
- Allergies: {allergies}
- Cooking skill level: {skill_level}
- Max cooking time: {max_time} minutes
- Preferred cuisines: {cuisine_preferences}
- Household size: {servings} people

CONSTRAINTS:
- Equipment available: {equipment_list}
- Budget conscious: {budget_flag}

RECENT COOKING HISTORY (avoid repetition):
{recent_recipes_names}

Task: Suggest {num_recipes} recipes that:
1. Maximize use of EXPIRING items
2. Use as many available ingredients as possible
3. Match user preferences and constraints
4. Are practical and achievable

For each recipe, provide:
{
  "name": "Recipe Name",
  "description": "Brief 1-2 sentence description",
  "cuisine_type": "Italian/Chinese/Mexican/etc",
  "difficulty": "easy/medium/hard",
  "ingredients": [
    {
      "name": "chicken breast",
      "quantity": 1.5,
      "unit": "lbs",
      "available": true,  // from inventory
      "expiring": true    // from priority list
    },
    {
      "name": "soy sauce",
      "quantity": 3,
      "unit": "tbsp",
      "available": false,  // must purchase
      "expiring": false
    }
  ],
  "steps": [
    "Step 1: Detailed instruction",
    "Step 2: Detailed instruction",
    ...
  ],
  "prep_time_minutes": 15,
  "cook_time_minutes": 30,
  "servings": 4,
  "equipment": ["stove", "large_pan"],
  "calories_per_serving": 450,
  "tags": ["quick", "healthy"],
  "match_score": 0.85,  // 0-1, based on ingredient availability
  "expiry_score": 0.90  // 0-1, how well it uses expiring items
}

Return as JSON array of recipes, sorted by expiry_score (highest first).
```

**Cooking Guidance** (Phase 2):

```
You are guiding a user through cooking: {recipe_name}

Current step ({step_number}/{total_steps}):
"{current_step_instruction}"

User is at the stove. I will send you images of their cooking progress.

Analyze the image and determine:
1. Is the user performing this step correctly?
2. What is the current state of the food? (undercooked, perfect, overcooked, burning, etc.)
3. Any visible errors or issues?
4. Is this step complete, or should cooking continue?
5. Any safety concerns? (smoke, flames, splatter, etc.)
6. Helpful tips or encouragement?

Return as JSON:
{
  "step_status": "in_progress/complete/error",
  "food_state": "description of current state",
  "errors": ["error1", "error2"],
  "safety_concerns": ["concern1"],
  "should_continue_cooking": true/false,
  "estimated_time_remaining_seconds": 120,
  "guidance_message": "Short, actionable advice for user",
  "encouragement": "Optional positive feedback",
  "confidence": 0.92
}

Be specific and actionable in your guidance. Users need clear next steps.
```

#### 8.2.3 Few-Shot Examples

**Including examples improves accuracy**:

```
Extract food items from user statement.

Example 1:
Input: "I bought chicken, milk, and a bag of apples"
Output: [
  {"name": "chicken", "quantity": null, "unit": null, "category": "meat"},
  {"name": "milk", "quantity": null, "unit": null, "category": "dairy"},
  {"name": "apples", "quantity": null, "unit": "bag", "category": "fruit"}
]

Example 2:
Input: "I got 2 pounds of ground beef and it expires on the 25th"
Output: [
  {"name": "ground beef", "quantity": 2, "unit": "lbs", "expiry_date": "2025-10-25", "category": "meat"}
]

Now process:
Input: "{user_input}"
Output: [your response here]
```

### 8.3 Response Parsing & Validation

#### 8.3.1 Parsing Strategy

**Step 1: Try Direct JSON Parse**
- LLM instructed to return valid JSON
- Attempt: `json.loads(response)`
- Success rate: ~80%

**Step 2: Extract from Markdown Code Block**
- LLM sometimes wraps JSON in ```json ... ```
- Regex: `r'```json\n(.*?)\n```'`
- Success rate: ~15%

**Step 3: Fix Common Issues**
- Trailing commas: Remove
- Single quotes: Replace with double quotes
- Missing quotes on keys: Add them
- Success rate: ~4%

**Step 4: Re-prompt LLM**
- If all else fails, send error back to LLM
- Request: "Please return valid JSON only"
- Success rate: ~1%

**Total Success Rate: >99%**

#### 8.3.2 Schema Validation

**Use Pydantic models for validation**:

All LLM responses validated against predefined schemas:
- Type checking (string vs number)
- Required field verification
- Range validation (e.g., confidence must be 0-1)
- Enum validation (e.g., category must be in predefined list)

**Example**:
```
Response from LLM: {"name": "chicken", "quantity": "2", "category": "unknown"}

Validation errors:
- quantity: Expected float, got string "2" → Auto-fix: Convert to 2.0
- category: "unknown" not in allowed categories → Reject, re-prompt
```

#### 8.3.3 Confidence Thresholds

**Action based on LLM confidence**:

| Confidence | Action |
|------------|--------|
| ≥ 0.9 | Auto-accept (with confirmation prompt) |
| 0.7 - 0.89 | Show to user, request confirmation |
| 0.5 - 0.69 | Flag for review, highlight uncertainty |
| < 0.5 | Reject, ask user to re-enter manually |

**Confidence Calibration**:
- Track LLM confidence vs actual user corrections
- If LLM consistently overconfident: Adjust thresholds
- If LLM consistently underconfident: Loosen thresholds

### 8.4 Context Management

#### 8.4.1 Context Window Optimization

**Challenge**: 8K token limit, must fit:
- System prompt (~500 tokens)
- Current request (~500 tokens)
- Inventory (variable, 500-2000 tokens)
- Conversation history (variable, 1000-2000 tokens)
- Recipe database info (variable, 1000-3000 tokens)

**Strategy**:

1. **Priority Allocation**
   - System prompt: Always included (500 tokens)
   - Current request: Always included (500 tokens)
   - Recent conversation: Up to last 5 exchanges (1500 tokens)
   - Relevant inventory: Only items related to query (1000 tokens)
   - Recipe info: Retrieved via vector search, top 3-5 results (1500 tokens)

2. **Dynamic Truncation**
   - If over budget: Remove oldest conversation first
   - If still over: Summarize inventory (categories only, not full details)
   - If still over: Limit recipe info to titles only

3. **Context Caching** (if supported by model)
   - Cache system prompt + user profile (static)
   - Refresh cache only when user preferences change

#### 8.4.2 Multi-Turn Conversation Handling

**Challenge**: Maintain context across multiple turns without exploding token count

**Solution: Sliding Window + Summarization**

```
Turn 1:
User: "What can I cook with chicken?"
LLM: [Suggests 5 recipes]

Turn 2:
User: "Tell me more about the stir fry"
Context includes:
- System prompt
- Turn 1 user query
- Turn 1 LLM response (full recipe list)
- Turn 2 user query

Turn 3:
User: "How long does it take?"
Context includes:
- System prompt
- Turn 1 summary: "User asked for chicken recipes"
- Turn 2 user query
- Turn 2 LLM response (stir fry details)
- Turn 3 user query

Turn 4+:
Context includes:
- System prompt
- Summary of Turns 1-2
- Turn 3 query + response
- Turn 4 query
```

**Summarization Prompt**:
```
Summarize this conversation history in 2-3 sentences, preserving key facts:

{conversation_history}

Summary:
```

### 8.5 Error Handling & Fallbacks

#### 8.5.1 LLM Unavailable

**Causes**:
- Model crashed
- GPU out of memory
- Inference taking too long (timeout)

**Fallback**:
1. Check if LLM is healthy (health check endpoint)
2. If unhealthy: Attempt restart (auto-recovery)
3. If restart fails: Switch to "degraded mode"

**Degraded Mode**:
- Simple rule-based responses
- Pre-generated recipe suggestions (cached)
- Basic inventory tracking (no AI features)
- Show user: "⚠️ AI temporarily unavailable, basic features only"

#### 8.5.2 Low-Quality Response

**Detection**:
- Parsing failed multiple times
- Response doesn't match schema
- Confidence scores all below 0.5
- Response is nonsensical or off-topic

**Actions**:
1. Log incident for later analysis
2. Re-prompt with clearer instructions
3. If still fails: Fallback to rule-based logic
4. Notify user: "I'm having trouble understanding. Can you rephrase?"

#### 8.5.3 Hallucination Prevention

**Strategies**:
1. **Grounding**: Always provide full context, don't let LLM invent facts
2. **Validation**: Cross-check LLM outputs against database
3. **Confidence**: Require high confidence for critical operations
4. **User Confirmation**: Never auto-execute important actions without user approval

**Example**:
```
LLM suggests recipe "Chicken Carbonara" using "chicken, pasta, eggs, parmesan"
Validation: Check inventory for these items
- chicken: ✓ Available
- pasta: ❌ NOT in inventory
- eggs: ✓ Available
- parmesan: ✓ Available

Action: Flag "pasta" as missing, ask user to confirm or choose different recipe
```

---

## 9. Phase 2: Cooking Camera Assistant

### 9.1 System Overview

**Purpose**: Provide real-time visual guidance during cooking process

**Key Features**:
- Step-by-step visual monitoring
- Error detection and correction
- Technique tips
- Safety alerts
- Timing guidance

### 9.2 Hardware Specifications

**Cooking Camera Device**:
- **Camera**: 1080p HD, 60fps, wide angle (120°)
- **Mounting**: Flexible arm or magnetic mount above cooking surface
- **Processor**: Raspberry Pi 4 (4GB) or similar
- **Storage**: 32GB SD card (for local buffering)
- **Connectivity**: WiFi 5GHz for video streaming
- **Speaker**: Integrated for voice guidance
- **Power**: USB-C power supply

**Optional Enhancements**:
- Dual cameras (overhead + side view)
- IR sensor for temperature detection
- Microphone array for hands-free interaction

### 9.3 Functional Requirements

#### 9.3.1 Real-Time Video Analysis

**Video Stream Processing**:
- Capture: 1080p @ 30fps (balance quality vs bandwidth)
- Transmission: Send frame to hub every 5 seconds during active cooking
- Analysis: LLM processes frame and compares with expected state for current step
- Latency: < 10 seconds from capture to guidance

**Frame Selection Strategy**:
- Continuous monitoring, but only send frames at key moments:
  - User starts a new step
  - Timer expires
  - Motion detected after period of stillness
  - User requests help

#### 9.3.2 Step Tracking

**Current Step Context**:
- Recipe loaded from active cooking session
- Display shows: Current step number, instruction, expected outcome
- User can manually advance steps or system auto-advances when step detected as complete

**Step Completion Detection**:
- **Visual cues**: Food state changes (chicken turns brown, water boils, etc.)
- **Time-based**: Minimum time elapsed for step
- **User confirmation**: User taps "Done" button

#### 9.3.3 Error Detection

**Common Cooking Errors to Detect**:

1. **Temperature Issues**
   - Too high: Food burning, smoke visible
   - Too low: Food not sizzling when it should, water not boiling

2. **Timing Issues**
   - Overcooking: Food turning dark/black
   - Undercooking: Food still raw/pink when should be done

3. **Technique Errors**
   - Overcrowding pan (items too close together)
   - Not stirring when needed (food sticking to bottom)
   - Wrong utensil (metal in non-stick pan)

4. **Safety Hazards**
   - Grease fire starting (flames visible)
   - Boiling over (liquid spilling)
   - Unattended cooking (no motion for >5 minutes)

**Alert Priority**:
- **Critical (immediate)**: Safety hazards → Loud audio alert + flashing display
- **High (urgent)**: Food burning → Strong audio alert + visual warning
- **Medium**: Technique improvement → Gentle audio cue + text suggestion
- **Low**: Tips/encouragement → Text only

#### 9.3.4 Guidance Types

**Proactive Guidance**:
```
[System sees chicken browning nicely]
"Your chicken looks perfect! Keep cooking for 2 more minutes, then flip."
```

**Corrective Guidance**:
```
[System sees food sticking]
"I notice your vegetables are sticking. Try adding a bit more oil and stirring."
```

**Educational Guidance**:
```
[System sees user struggling with technique]
"Tip: When dicing onions, keep the root end intact to hold pieces together."
```

**Encouragement**:
```
[System sees user successfully completing a complex step]
"Excellent technique! Your knife skills are impressive."
```

### 9.4 User Interface (Cooking Camera Display)

**Screen Layout**:

```
┌─────────────────────────────────────────┐
│  🍛 Chicken Stir Fry                    │
│  Step 3 of 8 • ⏱️ 18 min remaining      │
├─────────────────────────────────────────┤
│                                         │
│  [LIVE VIDEO FEED]                      │
│  Shows what camera sees                 │
│                                         │
├─────────────────────────────────────────┤
│  📋 Current Step:                       │
│  "Cook chicken until golden brown       │
│   (6-7 minutes)"                        │
│                                         │
│  💬 AI Guidance:                        │
│  "Looking good! Flip pieces that        │
│   are browning on edges."               │
│                                         │
│  [Previous] [Mark Done] [Need Help]     │
└─────────────────────────────────────────┘
```

**Interaction Modes**:

1. **Passive Monitoring** (default)
   - Camera watches, provides occasional guidance
   - User works independently
   - System intervenes only if error detected

2. **Active Guidance** (user requests)
   - User says "Help me with this step"
   - Continuous commentary on user's actions
   - More frequent tips and feedback

3. **Learning Mode** (novice users)
   - Detailed explanations for each action
   - Visual indicators (arrows, highlights) on video feed
   - Slower pace, more patience

### 9.5 LLM Prompts for Cooking Guidance

**Real-Time Analysis Prompt**:

```
You are watching a user cook: {recipe_name}

Current step ({step_number} of {total_steps}):
"{step_instruction}"

Expected outcome:
"{expected_outcome_description}"

Analyze the attached image of the cooking process.

Determine:
1. Current state of the food (appearance, color, texture)
2. Is the user following the instruction correctly?
3. Is the step complete, or should cooking continue?
4. Estimated time until step completion (seconds)
5. Any visible errors or issues?
6. Any safety concerns?
7. Brief guidance message for user (1-2 sentences, actionable)

Return as JSON:
{
  "food_state": "Chicken pieces are browning on edges, some still pale in center",
  "following_instructions": true,
  "step_complete": false,
  "time_remaining_seconds": 180,
  "errors": [],
  "safety_concerns": [],
  "guidance_message": "Great progress! Flip the pieces that are golden brown. Cook for 3 more minutes.",
  "confidence": 0.88
}

Be specific, encouraging, and actionable.
```

### 9.6 Integration with Phase 1 (Fridge System)

**Shared Context**:
- When user starts cooking session from fridge, camera automatically activates
- Recipe details, user preferences, dietary restrictions flow from fridge to camera
- Inventory updated in real-time as ingredients used
- Cooking outcomes (success/failure, ratings) logged back to fridge system

**Communication Flow**:
```
User (at fridge): "Start Chicken Stir Fry recipe"
  ↓
Fridge Device: Create cooking session in shared memory
  ↓
LLM Hub: Notify cooking camera of active session
  ↓
Cooking Camera: Activate, load recipe, begin monitoring
  ↓
[User moves to stove]
  ↓
Cooking Camera: Detect user presence, display first step
  ↓
[Cooking progresses...]
  ↓
Cooking Camera: Send frame updates to LLM, receive guidance
  ↓
[Cooking completes]
  ↓
Cooking Camera: Mark session complete, request rating
  ↓
LLM Hub: Update inventory (ingredients consumed), save rating
  ↓
Fridge Device: Show completion message, suggest leftovers storage
```

---

## 10. Security & Privacy

### 10.1 Data Privacy Principles

**Core Commitments**:
1. **Local-First Processing**: All AI inference on local hub, not cloud
2. **User Data Ownership**: User owns all their data, can export/delete anytime
3. **Minimal Data Collection**: Only collect what's necessary for functionality
4. **Transparency**: Clear disclosure of what data is collected and why
5. **No Third-Party Sharing**: Data never sold or shared without explicit consent

### 10.2 Data Storage & Encryption

**At Rest**:
- Database files encrypted using AES-256
- Encryption key derived from user's master password (not stored on device)
- Images stored encrypted, decrypted only when displayed
- Automatic backup to local encrypted storage (optional)

**In Transit**:
- All device-to-hub communication via TLS 1.3
- MQTT over TLS (port 8883)
- HTTP/REST over HTTPS
- WebSocket over WSS
- Self-signed certificates for local network (or Let's Encrypt if internet-exposed)

### 10.3 Authentication & Authorization

**User Authentication**:
- Local PIN/password (not transmitted over network)
- Optional: Biometric (fingerprint) on fridge touchscreen
- Session tokens with expiration (JWT)
- Multi-user support: Each family member has profile

**Device Authentication**:
- Each device has unique certificate
- Mutual TLS authentication (device ↔ hub)
- Device registration process (first-time setup)

**Authorization Levels**:
- **Admin**: Full access, can modify system settings
- **User**: Standard access, can manage inventory and cook
- **Guest**: Read-only, can view recipes but not modify inventory

### 10.4 Privacy Modes

**Disable Camera Mode**:
- User can disable automatic fridge scanning
- Camera only activates on manual trigger
- Indicator LED shows when camera is active

**Disable Voice Mode**:
- Microphone disabled unless wake word detected
- No audio transmitted to hub without user activation
- Visual indicator when microphone is listening

**Offline Mode**:
- System continues to function without internet
- LLM runs locally, no cloud dependency
- Syncs data when connection restored

### 10.5 Compliance Considerations

**GDPR (if deployed in EU)**:
- Right to access: User can export all data
- Right to deletion: User can delete all data
- Right to portability: Data export in standard format (JSON)
- Privacy by design: Default settings prioritize privacy

**CCPA (if deployed in California)**:
- Disclosure of data collection practices
- Opt-out of any future third-party sharing
- Data deletion upon request

**Food Safety Regulations**:
- System provides guidance, not medical/professional advice
- Disclaimers: "For informational purposes only"
- Critical food safety decisions (expired food disposal) require user confirmation

---

## 11. Scalability & Performance

### 11.1 Performance Requirements

**Latency Targets**:
- Voice input processing: < 3 seconds
- Image analysis: < 8 seconds
- Recipe suggestion: < 5 seconds
- Real-time cooking guidance: < 10 seconds

**Throughput**:
- LLM Hub: Handle 10 concurrent requests (multiple devices/users)
- MQTT Broker: 100 messages/second
- Database: 1000 queries/second (read-heavy)

**Availability**:
- System uptime: 99.9% (< 9 hours downtime per year)
- Recovery time: < 5 minutes after failure

### 11.2 Scalability Strategies

#### 11.2.1 Horizontal Scaling (Multi-Home)

**Cloud Service Model** (future):
- Multiple households, each with local hub
- Optional: Central cloud service for recipe sharing, community features
- Local hub remains autonomous even if cloud unavailable

**Hub Clustering** (large households):
- Multiple hubs for redundancy
- Active-passive failover
- Shared storage (NAS)

#### 11.2.2 Vertical Scaling (Single Hub)

**Resource Optimization**:
- Model quantization: 4-bit vs 8-bit vs 16-bit based on available resources
- Dynamic batching: Combine multiple requests if possible
- Request prioritization: Safety > User input > Background tasks

**Caching Strategies**:
- Recipe cache: Store frequently accessed recipes in Redis
- Inventory cache: 30-minute TTL, refresh on updates
- LLM response cache: Cache identical requests (rare but possible)

### 11.3 Performance Monitoring

**Metrics to Track**:
- LLM inference latency (p50, p95, p99)
- Request queue depth
- Memory usage (RAM, VRAM)
- Database query times
- MQTT message rate
- WebSocket connection count

**Alerting Thresholds**:
- If LLM latency > 10 seconds: Alert
- If memory usage > 90%: Alert
- If queue depth > 50: Alert
- If database query > 1 second: Log for optimization

**Dashboard**:
- Real-time system health visualization
- Historical performance trends
- User activity patterns

---

## 12. Testing Strategy

### 12.1 Unit Testing

**Components to Test**:
- Data models (validation logic)
- API endpoints (request/response handling)
- LLM prompt construction
- Response parsing
- Database queries
- MQTT message handling

**Test Framework**: pytest
**Coverage Goal**: > 80%

### 12.2 Integration Testing

**Test Scenarios**:
1. **End-to-End Voice Flow**
   - Voice input → Transcription → LLM extraction → Database update → User confirmation
   - Verify: Data flows correctly through all components

2. **End-to-End Image Flow**
   - Image capture → LLM analysis → Change detection → Database update → User confirmation
   - Verify: Images processed correctly, changes detected accurately

3. **Recipe Suggestion Flow**
   - User query → Inventory retrieval → LLM generation → Ranking → Display
   - Verify: Recipes match inventory, ranked correctly

4. **Expiry Alert Flow**
   - Scheduled task → Expiry detection → Recipe suggestion → Notification
   - Verify: Alerts triggered correctly, recipes relevant

**Test Framework**: pytest with integration test fixtures
**Frequency**: Run on every commit

### 12.3 Performance Testing

**Load Testing**:
- Simulate 10 concurrent users
- Measure: Response times, throughput, error rates
- Tool: Locust or k6

**Stress Testing**:
- Push system beyond normal capacity
- Identify: Breaking points, bottlenecks
- Verify: Graceful degradation

**Endurance Testing**:
- Run system for 24-48 hours
- Check for: Memory leaks, resource exhaustion
- Verify: Stable operation over time

### 12.4 User Acceptance Testing (UAT)

**Test with Real Users**:
- Recruit 5-10 beta testers (diverse cooking skill levels)
- Provide complete system (fridge device simulator + hub)
- Track: Daily usage, feature adoption, errors encountered

**Key Metrics**:
- Task completion rate
- Time to complete tasks
- User satisfaction (SUS score)
- Feature usage frequency
- Bug reports

**Feedback Channels**:
- In-app feedback button
- Weekly survey
- Interview sessions

### 12.5 LLM Evaluation

**Accuracy Testing**:
- Create test dataset of 100 user inputs (voice transcripts)
- Expected outputs (structured food items)
- Measure: Precision, recall, F1 score

**Vision Testing**:
- Create test dataset of 50 fridge images
- Ground truth labels (items, quantities, expiry dates)
- Measure: Detection rate, false positives, expiry date reading accuracy

**Recipe Quality Testing**:
- Generate 100 recipes for diverse inventories
- Human evaluators rate: Relevance, creativity, practicality
- Measure: Average rating, user satisfaction

**Hallucination Detection**:
- Test if LLM invents non-existent food items
- Test if LLM suggests impossible recipes (missing key ingredients)
- Measure: Hallucination rate (should be < 1%)

---

## 13. Implementation Roadmap

### 13.1 Phase 1: Foundation (Weeks 1-2)

**Goals**: Set up infrastructure, basic components

**Tasks**:
- [ ] Set up development environment
  - Docker, Docker Compose
  - Redis, SQLite, ChromaDB
  - MQTT broker (Mosquitto)
- [ ] Implement data models
  - FoodItem, Recipe, Inventory schemas
  - Database migrations
- [ ] Set up LLM Hub
  - Install Ollama
  - Download LLaVA 13B model
  - Test inference
- [ ] Build basic API server
  - FastAPI setup
  - Health check endpoint
  - Database connection

**Deliverables**:
- Working hub with LLM responding to test prompts
- Database with sample data
- API server running and accessible

### 13.2 Phase 2: Core Features (Weeks 3-5)

**Goals**: Implement voice input, image analysis, inventory management

**Tasks**:
- [ ] Voice Input Pipeline
  - Integrate Whisper for STT
  - Build voice input processor
  - Test with sample audio files
- [ ] Image Input Pipeline
  - Build image processor with LLaVA
  - Implement change detection logic
  - Test with sample fridge images
- [ ] Inventory Management
  - CRUD API endpoints
  - Inventory query functions
  - Confirmation workflow
- [ ] Shared Memory System
  - Redis integration
  - Context builder
  - Device context management
- [ ] Virtual Fridge Device
  - Simulator with UI
  - MQTT client
  - Display confirmation interface

**Deliverables**:
- Working voice input → inventory addition
- Working image scan → inventory update
- Virtual fridge device for testing

### 13.3 Phase 3: Intelligence (Weeks 6-8)

**Goals**: Recipe engine, expiry tracking, proactive suggestions

**Tasks**:
- [ ] Recipe Engine
  - Recipe database seeding (10,000 recipes)
  - Recipe generation prompts
  - Ranking algorithm
  - Vector search integration
- [ ] Expiry Tracker
  - Daily scheduled task
  - Alert generation
  - Notification system
- [ ] Recipe Suggestion System
  - Inventory-based suggestions
  - Expiry-prioritized suggestions
  - User preference learning
- [ ] User Profile Management
  - Profile creation
  - Preference settings
  - Dietary restriction handling

**Deliverables**:
- Recipe suggestions working end-to-end
- Expiry alerts triggering correctly
- User profiles customizing experience

### 13.4 Phase 4: Polish & Testing (Weeks 9-10)

**Goals**: Improve UX, fix bugs, optimize performance

**Tasks**:
- [ ] UI/UX Improvements
  - Refine virtual fridge display
  - Add animations, transitions
  - Improve error messages
- [ ] Performance Optimization
  - Optimize LLM prompts (reduce tokens)
  - Add caching where beneficial
  - Database query optimization
- [ ] Testing
  - Write unit tests
  - Run integration tests
  - Perform load testing
  - Conduct UAT with beta testers
- [ ] Documentation
  - User guide
  - API documentation
  - Deployment guide

**Deliverables**:
- Polished, production-ready Phase 1 system
- Comprehensive test suite
- Complete documentation

### 13.5 Phase 5: Cooking Camera (Weeks 11-14)

**Goals**: Implement Phase 2 - real-time cooking guidance

**Tasks**:
- [ ] Cooking Camera Device
  - Build virtual camera device
  - Video stream capture & transmission
  - Display interface
- [ ] Real-Time Analysis
  - Frame processing pipeline
  - Step tracking logic
  - Error detection algorithms
- [ ] Guidance System
  - LLM prompts for cooking guidance
  - Audio feedback (TTS)
  - Visual indicators
- [ ] Integration
  - Connect with Phase 1 fridge system
  - Shared cooking session management
  - Inventory updates from cooking
- [ ] Testing
  - Test with real cooking scenarios
  - Verify error detection accuracy
  - Measure guidance helpfulness

**Deliverables**:
- Working cooking camera assistant
- Integrated Phase 1 + Phase 2 system
- Demo video showcasing full capabilities

### 13.6 Deployment (Week 15+)

**Goals**: Deploy to real hardware, prepare for pilot launch

**Tasks**:
- [ ] Hardware Procurement
  - Purchase Jetson Orin NX
  - Acquire cameras, displays, sensors
  - Build physical prototypes
- [ ] Hardware Integration
  - Flash firmware to devices
  - Install software on hub
  - Network configuration
- [ ] Pilot Program
  - Recruit 5-10 pilot users
  - Install systems in homes
  - Monitor usage and collect feedback
- [ ] Iteration
  - Fix bugs discovered in pilot
  - Implement feature requests
  - Optimize based on real usage patterns

**Deliverables**:
- Systems deployed in pilot homes
- Feedback and metrics from real users
- Roadmap for full product launch

---

## 14. Risk Assessment

### 14.1 Technical Risks

**Risk 1: LLM Performance on Edge Device**
- **Description**: LLaVA 13B may be too slow or resource-intensive for Jetson Orin NX
- **Likelihood**: Medium
- **Impact**: High
- **Mitigation**:
  - Test thoroughly on target hardware before committing
  - Have backup: Smaller model (Phi-3 Vision 4B) or cloud fallback
  - Optimize: Quantization, pruning, model distillation

**Risk 2: Vision Accuracy for Food Recognition**
- **Description**: LLM may struggle to accurately identify food items from images
- **Likelihood**: Medium
- **Impact**: Medium
- **Mitigation**:
  - Fine-tune model on food images dataset
  - Combine with OCR for label reading
  - Always require user confirmation for low-confidence detections
  - Allow manual correction

**Risk 3: Speech Recognition Accuracy**
- **Description**: Whisper may misunderstand accents, background noise, or food terms
- **Likelihood**: Medium
- **Impact**: Medium
- **Mitigation**:
  - Use Whisper medium or large model (better accuracy)
  - Noise cancellation preprocessing
  - Show transcription to user for confirmation
  - Support manual text entry as fallback

**Risk 4: Network Reliability**
- **Description**: Devices lose connection to hub, system becomes unusable
- **Likelihood**: Low
- **Impact**: High
- **Mitigation**:
  - Design for offline operation (local processing on devices)
  - Automatic reconnection with exponential backoff
  - Queue messages during downtime, sync when reconnected
  - Display clear status indicators (online/offline)

### 14.2 User Experience Risks

**Risk 5: User Frustration with AI Errors**
- **Description**: LLM makes mistakes, users lose trust
- **Likelihood**: Medium
- **Impact**: High
- **Mitigation**:
  - Set correct expectations (AI assistant, not perfect)
  - Always allow user override
  - Learn from corrections (improve over time)
  - Provide easy feedback mechanism

**Risk 6: Privacy Concerns**
- **Description**: Users uncomfortable with camera in fridge or cooking area
- **Likelihood**: Medium
- **Impact**: High
- **Mitigation**:
  - Transparent privacy policy
  - Physical camera shutter for privacy
  - Clear indicators when camera is active
  - Local processing only (no cloud)
  - User control over data (export, delete)

**Risk 7: Complexity Overload**
- **Description**: Too many features, users find system confusing
- **Likelihood**: Low
- **Impact**: Medium
- **Mitigation**:
  - Prioritize simplicity in MVP
  - Progressive disclosure (advanced features hidden initially)
  - Comprehensive onboarding
  - Contextual help and tutorials

### 14.3 Business Risks

**Risk 8: Competitive Landscape**
- **Description**: Large companies (Samsung, LG, Google) launch similar products
- **Likelihood**: High
- **Impact**: High
- **Mitigation**:
  - Focus on open-source, privacy-first differentiator
  - Build strong community
  - Move fast, iterate based on feedback
  - Partner with appliance manufacturers

**Risk 9: Hardware Costs**
- **Description**: BOM (Bill of Materials) too expensive, can't compete on price
- **Likelihood**: Medium
- **Impact**: High
- **Mitigation**:
  - Start with aftermarket solution (retrofit existing fridges)
  - Volume discounts through bulk orders
  - Optimize hardware (cheaper cameras, processors)
  - Freemium model: Basic free, premium features paid

**Risk 10: Regulatory Hurdles**
- **Description**: Food safety regulations restrict ability to provide cooking guidance
- **Likelihood**: Low
- **Impact**: Medium
- **Mitigation**:
  - Position as educational tool, not medical device
  - Clear disclaimers
  - Consult food safety experts
  - User assumes responsibility for food decisions

### 14.4 Risk Mitigation Summary

| Risk | Likelihood | Impact | Priority | Mitigation Status |
|------|------------|--------|----------|-------------------|
| LLM Performance | Medium | High | **P0** | Test on hardware early |
| Vision Accuracy | Medium | Medium | **P1** | Fine-tuning + user confirmation |
| Speech Accuracy | Medium | Medium | **P1** | Better model + fallbacks |
| Network Reliability | Low | High | **P1** | Offline mode + auto-reconnect |
| AI Errors | Medium | High | **P0** | Manage expectations + learning |
| Privacy Concerns | Medium | High | **P0** | Transparency + user control |
| Complexity | Low | Medium | **P2** | Simplicity focus + onboarding |
| Competition | High | High | **P0** | Differentiate + speed |
| Hardware Costs | Medium | High | **P1** | Aftermarket + optimization |
| Regulations | Low | Medium | **P2** | Proper positioning + disclaimers |

---

## 15. Future Enhancements

### 15.1 Advanced Features

**Smart Shopping List**:
- Auto-generate shopping list from meal plan
- Integrate with grocery delivery APIs (Instacart, Amazon Fresh)
- Price comparison across stores
- Coupon and deal alerts

**Meal Planning**:
- Generate weekly meal plan based on user goals
- Balance nutrition across multiple meals
- Variety optimization (avoid repetition)
- Prep-ahead suggestions (batch cooking)

**Social Features**:
- Share recipes with family/friends
- Household cooking calendar
- Recipe ratings and reviews (community)
- Cooking challenges and achievements

**Health Integration**:
- Track macros, calories, sodium, etc.
- Integrate with fitness apps (Fitbit, Apple Health)
- Suggest meals for specific health goals (weight loss, muscle gain)
- Diabetes management (carb counting, glucose tracking)

### 15.2 Hardware Expansion

**Smart Appliance Control**:
- Integrate with slow cookers, ovens, sous vide
- Preheat oven remotely
- Start slow cooker from phone
- Temperature monitoring

**Additional Sensors**:
- Weight sensors on fridge shelves (auto-detect removal)
- Temperature probes for cooked meat
- Humidity sensors for produce drawers
- RFID tags for packaged goods

**Mobile App**:
- Access system from phone anywhere
- Receive notifications remotely
- Add items while shopping (scan barcode at store)
- View recipes on phone, sync with fridge

### 15.3 AI Improvements

**Personalization Engine**:
- Learn user's taste preferences over time
- Predict what user will cook next
- Suggest recipes before user asks
- Adapt difficulty based on skill improvement

**Multi-User Optimization**:
- Learn each family member's preferences
- Suggest meals that satisfy everyone
- Handle conflicting dietary restrictions
- Personal recipe collections per user

**Advanced Vision**:
- 3D reconstruction of fridge contents
- Freshness assessment (detect wilting, mold)
- Quantity estimation improvement
- Brand recognition (for recall alerts)

**Voice Conversation**:
- Natural multi-turn dialogue
- Interruptions and clarifications
- Contextual understanding ("that one" refers to item just mentioned)
- Humor and personality

### 15.4 Business Model Evolution

**Freemium Tiers**:
- **Basic (Free)**: Inventory tracking, basic recipes
- **Plus ($4.99/month)**: Advanced recipes, meal planning, unlimited AI queries
- **Premium ($9.99/month)**: Health tracking, smart appliance control, family sharing

**B2B Opportunities**:
- Partner with appliance manufacturers (embed system in new fridges)
- Licensing to grocery stores (promote their products)
- Healthcare providers (nutrition management for patients)
- Senior living facilities (assisted cooking)

**Data Products** (anonymized, aggregated):
- Food trend reports for brands
- Recipe performance analytics for publishers
- Nutrition insights for researchers

---

## Appendix A: Glossary

**LLM**: Large Language Model - AI model trained on vast amounts of text data, capable of understanding and generating human-like text.

**Multimodal**: AI model that can process multiple types of input (text, images, audio, video).

**LLaVA**: Large Language and Vision Assistant - Open-source multimodal model combining language understanding with image analysis.

**Ollama**: Tool for running large language models locally on personal hardware.

**Quantization**: Technique to reduce model size and improve inference speed by using lower-precision numbers (e.g., 4-bit instead of 16-bit).

**Vector Database**: Database optimized for similarity search on high-dimensional vectors (embeddings).

**Embedding**: Numerical representation of data (text, image) that captures semantic meaning.

**MQTT**: Message Queuing Telemetry Transport - Lightweight messaging protocol for IoT devices.

**Redis**: In-memory data store used for caching and real-time applications.

**ChromaDB**: Open-source vector database for AI applications.

**Jetson Orin NX**: NVIDIA embedded computing platform with GPU acceleration, designed for edge AI.

**Whisper**: OpenAI's speech-to-text model.

**OCR**: Optical Character Recognition - Technology to extract text from images.

**POC**: Proof of Concept - Early prototype to validate feasibility.

**MVP**: Minimum Viable Product - Version with just enough features to be usable by early adopters.

**TTL**: Time To Live - Duration before cached data expires.

**QoS**: Quality of Service - Reliability level for message delivery in MQTT.

**JWT**: JSON Web Token - Standard for securely transmitting information between parties.

**REST**: Representational State Transfer - Architectural style for web APIs.

**WebSocket**: Protocol for bidirectional, real-time communication over a single TCP connection.

---

## Appendix B: Reference Architecture Diagram (Detailed)

```
┌───────────────────────────────────────────────────────────────────────┐
│                             USER LAYER                                 │
│                                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │ Voice Input  │  │ Touch Input  │  │ Visual       │               │
│  │ (Microphone) │  │ (Display)    │  │ Feedback     │               │
│  └──────────────┘  └──────────────┘  └──────────────┘               │
└───────────────────────────────────────────────────────────────────────┘
                               ↕
┌───────────────────────────────────────────────────────────────────────┐
│                         DEVICE LAYER                                   │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Smart Fridge Device (Phase 1)                                 │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │  │
│  │  │ Camera   │  │ Mic      │  │ Display  │  │ Door     │     │  │
│  │  │ Module   │  │ Array    │  │ (7" LCD) │  │ Sensor   │     │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │  │
│  │                                                                 │  │
│  │  Hardware: Raspberry Pi 4 (4GB) or equivalent                  │  │
│  │  OS: Raspberry Pi OS Lite                                      │  │
│  │  Software: Python client application                           │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Cooking Camera Device (Phase 2)                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                    │  │
│  │  │ HD Camera│  │ Speaker  │  │ Display  │                    │  │
│  │  │ (1080p)  │  │ Output   │  │ (Optional)│                    │  │
│  │  └──────────┘  └──────────┘  └──────────┘                    │  │
│  │                                                                 │  │
│  │  Hardware: Raspberry Pi 4 (4GB) + Camera Module v2             │  │
│  │  Mounting: Flexible arm above cooking surface                  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────┘
                               ↕
              ┌─────────────────────────────────┐
              │   COMMUNICATION PROTOCOLS       │
              │                                 │
              │  MQTT (QoS 0,1,2)              │
              │  Topic: home/device/id/type    │
              │                                 │
              │  HTTP REST                      │
              │  Endpoint: /api/v1/resource    │
              │                                 │
              │  WebSocket                      │
              │  Connection: ws://hub/ws       │
              └─────────────────────────────────┘
                               ↕
┌───────────────────────────────────────────────────────────────────────┐
│                    CENTRALIZED LLM HUB                                 │
│                    (Jetson Orin NX 16GB)                               │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Application Layer                                             │  │
│  │                                                                 │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  LLM Request Queue (Priority: 1-5)                       │ │  │
│  │  │  - Async queue (asyncio.PriorityQueue)                   │ │  │
│  │  │  - Max size: 100 per priority                            │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │                        ↓                                        │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  Context Builder                                          │ │  │
│  │  │  - Fetches from Redis & DB                               │ │  │
│  │  │  - Assembles prompt with context                         │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │                        ↓                                        │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  LLM Inference Engine                                     │ │  │
│  │  │  Backend: Ollama (http://localhost:11434)                │ │  │
│  │  │  Model: LLaVA 13B (4-bit quantized)                      │ │  │
│  │  │  VRAM: ~10GB                                              │ │  │
│  │  │  Inference: 2-8 seconds per request                      │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │                        ↓                                        │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  Response Parser & Validator                              │ │  │
│  │  │  - Extracts JSON from response                            │ │  │
│  │  │  - Validates against Pydantic schemas                     │ │  │
│  │  │  - Checks safety constraints                              │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │                        ↓                                        │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │  Action Dispatcher                                        │ │  │
│  │  │  - Routes to services                                     │ │  │
│  │  │  - Updates databases                                      │ │  │
│  │  │  - Sends MQTT/HTTP responses                             │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Service Layer                                                 │  │
│  │                                                                 │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐           │  │
│  │  │ Input       │  │ Expiry      │  │ Recipe      │           │  │
│  │  │ Processor   │  │ Tracker     │  │ Engine      │           │  │
│  │  │             │  │             │  │             │           │  │
│  │  │ - Voice     │  │ - Daily     │  │ - Vector    │           │  │
│  │  │ - Image     │  │   scan      │  │   search    │           │  │
│  │  │ - Manual    │  │ - Alerts    │  │ - Ranking   │           │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘           │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Communication Layer                                           │  │
│  │                                                                 │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐           │  │
│  │  │ MQTT        │  │ HTTP REST   │  │ WebSocket   │           │  │
│  │  │ Broker      │  │ API Server  │  │ Server      │           │  │
│  │  │ (Mosquitto) │  │ (FastAPI)   │  │ (FastAPI)   │           │  │
│  │  │ Port: 1883  │  │ Port: 8080  │  │ Port: 8080  │           │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘           │  │
│  └────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────┘
                               ↕
┌───────────────────────────────────────────────────────────────────────┐
│                         MEMORY LAYER                                   │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Hot Memory (Redis)                                            │  │
│  │  Port: 6379                                                    │  │
│  │                                                                 │  │
│  │  Data Structures:                                              │  │
│  │  - Hash: kitchen:global_state                                 │  │
│  │  - Hash: device:{id}:context                                  │  │
│  │  - List: conversation:{id}                                    │  │
│  │  - Hash: kitchen:active_recipe                                │  │
│  │  - String: cache:inventory                                    │  │
│  │  - SortedSet: llm:queue:priority_{1-5}                        │  │
│  │                                                                 │  │
│  │  TTL: 5 minutes - 24 hours                                     │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Warm Memory (ChromaDB - Vector Database)                     │  │
│  │  Port: 8000                                                    │  │
│  │                                                                 │  │
│  │  Collections:                                                  │  │
│  │  - recipes_collection (embeddings of 10K recipes)             │  │
│  │  - ingredients_collection (substitution lookup)               │  │
│  │  - user_preferences_collection                                │  │
│  │                                                                 │  │
│  │  Persistence: Local disk                                       │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Cold Storage (SQLite)                                         │  │
│  │  File: /data/smart_kitchen.db                                 │  │
│  │                                                                 │  │
│  │  Tables:                                                       │  │
│  │  - food_items (current inventory)                             │  │
│  │  - recipes (recipe database)                                  │  │
│  │  - users (user profiles)                                      │  │
│  │  - user_recipes (ratings, history)                            │  │
│  │  - cooking_sessions (active & historical)                     │  │
│  │  - inventory_history (audit log)                              │  │
│  │                                                                 │  │
│  │  Backup: Daily to /backup/                                     │  │
│  └────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────┘
                               ↕
┌───────────────────────────────────────────────────────────────────────┐
│                    AUXILIARY SERVICES                                  │
│                                                                        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │ Whisper STT     │  │ Monitoring      │  │ Backup Service  │     │
│  │ (Speech-to-Text)│  │ (Prometheus +   │  │ (Automated      │     │
│  │                 │  │  Grafana)       │  │  daily backup)  │     │
│  │ Model: medium   │  │                 │  │                 │     │
│  │ Languages: 99   │  │ Metrics:        │  │ Retention: 30d  │     │
│  │ Latency: 1-2s   │  │ - LLM latency   │  │ Destination:    │     │
│  └─────────────────┘  │ - Queue depth   │  │ local + cloud   │     │
│                       │ - Memory usage  │  └─────────────────┘     │
│                       └─────────────────┘                            │
└───────────────────────────────────────────────────────────────────────┘
```

---

## Appendix C: Sample MQTT Message Flows

### Voice Input Flow

```
Device → Hub:
Topic: home/fridge/fridge_001/input
Payload:
{
  "device_id": "fridge_001",
  "event_type": "voice_input",
  "timestamp": "2025-10-19T14:30:00Z",
  "data": {
    "audio_format": "wav",
    "audio_base64": "UklGRiQAAABXQVZFZm10IBAAAAABAAEAQB8AAAB...",
    "duration_seconds": 5.2
  },
  "priority": 2
}

Hub → Device:
Topic: home/fridge/fridge_001/response
Payload:
{
  "request_id": "req_abc123",
  "device_id": "fridge_001",
  "timestamp": "2025-10-19T14:30:04Z",
  "response_type": "food_items_extracted",
  "data": {
    "transcription": "I bought chicken breast and milk",
    "items": [
      {
        "name": "chicken breast",
        "quantity": null,
        "unit": null,
        "category": "meat",
        "expiry_date": null,
        "confidence": 0.92
      },
      {
        "name": "milk",
        "quantity": null,
        "unit": null,
        "category": "dairy",
        "expiry_date": null,
        "confidence": 0.95
      }
    ],
    "needs_confirmation": true
  }
}
```

### Expiry Alert Flow

```
Hub → Device:
Topic: home/fridge/fridge_001/alert
Payload:
{
  "alert_id": "alert_xyz789",
  "device_id": "fridge_001",
  "timestamp": "2025-10-19T08:00:00Z",
  "alert_type": "expiry_warning",
  "severity": "high",
  "message": "2 items expire today",
  "data": {
    "expiring_items": [
      {
        "item_id": "item_123",
        "name": "chicken breast",
        "quantity": 2,
        "unit": "lbs",
        "expiry_date": "2025-10-19",
        "days_remaining": 0
      },
      {
        "item_id": "item_456",
        "name": "heavy cream",
        "quantity": 1,
        "unit": "pint",
        "expiry_date": "2025-10-19",
        "days_remaining": 0
      }
    ],
    "suggested_recipes": [
      {
        "recipe_id": "recipe_abc",
        "name": "Chicken Alfredo",
        "uses_expiring": ["chicken breast", "heavy cream"],
        "cook_time_minutes": 30
      }
    ]
  },
  "actions": [
    {"label": "View Recipes", "action": "show_recipes"},
    {"label": "Snooze Until Noon", "action": "snooze_alert", "params": {"until": "2025-10-19T12:00:00Z"}},
    {"label": "Dismiss", "action": "dismiss_alert"}
  ]
}
```

---

**End of Design Document**

---

This design document provides a comprehensive blueprint for building the Smart Kitchen LLM System. It covers all major aspects from architecture to implementation, serving as a guide for the development team and stakeholders.

**Next Steps**:
1. Review and approve this design document
2. Prioritize features for MVP
3. Begin Phase 1 implementation
4. Iterate based on feedback and testing

**Document Version**: 1.0  
**Last Updated**: October 19, 2025  
**Status**: Ready for Review
