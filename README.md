# ID reader Python: Exam identity check

Verifies the test taker when the exam starts. This is the ID reader Python version, written in Python.

Single capture at login, with a second check if the proctor flags the session.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
