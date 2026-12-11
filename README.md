# Future Gate

Future Gate is a training and internship platform built as a university graduation project. Students take courses, sit timed assessments, build a CV and apply to internships. Companies post opportunities and review applicants. Admins manage courses, internships and user profiles.

This repository holds the Flutter client and the Python services that score a CV against a job description.

## What is in here

Flutter client (Dart), at the repo root: `main.dart`, `Student Screens/`, `Company Screens/`, `Adminscreens/`, `services/`, `firebase_options.dart`.

- Email, Google and Facebook sign-in through Firebase Auth
- Student area: onboarding, courses and roadmaps, timed assessments with results, CV builder and CV upload, internship details with an apply flow, an in-app assistant
- Company area: post an opportunity, list applicants, open applicant CVs, an analysis page, application history
- Admin area: add courses, internships and admins, overview with charts, manage student and company profiles
- Data in Cloud Firestore and Firebase Storage, uploaded files in Supabase Storage, push notifications through OneSignal

Python services (Flask):

| File | What it does |
| --- | --- |
| `app.py` | `POST /process` takes a job description (`input_text`) and a CV file, renders the first PDF page to an image and sends it to Gemini 1.5 Flash with a prompt asking for an ATS match percentage and the missing keywords. Returns `{"result": ...}`. Listens on port 8501. |
| `server.py` | `POST /submit` takes a CV upload and a job description, stores the file in a Supabase Storage bucket, sends the pair to the same model and parses the percentage out of the reply. Listens on port 5000. |
| `Uploda Assessment .py` | One-off seeding script that writes quiz documents into the Firestore `Assessment` collection from a JSON list. |

## Running it

Backend:

```bash
pip install -r requirements.txt   # Flask, google-generativeai, pdf2image, python-dotenv
# pdf2image also needs Poppler installed on the machine
export GOOGLE_API_KEY=...         # Gemini API key
export SUPABASE_URL=...           # Supabase project URL
export SUPABASE_KEY=...           # Supabase key
python app.py                     # ATS scoring service on :8501
python server.py                  # upload and scoring service on :5000
```

Flutter client:

```bash
# the Dart sources sit at the repo root; put them under lib/ first
flutter pub get
flutterfire configure              # generates your own lib/firebase_options.dart
flutter run
```

You need your own Firebase project, Gemini key and Supabase project; point the configuration at yours.

## Notes

- `server.py` renders `templates/index.html` for its `/` route, and that template is not in the repository, so the upload page is not runnable as committed. The `/submit` endpoint itself is.
- Built as a graduation project. The Flutter client is the most complete part of it.
