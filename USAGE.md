# ATEX — Attendance & Exam

A full-stack web application that helps teachers manage student attendance via face recognition and supports paper-based exam grading with AI assistance. ATEX (Attendance & Exam) provides user management, face recognition attendance, question bank management, exam generation, multiple-choice answer-sheet scoring, and AI-assisted essay grading.

## Features

- **Role-based access** — Admin, Teacher, Student
- **Class management** — Admin creates classes, assigns teachers, and adds students to classes
- **Face-recognition attendance** — Teachers enroll student faces and open a live attendance session in the browser
- **Question Bank** — Multiple choice + Essay with Easy / Medium / Hard difficulty
- **Exam Builder** — Generate exams from the question bank and export `.docx` files for printing
- **Paper Scan + Auto Grading** — OMR for multiple-choice questions, AI for essay questions
- **Result Review** — Review scanned images and scores before publishing to students

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL |
| Face Recognition | `@vladmandic/face-api` |
| OMR Service | Python 3, OpenCV (`opencv-python-headless`), Flask |
| AI Grading | Google Gemini API |
| Storage | Cloudinary |

## Usage

### Admin

1. Log in with the admin account (`admin` / the configured `ADMIN_PASSWORD`)
2. **Manage teachers** — Create teacher accounts and add teachers to the corresponding faculty
3. **Manage classes** — Create classes, assign teachers to each class, and add students using their student IDs
4. **Manage students** — Create student accounts and organize them by homeroom class

### Teacher

1. **Classes** — View assigned classes and student lists
2. **Face Enrollment** — Register student faces for a class
3. **Face Attendance** — Open a live attendance session; the camera recognizes registered faces and marks students present
4. **Subjects & Questions** — Create subjects, learning outcomes, and a question bank (multiple choice / essay)
5. **Exam Builder** — Create an exam from the question bank with customizable difficulty ratios
6. **Exam Session Management** — Assign a class to start a paper-based exam session, print the `.docx` exam, scan answer sheets, run OMR + AI grading, review results, and publish scores

### Student

1. The dashboard shows enrolled classes
2. View attendance history per class
3. Exam results appear after the teacher confirms and publishes the session report

