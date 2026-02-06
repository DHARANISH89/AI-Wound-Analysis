# Design Document

## AI Wound Analysis System

### Project Overview
This document outlines the architectural design, system components, data models, and technical implementation details for the AI Wound Analysis System - a healthcare application that leverages artificial intelligence to assess wound healing progress.

---

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                            │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              React.js Frontend Application               │   │
│  │  - User Authentication (Firebase)                        │   │
│  │  - Patient Dashboard                                     │   │
│  │  - Wound Upload Interface                                │   │
│  │  - Results Display                                       │   │
│  │  - Patient Profile Management                            │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↕ HTTP/HTTPS
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           Express.js Backend Server (Node.js)            │   │
│  │  - RESTful API Endpoints                                 │   │
│  │  - Authentication Middleware                             │   │
│  │  - File Upload Handler (Multer)                          │   │
│  │  - Business Logic                                        │   │
│  │  - ML Model Integration                                  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                    ↕                           ↕
         ┌──────────────────┐        ┌──────────────────┐
         │   DATA LAYER     │        │    ML LAYER      │
         │                  │        │                  │
         │  MongoDB         │        │  Flask Server    │
         │  - User Data     │        │  - Aurum-H1      │
         │  - Analysis      │        │  - Image/Video   │
         │    Records       │        │    Processing    │
         │  - Media Refs    │        │  - Prediction    │
         └──────────────────┘        └──────────────────┘
```

### 1.2 Architecture Pattern
- **Pattern**: Three-tier architecture (Presentation, Application, Data)
- **Communication**: RESTful API with JSON payloads
- **Authentication**: Token-based authentication via Firebase
- **File Storage**: Local file system with database references

---

## 2. Component Design

### 2.1 Frontend Components (React.js)

#### 2.1.1 Component Hierarchy
```
App (Router)
├── LoginSignup
│   └── Firebase Authentication Integration
├── PatientDashboard
│   ├── User Profile Summary
│   ├── Latest Analysis Display
│   └── Navigation Menu
├── PatientDetails
│   └── Profile Form (Age, Weight, Height, Medical History)
├── WoundAnalysis
│   ├── File Upload Component
│   └── Upload Progress Indicator
└── Result
    ├── Analysis Summary
    ├── Severity Display
    ├── Recommendations
    └── Image/Video Preview
```

#### 2.1.2 Key Frontend Components

**LoginSignup Component**
- Purpose: User authentication interface
- Features:
  - Firebase email authentication
  - New user registration
  - Session management
- State Management: User authentication state
- Navigation: Redirects to dashboard on successful login

**PatientDashboard Component**
- Purpose: Central hub for user activities
- Features:
  - Display user profile summary
  - Show latest analysis results
  - Quick access buttons for new analysis and profile update
  - Total analysis count
- Data Flow: Fetches user data from backend API

**PatientDetails Component**
- Purpose: Patient profile management
- Features:
  - Form for entering/updating patient information
  - Validation for age, height, weight
  - Medical history and allergy tracking
- API Integration: PUT /api/patient-details

**WoundAnalysis Component**
- Purpose: File upload interface
- Features:
  - Drag-and-drop or click-to-upload
  - File type validation (images/videos)
  - Upload progress indicator
  - File preview before submission
- API Integration: POST /api/analyze

**Result Component**
- Purpose: Display analysis results
- Features:
  - Visual presentation of wound assessment
  - Severity indicator (color-coded)
  - Detailed recommendations
  - Confidence score display
  - Link to uploaded image/video
- Data Source: Analysis result from backend

### 2.2 Backend Components (Express.js)

#### 2.2.1 Server Structure
```
server/
├── server.js (Main application file)
├── models/
│   └── User.js (Mongoose schema)
├── db/
│   └── db.js (Database connection)
└── uploads/ (File storage directory)
```

#### 2.2.2 API Endpoints

**Authentication & User Management**

```javascript
GET /api
- Purpose: Health check endpoint
- Response: "Api is Live"

POST /api/login
- Purpose: User authentication and registration
- Request Body: { email, name }
- Response: User data with analysis history
- Logic:
  - Check if user exists in database
  - If exists: return user data
  - If new: create user record and return

GET /api/user/:email
- Purpose: Retrieve user profile and analysis history
- Parameters: email (URL parameter)
- Response: Complete user profile with latest analysis
```

**Patient Profile Management**

```javascript
PUT /api/patient-details
- Purpose: Update patient information
- Request Body: {
    email,
    age,
    height,
    weight,
    medicalHistory,
    injury,
    allergies
  }
- Response: Updated user profile
- Validation: Email required, other fields optional
```

**Wound Analysis**

```javascript
POST /api/analyze
- Purpose: Upload and analyze wound image/video
- Content-Type: multipart/form-data
- Request Body:
  - file: Image/video file (max 100MB)
  - email: User identifier
  - fileType: "image" or "video"
- Process Flow:
  1. Validate file upload
  2. Save file to uploads directory
  3. Send file to ML model (Flask server)
  4. Receive analysis results
  5. Store results in database
  6. Return analysis to client
- Response: {
    success: true,
    message: "Analysis completed successfully",
    data: {
      date,
      result,
      severity,
      recommendations,
      confidence,
      imageUrl,
      fileName,
      fileType
    }
  }
```

#### 2.2.3 Middleware Components

**File Upload Middleware (Multer)**
- Storage: Disk storage with unique filenames
- File Filter: Validates image/video file types
- Size Limit: 100MB maximum
- Naming Convention: timestamp-random-originalname

**CORS Middleware**
- Origin: http://localhost:3000
- Credentials: Enabled
- Purpose: Allow cross-origin requests from React app

**Logging Middleware**
- Logs all incoming requests
- Captures: method, URL, headers, body
- Purpose: Debugging and monitoring

### 2.3 ML Component (Flask/Python)

#### 2.3.1 ML Server Design
```
Flask Server (Port 5001)
├── /predict endpoint
│   ├── Receives image/video file
│   ├── Preprocesses input
│   ├── Runs Aurum-H1 model
│   └── Returns prediction results
└── Model: Aurum-H1 (Wound Classification)
```

#### 2.3.2 ML API Specification

```python
POST /predict
- Content-Type: multipart/form-data
- Request:
  - file: Image/video file
  - email: User identifier
  - fileType: "image" or "video"
- Response: {
    result: "Wound classification",
    severity: "Low/Medium/High",
    recommendations: "Care instructions",
    confidence: 0.95,
    additionalData: { ... }
  }
```

---

## 3. Data Design

### 3.1 Database Schema (MongoDB)

#### 3.1.1 User/Patient Collection

```javascript
{
  _id: ObjectId,
  email: String (required, unique, lowercase),
  name: String (required),
  age: Number (optional),
  weight: Number (optional),
  height: Number (optional),
  injury: {
    description: String (optional)
  },
  medicalHistory: String (optional),
  allergies: String (optional),
  analysis: [
    {
      date: Date (default: now),
      result: String,
      severity: String,
      recommendations: String,
      confidence: Number,
      imageUrl: String,
      fileName: String,
      fileType: String,
      additionalData: Object
    }
  ],
  createdAt: Date (default: now),
  updatedAt: Date (auto-updated)
}
```

#### 3.1.2 Indexes
- Primary Index: `_id` (auto-generated)
- Unique Index: `email` (for fast user lookup)

#### 3.1.3 Data Relationships
- One-to-Many: One user has many analysis records
- Embedded Documents: Analysis records embedded in user document

### 3.2 File Storage Design

#### 3.2.1 Storage Structure
```
uploads/
├── [timestamp]-[random]-[originalname].jpg
├── [timestamp]-[random]-[originalname].mp4
└── ...
```

#### 3.2.2 File Naming Convention
- Format: `{timestamp}-{random}-{originalname}`
- Example: `1760382638582-10963980-wound-image.jpeg`
- Purpose: Prevent naming conflicts and ensure uniqueness

#### 3.2.3 File Access
- Static serving via Express: `/uploads/:filename`
- URL stored in database: `http://localhost:5000/uploads/{filename}`
- Access control: Public access (consider adding authentication in production)

---

## 4. Interface Design

### 4.1 User Interface Flow

```
┌─────────────┐
│   Login     │
│   Screen    │
└──────┬──────┘
       │
       ↓
┌─────────────┐
│  Patient    │
│  Dashboard  │
└──┬───────┬──┘
   │       │
   ↓       ↓
┌──────┐ ┌──────────┐
│Profile││  Upload  │
│Update ││  Wound   │
└──────┘ │  Image   │
         └────┬─────┘
              │
              ↓
         ┌─────────┐
         │ Results │
         │ Display │
         └─────────┘
```

### 4.2 API Communication Flow

```
Client                Backend              ML Server         Database
  │                     │                     │                 │
  │──Login Request──────>│                     │                 │
  │                     │──Query User─────────>│                 │
  │<──User Data─────────│<──User Record───────│                 │
  │                     │                     │                 │
  │──Upload File────────>│                     │                 │
  │                     │──Send File──────────>│                 │
  │                     │                     │                 │
  │                     │<──Analysis Result───│                 │
  │                     │──Save Analysis──────>│                 │
  │<──Analysis Data─────│                     │                 │
```

---

## 5. Security Design

### 5.1 Authentication Flow
1. User enters credentials in React app
2. Firebase Authentication validates credentials
3. Firebase returns authentication token
4. Token stored in client session
5. Token sent with each API request
6. Backend validates token before processing

### 5.2 Data Security Measures
- **Password Security**: Handled by Firebase (bcrypt hashing)
- **Data Transmission**: HTTPS in production
- **Input Validation**: Server-side validation for all inputs
- **File Validation**: Type and size checks before processing
- **Database Security**: MongoDB authentication and access controls

### 5.3 Privacy Considerations
- User data isolated by email identifier
- Medical information stored securely
- File access requires knowledge of unique filename
- No public listing of user data

---

## 6. Performance Design

### 6.1 Optimization Strategies

**Frontend**
- React component lazy loading
- Image optimization before upload
- Caching of user data in session
- Minimal re-renders with proper state management

**Backend**
- Efficient database queries with indexes
- Connection pooling for MongoDB
- Async/await for non-blocking operations
- File streaming for large uploads

**ML Integration**
- Timeout handling (60 seconds)
- Retry logic for failed predictions
- Queue system for multiple concurrent requests (future enhancement)

### 6.2 Scalability Considerations
- Stateless backend design for horizontal scaling
- Database sharding capability (MongoDB)
- CDN for static file serving (future)
- Load balancing for multiple backend instances (future)

---

## 7. Error Handling Design

### 7.1 Error Categories

**Client-Side Errors**
- Invalid file type
- File size exceeded
- Network connectivity issues
- Form validation errors

**Server-Side Errors**
- Database connection failures
- ML service unavailable
- File upload failures
- Invalid request data

**ML Service Errors**
- Model prediction failures
- Timeout errors
- Invalid image format

### 7.2 Error Response Format

```javascript
{
  success: false,
  message: "User-friendly error message",
  error: "Technical error details (dev mode only)"
}
```

### 7.3 Error Recovery Strategies
- Graceful degradation when ML service is down
- Retry logic for transient failures
- User-friendly error messages
- Logging for debugging

---

## 8. Technology Stack Details

### 8.1 Frontend Stack
```
React.js v18+
├── react-router-dom (Navigation)
├── Firebase SDK (Authentication)
├── Axios/Fetch (HTTP requests)
└── CSS3 (Styling)
```

### 8.2 Backend Stack
```
Node.js v14+
└── Express.js v5+
    ├── Mongoose (MongoDB ODM)
    ├── Multer (File uploads)
    ├── Axios (HTTP client)
    ├── CORS (Cross-origin)
    └── Form-Data (Multipart handling)
```

### 8.3 Database
```
MongoDB v4.4+
└── Collections
    └── patients (User and analysis data)
```

### 8.4 ML Stack
```
Python 3.8+
└── Flask
    ├── Aurum-H1 Model
    ├── OpenCV (Image processing)
    ├── NumPy (Numerical operations)
    └── TensorFlow/PyTorch (ML framework)
```

---

## 9. Deployment Architecture

### 9.1 Development Environment
```
Localhost Setup:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000
- ML Server: http://localhost:5001
- MongoDB: mongodb://localhost:27017
```

### 9.2 Production Considerations (Future)
```
Cloud Deployment:
- Frontend: Vercel/Netlify (Static hosting)
- Backend: AWS EC2/Heroku (Node.js hosting)
- ML Server: AWS SageMaker/Google Cloud AI
- Database: MongoDB Atlas (Managed MongoDB)
- File Storage: AWS S3/Google Cloud Storage
- CDN: CloudFront/Cloudflare
```

---

## 10. Design Patterns Used

### 10.1 Architectural Patterns
- **MVC Pattern**: Model (Mongoose), View (React), Controller (Express routes)
- **Repository Pattern**: Database access abstraction through Mongoose models
- **Middleware Pattern**: Express middleware for cross-cutting concerns

### 10.2 Code Patterns
- **Async/Await**: For asynchronous operations
- **Error-First Callbacks**: Node.js convention
- **Component Composition**: React component hierarchy
- **RESTful API Design**: Standard HTTP methods and status codes

---

## 11. Testing Strategy

### 11.1 Frontend Testing
- Unit tests for React components
- Integration tests for user flows
- E2E tests for critical paths

### 11.2 Backend Testing
- API endpoint testing
- Database integration tests
- File upload testing
- ML integration mocking

### 11.3 ML Model Testing
- Model accuracy validation
- Performance benchmarking
- Edge case handling

---

## 12. Monitoring & Logging

### 12.1 Logging Strategy
- Request/response logging
- Error logging with stack traces
- ML prediction logging
- Database query logging

### 12.2 Monitoring Metrics
- API response times
- ML prediction latency
- Database query performance
- File upload success rate
- User authentication success rate

---

## 13. Future Design Enhancements

### 13.1 Planned Improvements
- Real-time notifications using WebSockets
- Advanced analytics dashboard with charts
- Multi-language support (i18n)
- Mobile-responsive design improvements
- Progressive Web App (PWA) capabilities

### 13.2 Scalability Enhancements
- Microservices architecture
- Message queue for ML processing (RabbitMQ/Kafka)
- Caching layer (Redis)
- API rate limiting
- Load balancing

---

**Document Version**: 1.0  
**Last Updated**: February 2026  
**Project**: AI Wound Analysis System  
**Domain**: Health & Lifestyle  
**Architecture**: Three-tier, RESTful, Microservices-ready
