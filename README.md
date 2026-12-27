# Smart Message Organizer

**A Chrome extension that sorts the emails on your Gmail screen into Needs Reply, Important and Ignore.** It reads nothing until you allow it and press Analyze.

JavaScript (Manifest V3) for the extension, Python and FastAPI for the backend, and a DistilBERT model from Hugging Face.

## How it works

1. You open Gmail, click the extension and allow it to read the page.
2. It takes the subject, sender, preview and time of up to 50 emails that are visible in the list. It does not open the emails.
3. It sends them to the FastAPI backend, which puts each one in a group.
4. The popup shows the three groups and a few suggestions.

The backend can sort emails in two ways:

| Mode | How it decides |
| --- | --- |
| Model (default) | School and teacher emails go through written rules. The rest go to a zero-shot DistilBERT model, with the rules as a backup if the model fails or takes too long. |
| Rules only | Keywords and sender patterns. Much faster, and it needs no model download. |

## Run it

You need Chrome and Python 3.12.

**1. Start the backend**

```bash
git clone https://github.com/sasmit-yadav/ai-extension-gmail.git
cd ai-extension-gmail/backend
python -m venv venv
venv\Scripts\activate          # macOS or Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --port 8000
```

For rules-only mode, set `USE_ML_CLASSIFIER=false` before the last command.

**2. Point the extension at your backend**

In [`extension/popup/config.js`](extension/popup/config.js), set `API_BASE_URL` to `http://localhost:8000`.

**3. Load the extension**

Open `chrome://extensions`, turn on Developer mode, choose **Load unpacked** and pick the `extension` folder. Then open Gmail and click the extension.

## Privacy

- The subject, sender and preview of the visible emails are sent to the backend set in `config.js`. **Run the backend on your own computer to keep them there.** If you host it, use HTTPS.
- The backend does not save the emails it sorts. It saves an email only when a correction is sent to `/correction`.
- The last result stays in Chrome's local storage. You can clear it, or take back permission, from the extension's settings.

## API

| Route | What it does |
| --- | --- |
| `POST /classify` | Sorts up to 100 emails |
| `POST /correction` | Records a wrong result, to improve the model later |
| `GET /model-stats` | Shows the corrections recorded so far |
| `GET /health` | Shows whether the backend is running |

With the backend running, the full reference is at `http://localhost:8000/docs`.

## Limits

- It reads Gmail's page directly, so a change to Gmail's design can break it.
- The model is a general one and was not trained on emails. I have not measured its accuracy yet.
- There are no automated tests yet.
