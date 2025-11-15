# Blackhole Infiverse LLP - News AI Analysis System

An advanced AI-powered news analysis system that provides comprehensive news processing, verification, and video generation capabilities.

## Features

- **Web Scraping**: Automated news data extraction from URLs
- **Vetting Agent**: AI-powered authenticity and credibility verification
- **Intelligent Summarization**: Advanced text summarization using AI
- **Prompt Generation**: Automated video prompt creation
- **Video Search**: Related video content discovery
- **Real-time Analysis**: Live processing with step-by-step workflow tracking

## Tech Stack

### Frontend
- **Next.js 14** with TypeScript
- **Tailwind CSS** for styling
- **Lucide React** for icons
- **React Hooks** for state management

### Backend
- **FastAPI** for REST API
- **Python 3.8+**
- **AI/ML Integration** for news analysis
- **Web Scraping** capabilities

## Project Structure

```
v1 News AI/
├── blackhole-frontend/          # Next.js frontend application
│   ├── app/                     # Next.js app directory
│   ├── components/              # React components
│   ├── lib/                     # Utility functions and API calls
│   └── public/                  # Static assets
├── unified_tools_backend/       # FastAPI backend
│   ├── main.py                  # Main FastAPI application
│   ├── requirements.txt         # Python dependencies
│   └── .env                     # Environment variables
└── run_both.bat                 # Script to run both frontend and backend
```

## Installation

### Prerequisites
- Node.js 18+ and npm
- Python 3.8+
- Git

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/blackholeinfiverse32/news.git
   cd news
   ```

2. **Backend Setup**
   ```bash
   cd unified_tools_backend
   pip install -r requirements.txt
   ```

3. **Frontend Setup**
   ```bash
   cd blackhole-frontend
   npm install
   ```

4. **Environment Configuration**
   - Copy `.env.example` to `.env` in the backend directory
   - Configure your API keys and settings

## Usage

### Quick Start
Run both frontend and backend with the provided script:
```bash
run_both.bat
```

### Manual Start

**Backend:**
```bash
cd unified_tools_backend
python main.py
```

**Frontend:**
```bash
cd blackhole-frontend
npm run dev
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Documentation: http://localhost:8000/docs

## API Endpoints

- `GET /health` - Health check
- `POST /analyze` - News analysis workflow
- `GET /status` - System status

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is proprietary software of Blackhole Infiverse LLP.

## Contact

**Blackhole Infiverse LLP**
- Website: [Coming Soon]
- Email: [Contact Information]

---

*Advanced AI News Analysis System - Powered by Blackhole Infiverse LLP*