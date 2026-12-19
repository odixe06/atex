# ATEX | Attendance & Exam

ATEX connects a teacher’s question bank to a printable exam and a review queue for scanned papers. Teachers can check the original image alongside proposed scores before releasing results. The same application manages class rosters and face-based attendance.

## My contribution

I built the question bank, exam generation and AI-assisted grading workflows. Teachers classify questions by type and difficulty, assemble a paper and export it to Word. The grading workflow distinguishes marked choices from written responses. OpenCV reads answer sheets and Gemini assists with essay assessment.

Phan Bản Nhật Nam handled application architecture, accounts, attendance and deployment. We developed ATEX together for NT208.

## Run locally

Use Node.js, PostgreSQL and Python for the optional scanning service. Follow the [English setup guide](USAGE.md) or [Vietnamese guide](USAGE_VI.md) for environment variables, migrations and startup commands.

- `frontend/` contains the React and TypeScript interface.
- `backend/` contains the Express API, Prisma schema and Python OMR service.
- `template/` holds the question import spreadsheet and printable documents.

## Credits

Nguyễn Minh Triết and Phan Bản Nhật Nam developed this project together. This copy preserves the original development history.
