# Recipe Sharing Platform - Service Contract

## 1. Service Overview

### 1.1 Service Name
**RecipeHub** - A comprehensive recipe sharing and discovery platform

### 1.2 Service Description
RecipeHub is a modern, community-driven recipe sharing platform that enables users to discover, share, rate, and search for recipes. The platform leverages AI-powered search capabilities and personalized recommendations to help users find the perfect recipe for any occasion.

### 1.3 Business Objectives
- Create a thriving community of home cooks and food enthusiasts
- Provide intelligent recipe discovery through advanced search and filtering
- Enable quality control through user ratings and reviews
- Facilitate recipe sharing with rich media support (images, videos)
- Offer personalized recipe recommendations based on user preferences and dietary restrictions

### 1.4 Target Audience
- Home cooks seeking new recipe inspiration
- Food bloggers wanting to share their creations
- Dietary-restricted individuals (vegan, gluten-free, etc.)
- Meal planners looking for organized cooking solutions
- Culinary students and professionals

### 1.5 Key Features
- User authentication and profile management
- Recipe creation with rich text editor and media upload
- Advanced search with filters (cuisine, dietary restrictions, cooking time, difficulty)
- Star-based rating system (1-5 stars) with written reviews
- Recipe collections and favorites
- Social features (follow users, share recipes)
- AI-powered recipe recommendations
- Ingredient-based search
- Nutritional information display

---

## 2. System Architecture

### 2.1 High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application<br/>React + TypeScript]
        MOBILE[Mobile Responsive]
    end
    
    subgraph "API Gateway Layer"
        NGINX[Nginx Reverse Proxy<br/>Rate Limiting & SSL]
    end
    
    subgraph "Application Layer"
        API[FastAPI Backend<br/>Python 3.11]
        AGENT[AI Agent Service<br/>LangChain + GPT-4]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL 15<br/>Primary Database)]
        REDIS[(Redis 7<br/>Cache & Sessions)]
        S3[S3-Compatible Storage<br/>Media Files]
        ELASTIC[Elasticsearch 8<br/>Search Index]
    end
    
    subgraph "External Services"
        AUTH[Auth0<br/>Authentication]
        CDN[CloudFront CDN<br/>Static Assets]
        NUTRITION[Nutritionix API<br/>Nutrition Data]
    end
    
    WEB --> NGINX
    MOBILE --> NGINX
    NGINX --> API
    API --> AGENT
    API --> PG
    API --> REDIS
    API --> S3
    API --> ELASTIC
    API --> AUTH
    API --> NUTRITION
    WEB --> CDN
```

### 2.2 Component Breakdown

#### 2.2.1 Frontend Components
- **Web Application**: React 18 with TypeScript, Vite build tool
- **UI Framework**: TailwindCSS + shadcn/ui component library
- **State Management**: Zustand for global state, React Query for server state
- **Routing**: React Router v6

#### 2.2.2 Backend Components
- **API Server**: FastAPI (Python 3.11) with async/await
- **ORM**: SQLAlchemy 2.0 with Alembic migrations
- **Authentication**: Auth0 integration with JWT tokens
- **Task Queue**: Celery with Redis broker for background jobs
- **Search Engine**: Elasticsearch integration for full-text search

#### 2.2.3 Agent Components
- **Framework**: LangChain with OpenAI GPT-4
- **Capabilities**: Recipe recommendations, ingredient substitutions, meal planning
- **Vector Store**: Pinecone for semantic recipe search

### 2.3 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | React | 18.2+ | UI Framework |
| Frontend | TypeScript | 5.0+ | Type Safety |
| Frontend | TailwindCSS | 3.3+ | Styling |
| Frontend | Vite | 4.4+ | Build Tool |
| Backend | Python | 3.11+ | Runtime |
| Backend | FastAPI | 0.104+ | API Framework |
| Backend | SQLAlchemy | 2.0+ | ORM |
| Backend | Pydantic | 2.0+ | Data Validation |
| Database | PostgreSQL | 15+ | Primary Database |
| Cache | Redis | 7.0+ | Caching & Sessions |
| Search | Elasticsearch | 8.0+ | Full-text Search |
| Storage | S3-compatible | - | Media Storage |
| Agent | LangChain | 0.1+ | AI Framework |
| Agent | OpenAI | 1.0+ | LLM Provider |
| Deployment | Docker | 24+ | Containerization |
| Orchestration | Kubernetes | 1.28+ | Container Orchestration |

### 2.4 Infrastructure Requirements

- **Compute**: 
  - API: 4 vCPU, 8GB RAM (scalable 2-10 instances)
  - Agent: 2 vCPU, 4GB RAM (scalable 1-5 instances)
- **Database**: 
  - PostgreSQL: 8GB RAM, 100GB SSD storage
  - Redis: 4GB RAM
  - Elasticsearch: 8GB RAM, 50GB SSD storage
- **Storage**: S3-compatible object storage (500GB initial, scalable)
- **Network**: Load balancer with SSL termination, CDN integration

---

## 3. Frontend Specifications

### 3.1 Page Structure

| Page | Route | Description | Auth Required |
|------|-------|-------------|---------------|
| Home | / | Landing page with featured recipes | No |
| Browse Recipes | /recipes | Recipe listing with filters | No |
| Recipe Detail | /recipes/:id | Single recipe view with ratings | No |
| Search Results | /search | Search results page | No |
| My Recipes | /my-recipes | User's created recipes | Yes |
| Create Recipe | /recipes/new | Recipe creation form | Yes |
| Edit Recipe | /recipes/:id/edit | Recipe editing form | Yes |
| User Profile | /users/:id | Public user profile | No |
| My Profile | /profile | User's own profile settings | Yes |
| Favorites | /favorites | Saved favorite recipes | Yes |
| Collections | /collections | User's recipe collections | Yes |
| Sign In | /signin | Authentication page | No |
| Sign Up | /signup | Registration page | No |

### 3.2 Component Hierarchy

```
App
├── Layout
│   ├── Header
│   │   ├── Logo
│   │   ├── SearchBar
│   │   ├── Navigation
│   │   └── UserMenu
│   ├── Main
│   └── Footer
├── Pages
│   ├── HomePage
│   │   ├── HeroSection
│   │   ├── FeaturedRecipes
│   │   ├── TrendingRecipes
│   │   └── CategoriesGrid
│   ├── RecipeListPage
│   │   ├── FilterSidebar
│   │   ├── RecipeGrid
│   │   └── Pagination
│   ├── RecipeDetailPage
│   │   ├── RecipeHeader
│   │   ├── RecipeImages
│   │   ├── IngredientsList
│   │   ├── InstructionsSteps
│   │   ├── NutritionalInfo
│   │   ├── RatingSection
│   │   └── ReviewsList
│   ├── CreateRecipePage
│   │   ├── RecipeForm
│   │   ├── IngredientInput
│   │   ├── InstructionEditor
│   │   └── ImageUpload
│   └── ProfilePage
│       ├── ProfileHeader
│       ├── RecipeTabs
│       └── FollowStats
└── Shared Components
    ├── RecipeCard
    ├── RatingStars
    ├── LoadingSpinner
    ├── ErrorBoundary
    └── Modal
```

### 3.3 State Management

#### 3.3.1 Global State (Zustand)
```typescript
interface AppState {
  user: User | null;
  theme: 'light' | 'dark';
  filters: RecipeFilters;
  setUser: (user: User | null) => void;
  setTheme: (theme: 'light' | 'dark') => void;
  updateFilters: (filters: Partial<RecipeFilters>) => void;
}
```

#### 3.3.2 Server State (React Query)
- Recipe data fetching and caching
- Infinite scroll pagination
- Optimistic updates for ratings
- Background refetching for stale data

### 3.4 API Integration Patterns

```typescript
// API Client Configuration
const apiClient = axios.create({
  baseURL: process.env.VITE_API_URL,
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor for auth token
apiClient.interceptors.request.use((config) => {
  const token = getAuthToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor for error handling
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Redirect to login
    }
    return Promise.reject(error);
  }
);
```

### 3.5 Key UI Features

#### 3.5.1 Search Interface
- Real-time search suggestions (debounced)
- Advanced filters panel (cuisine, diet, time, difficulty)
- Ingredient-based search with autocomplete
- Search history (local storage)

#### 3.5.2 Recipe Card
- Thumbnail image with lazy loading
- Recipe title and brief description
- Author avatar and name
- Rating stars and count
- Cooking time, difficulty level
- Dietary tags (vegan, gluten-free, etc.)
- Quick action buttons (save, share)

#### 3.5.3 Rating System
- 5-star interactive rating component
- Display average rating and total count
- Written review form
- Review sorting (newest, highest rated, most helpful)
- Helpful/Not helpful voting on reviews

---

## 4. Backend Specifications

### 4.1 API Architecture

The backend follows a layered architecture:
- **Router Layer**: FastAPI routers handling HTTP requests
- **Service Layer**: Business logic and orchestration
- **Repository Layer**: Database access and queries
- **Model Layer**: SQLAlchemy models and Pydantic schemas

### 4.2 Project Structure

```
backend/
├── alembic/                 # Database migrations
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── endpoints/
│   │   │   │   ├── recipes.py
│   │   │   │   ├── users.py
│   │   │   │   ├── ratings.py
│   │   │   │   ├── search.py
│   │   │   │   └── auth.py
│   │   │   └── api.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── dependencies.py
│   ├── models/
│   │   ├── user.py
│   │   ├── recipe.py
│   │   ├── rating.py
│   │   └── collection.py
│   ├── schemas/
│   │   ├── user.py
│   │   ├── recipe.py
│   │   ├── rating.py
│   │   └── collection.py
│   ├── services/
│   │   ├── recipe_service.py
│   │   ├── user_service.py
│   │   ├── rating_service.py
│   │   ├── search_service.py
│   │   └── storage_service.py
│   ├── repositories/
│   │   ├── recipe_repository.py
│   │   ├── user_repository.py
│   │   └── rating_repository.py
│   ├── tasks/
│   │   ├── celery_app.py
│   │   ├── search_indexing.py
│   │   └── notifications.py
│   └── main.py
├── tests/
├── requirements.txt
└── docker-compose.yml
```

### 4.3 Database Schema Design

#### 4.3.1 Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    full_name VARCHAR(255),
    bio TEXT,
    avatar_url VARCHAR(500),
    auth0_id VARCHAR(255) UNIQUE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    CONSTRAINT email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$')
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_auth0_id ON users(auth0_id);
```

#### 4.3.2 Recipes Table
```sql
CREATE TABLE recipes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    ingredients JSONB NOT NULL,
    instructions JSONB NOT NULL,
    prep_time INTEGER, -- minutes
    cook_time INTEGER, -- minutes
    servings INTEGER,
    difficulty VARCHAR(20) CHECK (difficulty IN ('easy', 'medium', 'hard')),
    cuisine_type VARCHAR(50),
    dietary_tags TEXT[], -- ['vegan', 'gluten-free', 'dairy-free', etc.]
    image_urls TEXT[],
    video_url VARCHAR(500),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    is_published BOOLEAN DEFAULT TRUE,
    view_count INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    CONSTRAINT prep_time_positive CHECK (prep_time >= 0),
    CONSTRAINT cook_time_positive CHECK (cook_time >= 0),
    CONSTRAINT servings_positive CHECK (servings > 0)
);

CREATE INDEX idx_recipes_user_id ON recipes(user_id);
CREATE INDEX idx_recipes_cuisine_type ON recipes(cuisine_type);
CREATE INDEX idx_recipes_difficulty ON recipes(difficulty);
CREATE INDEX idx_recipes_created_at ON recipes(created_at DESC);
CREATE INDEX idx_recipes_dietary_tags ON recipes USING GIN(dietary_tags);
```

#### 4.3.3 Ratings Table
```sql
CREATE TABLE ratings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipe_id UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
    review TEXT,
    helpful_count INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    UNIQUE(recipe_id, user_id)
);

CREATE INDEX idx_ratings_recipe_id ON ratings(recipe_id);
CREATE INDEX idx_ratings_user_id ON ratings(user_id);
CREATE INDEX idx_ratings_rating ON ratings(rating);
```

#### 4.3.4 Recipe Statistics Table (Materialized View)
```sql
CREATE MATERIALIZED VIEW recipe_statistics AS
SELECT 
    r.id AS recipe_id,
    COUNT(DISTINCT rt.id) AS rating_count,
    COALESCE(AVG(rt.rating), 0) AS average_rating,
    r.view_count
FROM recipes r
LEFT JOIN ratings rt ON r.id = rt.recipe_id
GROUP BY r.id, r.view_count;

CREATE UNIQUE INDEX idx_recipe_statistics_recipe_id ON recipe_statistics(recipe_id);

-- Refresh strategy: hourly via Celery task
```

#### 4.3.5 Collections Table
```sql
CREATE TABLE collections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    is_public BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_collections_user_id ON collections(user_id);
```

#### 4.3.6 Collection Recipes (Junction Table)
```sql
CREATE TABLE collection_recipes (
    collection_id UUID REFERENCES collections(id) ON DELETE CASCADE,
    recipe_id UUID REFERENCES recipes(id) ON DELETE CASCADE,
    added_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    PRIMARY KEY (collection_id, recipe_id)
);

CREATE INDEX idx_collection_recipes_collection_id ON collection_recipes(collection_id);
CREATE INDEX idx_collection_recipes_recipe_id ON collection_recipes(recipe_id);
```

#### 4.3.7 Favorites Table
```sql
CREATE TABLE favorites (
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    recipe_id UUID REFERENCES recipes(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    PRIMARY KEY (user_id, recipe_id)
);

CREATE INDEX idx_favorites_user_id ON favorites(user_id);
CREATE INDEX idx_favorites_recipe_id ON favorites(recipe_id);
```

#### 4.3.8 Follows Table
```sql
CREATE TABLE follows (
    follower_id UUID REFERENCES users(id) ON DELETE CASCADE,
    following_id UUID REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    PRIMARY KEY (follower_id, following_id),
    CHECK (follower_id != following_id)
);

CREATE INDEX idx_follows_follower_id ON follows(follower_id);
CREATE INDEX idx_follows_following_id ON follows(following_id);
```

### 4.4 Authentication & Authorization

#### 4.4.1 Authentication Flow
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Auth0
    participant Database
    
    Client->>API: Login Request
    API->>Auth0: Validate credentials
    Auth0-->>API: Return JWT token
    API->>Database: Find or create user
    Database-->>API: User data
    API-->>Client: JWT token + User data
    
    Note over Client,API: Subsequent requests
    Client->>API: Request with JWT
    API->>API: Validate JWT
    API->>Database: Query data
    Database-->>API: Data
    API-->>Client: Response
```

#### 4.4.2 Authorization Rules
- **Public**: Anyone can view published recipes, user profiles, ratings
- **Authenticated**: Can create recipes, rate recipes, save favorites, follow users
- **Owner**: Can edit/delete own recipes, collections, profile
- **Admin**: Can moderate content, manage users (future feature)

### 4.5 Caching Strategy

#### 4.5.1 Cache Layers
```python
# Redis caching configuration
CACHE_CONFIGS = {
    "recipe_detail": {
        "ttl": 3600,  # 1 hour
        "key_pattern": "recipe:{recipe_id}"
    },
    "user_profile": {
        "ttl": 1800,  # 30 minutes
        "key_pattern": "user:{user_id}"
    },
    "recipe_list": {
        "ttl": 300,  # 5 minutes
        "key_pattern": "recipes:list:{page}:{filters_hash}"
    },
    "search_results": {
        "ttl": 600,  # 10 minutes
        "key_pattern": "search:{query_hash}"
    }
}
```

#### 4.5.2 Cache Invalidation
- **Recipe updates**: Invalidate recipe detail cache
- **New rating**: Invalidate recipe detail and statistics
- **User profile update**: Invalidate user profile cache
- **New recipe**: Invalidate recipe list caches

### 4.6 Background Jobs (Celery)

```python
# Task definitions
@celery_app.task
def index_recipe_to_elasticsearch(recipe_id: str):
    """Index a recipe to Elasticsearch for full-text search"""
    pass

@celery_app.task
def refresh_recipe_statistics():
    """Refresh materialized view for recipe statistics"""
    pass

@celery_app.task
def process_image_uploads(image_path: str):
    """Generate thumbnails and optimize images"""
    pass

@celery_app.task
def send_notification_email(user_id: str, notification_type: str):
    """Send email notifications to users"""
    pass
```

---

## 5. API Specifications

### 5.1 API Endpoints

#### 5.1.1 Authentication Endpoints

##### POST /api/v1/auth/login
Login with Auth0 credentials

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 3600,
  "user": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "email": "user@example.com",
    "username": "johndoe",
    "full_name": "John Doe",
    "avatar_url": "https://cdn.example.com/avatars/johndoe.jpg"
  }
}
```

##### POST /api/v1/auth/register
Register a new user

**Request:**
```json
{
  "email": "newuser@example.com",
  "username": "newuser",
  "password": "securePassword123",
  "full_name": "New User"
}
```

**Response (201):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174001",
  "email": "newuser@example.com",
  "username": "newuser",
  "full_name": "New User",
  "created_at": "2025-10-18T10:00:00Z"
}
```

##### POST /api/v1/auth/refresh
Refresh access token

**Request:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

#### 5.1.2 Recipe Endpoints

##### GET /api/v1/recipes
Get list of recipes with pagination and filters

**Query Parameters:**
- `page` (integer, default: 1): Page number
- `limit` (integer, default: 20, max: 100): Items per page
- `cuisine` (string, optional): Filter by cuisine type
- `difficulty` (string, optional): Filter by difficulty (easy, medium, hard)
- `max_time` (integer, optional): Maximum total time in minutes
- `dietary_tags` (array, optional): Filter by dietary tags
- `sort_by` (string, default: "created_at"): Sort field (created_at, rating, views)
- `order` (string, default: "desc"): Sort order (asc, desc)

**Response (200):**
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174002",
      "title": "Classic Margherita Pizza",
      "description": "Authentic Italian pizza with fresh mozzarella and basil",
      "prep_time": 30,
      "cook_time": 15,
      "servings": 4,
      "difficulty": "medium",
      "cuisine_type": "Italian",
      "dietary_tags": ["vegetarian"],
      "image_urls": ["https://cdn.example.com/recipes/pizza1.jpg"],
      "author": {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "username": "johndoe",
        "avatar_url": "https://cdn.example.com/avatars/johndoe.jpg"
      },
      "statistics": {
        "average_rating": 4.5,
        "rating_count": 124,
        "view_count": 1532
      },
      "created_at": "2025-10-15T14:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 156,
    "pages": 8
  }
}
```

##### GET /api/v1/recipes/{recipe_id}
Get detailed recipe information

**Response (200):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174002",
  "title": "Classic Margherita Pizza",
  "description": "Authentic Italian pizza with fresh mozzarella and basil",
  "ingredients": [
    {
      "name": "Pizza dough",
      "amount": "500",
      "unit": "g"
    },
    {
      "name": "Tomato sauce",
      "amount": "200",
      "unit": "ml"
    },
    {
      "name": "Fresh mozzarella",
      "amount": "250",
      "unit": "g"
    },
    {
      "name": "Fresh basil leaves",
      "amount": "20",
      "unit": "leaves"
    }
  ],
  "instructions": [
    {
      "step": 1,
      "description": "Preheat oven to 475°F (245°C) with pizza stone inside"
    },
    {
      "step": 2,
      "description": "Roll out pizza dough on a floured surface to 12-inch diameter"
    },
    {
      "step": 3,
      "description": "Spread tomato sauce evenly, leaving 1-inch border"
    },
    {
      "step": 4,
      "description": "Add torn mozzarella pieces evenly across pizza"
    },
    {
      "step": 5,
      "description": "Bake for 12-15 minutes until crust is golden and cheese bubbles"
    },
    {
      "step": 6,
      "description": "Remove from oven, add fresh basil leaves, and serve"
    }
  ],
  "prep_time": 30,
  "cook_time": 15,
  "servings": 4,
  "difficulty": "medium",
  "cuisine_type": "Italian",
  "dietary_tags": ["vegetarian"],
  "image_urls": ["https://cdn.example.com/recipes/pizza1.jpg", "https://cdn.example.com/recipes/pizza2.jpg"],
  "video_url": "https://cdn.example.com/videos/pizza.mp4",
  "nutritional_info": {
    "calories": 285,
    "protein": 12,
    "carbohydrates": 35,
    "fat": 10,
    "fiber": 2,
    "sugar": 3
  },
  "author": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "full_name": "John Doe",
    "avatar_url": "https://cdn.example.com/avatars/johndoe.jpg"
  },
  "statistics": {
    "average_rating": 4.5,
    "rating_count": 124,
    "view_count": 1532
  },
  "is_favorited": false,
  "user_rating": null,
  "created_at": "2025-10-15T14:30:00Z",
  "updated_at": "2025-10-16T09:15:00Z"
}
```

**Response (404):**
```json
{
  "detail": "Recipe not found"
}
```

##### POST /api/v1/recipes
Create a new recipe (Authentication required)

**Request:**
```json
{
  "title": "Homemade Pasta Carbonara",
  "description": "Creamy Italian pasta dish with eggs, cheese, and pancetta",
  "ingredients": [
    {
      "name": "Spaghetti",
      "amount": "400",
      "unit": "g"
    },
    {
      "name": "Pancetta",
      "amount": "200",
      "unit": "g"
    },
    {
      "name": "Eggs",
      "amount": "4",
      "unit": "whole"
    },
    {
      "name": "Pecorino Romano cheese",
      "amount": "100",
      "unit": "g"
    }
  ],
  "instructions": [
    {
      "step": 1,
      "description": "Cook pasta in salted boiling water until al dente"
    },
    {
      "step": 2,
      "description": "Fry pancetta until crispy"
    },
    {
      "step": 3,
      "description": "Whisk eggs with grated cheese"
    },
    {
      "step": 4,
      "description": "Toss hot pasta with pancetta and egg mixture"
    }
  ],
  "prep_time": 10,
  "cook_time": 20,
  "servings": 4,
  "difficulty": "easy",
  "cuisine_type": "Italian",
  "dietary_tags": [],
  "is_published": true
}
```

**Response (201):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174003",
  "title": "Homemade Pasta Carbonara",
  "created_at": "2025-10-18T10:00:00Z"
}
```

**Response (422):**
```json
{
  "detail": [
    {
      "loc": ["body", "title"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

##### PUT /api/v1/recipes/{recipe_id}
Update an existing recipe (Authentication required, owner only)

**Request:** Same as POST /api/v1/recipes

**Response (200):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174003",
  "title": "Homemade Pasta Carbonara",
  "updated_at": "2025-10-18T11:00:00Z"
}
```

**Response (403):**
```json
{
  "detail": "Not authorized to update this recipe"
}
```

##### DELETE /api/v1/recipes/{recipe_id}
Delete a recipe (Authentication required, owner only)

**Response (204):** No content

**Response (403):**
```json
{
  "detail": "Not authorized to delete this recipe"
}
```

##### POST /api/v1/recipes/{recipe_id}/images
Upload images for a recipe (Authentication required, owner only)

**Request:** Multipart form data with image files

**Response (200):**
```json
{
  "image_urls": [
    "https://cdn.example.com/recipes/123e4567-e89b-12d3-a456-426614174003/image1.jpg",
    "https://cdn.example.com/recipes/123e4567-e89b-12d3-a456-426614174003/image2.jpg"
  ]
}
```

#### 5.1.3 Rating Endpoints

##### GET /api/v1/recipes/{recipe_id}/ratings
Get ratings and reviews for a recipe

**Query Parameters:**
- `page` (integer, default: 1): Page number
- `limit` (integer, default: 10, max: 50): Items per page
- `sort_by` (string, default: "created_at"): Sort field (created_at, rating, helpful_count)

**Response (200):**
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174004",
      "rating": 5,
      "review": "Absolutely delicious! The instructions were clear and easy to follow.",
      "user": {
        "id": "123e4567-e89b-12d3-a456-426614174005",
        "username": "foodlover42",
        "avatar_url": "https://cdn.example.com/avatars/foodlover42.jpg"
      },
      "helpful_count": 15,
      "created_at": "2025-10-17T14:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 124,
    "pages": 13
  },
  "summary": {
    "average_rating": 4.5,
    "rating_distribution": {
      "5": 82,
      "4": 28,
      "3": 10,
      "2": 3,
      "1": 1
    }
  }
}
```

##### POST /api/v1/recipes/{recipe_id}/ratings
Create or update a rating (Authentication required)

**Request:**
```json
{
  "rating": 5,
  "review": "Absolutely delicious! The instructions were clear and easy to follow."
}
```

**Response (201):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174004",
  "rating": 5,
  "review": "Absolutely delicious! The instructions were clear and easy to follow.",
  "created_at": "2025-10-18T10:00:00Z"
}
```

**Response (400):**
```json
{
  "detail": "Cannot rate your own recipe"
}
```

##### DELETE /api/v1/ratings/{rating_id}
Delete a rating (Authentication required, owner only)

**Response (204):** No content

##### POST /api/v1/ratings/{rating_id}/helpful
Mark a rating as helpful (Authentication required)

**Response (200):**
```json
{
  "helpful_count": 16
}
```

#### 5.1.4 Search Endpoints

##### GET /api/v1/search
Search recipes with full-text and semantic search

**Query Parameters:**
- `q` (string, required): Search query
- `page` (integer, default: 1): Page number
- `limit` (integer, default: 20, max: 100): Items per page
- `search_type` (string, default: "fulltext"): Search type (fulltext, semantic)
- `cuisine` (string, optional): Filter by cuisine
- `difficulty` (string, optional): Filter by difficulty
- `max_time` (integer, optional): Maximum total time
- `dietary_tags` (array, optional): Filter by dietary tags

**Response (200):**
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174002",
      "title": "Classic Margherita Pizza",
      "description": "Authentic Italian pizza...",
      "relevance_score": 0.95,
      "matched_fields": ["title", "description", "ingredients"],
      "highlight": {
        "title": "Classic <em>Margherita</em> Pizza"
      },
      "statistics": {
        "average_rating": 4.5,
        "rating_count": 124
      }
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "pages": 3
  },
  "suggestions": [
    "margherita pizza recipe",
    "margherita flatbread",
    "pizza margherita authentic"
  ]
}
```

##### GET /api/v1/search/suggestions
Get search suggestions (autocomplete)

**Query Parameters:**
- `q` (string, required): Partial search query
- `limit` (integer, default: 10, max: 20): Number of suggestions

**Response (200):**
```json
{
  "suggestions": [
    "margherita pizza",
    "chicken marsala",
    "margarita cocktail",
    "margherita pasta"
  ]
}
```

##### POST /api/v1/search/ingredients
Search recipes by ingredients

**Request:**
```json
{
  "ingredients": ["chicken", "tomatoes", "basil"],
  "match_all": false
}
```

**Response (200):**
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174006",
      "title": "Chicken Caprese",
      "matched_ingredients": ["chicken", "tomatoes", "basil"],
      "match_percentage": 100,
      "missing_ingredients": ["mozzarella", "balsamic vinegar"]
    }
  ]
}
```

#### 5.1.5 User Endpoints

##### GET /api/v1/users/{user_id}
Get user profile

**Response (200):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "username": "johndoe",
  "full_name": "John Doe",
  "bio": "Home cook and food enthusiast",
  "avatar_url": "https://cdn.example.com/avatars/johndoe.jpg",
  "statistics": {
    "recipe_count": 42,
    "follower_count": 1523,
    "following_count": 87,
    "total_ratings_received": 3456
  },
  "is_following": false,
  "created_at": "2024-05-12T08:00:00Z"
}
```

##### PUT /api/v1/users/me
Update own profile (Authentication required)

**Request:**
```json
{
  "full_name": "John M. Doe",
  "bio": "Home cook and food enthusiast. Specializing in Italian cuisine."
}
```

**Response (200):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "username": "johndoe",
  "full_name": "John M. Doe",
  "bio": "Home cook and food enthusiast. Specializing in Italian cuisine.",
  "updated_at": "2025-10-18T10:00:00Z"
}
```

##### GET /api/v1/users/{user_id}/recipes
Get recipes created by a user

**Query Parameters:**
- `page` (integer, default: 1): Page number
- `limit` (integer, default: 20, max: 100): Items per page

**Response (200):** Similar to GET /api/v1/recipes

##### POST /api/v1/users/{user_id}/follow
Follow a user (Authentication required)

**Response (201):**
```json
{
  "is_following": true,
  "follower_count": 1524
}
```

##### DELETE /api/v1/users/{user_id}/follow
Unfollow a user (Authentication required)

**Response (200):**
```json
{
  "is_following": false,
  "follower_count": 1523
}
```

#### 5.1.6 Favorites Endpoints

##### GET /api/v1/favorites
Get user's favorite recipes (Authentication required)

**Query Parameters:**
- `page` (integer, default: 1): Page number
- `limit` (integer, default: 20, max: 100): Items per page

**Response (200):** Similar to GET /api/v1/recipes

##### POST /api/v1/favorites/{recipe_id}
Add recipe to favorites (Authentication required)

**Response (201):**
```json
{
  "is_favorited": true
}
```

##### DELETE /api/v1/favorites/{recipe_id}
Remove recipe from favorites (Authentication required)

**Response (200):**
```json
{
  "is_favorited": false
}
```

#### 5.1.7 Collections Endpoints

##### GET /api/v1/collections
Get user's collections (Authentication required)

**Response (200):**
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174007",
      "name": "Quick Weeknight Dinners",
      "description": "Easy recipes for busy weekdays",
      "recipe_count": 15,
      "is_public": true,
      "created_at": "2025-09-01T10:00:00Z"
    }
  ]
}
```

##### POST /api/v1/collections
Create a new collection (Authentication required)

**Request:**
```json
{
  "name": "Summer BBQ Favorites",
  "description": "Perfect recipes for outdoor grilling",
  "is_public": true
}
```

**Response (201):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174008",
  "name": "Summer BBQ Favorites",
  "created_at": "2025-10-18T10:00:00Z"
}
```

##### POST /api/v1/collections/{collection_id}/recipes/{recipe_id}
Add recipe to collection (Authentication required)

**Response (201):**
```json
{
  "message": "Recipe added to collection"
}
```

##### DELETE /api/v1/collections/{collection_id}/recipes/{recipe_id}
Remove recipe from collection (Authentication required)

**Response (200):**
```json
{
  "message": "Recipe removed from collection"
}
```

#### 5.1.8 Agent Endpoints

##### POST /api/v1/agent/recommendations
Get AI-powered recipe recommendations

**Request:**
```json
{
  "preferences": {
    "dietary_restrictions": ["vegetarian"],
    "cuisine_preferences": ["Italian", "Mediterranean"],
    "skill_level": "intermediate",
    "available_time": 45
  },
  "context": "I want to make a healthy dinner for 4 people"
}
```

**Response (200):**
```json
{
  "recommendations": [
    {
      "recipe_id": "123e4567-e89b-12d3-a456-426614174002",
      "title": "Mediterranean Quinoa Salad",
      "reason": "Vegetarian, Mediterranean cuisine, takes 30 minutes, perfect for 4 servings",
      "confidence": 0.92
    }
  ],
  "explanation": "Based on your preferences for vegetarian Mediterranean cuisine with moderate cooking time, these recipes are ideal for a healthy dinner."
}
```

##### POST /api/v1/agent/substitutions
Get ingredient substitution suggestions

**Request:**
```json
{
  "ingredient": "eggs",
  "recipe_context": "baking a cake",
  "dietary_restrictions": ["vegan"]
}
```

**Response (200):**
```json
{
  "substitutions": [
    {
      "ingredient": "Flax eggs",
      "ratio": "1 tbsp ground flaxseed + 3 tbsp water per egg",
      "notes": "Works well in baking, adds nutty flavor"
    },
    {
      "ingredient": "Applesauce",
      "ratio": "1/4 cup per egg",
      "notes": "Best for moist cakes, may affect texture slightly"
    }
  ]
}
```

##### POST /api/v1/agent/meal-plan
Generate a meal plan

**Request:**
```json
{
  "days": 7,
  "meals_per_day": 3,
  "preferences": {
    "dietary_restrictions": ["gluten-free"],
    "cuisine_preferences": ["Asian", "Mediterranean"],
    "budget": "moderate"
  }
}
```

**Response (200):**
```json
{
  "meal_plan": [
    {
      "day": 1,
      "date": "2025-10-19",
      "meals": [
        {
          "meal_type": "breakfast",
          "recipe_id": "123e4567-e89b-12d3-a456-426614174009",
          "title": "Greek Yogurt Parfait"
        },
        {
          "meal_type": "lunch",
          "recipe_id": "123e4567-e89b-12d3-a456-426614174010",
          "title": "Thai Chicken Lettuce Wraps"
        },
        {
          "meal_type": "dinner",
          "recipe_id": "123e4567-e89b-12d3-a456-426614174011",
          "title": "Mediterranean Grilled Salmon"
        }
      ]
    }
  ],
  "shopping_list": {
    "produce": ["lettuce", "tomatoes", "cucumber"],
    "protein": ["chicken breast", "salmon"],
    "dairy": ["Greek yogurt"]
  }
}
```

### 5.2 Error Handling

#### Standard Error Response Format
```json
{
  "detail": "Error message",
  "error_code": "ERROR_CODE",
  "timestamp": "2025-10-18T10:00:00Z",
  "path": "/api/v1/recipes/123"
}
```

#### HTTP Status Codes

| Status Code | Description | Use Case |
|-------------|-------------|----------|
| 200 | OK | Successful GET, PUT, DELETE |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE with no response |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource conflict (duplicate) |
| 422 | Unprocessable Entity | Validation errors |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Service temporarily down |

### 5.3 Rate Limiting

```python
RATE_LIMITS = {
    "anonymous": {
        "requests_per_minute": 60,
        "requests_per_hour": 1000
    },
    "authenticated": {
        "requests_per_minute": 120,
        "requests_per_hour": 5000
    },
    "premium": {
        "requests_per_minute": 300,
        "requests_per_hour": 20000
    }
}
```

**Rate Limit Headers:**
```
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 115
X-RateLimit-Reset: 1697625600
```

---

## 6. Agent Specifications

### 6.1 Agent Purpose

The AI Agent service provides intelligent features for RecipeHub:
- Personalized recipe recommendations
- Ingredient substitution suggestions
- Meal planning assistance
- Natural language recipe search
- Cooking tips and techniques

### 6.2 Architecture

```mermaid
graph LR
    API[FastAPI Backend] --> AGENT[Agent Service]
    AGENT --> LLM[OpenAI GPT-4]
    AGENT --> VECTOR[Pinecone Vector DB]
    AGENT --> TOOLS[Agent Tools]
    
    TOOLS --> DB[(PostgreSQL)]
    TOOLS --> SEARCH[Elasticsearch]
    TOOLS --> NUTRITION[Nutritionix API]
    
    VECTOR --> EMBED[OpenAI Embeddings]
```

### 6.3 LangChain Configuration

```python
from langchain.chat_models import ChatOpenAI
from langchain.agents import Tool, AgentExecutor, ZeroShotAgent
from langchain.memory import ConversationBufferMemory
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import Pinecone

# LLM Configuration
llm = ChatOpenAI(
    model="gpt-4-turbo-preview",
    temperature=0.7,
    max_tokens=2000
)

# Embeddings for semantic search
embeddings = OpenAIEmbeddings(model="text-embedding-3-large")

# Vector store for recipe embeddings
vector_store = Pinecone.from_existing_index(
    index_name="recipe-embeddings",
    embedding=embeddings
)
```

### 6.4 Agent Tools

#### 6.4.1 Recipe Search Tool
```python
@tool
def search_recipes(query: str, filters: dict = None) -> List[dict]:
    """
    Search for recipes based on natural language query.
    
    Args:
        query: Natural language search query
        filters: Optional filters (cuisine, dietary, time, difficulty)
        
    Returns:
        List of matching recipes with relevance scores
    """
    # Semantic search using vector embeddings
    results = vector_store.similarity_search_with_score(query, k=10)
    
    # Apply filters if provided
    if filters:
        results = apply_filters(results, filters)
        
    return format_recipe_results(results)
```

#### 6.4.2 Ingredient Substitution Tool
```python
@tool
def find_substitutions(
    ingredient: str,
    recipe_context: str,
    dietary_restrictions: List[str] = None
) -> List[dict]:
    """
    Find suitable ingredient substitutions.
    
    Args:
        ingredient: The ingredient to substitute
        recipe_context: Context about the recipe (e.g., "baking", "sauce")
        dietary_restrictions: Dietary constraints to consider
        
    Returns:
        List of substitution suggestions with ratios and notes
    """
    # Query LLM with structured prompt
    prompt = f"""
    Find substitutions for {ingredient} in the context of {recipe_context}.
    Dietary restrictions: {dietary_restrictions or 'none'}
    
    Provide 3-5 substitution options with:
    - Ingredient name
    - Substitution ratio
    - Notes on flavor/texture differences
    """
    
    response = llm.predict(prompt)
    return parse_substitutions(response)
```

#### 6.4.3 Nutritional Analysis Tool
```python
@tool
def get_nutritional_info(ingredients: List[dict]) -> dict:
    """
    Get nutritional information for a list of ingredients.
    
    Args:
        ingredients: List of ingredients with amounts
        
    Returns:
        Aggregated nutritional information
    """
    # Call Nutritionix API
    nutrition_data = nutritionix_client.get_nutrition(ingredients)
    
    return {
        "calories": sum(item["calories"] for item in nutrition_data),
        "protein": sum(item["protein"] for item in nutrition_data),
        "carbohydrates": sum(item["carbs"] for item in nutrition_data),
        "fat": sum(item["fat"] for item in nutrition_data),
        "fiber": sum(item["fiber"] for item in nutrition_data)
    }
```

#### 6.4.4 Recipe Recommendation Tool
```python
@tool
def recommend_recipes(
    user_id: str,
    preferences: dict,
    context: str = None
) -> List[dict]:
    """
    Generate personalized recipe recommendations.
    
    Args:
        user_id: User ID for personalization
        preferences: User preferences (dietary, cuisine, skill level, time)
        context: Optional context (e.g., "dinner party", "quick lunch")
        
    Returns:
        List of recommended recipes with explanations
    """
    # Get user history and preferences
    user_history = get_user_recipe_history(user_id)
    user_ratings = get_user_ratings(user_id)
    
    # Build preference vector
    pref_vector = build_preference_vector(preferences, user_history)
    
    # Semantic search with preference weighting
    candidates = vector_store.similarity_search_with_score(
        pref_vector,
        k=50
    )
    
    # Filter and rank based on preferences
    filtered = filter_by_preferences(candidates, preferences)
    ranked = rank_by_user_preferences(filtered, user_ratings)
    
    # Generate explanations using LLM
    recommendations = []
    for recipe in ranked[:10]:
        explanation = generate_recommendation_reason(recipe, preferences, context)
        recommendations.append({
            "recipe": recipe,
            "reason": explanation,
            "confidence": calculate_confidence(recipe, preferences)
        })
    
    return recommendations
```

#### 6.4.5 Meal Planning Tool
```python
@tool
def generate_meal_plan(
    days: int,
    meals_per_day: int,
    preferences: dict
) -> dict:
    """
    Generate a meal plan for specified duration.
    
    Args:
        days: Number of days to plan
        meals_per_day: Number of meals per day
        preferences: Dietary and cuisine preferences
        
    Returns:
        Structured meal plan with recipes and shopping list
    """
    meal_plan = []
    used_recipes = set()
    
    for day in range(days):
        daily_meals = []
        for meal_type in ["breakfast", "lunch", "dinner"][:meals_per_day]:
            # Get recipes suitable for meal type
            candidates = search_recipes_by_meal_type(
                meal_type,
                preferences,
                exclude=used_recipes
            )
            
            # Select recipe ensuring variety
            selected = select_with_variety(candidates, daily_meals)
            used_recipes.add(selected["id"])
            
            daily_meals.append({
                "meal_type": meal_type,
                "recipe": selected
            })
        
        meal_plan.append({
            "day": day + 1,
            "date": (datetime.now() + timedelta(days=day)).date(),
            "meals": daily_meals
        })
    
    # Generate consolidated shopping list
    shopping_list = generate_shopping_list(meal_plan)
    
    return {
        "meal_plan": meal_plan,
        "shopping_list": shopping_list
    }
```

### 6.5 Agent Prompts

#### System Prompt
```
You are RecipeHub AI, a helpful cooking assistant specializing in recipe recommendations, 
ingredient substitutions, and meal planning. You have access to a comprehensive database 
of recipes with ratings, reviews, and nutritional information.

Your goal is to help users:
- Discover new recipes that match their preferences and dietary needs
- Find suitable ingredient substitutions
- Plan nutritious and varied meals
- Learn cooking techniques and tips

Always consider:
- Dietary restrictions and allergies
- Cooking skill level
- Available time
- Equipment availability
- Ingredient accessibility
- Nutritional balance

Provide specific, actionable recommendations with clear explanations.
```

#### Recommendation Prompt Template
```
Based on the user's preferences and history, recommend recipes that:
- Match dietary restrictions: {dietary_restrictions}
- Fit cuisine preferences: {cuisine_preferences}
- Match skill level: {skill_level}
- Can be prepared in: {time_limit} minutes
- Serve {servings} people

User context: {context}

Recent user activity:
{user_history}

Provide 5-10 recommendations with:
1. Recipe title and brief description
2. Why it matches the user's preferences
3. Confidence score (0-1)
4. Any special considerations

Format as JSON array.
```

### 6.6 Integration Points

#### 6.6.1 Backend API Integration
```python
# Agent service exposes FastAPI endpoints
@router.post("/agent/recommendations")
async def get_recommendations(
    request: RecommendationRequest,
    current_user: User = Depends(get_current_user)
):
    # Call agent service
    agent_response = await agent_service.recommend(
        user_id=current_user.id,
        preferences=request.preferences,
        context=request.context
    )
    
    # Enrich with recipe data from database
    recipes = await recipe_service.get_by_ids(
        [r["recipe_id"] for r in agent_response["recommendations"]]
    )
    
    return {
        "recommendations": recipes,
        "explanation": agent_response["explanation"]
    }
```

#### 6.6.2 Real-time Streaming
```python
@router.post("/agent/chat")
async def chat_with_agent(
    request: ChatRequest,
    current_user: User = Depends(get_current_user)
):
    """Stream agent responses for interactive chat"""
    
    async def generate():
        async for token in agent_service.chat_stream(
            user_id=current_user.id,
            message=request.message,
            conversation_history=request.history
        ):
            yield f"data: {json.dumps({'token': token})}\n\n"
    
    return StreamingResponse(generate(), media_type="text/event-stream")
```

### 6.7 Performance Optimization

#### 6.7.1 Caching Strategy
```python
# Cache agent responses for common queries
@cache(ttl=3600, key_prefix="agent:recommendations")
async def get_cached_recommendations(preferences_hash: str):
    return await agent_service.recommend(preferences)

# Cache embeddings
@cache(ttl=86400, key_prefix="embeddings:recipe")
async def get_recipe_embedding(recipe_id: str):
    return await embedding_service.embed_recipe(recipe_id)
```

#### 6.7.2 Batch Processing
```python
# Batch embedding generation for new recipes
@celery_app.task
def batch_generate_embeddings(recipe_ids: List[str]):
    recipes = recipe_repository.get_by_ids(recipe_ids)
    embeddings = embedding_service.embed_batch(recipes)
    vector_store.upsert(embeddings)
```

---

## 7. Non-Functional Requirements

### 7.1 Performance Requirements

#### 7.1.1 Response Time Targets
| Operation | Target | Maximum |
|-----------|--------|---------|
| Recipe list API | < 200ms | < 500ms |
| Recipe detail API | < 300ms | < 700ms |
| Search query | < 500ms | < 1000ms |
| Image upload | < 2s | < 5s |
| Agent recommendations | < 3s | < 7s |
| Page load (FCP) | < 1.5s | < 3s |
| Page load (LCP) | < 2.5s | < 4s |

#### 7.1.2 Throughput Targets
- **API**: 1000 requests/second sustained, 2000 burst
- **Search**: 500 queries/second
- **Concurrent users**: 10,000 active users
- **Database connections**: Pool of 100 connections

#### 7.1.3 Resource Limits
- **Max recipe image size**: 10MB
- **Max recipe images per recipe**: 10
- **Max ingredients per recipe**: 100
- **Max instruction steps**: 50
- **Max review length**: 2000 characters

### 7.2 Security Requirements

#### 7.2.1 Authentication & Authorization
- **OAuth 2.0** with Auth0 for authentication
- **JWT tokens** with 1-hour expiration
- **Refresh tokens** with 30-day expiration
- **Password requirements**: Minimum 8 characters, mix of uppercase, lowercase, numbers, special characters
- **MFA support** (optional for users)

#### 7.2.2 Data Security
- **Encryption at rest**: AES-256 for database and file storage
- **Encryption in transit**: TLS 1.3 for all API communications
- **PII protection**: User email and personal data encrypted
- **SQL injection prevention**: Parameterized queries, ORM usage
- **XSS prevention**: Input sanitization, CSP headers
- **CSRF protection**: CSRF tokens for state-changing operations

#### 7.2.3 API Security
```python
# Rate limiting by IP and user
RATE_LIMITS = {
    "anonymous": "60/minute",
    "authenticated": "120/minute",
    "image_upload": "10/minute"
}

# CORS configuration
CORS_ORIGINS = [
    "https://recipehub.com",
    "https://www.recipehub.com"
]

# Security headers
SECURITY_HEADERS = {
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "X-XSS-Protection": "1; mode=block",
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
    "Content-Security-Policy": "default-src 'self'; img-src 'self' https://cdn.recipehub.com"
}
```

#### 7.2.4 Content Moderation
- **Profanity filter** for recipe titles and reviews
- **Image moderation** using AI moderation API
- **Spam detection** for reviews and recipes
- **User reporting system** for inappropriate content
- **Admin review queue** for flagged content

### 7.3 Scalability Requirements

#### 7.3.1 Horizontal Scaling
- **API servers**: Auto-scale 2-10 instances based on CPU (70% threshold)
- **Agent service**: Auto-scale 1-5 instances based on queue length
- **Database**: PostgreSQL with read replicas (1 primary, 2-5 replicas)
- **Redis**: Redis Cluster with 3-6 nodes
- **Elasticsearch**: 3-node cluster, scalable to 9 nodes

#### 7.3.2 Data Growth Planning
- **Storage**: 100GB initial, 20GB/month growth projection
- **Database size**: 50GB initial, 10GB/month growth
- **Users**: 10,000 initial, 5,000/month growth
- **Recipes**: 5,000 initial, 2,000/month growth

#### 7.3.3 Caching Strategy
```python
CACHE_HIERARCHY = {
    "L1": {
        "type": "In-memory (LRU cache)",
        "size": "1GB per instance",
        "ttl": "5 minutes",
        "content": ["hot recipes", "user sessions"]
    },
    "L2": {
        "type": "Redis",
        "size": "10GB",
        "ttl": "1 hour",
        "content": ["recipe details", "search results", "user profiles"]
    },
    "L3": {
        "type": "CDN",
        "ttl": "24 hours",
        "content": ["images", "static assets"]
    }
}
```

### 7.4 Availability & Reliability

#### 7.4.1 SLA Targets
- **Uptime**: 99.9% (8.76 hours downtime/year)
- **API availability**: 99.95%
- **Scheduled maintenance**: 4 hours/quarter, off-peak hours
- **RTO (Recovery Time Objective)**: < 1 hour
- **RPO (Recovery Point Objective)**: < 15 minutes

#### 7.4.2 Disaster Recovery
- **Database backups**: 
  - Full backup daily (retained 30 days)
  - Incremental backup every 6 hours (retained 7 days)
  - Point-in-time recovery within 5-minute granularity
- **Media storage backups**: 
  - Cross-region replication
  - Versioning enabled
- **Failover strategy**:
  - Active-passive for database
  - Active-active for API services
  - Automated health checks every 30 seconds
  - Automatic failover within 5 minutes

#### 7.4.3 Error Handling
```python
# Retry logic with exponential backoff
@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10),
    retry=retry_if_exception_type(TransientError)
)
async def call_external_service():
    pass

# Circuit breaker pattern
circuit_breaker = CircuitBreaker(
    failure_threshold=5,
    recovery_timeout=60,
    expected_exception=ServiceUnavailable
)

@circuit_breaker
async def search_recipes():
    pass
```

### 7.5 Monitoring & Logging

#### 7.5.1 Metrics Collection
```python
# Prometheus metrics
metrics = {
    "api_request_duration_seconds": Histogram(
        "api_request_duration_seconds",
        "API request duration",
        ["method", "endpoint", "status"]
    ),
    "api_requests_total": Counter(
        "api_requests_total",
        "Total API requests",
        ["method", "endpoint", "status"]
    ),
    "active_users": Gauge(
        "active_users",
        "Number of active users"
    ),
    "recipe_views_total": Counter(
        "recipe_views_total",
        "Total recipe views",
        ["recipe_id"]
    ),
    "search_queries_total": Counter(
        "search_queries_total",
        "Total search queries",
        ["search_type"]
    ),
    "agent_recommendation_duration_seconds": Histogram(
        "agent_recommendation_duration_seconds",
        "Agent recommendation latency"
    )
}
```

#### 7.5.2 Logging Strategy
```python
# Structured logging with correlation IDs
import structlog

logger = structlog.get_logger()

# Log levels
LOG_LEVELS = {
    "DEBUG": "Development only",
    "INFO": "General application flow",
    "WARNING": "Unexpected behavior, degraded performance",
    "ERROR": "Error that doesn't stop application",
    "CRITICAL": "System failure, immediate attention required"
}

# Log retention
LOG_RETENTION = {
    "application_logs": "30 days",
    "access_logs": "90 days",
    "audit_logs": "365 days",
    "error_logs": "90 days"
}

# Example log entry
logger.info(
    "recipe_created",
    user_id=user.id,
    recipe_id=recipe.id,
    recipe_title=recipe.title,
    request_id=request_context.id,
    duration_ms=123
)
```

#### 7.5.3 Alerting Rules
| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| High error rate | Error rate > 5% for 5min | Critical | Page on-call engineer |
| High latency | P95 latency > 2s for 10min | High | Alert team channel |
| Database connection pool exhausted | Available connections < 10 | Critical | Auto-scale, page engineer |
| Disk space low | Disk usage > 85% | High | Alert ops team |
| Search service down | Health check fails 3x | Critical | Failover, page engineer |
| High memory usage | Memory > 90% for 15min | High | Auto-scale, alert team |

#### 7.5.4 Dashboards
```
# Grafana dashboards
- System Overview: CPU, memory, disk, network
- API Performance: Request rate, latency, error rate
- Database Metrics: Connection pool, query performance, cache hit rate
- User Metrics: Active users, new registrations, engagement
- Business Metrics: Recipes created, ratings submitted, searches performed
- Agent Performance: Recommendation latency, accuracy metrics
```

### 7.6 Testing Requirements

#### 7.6.1 Unit Testing
- **Coverage target**: > 80% code coverage
- **Framework**: pytest for backend, Jest for frontend
- **Mock external dependencies**: Database, Redis, external APIs
- **Run on**: Every commit, pre-merge

#### 7.6.2 Integration Testing
- **API endpoint testing**: All endpoints with various scenarios
- **Database integration**: Test with real PostgreSQL instance
- **Authentication flow**: End-to-end auth testing
- **Search integration**: Elasticsearch integration tests
- **Run on**: Pre-merge, nightly builds

#### 7.6.3 End-to-End Testing
- **Framework**: Playwright for browser automation
- **Critical user flows**:
  - User registration and login
  - Create and publish recipe
  - Search and filter recipes
  - Rate and review recipe
  - Save favorites and create collections
- **Run on**: Pre-release, weekly

#### 7.6.4 Performance Testing
- **Load testing**: JMeter or k6
- **Scenarios**:
  - 1000 concurrent users browsing
  - 500 concurrent searches
  - 100 concurrent recipe creations
- **Run on**: Pre-release, quarterly

#### 7.6.5 Security Testing
- **OWASP Top 10**: Automated scanning with OWASP ZAP
- **Dependency scanning**: Snyk or Dependabot
- **Penetration testing**: Annual third-party audit
- **Run on**: Pre-release, continuous monitoring

### 7.7 Deployment Requirements

#### 7.7.1 CI/CD Pipeline
```yaml
# GitLab CI / GitHub Actions pipeline
stages:
  - lint
  - test
  - build
  - deploy

lint:
  script:
    - flake8 backend/
    - eslint frontend/src/
    - prettier --check frontend/src/

test:
  script:
    - pytest backend/ --cov=app --cov-report=xml
    - npm run test:ci
  coverage: '/TOTAL.*\s+(\d+%)$/'

build:
  script:
    - docker build -t recipehub-api:$CI_COMMIT_SHA backend/
    - docker build -t recipehub-frontend:$CI_COMMIT_SHA frontend/

deploy-staging:
  stage: deploy
  script:
    - kubectl set image deployment/api api=recipehub-api:$CI_COMMIT_SHA
    - kubectl rollout status deployment/api
  environment:
    name: staging
  only:
    - develop

deploy-production:
  stage: deploy
  script:
    - kubectl set image deployment/api api=recipehub-api:$CI_COMMIT_SHA
    - kubectl rollout status deployment/api
  environment:
    name: production
  only:
    - main
  when: manual
```

#### 7.7.2 Deployment Strategy
- **Blue-green deployment** for zero-downtime releases
- **Canary releases**: 10% → 50% → 100% over 2 hours
- **Automatic rollback** on error rate > 3%
- **Database migrations**: Run before deployment, backward compatible

#### 7.7.3 Environment Configuration
```yaml
# Kubernetes deployment
environments:
  development:
    replicas: 1
    resources:
      cpu: "500m"
      memory: "1Gi"
    database: "dev-db"
    
  staging:
    replicas: 2
    resources:
      cpu: "1000m"
      memory: "2Gi"
    database: "staging-db"
    
  production:
    replicas: 4
    resources:
      cpu: "2000m"
      memory: "4Gi"
    database: "prod-db"
    autoscaling:
      min_replicas: 2
      max_replicas: 10
      target_cpu: 70
```

---

## 8. Operational Considerations

### 8.1 Maintenance Windows
- **Scheduled maintenance**: Every quarter, 4-hour window
- **Timing**: Sunday 2 AM - 6 AM (lowest traffic)
- **Notification**: 2 weeks advance notice to users
- **Emergency maintenance**: As needed with 24-hour notice when possible

### 8.2 Data Retention Policy
| Data Type | Retention Period | Archival |
|-----------|-----------------|----------|
| User accounts | Active + 2 years after deletion | Cold storage after 1 year inactive |
| Recipes | Active + 1 year after deletion | Archive deleted recipes |
| Ratings | Permanent (anonymized after user deletion) | Archive after 2 years |
| Application logs | 30 days | Archive to S3 for 1 year |
| Access logs | 90 days | Archive to S3 for 1 year |
| Audit logs | 365 days | Archive to S3 for 7 years |
| Media files | Active + 30 days after recipe deletion | Move to cold storage |

### 8.3 Cost Optimization
- **Database**: Use read replicas for read-heavy operations
- **Storage**: Lifecycle policies to move old media to cold storage
- **CDN**: Cache static assets with long TTL
- **Compute**: Auto-scaling to match demand
- **LLM costs**: Cache common agent queries, batch processing

### 8.4 Compliance Requirements
- **GDPR**: Right to be forgotten, data export, consent management
- **CCPA**: California privacy rights compliance
- **Cookie policy**: Explicit consent for non-essential cookies
- **Terms of Service**: User agreement for content sharing
- **Privacy Policy**: Transparent data usage disclosure

### 8.5 Documentation Requirements
- **API documentation**: OpenAPI/Swagger with examples
- **Architecture documentation**: System design, component diagrams
- **Runbooks**: Operational procedures for common issues
- **Development guides**: Setup instructions, contribution guidelines
- **User documentation**: Help center, FAQ, tutorials

---

## 9. Success Criteria

### 9.1 Technical Success Metrics
- ✅ All API endpoints operational with < 1% error rate
- ✅ Average response time < 500ms for 95th percentile
- ✅ 99.9% uptime over 30-day period
- ✅ Zero critical security vulnerabilities
- ✅ Unit test coverage > 80%
- ✅ All performance targets met under load testing

### 9.2 Business Success Metrics
- ✅ 10,000+ registered users within 6 months
- ✅ 5,000+ recipes published within 6 months
- ✅ 20,000+ ratings submitted within 6 months
- ✅ Average user session > 5 minutes
- ✅ 30% user return rate within 7 days
- ✅ < 3% bounce rate on recipe pages

### 9.3 User Experience Metrics
- ✅ Page load time (LCP) < 2.5s for 75th percentile
- ✅ Search result relevance > 80% user satisfaction
- ✅ Agent recommendation acceptance rate > 40%
- ✅ Recipe creation completion rate > 70%
- ✅ Mobile responsiveness score > 90 (Lighthouse)

---

## 10. Future Enhancements

### Phase 2 Features (6-12 months)
- Mobile native apps (iOS, Android)
- Video recipe tutorials with step-by-step playback
- Live cooking sessions and streaming
- Social feed with recipe activity from followed users
- Advanced meal planning with grocery delivery integration
- Recipe scaling calculator (adjust servings)
- Cooking timer integration
- Voice assistant integration (Alexa, Google Home)

### Phase 3 Features (12-24 months)
- Community features (forums, cooking challenges)
- Verified chef/influencer accounts
- Premium subscription tier with exclusive content
- Recipe marketplace for selling premium recipes
- Cooking class integration
- Augmented reality recipe viewing
- Smart kitchen appliance integration
- Nutritionist consultation service

### Technical Improvements
- GraphQL API alongside REST
- Real-time notifications with WebSockets
- Progressive Web App (PWA) capabilities
- Offline mode for saved recipes
- Advanced analytics and personalization
- Multi-language support (i18n)
- Accessibility improvements (WCAG 2.1 AA compliance)

---

## Appendix

### A. Technology Alternatives Considered

| Component | Selected | Alternatives Considered | Rationale |
|-----------|----------|------------------------|-----------|
| Backend Framework | FastAPI | Django, Flask, Express.js | Async support, performance, modern Python |
| Database | PostgreSQL | MySQL, MongoDB | JSONB support, reliability, ACID compliance |
| Search Engine | Elasticsearch | Algolia, Meilisearch | Full-text search, flexibility, self-hosted |
| Frontend Framework | React | Vue.js, Angular, Svelte | Ecosystem, community, hiring pool |
| State Management | Zustand + React Query | Redux, MobX, Recoil | Simplicity, performance, server state handling |
| Cache | Redis | Memcached, Hazelcast | Data structures, persistence, pub/sub |
| Agent Framework | LangChain | Custom, Haystack | Flexibility, tool ecosystem, documentation |

### B. Glossary

- **LCP (Largest Contentful Paint)**: Time until largest content element is rendered
- **FCP (First Contentful Paint)**: Time until first content is rendered
- **RTO (Recovery Time Objective)**: Maximum acceptable downtime
- **RPO (Recovery Point Objective)**: Maximum acceptable data loss
- **SLA (Service Level Agreement)**: Committed uptime and performance levels
- **JSONB**: JSON Binary format in PostgreSQL for efficient JSON storage
- **JWT (JSON Web Token)**: Standard for securely transmitting information
- **CORS (Cross-Origin Resource Sharing)**: Security feature for cross-domain requests
- **CSP (Content Security Policy)**: Security header to prevent XSS attacks

### C. References

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [LangChain Documentation](https://python.langchain.com/)
- [Elasticsearch Documentation](https://www.elastic.co/guide/)
- [Auth0 Documentation](https://auth0.com/docs)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Web.dev Performance](https://web.dev/performance/)

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-18  
**Status**: Final  
**Approved By**: Product & Engineering Teams
