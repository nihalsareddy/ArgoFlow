# ArgoFLow


This repository contains a two-part application with a Python backend and a Next.js frontend.

## Structure

- `Backend/` - Python backend implementation
  - `main.py` - backend entry point
  - `Prompts/` - prompt definitions and agent logic
  - `Tools/` - utility and tool modules
  - `utilities/` - database, models, and schema helpers
- `frontend/` - Next.js frontend application
  - `src/app/` - page and layout files
  - `src/components/` - reusable UI components and chat interface
  - `src/context/` - authentication context
  - `src/lib/` - constants and shared utilities
  - `src/types/` - TypeScript type definitions

## Setup

### Backend

1. Create a Python environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the backend:
   ```bash
   python Backend/main.py
   ```

### Frontend

1. Install dependencies:
   ```bash
   cd frontend
   npm install
   ```
2. Run the frontend:
   ```bash
   npm run dev
   ```

## Notes

- There is no GitHub remote configured in this workspace yet.
- If you want to push to GitHub, initialize the repository, add a remote, and push your branch.
