# English Listening Exam Management — Software Engineering Project

Phase-2 project of *Software Engineering 1* at **Amirkabir University of Technology** (Computer Engineering) — a **Django microservice** developed by course group 1 as part of an English-learning platform.

## What it does

- **Exam management** — admins create listening exams with difficulty levels (Easy / Medium / Hard) and categories
- **Audio upload** — associate audio files with exams
- **Questions** — multiple-choice and text-answer questions tied to the audio content
- **Student records** — record and analyze students' answers and performance
- **Filtering** — filter exams by difficulty, category, and taken/not-taken

## Domain model

| Model | Key fields |
|---|---|
| `Exam` | title, description, difficulty, category (FK), date_created |
| `AudioFile` | exam (FK), audio_file, description |
| `Question` | exam (FK), question_text, question_type (MC / text), options (JSON), correct_answer |
| `StudentExamRecord` | student (FK), exam (FK), question (FK), answer, date_taken |

## Structure

```
models.py / views.py / urls.py   Django app (exams, questions, attempts)
templates/                       server-rendered pages
templatetags/                    custom template tags
migrations/                      database migrations
tests.py                         tests
Dockerfile / docker-compose.yml  containerized deployment
docs/                            phase assignment statements + the phase-1 report
```

## Running

With Docker:

```bash
docker-compose up --build
```

Or classic Django:

```bash
pip install -r requirements.txt   # if present
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver        # http://127.0.0.1:8000/
```

> Course group project (group 1) — developed collaboratively during the Software Engineering 1 course.
