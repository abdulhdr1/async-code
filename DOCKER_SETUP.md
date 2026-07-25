# Docker Setup Guide

## Prerequisites

- Docker and Docker Compose installed
- Git

## Environment Setup

### 1. Clone the repository
```bash
git clone <repository-url>
cd async-code
```

### 2. Configure Backend Environment

Create a `.env` file in the `server` directory by copying the example:

```bash
cp server/.env.example server/.env
```

Edit `server/.env` and configure the following:

#### Required:
- `ANTHROPIC_API_KEY`: Your Anthropic API key for Claude

#### Optional (for database features):
- `SUPABASE_URL`: Your Supabase project URL
- `SUPABASE_SERVICE_ROLE_KEY`: Your Supabase service role key

**Note**: The application will run without Supabase configuration, but database features will be disabled. You'll see warning messages in the logs.

### 3. Build and Run

```bash
docker-compose up --build
```

This will:
- Build the frontend (Next.js) on port 3000
- Build the backend (Flask) on port 5000
- Build the Claude automation image

## Troubleshooting

### Frontend setup.sh error
If you see "Cannot find module '/app/setup.sh'", ensure the setup.sh file exists in the root directory and has execute permissions:

```bash
chmod +x setup.sh
```

### Backend Supabase errors
If you see "ValueError: Supabase configuration is missing":
- This is expected if you haven't configured Supabase
- The application will still run but without database features
- To enable database features, add valid Supabase credentials to `server/.env`

### Rebuilding containers
If you make changes to Dockerfiles or dependencies:

```bash
docker-compose down
docker-compose up --build
```

## Services

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000

## Claude Subscription Support

The application supports Claude usage through:
1. **API Key** (default): Uses your Anthropic API key
2. **Browser Automation**: Available through the claude_service.py module for subscription-based access

To use browser automation for Claude subscriptions, the backend will handle authentication and automation through Playwright.