# Requirements Document

## AI Wound Analysis System

### Project Overview
An AI-powered healthcare application that enables patients and healthcare providers to monitor wound healing progress through automated image and video analysis. The system provides real-time assessments, personalized recommendations, and tracks healing progress over time.

---

## 1. Functional Requirements

### 1.1 User Authentication & Management
- **FR-1.1**: Users must be able to sign up and log in using Firebase Authentication
- **FR-1.2**: System must support email-based authentication
- **FR-1.3**: New users must be automatically registered in the database upon first login
- **FR-1.4**: Returning users must have access to their historical data and analysis records

### 1.2 Patient Profile Management
- **FR-2.1**: Users must be able to create and update their patient profile including:
  - Name and email
  - Age, height, and weight
  - Medical history
  - Known allergies
  - Current injury description
- **FR-2.2**: System must validate and store patient information securely
- **FR-2.3**: Patient data must be retrievable for display on the dashboard

### 1.3 Wound Image/Video Upload
- **FR-3.1**: Users must be able to upload wound images in formats: JPEG, JPG, PNG, GIF, BMP
- **FR-3.2**: Users must be able to upload wound videos in formats: MP4, AVI, MOV, MKV, WEBM
- **FR-3.3**: System must support file uploads up to 100MB in size
- **FR-3.4**: System must validate file types before processing
- **FR-3.5**: Uploaded files must be stored securely on the server

### 1.4 AI-Powered Wound Analysis
- **FR-4.1**: System must send uploaded images/videos to the ML model (Aurum-H1) for analysis
- **FR-4.2**: ML model must analyze wound characteristics and healing status
- **FR-4.3**: System must receive and process analysis results including:
  - Wound classification/diagnosis
  - Severity assessment
  - Healing progress evaluation
  - Confidence score
- **FR-4.4**: Analysis must be completed within 60 seconds
- **FR-4.5**: System must handle ML service unavailability gracefully

### 1.5 Results & Recommendations
- **FR-5.1**: System must display analysis results to users including:
  - Wound assessment summary
  - Severity level
  - Personalized care recommendations
  - Confidence score of the analysis
- **FR-5.2**: System must provide actionable advice for wound care
- **FR-5.3**: Results must include visual reference to the uploaded image/video

### 1.6 Historical Data & Progress Tracking
- **FR-6.1**: System must store all analysis records with timestamps
- **FR-6.2**: Users must be able to view their complete analysis history
- **FR-6.3**: Dashboard must display the most recent analysis prominently
- **FR-6.4**: System must track total number of analyses per user
- **FR-6.5**: Users must be able to compare analyses over time to monitor healing progress

### 1.7 Dashboard & Navigation
- **FR-7.1**: System must provide an intuitive patient dashboard showing:
  - User profile summary
  - Latest analysis results
  - Quick access to upload new analysis
  - Navigation to patient details
- **FR-7.2**: Navigation must be seamless between all application sections
- **FR-7.3**: Dashboard must be responsive and mobile-friendly

---

## 2. Non-Functional Requirements

### 2.1 Performance
- **NFR-1.1**: Web application must load within 3 seconds on standard broadband
- **NFR-1.2**: Image upload and analysis must complete within 60 seconds
- **NFR-1.3**: Database queries must return results within 2 seconds
- **NFR-1.4**: System must support at least 100 concurrent users

### 2.2 Security
- **NFR-2.1**: All user authentication must be handled through Firebase Authentication
- **NFR-2.2**: Patient data must be stored securely in MongoDB with proper access controls
- **NFR-2.3**: Uploaded images/videos must be stored with unique identifiers to prevent unauthorized access
- **NFR-2.4**: API endpoints must validate user identity before processing requests
- **NFR-2.5**: Sensitive medical data must comply with healthcare data protection standards

### 2.3 Reliability & Availability
- **NFR-3.1**: System must have 99% uptime during business hours
- **NFR-3.2**: Database must implement automatic backup mechanisms
- **NFR-3.3**: System must gracefully handle ML service downtime
- **NFR-3.4**: Error messages must be user-friendly and informative

### 2.4 Scalability
- **NFR-4.1**: Architecture must support horizontal scaling for increased user load
- **NFR-4.2**: Database design must accommodate growing analysis records
- **NFR-4.3**: File storage system must scale to handle increasing media uploads

### 2.5 Usability
- **NFR-5.1**: User interface must be intuitive and require minimal training
- **NFR-5.2**: Application must be accessible on desktop and mobile devices
- **NFR-5.3**: UI must follow modern design principles with clear visual hierarchy
- **NFR-5.4**: Error messages and feedback must be clear and actionable

### 2.6 Maintainability
- **NFR-6.1**: Code must follow industry-standard best practices
- **NFR-6.2**: System components must be modular and loosely coupled
- **NFR-6.3**: API documentation must be maintained and up-to-date
- **NFR-6.4**: Logging must be implemented for debugging and monitoring

### 2.7 Compatibility
- **NFR-7.1**: Frontend must support modern browsers (Chrome, Firefox, Safari, Edge)
- **NFR-7.2**: System must work on devices with screen sizes from 320px to 4K
- **NFR-7.3**: Backend APIs must follow RESTful conventions

---

## 3. System Requirements

### 3.1 Client-Side Requirements
- Modern web browser with JavaScript enabled
- Internet connection (minimum 2 Mbps recommended)
- Device with camera capability (for capturing wound images)

### 3.2 Server-Side Requirements
- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- Python 3.8+ (for ML model)
- Minimum 4GB RAM
- 50GB storage for media files

---

## 4. Technical Stack Requirements

### 4.1 Frontend
- React.js (v18+)
- React Router for navigation
- Firebase SDK for authentication
- CSS3 for styling

### 4.2 Backend
- Express.js (Node.js framework)
- Mongoose (MongoDB ODM)
- Multer (file upload handling)
- Axios (HTTP client)
- CORS middleware

### 4.3 Database
- MongoDB (NoSQL database)
- Collections: patients (user data and analysis records)

### 4.4 AI/ML Component
- Flask (Python web framework)
- Aurum-H1 ML model for wound analysis
- Image processing libraries (OpenCV, PIL, etc.)

### 4.5 Authentication
- Firebase Authentication

---

## 5. Data Requirements

### 5.1 User Data
- Email (unique identifier)
- Name
- Age, height, weight
- Medical history
- Allergies
- Injury description

### 5.2 Analysis Data
- Timestamp
- Uploaded file reference
- File type (image/video)
- Analysis result
- Severity level
- Recommendations
- Confidence score
- Additional metadata

---

## 6. Integration Requirements

### 6.1 External Services
- **Firebase**: User authentication and session management
- **ML Model API**: Communication with Python Flask server for wound analysis

### 6.2 Internal APIs
- User authentication endpoint
- Patient profile management endpoints
- File upload and analysis endpoint
- Historical data retrieval endpoints

---

## 7. Constraints & Assumptions

### 7.1 Constraints
- ML model must be running on localhost:5001
- Backend server must run on localhost:5000
- Frontend must run on localhost:3000
- Maximum file upload size: 100MB
- Analysis timeout: 60 seconds

### 7.2 Assumptions
- Users have basic digital literacy
- Users have access to devices capable of capturing wound images
- Healthcare providers may use the system for patient monitoring
- Internet connectivity is available during usage
- ML model (Aurum-H1) is pre-trained and deployed

---

## 8. Future Enhancements (Out of Scope for Current Version)

- Multi-language support
- Telemedicine integration for direct doctor consultation
- Mobile native applications (iOS/Android)
- Advanced analytics and healing trend visualization
- Integration with electronic health records (EHR)
- Notification system for follow-up reminders
- Export analysis reports as PDF
- Role-based access for healthcare providers
- Real-time chat with medical professionals
- Integration with wearable health devices

---

## 9. Success Criteria

The system will be considered successful if:
- Users can successfully authenticate and access their accounts
- Wound images/videos are uploaded and analyzed with >85% accuracy
- Analysis results are returned within 60 seconds
- Users can view their complete analysis history
- System maintains 99% uptime
- User interface is intuitive and requires minimal support
- Medical recommendations are relevant and actionable

---

## 10. Compliance & Standards

- Healthcare data handling must follow best practices
- User privacy must be protected
- System should be designed with HIPAA compliance considerations
- Accessibility standards (WCAG 2.1) should be followed where possible

---

**Document Version**: 1.0  
**Last Updated**: February 2026  
**Project**: AI Wound Analysis System  
**Domain**: Health & Lifestyle
