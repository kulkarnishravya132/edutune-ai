# EduTune - Design Document

## 1. System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (React)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Upload  │  │   Song   │  │ Summary  │  │   Quiz   │   │
│  │   Page   │  │   Page   │  │   Page   │  │   Page   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend API (Node.js/Express)             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Note Parser  │  │ AI Processor │  │ Content Mgmt │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└────────────────────────────────────────────────
│ OpenAI API │  │ Text-to-Speech API │  │ Database │
│ (lyrics,   │  │ (audio generation) │  │(MongoDB) │
│ summary,   │  │                    │
│ quiz)      │  │                    │


### Simplified Architecture for Hackathon

- Single-page React application
- Express.js backend with minimal endpoints
- MongoDB for basic data persistence
- External AI APIs for heavy lifting
- No authentication for MVP (optional simple login)

## AI Role in the System

EduTune uses generative AI to understand study material and transform it into different learning formats. Instead of rule-based logic, the system relies on AI to:

- Extract key concepts from notes
- Convert concepts into song lyrics
- Generate concise summaries
- Create meaningful quiz questions

This enables dynamic, personalized, and engaging learning experiences.


## 2. Main Modules

### Frontend Modules

#### A. Note Upload Module
- Text input area for pasting notes
- File upload for PDF/TXT (optional for MVP)
- Character count display
- Subject/topic tagging

#### B. Song Generation Module
- Display generated song lyrics
- Audio player for playback
- Genre selection dropdown
- Download button for audio file

#### C. Summary Module
- Display AI-generated summary
- Copy to clipboard functionality
- Summary length selector (short/medium/long)

#### D. Quiz Module
- Question display with multiple choice options
- Answer submission and instant feedback
- Score tracking
- Retry functionality

#### E. Dashboard Module
- List of previously converted notes
- Quick access to songs, summaries, quizzes
- Simple search functionality

### Backend Modules

#### A. API Routes
```
POST /api/generate/song      - Generate song from notes
POST /api/generate/summary   - Generate summary from notes
POST /api/generate/quiz      - Generate quiz from notes
```

#### B. AI Integration Service
- OpenAI API wrapper for text processing
- Suno AI or similar for music generation
- Prompt engineering for optimal outputs
- Error handling and retry logic

#### C. Content Manager
- Store notes and generated content
- Basic CRUD operations
- Content retrieval and filtering

## 3. Data Flow

### Song Generation Flow

```
1. User Input
   └─> User pastes notes or uploads file
   
2. Frontend Processing
   └─> Validate input (length, format)
   └─> Send to backend API
   
3. Backend Processing
   └─> Parse and clean text
   └─> Generate song prompt for AI
   └─> Call OpenAI API for lyrics
   └─> Call Suno AI for music generation
   └─> Store result in database
   
4. Response
   └─> Return song data to frontend
   └─> Display lyrics and audio player
   └─> Enable download option
```

### Summary Generation Flow

```
1. User Input → 2. API Call → 3. OpenAI Processing → 4. Display Summary
   (Notes)        (Backend)      (Summarization)        (Frontend)
```

### Quiz Generation Flow

```
1. User Input → 2. Parse Notes → 3. Generate Questions → 4. Display Quiz
   (Notes)        (Backend)         (OpenAI API)           (Frontend)
                                                          ↓
                                                    5. Check Answers
                                                    6. Show Score
```

## 4. User Journey

### Primary User Flow

```
┌─────────────┐
│  Landing    │
│    Page     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Upload    │
│   Notes     │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────┐
│  Choose Conversion Type:        │
│  [ Song ] [ Summary ] [ Quiz ]  │
└──────┬──────────────────────────┘
       │
       ├─────────────┬─────────────┐
       ▼             ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Select  │  │ Generate │  │ Generate │
│  Genre   │  │ Summary  │  │   Quiz   │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │
     ▼             ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Listen  │  │   Read   │  │   Take   │
│   Song   │  │ Summary  │  │   Quiz   │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │
     └─────────────┴─────────────┘
                   │
                   ▼
            ┌──────────┐
            │   Save   │
            │ Content  │
            └──────────┘
```

### Simplified MVP Journey

1. User lands on homepage
2. Pastes study notes in text area
3. Clicks "Generate Song" button
4. Waits 30-60 seconds (loading animation)
5. Views lyrics and plays generated song
6. Optionally generates summary or quiz from same notes
7. Downloads or saves content

## 5. Technology Stack Overview

### Frontend (Simple & Fast)
- React.js with Vite for quick setup
- Tailwind CSS for styling
- React Router for navigation
- Axios for API calls
- React Audio Player component

### Backend (Minimal Setup)
- Node.js with Express.js
- MongoDB with Mongoose (or JSON file storage for MVP)
- dotenv for environment variables
- cors for cross-origin requests

### AI Services
- OpenAI API (GPT-3.5 or GPT-4)
  - Text summarization
  - Quiz generation
  - Song lyrics creation
- Suno AI or alternative
  - Music generation from lyrics
  - Or use Text-to-Speech as fallback

### Deployment (Quick & Free)
- Frontend: Vercel or Netlify
- Backend: Render or Railway

### Development Tools
- VS Code
- Postman for API testing
- Git for version control

## 6. Future Enhancements

### Phase 2 Features
- User authentication and profiles
- Mobile app (React Native)
- Collaborative study groups
- Share songs with friends
- Multiple language support (Hindi, regional languages)

### Phase 3 Features
- Voice input for notes
- Image-to-text conversion (OCR)
- Flashcard generation
- Spaced repetition system
- Progress analytics dashboard

### Advanced AI Features
- Personalized learning recommendations
- Adaptive quiz difficulty
- Custom voice selection for songs
- Video summary generation
- Mind map creation from notes

### Monetization Ideas
- Freemium model (limited generations per day)
- Premium subscription for unlimited access
- School/college institutional licenses
- Ad-supported free tier

### Technical Improvements
- Caching for faster repeated generations
- Background job processing for long tasks
- WebSocket for real-time progress updates
- CDN integration for audio files
- Advanced error handling and logging
- Rate limiting and abuse prevention

## MVP Scope for Hackathon

### Must Have (Core Features)
- Text input for notes
- Song generation with lyrics
- Summary generation
- Basic quiz (5 MCQs)
- Simple UI with one conversion at a time

### Nice to Have
- Save generated content
- Download audio files
- Multiple genre options
- Dashboard to view history

### Out of Scope for MVP
- User authentication
- File uploads (PDF/images)
- Mobile app
- Social sharing
- Advanced analytics
- Payment integration

## Development Timeline (48-hour Hackathon)

### Day 1 (24 hours)
- Hours 0-4: Setup project, design UI mockups
- Hours 4-8: Build frontend components
- Hours 8-12: Setup backend and API routes
- Hours 12-16: Integrate OpenAI API
- Hours 16-20: Integrate music generation
- Hours 20-24: Connect frontend to backend

### Day 2 (24 hours)
- Hours 24-28: Bug fixes and testing
- Hours 28-32: Add summary and quiz features
- Hours 32-36: Polish UI/UX
- Hours 36-40: Deploy application
- Hours 40-44: Create demo video
- Hours 44-48: Final testing and submission
