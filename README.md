# Historical Figure Chatbot

Chat with famous people from history. Pick a figure, ask a question, and they answer in character.

You can talk to **Napoleon**, **Cleopatra** and **Julius Caesar**. Answers are short and kid-friendly. Chats are saved locally, so you can reopen them from the sidebar.

Built with FastAPI, Google Gemini, SQLite and React.

## How to run it

You need Python, Node.js and a free [Gemini API key](https://aistudio.google.com/apikey).

**1. Start the backend** (from the project folder):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create a file called `.env` in the project folder with your key in it:

```
GEMINI_API_KEY=your-api-key-here
```

Then start the server:

```powershell
uvicorn app.main:app --reload
```

**2. Start the frontend** (in a second terminal):

```powershell
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 and start chatting.

## Adding a new figure

1. Add a prompt for them to `FIGURE_PROMPTS` in [app/main.py](app/main.py).
2. Add a button for them in [frontend/src/App.jsx](frontend/src/App.jsx).
3. New figures will not have pictures so this will need to be added manually as well.

## Common problems

- **`python` isn't recognized:** use `py` instead, for example `py -m venv venv`.
- **"Fatal error in launcher":** the project folder was moved. Delete the `venv` folder and do step 1 again.
- **"AI error or quota exceeded":** check your API key in `.env`. If the key is right, you've probably hit the free-tier limit, or Gemini is busy. Try again later.


## API docs

While the backend is running, you can see and test the API at http://127.0.0.1:8000/docs.

Example body for a `POST /chat` request:

```json
{
  "figure": "Napoleon",
  "message": "What was your greatest victory?",
  "session_id": "abc123"
}
```