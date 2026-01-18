# Quick Start Guide

Get the Learning Assistant up and running in 5 minutes!

## Step 1: Backend Setup

1. **Navigate to backend directory:**
```bash
cd backend
```

2. **Create virtual environment:**
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Create `.env` file:**
Create a file named `.env` in the `backend` directory with:
```env
OPENAI_API_KEY=your_openai_api_key_here
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_supabase_anon_key
WEBHOOK_URL=https://your-webhook-url.com/webhook
```

5. **Set up Supabase:**
- Go to your Supabase project dashboard
- Navigate to SQL Editor
- Copy and paste the contents of `supabase_setup.sql`
- Run the SQL

6. **Start the backend:**
```bash
python main.py
```

Backend will run on `http://localhost:8000`

## Step 2: Frontend Setup

1. **Open a new terminal and navigate to frontend:**
```bash
cd frontend
```

2. **Install dependencies:**
```bash
npm install
```

3. **Start the frontend:**
```bash
npm run dev
```

Frontend will run on `http://localhost:5173`

## Step 3: Test the System

1. Open `http://localhost:5173` in your browser
2. Type a message like "I'm struggling with math homework"
3. Follow the conversation to provide:
   - Your name
   - Your age
   - Your learning goal
4. Once all information is collected, the webhook will be triggered!

## Getting API Keys

### OpenAI API Key
1. Go to https://platform.openai.com/
2. Sign up or log in
3. Navigate to API Keys section
4. Create a new API key

### Supabase
1. Go to https://supabase.com/
2. Sign up for a free account
3. Create a new project
4. Get your project URL and anon key from Settings > API

### Webhook URL (Optional)
You can use a service like:
- https://webhook.site/ (for testing)
- Your own webhook endpoint
- Zapier/Make.com webhooks

If you don't set WEBHOOK_URL, the system will still work but won't trigger webhooks.

## Troubleshooting

### Backend won't start
- Make sure all dependencies are installed
- Check that `.env` file exists and has correct values
- Verify Python version is 3.9+

### Frontend won't connect to backend
- Ensure backend is running on port 8000
- Check CORS settings in `backend/main.py`
- Verify the API URL in `frontend/src/App.jsx`

### Supabase errors
- Verify your Supabase URL and key are correct
- Make sure you've run the SQL setup script
- Check that the table was created successfully

### LangGraph errors
- Ensure OpenAI API key is valid and has credits
- Check that langchain and langgraph are installed correctly

## Next Steps

- Customize the routing keywords in `backend/langgraph_workflow.py`
- Modify the UI styling in `frontend/src/App.css`
- Add more tracks or data fields as needed
- Deploy to production!
