# Recipe Sharing Platform - Service Contract

## 1. Service Overview

### Service Name
**RecipeHub** - A Modern Recipe Sharing Platform

### Service Description
RecipeHub is a community-driven recipe sharing platform that enables users to discover, share, and rate recipes. The platform provides powerful search capabilities, user ratings, and a clean, intuitive interface for managing personal recipe collections.

### Business Objectives
- Create a centralized platform for recipe enthusiasts to share and discover recipes
- Build an engaged community through ratings and reviews
- Provide fast, accurate recipe search with filtering capabilities
- Enable users to organize and save their favorite recipes
- Ensure simple, maintainable architecture for easy scaling

### Target Audience
- Home cooks looking for new recipe ideas
- Food enthusiasts wanting to share their creations
- Users seeking recipes based on specific ingredients or dietary requirements
- People building their personal recipe collections

### Key Features
- User registration and authentication
- Recipe creation with photos and detailed instructions
- Advanced search with filters (ingredients, cuisine, difficulty, time)
- 5-star rating system with reviews
- User profiles with recipe collections
- Favorite/bookmark recipes
- Responsive web interface

---

## 2. System Architecture

### Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
    end
    
    subgraph "Frontend Layer"
        REACT[React SPA]
    end
    
    subgraph "Backend Layer"
        API[FastAPI Server]
        AUTH[JWT Authentication]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL Database)]
        STORAGE[File Storage - S3/Local]
    end
    
    subgraph "Search Layer"
        SEARCH[Full-Text Search - PostgreSQL]
    end
    
    WEB --> REACT
    REACT --> API
    API --> AUTH
    API --> DB
    API --> STORAGE
    API --> SEARCH
    SEARCH --> DB
```

### Component Breakdown

#### Frontend
- **Technology**: React 18+ with TypeScript
- **Purpose**: Single-page application providing user interface
- **Responsibilities**:
  - User authentication flows
  - Recipe browsing and search interface
  - Recipe creation and editing forms
  - Rating and review submission
  - User profile management
  - Responsive design for mobile and desktop

#### Backend
- **Technology**: FastAPI (Python 3.11+)
- **Purpose**: RESTful API server handling business logic
- **Responsibilities**:
  - User authentication and authorization (JWT)
  - Recipe CRUD operations
  - Search and filtering logic
  - Rating and review management
  - Image upload and storage
  - Data validation and error handling

#### Database
- **Technology**: PostgreSQL 15+
- **Purpose**: Primary data store
- **Responsibilities**:
  - Persistent storage of all entities
  - Full-text search indexing
  - Data integrity and constraints
  - Transaction management

#### File Storage
- **Technology**: AWS S3 or local filesystem (configurable)
- **Purpose**: Store recipe images
- **Responsibilities**:
  - Image upload handling
  - Image serving with signed URLs
  - Storage management

### Technology Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Frontend Framework | React | 18.2+ | UI library |
| Frontend Language | TypeScript | 5.0+ | Type-safe JavaScript |
| State Management | React Context + Hooks | - | Application state |
| HTTP Client | Axios | 1.6+ | API communication |
| Routing | React Router | 6.0+ | Client-side routing |
| UI Components | Material-UI (MUI) | 5.14+ | Component library |
| Form Handling | React Hook Form | 7.0+ | Form validation |
| Backend Framework | FastAPI | 0.104+ | API server |
| Backend Language | Python | 3.11+ | Server-side language |
| Database | PostgreSQL | 15+ | Primary database |
| ORM | SQLAlchemy | 2.0+ | Database ORM |
| Authentication | JWT + bcrypt | - | User auth |
| File Upload | python-multipart | 0.0.6+ | File handling |
| Image Processing | Pillow | 10.0+ | Image manipulation |
| CORS | fastapi-cors | - | Cross-origin requests |
| Environment | Docker | 24+ | Containerization |

### Infrastructure Requirements

- **Development**: Docker Compose for local development
- **Staging/Production**: 
  - Application server: 2 CPU, 4GB RAM minimum
  - Database server: 2 CPU, 4GB RAM, 50GB storage minimum
  - File storage: S3-compatible object storage or local volume
  - SSL/TLS certificates for HTTPS
  - Domain with DNS configuration

---

## 3. Frontend Specifications

### Pages and Routes

| Route | Component | Purpose | Auth Required |
|-------|-----------|---------|---------------|
| `/` | HomePage | Landing page with featured recipes | No |
| `/login` | LoginPage | User login | No |
| `/register` | RegisterPage | User registration | No |
| `/recipes` | RecipesPage | Browse all recipes with search | No |
| `/recipes/:id` | RecipeDetailPage | View single recipe | No |
| `/recipes/new` | CreateRecipePage | Create new recipe | Yes |
| `/recipes/:id/edit` | EditRecipePage | Edit existing recipe | Yes (owner) |
| `/profile` | ProfilePage | User profile and recipes | Yes |
| `/favorites` | FavoritesPage | User's favorite recipes | Yes |

### Component Hierarchy

```
App
├── Layout
│   ├── Header
│   │   ├── Logo
│   │   ├── SearchBar
│   │   └── UserMenu
│   └── Footer
├── Pages
│   ├── HomePage
│   │   ├── HeroSection
│   │   ├── FeaturedRecipes
│   │   └── PopularCategories
│   ├── RecipesPage
│   │   ├── SearchFilters
│   │   │   ├── CuisineFilter
│   │   │   ├── DifficultyFilter
│   │   │   └── TimeFilter
│   │   └── RecipeGrid
│   │       └── RecipeCard (multiple)
│   ├── RecipeDetailPage
│   │   ├── RecipeHeader
│   │   ├── RecipeImage
│   │   ├── IngredientsList
│   │   ├── InstructionsSection
│   │   ├── RatingsSection
│   │   │   ├── AverageRating
│   │   │   ├── RatingForm
│   │   │   └── ReviewsList
│   │   └── RelatedRecipes
│   ├── CreateRecipePage
│   │   └── RecipeForm
│   │       ├── BasicInfoSection
│   │       ├── ImageUpload
│   │       ├── IngredientsEditor
│   │       └── InstructionsEditor
│   └── ProfilePage
│       ├── UserInfo
│       ├── UserRecipes
│       └── UserStats
└── Common
    ├── Button
    ├── Input
    ├── Card
    ├── Modal
    └── LoadingSpinner
```

### State Management

**Authentication State**
- Current user information
- JWT token storage (localStorage)
- Login/logout actions

**Recipe State**
- Current recipe list
- Search filters
- Selected recipe details
- User's recipes

**UI State**
- Loading states
- Error messages
- Modal visibility
- Toast notifications

### API Integration Points

All API calls go through a centralized API service:

```typescript
// services/api.ts
const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8000/api/v1';

// Authentication
- POST /auth/register
- POST /auth/login
- GET /auth/me

// Recipes
- GET /recipes
- GET /recipes/:id
- POST /recipes
- PUT /recipes/:id
- DELETE /recipes/:id

// Ratings
- POST /recipes/:id/ratings
- GET /recipes/:id/ratings

// Favorites
- POST /recipes/:id/favorite
- DELETE /recipes/:id/favorite
- GET /users/me/favorites
```

### UI/UX Requirements

- **Responsive Design**: Mobile-first approach, breakpoints at 768px and 1024px
- **Accessibility**: WCAG 2.1 Level AA compliance
- **Loading States**: Skeleton screens for content loading
- **Error Handling**: User-friendly error messages with retry options
- **Image Optimization**: Lazy loading for recipe images
- **Search UX**: Real-time search suggestions, debounced input (300ms)
- **Forms**: Inline validation with clear error messages

---

## 4. Backend Specifications

### API Endpoints

#### Authentication Endpoints

**POST /api/v1/auth/register**
- Description: Register a new user
- Request Body:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "username": "johndoe",
  "full_name": "John Doe"
}
```
- Response (201):
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "username": "johndoe",
  "full_name": "John Doe",
  "created_at": "2025-10-18T10:00:00Z"
}
```
- Errors: 400 (validation), 409 (email/username exists)

**POST /api/v1/auth/login**
- Description: Authenticate user and receive JWT token
- Request Body:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```
- Response (200):
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "username": "johndoe",
    "full_name": "John Doe"
  }
}
```
- Errors: 401 (invalid credentials)

**GET /api/v1/auth/me**
- Description: Get current authenticated user
- Headers: `Authorization: Bearer {token}`
- Response (200):
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "username": "johndoe",
  "full_name": "John Doe",
  "created_at": "2025-10-18T10:00:00Z"
}
```
- Errors: 401 (unauthorized)

#### Recipe Endpoints

**GET /api/v1/recipes**
- Description: List recipes with search and filters
- Query Parameters:
  - `q` (string): Search query
  - `cuisine` (string): Filter by cuisine type
  - `difficulty` (string): easy, medium, hard
  - `max_time` (integer): Maximum cooking time in minutes
  - `page` (integer): Page number (default: 1)
  - `limit` (integer): Items per page (default: 20, max: 100)
- Response (200):
```json
{
  "total": 150,
  "page": 1,
  "limit": 20,
  "recipes": [
    {
      "id": "uuid",
      "title": "Spaghetti Carbonara",
      "description": "Classic Italian pasta dish",
      "cuisine": "Italian",
      "difficulty": "medium",
      "prep_time": 10,
      "cook_time": 20,
      "servings": 4,
      "image_url": "https://example.com/images/recipe.jpg",
      "author": {
        "id": "uuid",
        "username": "johndoe",
        "full_name": "John Doe"
      },
      "average_rating": 4.5,
      "ratings_count": 23,
      "created_at": "2025-10-18T10:00:00Z"
    }
  ]
}
```

**GET /api/v1/recipes/:id**
- Description: Get detailed recipe information
- Response (200):
```json
{
  "id": "uuid",
  "title": "Spaghetti Carbonara",
  "description": "Classic Italian pasta dish with eggs, cheese, and pancetta",
  "cuisine": "Italian",
  "difficulty": "medium",
  "prep_time": 10,
  "cook_time": 20,
  "servings": 4,
  "image_url": "https://example.com/images/recipe.jpg",
  "ingredients": [
    {
      "name": "Spaghetti",
      "amount": "400",
      "unit": "g"
    },
    {
      "name": "Eggs",
      "amount": "4",
      "unit": "whole"
    }
  ],
  "instructions": [
    {
      "step": 1,
      "description": "Boil water and cook spaghetti according to package directions"
    },
    {
      "step": 2,
      "description": "While pasta cooks, whisk eggs with grated cheese"
    }
  ],
  "author": {
    "id": "uuid",
    "username": "johndoe",
    "full_name": "John Doe"
  },
  "average_rating": 4.5,
  "ratings_count": 23,
  "is_favorited": false,
  "created_at": "2025-10-18T10:00:00Z",
  "updated_at": "2025-10-18T10:00:00Z"
}
```
- Errors: 404 (not found)

**POST /api/v1/recipes**
- Description: Create a new recipe
- Headers: `Authorization: Bearer {token}`
- Request Body (multipart/form-data):
```json
{
  "title": "Spaghetti Carbonara",
  "description": "Classic Italian pasta dish",
  "cuisine": "Italian",
  "difficulty": "medium",
  "prep_time": 10,
  "cook_time": 20,
  "servings": 4,
  "ingredients": [
    {
      "name": "Spaghetti",
      "amount": "400",
      "unit": "g"
    }
  ],
  "instructions": [
    {
      "step": 1,
      "description": "Boil water and cook spaghetti"
    }
  ],
  "image": "<file upload>"
}
```
- Response (201): Same as GET /recipes/:id
- Errors: 400 (validation), 401 (unauthorized)

**PUT /api/v1/recipes/:id**
- Description: Update an existing recipe
- Headers: `Authorization: Bearer {token}`
- Request Body: Same as POST /recipes
- Response (200): Updated recipe object
- Errors: 400 (validation), 401 (unauthorized), 403 (not owner), 404 (not found)

**DELETE /api/v1/recipes/:id**
- Description: Delete a recipe
- Headers: `Authorization: Bearer {token}`
- Response (204): No content
- Errors: 401 (unauthorized), 403 (not owner), 404 (not found)

#### Rating Endpoints

**POST /api/v1/recipes/:id/ratings**
- Description: Add or update a rating for a recipe
- Headers: `Authorization: Bearer {token}`
- Request Body:
```json
{
  "rating": 5,
  "comment": "Absolutely delicious! Easy to follow instructions."
}
```
- Response (201):
```json
{
  "id": "uuid",
  "recipe_id": "uuid",
  "user": {
    "id": "uuid",
    "username": "johndoe",
    "full_name": "John Doe"
  },
  "rating": 5,
  "comment": "Absolutely delicious!",
  "created_at": "2025-10-18T10:00:00Z"
}
```
- Errors: 400 (validation), 401 (unauthorized), 404 (recipe not found)

**GET /api/v1/recipes/:id/ratings**
- Description: Get all ratings for a recipe
- Query Parameters:
  - `page` (integer): Page number (default: 1)
  - `limit` (integer): Items per page (default: 10)
- Response (200):
```json
{
  "total": 23,
  "page": 1,
  "limit": 10,
  "ratings": [
    {
      "id": "uuid",
      "user": {
        "id": "uuid",
        "username": "johndoe",
        "full_name": "John Doe"
      },
      "rating": 5,
      "comment": "Absolutely delicious!",
      "created_at": "2025-10-18T10:00:00Z"
    }
  ]
}
```

#### Favorite Endpoints

**POST /api/v1/recipes/:id/favorite**
- Description: Add recipe to favorites
- Headers: `Authorization: Bearer {token}`
- Response (201):
```json
{
  "message": "Recipe added to favorites"
}
```
- Errors: 401 (unauthorized), 404 (recipe not found), 409 (already favorited)

**DELETE /api/v1/recipes/:id/favorite**
- Description: Remove recipe from favorites
- Headers: `Authorization: Bearer {token}`
- Response (204): No content
- Errors: 401 (unauthorized), 404 (not found)

**GET /api/v1/users/me/favorites**
- Description: Get user's favorite recipes
- Headers: `Authorization: Bearer {token}`
- Query Parameters: Same as GET /recipes
- Response (200): Same structure as GET /recipes

### Business Logic Requirements

1. **Authentication**
   - Passwords must be hashed using bcrypt (cost factor: 12)
   - JWT tokens expire after 7 days
   - Email validation must check format and domain
   - Username must be unique and 3-30 characters

2. **Recipe Management**
   - Title required, 3-200 characters
   - Description optional, max 2000 characters
   - Prep and cook time must be positive integers
   - Servings must be between 1-50
   - At least one ingredient required
   - At least one instruction step required
   - Images must be JPEG or PNG, max 5MB
   - Images resized to max 1200px width, maintaining aspect ratio

3. **Search**
   - Full-text search on title, description, and ingredients
   - Case-insensitive search
   - Results ranked by relevance (PostgreSQL full-text search)
   - Filters can be combined (AND logic)

4. **Ratings**
   - Rating must be 1-5 stars (integers)
   - One rating per user per recipe (update if exists)
   - Comment optional, max 1000 characters
   - Average rating recalculated on each new rating
   - Users cannot rate their own recipes

5. **Favorites**
   - Users can favorite unlimited recipes
   - Duplicate favorites prevented
   - Favorites count shown on recipes

### Database Schema Design

See Data Models section below.

### Authentication and Authorization

- **Strategy**: JWT (JSON Web Tokens)
- **Token Storage**: Client stores in localStorage
- **Token Transmission**: Authorization header: `Bearer {token}`
- **Token Expiration**: 7 days
- **Password Requirements**: 
  - Minimum 8 characters
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one number
- **Authorization Rules**:
  - Public: View recipes, search, view ratings
  - Authenticated: Create recipes, rate recipes, favorite recipes
  - Owner only: Edit/delete own recipes

---

## 5. Data Models

### User Entity

```python
class User:
    id: UUID (Primary Key)
    email: String(255) (Unique, Not Null, Indexed)
    username: String(50) (Unique, Not Null, Indexed)
    full_name: String(100) (Not Null)
    password_hash: String(255) (Not Null)
    created_at: DateTime (Not Null, Default: now)
    updated_at: DateTime (Not Null, Default: now, Auto-update)
    
    # Relationships
    recipes: List[Recipe] (One-to-Many)
    ratings: List[Rating] (One-to-Many)
    favorites: List[Recipe] (Many-to-Many through UserFavorite)
```

**Validation Rules**:
- Email: Valid email format, max 255 characters
- Username: Alphanumeric + underscore, 3-50 characters
- Full name: 1-100 characters
- Password: Min 8 characters, validated on input before hashing

**Indexes**:
- Primary key on `id`
- Unique index on `email`
- Unique index on `username`

### Recipe Entity

```python
class Recipe:
    id: UUID (Primary Key)
    author_id: UUID (Foreign Key -> User.id, Not Null, Indexed)
    title: String(200) (Not Null)
    description: Text (Nullable)
    cuisine: String(50) (Nullable, Indexed)
    difficulty: Enum('easy', 'medium', 'hard') (Not Null, Indexed)
    prep_time: Integer (Not Null) # minutes
    cook_time: Integer (Not Null) # minutes
    servings: Integer (Not Null)
    image_url: String(500) (Nullable)
    average_rating: Decimal(3,2) (Default: 0.0)
    ratings_count: Integer (Default: 0)
    search_vector: TSVector (Generated, Indexed) # Full-text search
    created_at: DateTime (Not Null, Default: now)
    updated_at: DateTime (Not Null, Default: now, Auto-update)
    
    # Relationships
    author: User (Many-to-One)
    ingredients: List[Ingredient] (One-to-Many)
    instructions: List[Instruction] (One-to-Many)
    ratings: List[Rating] (One-to-Many)
    favorited_by: List[User] (Many-to-Many through UserFavorite)
```

**Validation Rules**:
- Title: 3-200 characters, required
- Description: Max 2000 characters
- Cuisine: Max 50 characters
- Difficulty: Must be 'easy', 'medium', or 'hard'
- Prep/cook time: Positive integers, max 1440 (24 hours)
- Servings: 1-50
- Image URL: Valid URL format if provided

**Indexes**:
- Primary key on `id`
- Foreign key index on `author_id`
- Index on `cuisine`
- Index on `difficulty`
- Index on `created_at` (for sorting)
- GIN index on `search_vector` (full-text search)

**Computed Fields**:
- `search_vector`: Generated from title + description + ingredients
- `average_rating`: Updated via trigger on rating insert/update/delete
- `ratings_count`: Updated via trigger on rating insert/update/delete

### Ingredient Entity

```python
class Ingredient:
    id: UUID (Primary Key)
    recipe_id: UUID (Foreign Key -> Recipe.id, Not Null, Indexed)
    name: String(100) (Not Null)
    amount: String(50) (Not Null)
    unit: String(50) (Not Null)
    order: Integer (Not Null)
    
    # Relationships
    recipe: Recipe (Many-to-One)
```

**Validation Rules**:
- Name: 1-100 characters, required
- Amount: 1-50 characters, required
- Unit: 1-50 characters, required
- Order: Positive integer

**Indexes**:
- Primary key on `id`
- Foreign key index on `recipe_id`
- Composite index on `(recipe_id, order)`

### Instruction Entity

```python
class Instruction:
    id: UUID (Primary Key)
    recipe_id: UUID (Foreign Key -> Recipe.id, Not Null, Indexed)
    step: Integer (Not Null)
    description: Text (Not Null)
    
    # Relationships
    recipe: Recipe (Many-to-One)
```

**Validation Rules**:
- Step: Positive integer, required
- Description: 1-2000 characters, required

**Indexes**:
- Primary key on `id`
- Foreign key index on `recipe_id`
- Composite index on `(recipe_id, step)` (Unique)

### Rating Entity

```python
class Rating:
    id: UUID (Primary Key)
    recipe_id: UUID (Foreign Key -> Recipe.id, Not Null, Indexed)
    user_id: UUID (Foreign Key -> User.id, Not Null, Indexed)
    rating: Integer (Not Null, Check: 1-5)
    comment: Text (Nullable)
    created_at: DateTime (Not Null, Default: now)
    updated_at: DateTime (Not Null, Default: now, Auto-update)
    
    # Relationships
    recipe: Recipe (Many-to-One)
    user: User (Many-to-One)
```

**Validation Rules**:
- Rating: Integer 1-5, required
- Comment: Max 1000 characters, optional

**Indexes**:
- Primary key on `id`
- Foreign key index on `recipe_id`
- Foreign key index on `user_id`
- Unique composite index on `(recipe_id, user_id)` (one rating per user per recipe)

**Database Constraints**:
- CHECK constraint: `rating >= 1 AND rating <= 5`
- User cannot rate their own recipe (enforced in application logic)

### UserFavorite Entity (Join Table)

```python
class UserFavorite:
    id: UUID (Primary Key)
    user_id: UUID (Foreign Key -> User.id, Not Null, Indexed)
    recipe_id: UUID (Foreign Key -> Recipe.id, Not Null, Indexed)
    created_at: DateTime (Not Null, Default: now)
    
    # Relationships
    user: User (Many-to-One)
    recipe: Recipe (Many-to-One)
```

**Indexes**:
- Primary key on `id`
- Unique composite index on `(user_id, recipe_id)`
- Foreign key index on `recipe_id` (for reverse lookups)

### Entity Relationship Diagram

```mermaid
erDiagram
    User ||--o{ Recipe : "creates"
    User ||--o{ Rating : "writes"
    User ||--o{ UserFavorite : "favorites"
    Recipe ||--o{ Ingredient : "contains"
    Recipe ||--o{ Instruction : "contains"
    Recipe ||--o{ Rating : "receives"
    Recipe ||--o{ UserFavorite : "favorited_by"
    
    User {
        uuid id PK
        string email UK
        string username UK
        string full_name
        string password_hash
        datetime created_at
        datetime updated_at
    }
    
    Recipe {
        uuid id PK
        uuid author_id FK
        string title
        text description
        string cuisine
        enum difficulty
        int prep_time
        int cook_time
        int servings
        string image_url
        decimal average_rating
        int ratings_count
        tsvector search_vector
        datetime created_at
        datetime updated_at
    }
    
    Ingredient {
        uuid id PK
        uuid recipe_id FK
        string name
        string amount
        string unit
        int order
    }
    
    Instruction {
        uuid id PK
        uuid recipe_id FK
        int step
        text description
    }
    
    Rating {
        uuid id PK
        uuid recipe_id FK
        uuid user_id FK
        int rating
        text comment
        datetime created_at
        datetime updated_at
    }
    
    UserFavorite {
        uuid id PK
        uuid user_id FK
        uuid recipe_id FK
        datetime created_at
    }
```

---

## 6. API Specifications Summary

### Base URL
- Development: `http://localhost:8000/api/v1`
- Production: `https://api.recipehub.com/api/v1`

### Authentication
All authenticated endpoints require:
```
Authorization: Bearer {jwt_token}
```

### Content Types
- Request: `application/json` (except file uploads: `multipart/form-data`)
- Response: `application/json`

### Standard Response Format

**Success Response**:
```json
{
  "data": { ... },
  "message": "Optional success message"
}
```

**Error Response**:
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": ["Validation error message"]
    }
  }
}
```

### HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PUT |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Validation errors |
| 401 | Unauthorized | Missing/invalid auth token |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate resource |
| 422 | Unprocessable Entity | Semantic validation errors |
| 500 | Internal Server Error | Server error |

### Rate Limiting
- Anonymous users: 100 requests/hour
- Authenticated users: 1000 requests/hour
- Rate limit headers included in response:
  - `X-RateLimit-Limit`: Total requests allowed
  - `X-RateLimit-Remaining`: Requests remaining
  - `X-RateLimit-Reset`: Timestamp when limit resets

### Pagination
All list endpoints support pagination:
- Query parameters: `page` (default: 1), `limit` (default: 20, max: 100)
- Response includes pagination metadata:
```json
{
  "total": 150,
  "page": 1,
  "limit": 20,
  "pages": 8,
  "data": [ ... ]
}
```

### CORS Configuration
- Allowed origins: Configurable via environment variable
- Allowed methods: GET, POST, PUT, DELETE, OPTIONS
- Allowed headers: Authorization, Content-Type
- Credentials: Allowed

---

## 7. Non-Functional Requirements

### Performance Requirements

| Metric | Target | Measurement |
|--------|--------|-------------|
| API Response Time | < 200ms (p95) | 95th percentile response time |
| Page Load Time | < 2s | Full page interactive time |
| Database Query Time | < 50ms (p95) | Individual query execution |
| Search Response | < 300ms | Full-text search queries |
| Image Upload | < 5s | Upload and process 5MB image |
| Concurrent Users | 1000+ | Simultaneous active users |

**Optimization Strategies**:
- Database query optimization with proper indexes
- Image compression and optimization on upload
- Lazy loading for recipe images
- Pagination for large result sets
- Database connection pooling (min: 5, max: 20)

### Security Requirements

1. **Authentication & Authorization**
   - JWT tokens with 7-day expiration
   - Secure password hashing (bcrypt, cost: 12)
   - HTTPS required for all production endpoints
   - HTTP-only cookies option for token storage
   - Token refresh mechanism

2. **Data Protection**
   - Input validation on all endpoints
   - SQL injection prevention (parameterized queries)
   - XSS prevention (input sanitization, CSP headers)
   - CSRF protection for state-changing operations
   - Rate limiting to prevent abuse

3. **File Upload Security**
   - File type validation (JPEG, PNG only)
   - File size limits (5MB max)
   - Virus scanning on upload (optional)
   - Unique filename generation (UUID-based)
   - Separate storage domain for user content

4. **API Security**
   - CORS configuration with whitelist
   - Request size limits (10MB max)
   - Authentication required for sensitive operations
   - User can only modify their own resources
   - API versioning for backwards compatibility

5. **Infrastructure Security**
   - Environment variables for secrets
   - No credentials in code or logs
   - Regular security updates
   - Database backups (daily)
   - SSL/TLS certificates

### Scalability Considerations

**Horizontal Scaling**:
- Stateless API design (JWT tokens)
- Load balancer ready
- Database connection pooling
- Shared file storage (S3 or equivalent)

**Vertical Scaling**:
- Efficient database queries with indexes
- Optimized image storage
- Memory-efficient data structures

**Future Scaling Options**:
- Redis caching for frequently accessed recipes
- CDN for static assets and images
- Database read replicas for read-heavy operations
- Elasticsearch for advanced search (if PostgreSQL full-text becomes bottleneck)

### Availability Requirements

- **Uptime Target**: 99.5% (3.6 hours downtime/month acceptable)
- **Maintenance Windows**: Scheduled during low-traffic hours
- **Backup Strategy**: 
  - Daily automated database backups
  - 30-day backup retention
  - Point-in-time recovery capability
- **Disaster Recovery**: 
  - Recovery Time Objective (RTO): 4 hours
  - Recovery Point Objective (RPO): 24 hours

### Monitoring and Logging

**Application Monitoring**:
- Request/response logging with correlation IDs
- Error tracking and alerting
- Performance metrics (response times, throughput)
- User activity tracking (anonymized)

**Infrastructure Monitoring**:
- Server CPU, memory, disk usage
- Database performance metrics
- API endpoint health checks
- SSL certificate expiration alerts

**Logging Requirements**:
- Structured logging (JSON format)
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Sensitive data exclusion (passwords, tokens)
- Log retention: 90 days
- Centralized log aggregation

**Key Metrics to Track**:
- Total recipes created
- Active users (daily/monthly)
- Search queries performed
- Average ratings per recipe
- API error rates
- Response time percentiles (p50, p95, p99)

### Testing Requirements

1. **Unit Tests**
   - Backend: 80%+ code coverage
   - Test all business logic functions
   - Test data validation
   - Test error handling

2. **Integration Tests**
   - API endpoint testing
   - Database operations
   - Authentication flows
   - File upload functionality

3. **End-to-End Tests**
   - Critical user journeys:
     - User registration and login
     - Recipe creation and viewing
     - Search and filtering
     - Rating submission
     - Favorite management
   - Cross-browser testing (Chrome, Firefox, Safari)
   - Mobile responsive testing

4. **Performance Tests**
   - Load testing with expected concurrent users
   - Stress testing to find breaking points
   - Database query performance testing

5. **Security Tests**
   - Authentication/authorization testing
   - Input validation testing
   - SQL injection testing
   - XSS prevention testing

### Deployment Requirements

**Development Environment**:
- Docker Compose setup
- Hot reload for development
- Mock data seeding
- Local PostgreSQL instance

**Staging Environment**:
- Production-like configuration
- Separate database
- SSL enabled
- Same infrastructure as production

**Production Environment**:
- Container orchestration (Docker)
- Environment-based configuration
- Automated deployments
- Blue-green deployment strategy
- Rollback capability

**CI/CD Pipeline**:
- Automated testing on commits
- Code quality checks (linting)
- Build Docker images
- Deploy to staging automatically
- Manual approval for production deployment

---

## 8. Technical Constraints and Assumptions

### Constraints

1. **Technical**
   - Must use PostgreSQL for data storage
   - Must support modern browsers (last 2 versions)
   - API must be RESTful
   - Images stored as files, not in database

2. **Business**
   - Single currency/region initially
   - English language only initially
   - No payment processing required
   - No real-time collaboration features

3. **Resource**
   - Small development team (2-3 developers)
   - 3-month initial development timeline
   - Budget for basic cloud infrastructure
   - No dedicated DevOps initially

### Assumptions

1. Users have stable internet connection for image uploads
2. Recipe content is user-generated (no professional recipes initially)
3. No monetization features in MVP
4. Basic search is sufficient (no AI-powered recommendations)
5. Users trust community ratings (no moderation system in MVP)
6. Standard web hosting is sufficient (no edge computing needed)
7. Email verification not required for MVP
8. No social media integration in MVP

---

## 9. Success Criteria

### Technical Success Metrics

- All API endpoints respond within performance targets
- 95%+ uptime during business hours
- Zero critical security vulnerabilities
- All automated tests passing
- Code review completed for all features

### User Success Metrics

- Users can register and login successfully
- Users can create recipes with images
- Search returns relevant results in < 300ms
- Ratings are displayed accurately
- Mobile experience is fully functional

### Business Success Metrics

- Platform supports 100+ recipes
- 50+ registered users
- Average of 10+ ratings per recipe
- < 5% error rate on API calls
- Positive user feedback on usability

---

## 10. Out of Scope (Future Enhancements)

The following features are explicitly out of scope for the initial release:

1. **Social Features**
   - User following/followers
   - Recipe sharing to social media
   - Comments and discussions
   - User messaging

2. **Advanced Features**
   - Recipe video uploads
   - Meal planning and shopping lists
   - Nutrition calculation
   - Recipe scaling/conversion
   - Print-friendly formatting

3. **Personalization**
   - AI-powered recipe recommendations
   - Dietary preference filtering
   - Ingredient substitution suggestions
   - Personalized homepage

4. **Monetization**
   - Premium accounts
   - Ad integration
   - Recipe selling marketplace
   - Sponsored content

5. **Advanced Search**
   - Elasticsearch integration
   - Image-based search
   - Semantic search
   - Advanced filters (calories, macros)

6. **Moderation**
   - Content moderation system
   - Automated spam detection
   - Admin dashboard
   - User reporting

7. **Internationalization**
   - Multi-language support
   - Regional recipe variations
   - Unit conversion (metric/imperial)
   - Currency support

---

## 11. Development Roadmap

### Phase 1: Core Backend (Weeks 1-3)
- [ ] Database schema implementation
- [ ] User authentication (register, login)
- [ ] Recipe CRUD operations
- [ ] Image upload functionality
- [ ] Basic search implementation
- [ ] Unit tests for core logic

### Phase 2: API Completion (Weeks 4-5)
- [ ] Rating system implementation
- [ ] Favorites functionality
- [ ] Advanced search with filters
- [ ] API documentation
- [ ] Integration tests
- [ ] Error handling standardization

### Phase 3: Frontend Foundation (Weeks 6-8)
- [ ] Project setup and routing
- [ ] Authentication UI (login, register)
- [ ] Recipe listing and search UI
- [ ] Recipe detail page
- [ ] Responsive design implementation

### Phase 4: Frontend Features (Weeks 9-10)
- [ ] Recipe creation form
- [ ] Image upload UI
- [ ] Rating and review UI
- [ ] User profile page
- [ ] Favorites management

### Phase 5: Polish and Testing (Weeks 11-12)
- [ ] End-to-end testing
- [ ] Performance optimization
- [ ] Security audit
- [ ] Bug fixes
- [ ] User acceptance testing
- [ ] Documentation completion

### Phase 6: Deployment (Week 13)
- [ ] Production environment setup
- [ ] CI/CD pipeline
- [ ] Monitoring setup
- [ ] Production deployment
- [ ] Post-launch monitoring

---

## 12. Deployment Architecture

### Docker Compose Configuration

**Development Setup**:
```yaml
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: recipehub
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/recipehub
      JWT_SECRET: dev-secret-key
      UPLOAD_DIR: /app/uploads
    volumes:
      - ./backend:/app
      - uploads_data:/app/uploads
    depends_on:
      - postgres
  
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      REACT_APP_API_URL: http://localhost:8000/api/v1
    volumes:
      - ./frontend:/app
      - /app/node_modules
    depends_on:
      - backend

volumes:
  postgres_data:
  uploads_data:
```

### Environment Variables

**Backend (.env)**:
```bash
# Database
DATABASE_URL=postgresql://user:password@host:5432/recipehub

# Security
JWT_SECRET=your-secret-key-min-32-chars
JWT_ALGORITHM=HS256
JWT_EXPIRATION_DAYS=7

# File Upload
UPLOAD_DIR=/app/uploads
MAX_UPLOAD_SIZE=5242880  # 5MB in bytes
ALLOWED_EXTENSIONS=jpg,jpeg,png

# API
API_HOST=0.0.0.0
API_PORT=8000
API_PREFIX=/api/v1
CORS_ORIGINS=http://localhost:3000,https://recipehub.com

# Rate Limiting
RATE_LIMIT_ANONYMOUS=100
RATE_LIMIT_AUTHENTICATED=1000
```

**Frontend (.env)**:
```bash
REACT_APP_API_URL=http://localhost:8000/api/v1
REACT_APP_NAME=RecipeHub
REACT_APP_MAX_UPLOAD_SIZE=5242880
```

---

## Appendix A: Example API Calls

### Complete Recipe Creation Flow

```bash
# 1. Register a new user
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "chef@example.com",
    "password": "SecurePass123!",
    "username": "masterchef",
    "full_name": "Gordon Chef"
  }'

# 2. Login and get token
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "chef@example.com",
    "password": "SecurePass123!"
  }'

# Response: {"access_token": "eyJhbG...", "token_type": "bearer"}

# 3. Create a recipe
curl -X POST http://localhost:8000/api/v1/recipes \
  -H "Authorization: Bearer eyJhbG..." \
  -F 'title=Spaghetti Carbonara' \
  -F 'description=Classic Italian pasta' \
  -F 'cuisine=Italian' \
  -F 'difficulty=medium' \
  -F 'prep_time=10' \
  -F 'cook_time=20' \
  -F 'servings=4' \
  -F 'ingredients=[{"name":"Spaghetti","amount":"400","unit":"g"}]' \
  -F 'instructions=[{"step":1,"description":"Boil pasta"}]' \
  -F 'image=@carbonara.jpg'

# 4. Search for recipes
curl "http://localhost:8000/api/v1/recipes?q=pasta&cuisine=Italian"

# 5. Rate a recipe
curl -X POST http://localhost:8000/api/v1/recipes/{recipe_id}/ratings \
  -H "Authorization: Bearer eyJhbG..." \
  -H "Content-Type: application/json" \
  -d '{
    "rating": 5,
    "comment": "Delicious!"
  }'

# 6. Add to favorites
curl -X POST http://localhost:8000/api/v1/recipes/{recipe_id}/favorite \
  -H "Authorization: Bearer eyJhbG..."
```

---

## Document Version

- **Version**: 1.0.0
- **Date**: 2025-10-18
- **Author**: RecipeHub Team
- **Status**: Draft - Ready for Review

---

## Notes

This service contract provides a comprehensive blueprint for building the RecipeHub platform with a **simple, maintainable architecture**. The design prioritizes:

1. **Simplicity**: No complex caching layers, microservices, or over-engineered solutions
2. **Standard Technologies**: PostgreSQL for both data storage and search (no separate search engine)
3. **RESTful API**: Simple, well-understood API design patterns
4. **Monolithic Architecture**: Single backend service for easier development and deployment
5. **Straightforward Stack**: React frontend, FastAPI backend, PostgreSQL database

This approach allows for rapid development while maintaining the flexibility to scale and add complexity as needed in future iterations.
