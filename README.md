# StyleCheck AI

StyleCheck AI is a web app that rates the outfit in a photo and suggests how to improve it.

Live at [ai-style-rater.vercel.app](https://ai-style-rater.vercel.app).

## What it does

- Takes a photo by upload, drag and drop, or phone camera (up to 4 MB).
- Gives an overall score out of 10, plus scores for fit, colour, creativity, accessories and overall look.
- Adds a light roast, a compliment, three tips and a celebrity comparison.
- Lets you copy the result as text or share it as an image card. The card is drawn in your browser.
- Works without an account. If you sign in, your profile shows your 20 most recent ratings.

The prompt tells the model to comment on clothes and never on body shape or size.

## What happens to your photo

- **Every rating:** the photo goes to this app's server and on to OpenAI. If that request fails and a Gemini key is set, the photo is sent to Google Gemini instead.
- **Not signed in:** the app does not save the photo or the rating.
- **Signed in:** the photo is saved in Supabase Storage and the rating in the database. The app uses a public link for the photo, so anyone who has that link can open it.
- **Deleting:** the app has no button for deleting saved photos or ratings.

OpenAI and Google handle the photo under their own terms.

## How it is built

- Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4
- OpenAI `gpt-4o-mini`, with Gemini `gemini-2.0-flash` as the fallback
- Supabase for sign-in, the database and photo storage

One API route, `src/app/api/rate/route.ts`, does the main work: it sends the photo and prompt to the model, reads the JSON reply, saves it if you are signed in, and returns it to the page. The prompt is in `src/lib/prompts.ts`.

## Run it

```bash
npm install
cp .env.example .env.local
npm run dev
```

Then open http://localhost:3000.

| Variable | Needed |
|---|---|
| `OPENAI_API_KEY` | Yes |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes |
| `GEMINI_API_KEY` | Optional, for the fallback |

`.env.example` also lists `SUPABASE_SERVICE_ROLE_KEY`. Nothing in the app uses it yet, so you can leave it out.

Rating works without any database tables. Saved ratings need `profiles` and `ratings` tables and an `outfits` storage bucket. The SQL for these is not in the repo yet.

## Status and limits

- A small personal project, last changed in April 2026.
- Scores are a language model's opinion. The same photo can score differently each time.
- Each rating is a paid model request, so set spending limits before you deploy your own copy.
- There are no automated tests.
