## Backend
1. cd backend
2. cp .env.example .env and set MONGO_URI and JWT_SECRET
3. npm install
4. node seed.js (to add sample questions)
5. npm run dev

## Frontend
1. cd frontend
2. npm install
3. set REACT_APP_API_URL if needed
4. npm start

## API endpoints
- POST /api/auth/register { name, email, password }
- POST /api/auth/login { email, password } -> returns token
- GET /api/questions/random/:count (Authorization: Bearer TOKEN)
- POST /api/submit (Authorization) { answers: [{ questionId, selectedIndex }] } -> returns score

Include Postman collection or curl commands (example):
curl -X POST http://localhost:5000/api/auth/register -H "Content-Type: application/json" -d '{"name":"A","email":"a@a.com","password":"pass"}'
This implementation hides correctIndex on the /questions/random route so the client cannot see answers.

The timer is client-side for the assessment. If you want secure auto-submit in a real product, implement server-side time-locked exams or store start timestamp server-side.

Improve UI/UX (use Tailwind or Material UI), add loading states, validations, better error handling.

Add Swagger / Postman collection for easy API testing.

Add tests, linting, and GitHub Actions for CI if you want to impress.
