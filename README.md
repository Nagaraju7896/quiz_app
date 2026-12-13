# Daily Current Affairs Quiz (Vercel)

Paste news -> get an MCQ quiz. Backend: `api/quiz.js`. Installable PWA.

## Deploy
1. Create a GitHub repo and upload these files (keep the `api` folder).
2. On vercel.com: Add New > Project > import the repo > Deploy.
3. Project Settings > Environment Variables, add:
   - `ANTHROPIC_API_KEY` = your key (from console.anthropic.com)
   - optional `DAILY_LIMIT` (default 20 quizzes per visitor/day)
   - optional `QUIZ_MODEL` (default claude-haiku-5-5)
4. Redeploy. Open your https link; on a phone use "Add to Home Screen".

## Notes
- Never put your API key in index.html.
- The rate limiter is best-effort. Set a monthly spend limit in your API console.
- Check key facts against official sources before an exam.
