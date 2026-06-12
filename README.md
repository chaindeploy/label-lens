# LabelLens

LabelLens is a standalone proof-of-concept for AI-assisted alcohol label review. It helps a compliance agent upload label artwork, extract readable label text, compare that text against an application record, review field-by-field results, and persist submitted labels in a shared queue.

Production deployment:

https://label-lens-henna.vercel.app

Original take-home prompt:

https://github.com/treasurytakehome-rgb/instructions/blob/main/README.md

## Requirements Covered

The take-home prompt asked for a working prototype that helps agents verify alcohol labels against application data, with special attention to speed, ease of use, batch workflows, warning-statement exactness, and clear documentation.

| Requirement / stakeholder need | Implementation |
| --- | --- |
| Standalone proof of concept, no COLA integration | Built as an independent Next.js app with local OCR, API routes, and optional cloud services. |
| Check common TTB label fields | Checks brand name, class/type, alcohol content, net contents, producer/bottler, country of origin, and government warning. |
| Handle sample-style distilled spirits labels | Includes sample Old Tom labels plus support for real uploaded images. |
| Exact government warning check | Uses the required 27 CFR 16.21 text and treats casing/wording mismatches as failures. |
| Results in about 5 seconds for routine checks | Deterministic matching runs locally and quickly after OCR text is available. OCR time depends on image size and browser performance. |
| Simple agent-friendly workflow | Review and guidance tabs, obvious upload zone, editable extracted text, large decision cards, field-by-field details, and visible queue status. |
| Shared review queue | Uploaded labels appear in one queue and can be reviewed row by row. |
| AI help for imperfect images | Manual AI Review sends the selected image to OpenRouter/Gemini and reruns the deterministic matcher on AI-extracted text and structured fields. |
| Persist submitted labels | Supabase stores submitted label records and image previews so all users see the same queue after refresh. |
| Deployed URL | Deployed on Vercel at the production URL above. |
| README with setup, tools, assumptions | This document covers local setup, deployment, services, architecture, and tradeoffs. |

## Features

- Upload PNG, JPG, WebP, BMP, and GIF label images.
- Reject PDFs and unsupported file types at intake.
- Run OCR in the browser with Tesseract.js.
- Edit OCR text manually before verification.
- Run deterministic compliance checks against application fields.
- Return Pass, Needs Review, or Fail with confidence, processing time, matched fields, and an agent note.
- Persist submitted labels to a shared Supabase-backed queue with no login requirement.
- Store compressed image previews in Supabase Storage.
- View selected label images in the right panel.
- Open label images in a zoomable modal with zoom in, zoom out, slider, reset, close, backdrop close, and Escape close.
- Run optional AI image review through OpenRouter.

## Tech Stack

- **Next.js App Router**: application shell, API routes, production build.
- **React**: client-side queue, form, review, modal, and interaction state.
- **TypeScript**: shared data models and stricter API/UI contracts.
- **CSS**: custom responsive layout and controls in `src/app/globals.css`.
- **Tesseract.js**: browser-side OCR for image uploads.
- **OpenRouter**: server-side AI image analysis fallback.
- **Gemini model via OpenRouter**: default model is `google/gemini-3.5-flash`.
- **Supabase Postgres**: shared submitted-label queue.
- **Supabase Storage**: compressed public label image previews.
- **Vercel**: hosting, serverless API routes, and environment variables.
- **pnpm**: package manager.

## How It Works

1. **Application fields**
   The agent enters the application record: brand name, class/type, alcohol content, net contents, producer/bottler, and country.

2. **Upload**
   The agent uploads one or more label images. The app rejects PDFs and unsupported file types. New uploads do not inherit demo/sample application data.

3. **OCR**
   OCR runs in the browser through `src/lib/ocr-client.ts`. The Tesseract worker and core assets are served from `public/ocr`. English traineddata is loaded from the Tesseract traineddata host on first use.

4. **Editable extracted text**
   OCR output is placed into the extracted text editor. Agents can correct OCR mistakes before verification.

5. **Verification**
   `src/lib/compliance.ts` runs deterministic checks against the current application fields. The AI model does not make the final compliance decision.

6. **AI Review**
   The AI Review button sends the selected image through `src/app/api/ai-review/route.ts`. The server calls OpenRouter, parses structured JSON, extracts visible label text and structured fields, then feeds that better read back through the deterministic matcher so the displayed rating can be updated.

7. **Persistence**
   `src/app/api/submissions/route.ts` saves submitted labels to Supabase. The browser never receives the Supabase service role key. Uploaded image previews are compressed in the browser and saved to the `label-images` bucket.

8. **Image review**
   Selecting a row shows the selected image in the right panel. Clicking the image or row thumbnail opens the zoomable image modal.

## Project Structure

```text
src/app/
  api/ai-review/route.ts       Server route for OpenRouter image review
  api/submissions/route.ts     Server route for Supabase persistence
  globals.css                  App layout and component styling
  page.tsx                     App entry page

src/components/
  label-review-app.tsx         Main client application

src/lib/
  ai-review.ts                 AI response types
  compliance.ts                Deterministic field checks
  ocr-client.ts                Browser OCR integration
  samples.ts                   Demo sample data
  submissions.ts               Shared persistence types
  supabase-server.ts           Server-only Supabase client

public/ocr/                    Tesseract worker/core assets
supabase/schema.sql            Supabase table and storage bucket setup
```

## Local Setup

Prerequisites:

- Node.js 20+ recommended
- pnpm
- Optional: Supabase project for persistence
- Optional: OpenRouter API key for AI Review

Install dependencies:

```bash
pnpm install
```

Create a local env file:

```bash
cp .env.local.example .env.local
```

Fill in the values you want to use:

```bash
OPENROUTER_API_KEY=...
OPENROUTER_MODEL=google/gemini-3.5-flash
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_SERVICE_ROLE_KEY=...
SUPABASE_LABEL_IMAGE_BUCKET=label-images
```

Run locally:

```bash
pnpm dev
```

Open:

```text
http://localhost:3000
```

Run quality checks:

```bash
pnpm lint
pnpm build
```

## Supabase Setup

1. Create a Supabase project.
2. Open the Supabase SQL editor.
3. Run:

```sql
-- See supabase/schema.sql
```

The schema creates:

- `public.label_submissions`
- `label_submissions_created_at_idx`
- public `label-images` storage bucket

The app uses the service role key only inside server-side Next.js API routes. Do not expose `SUPABASE_SERVICE_ROLE_KEY` as a `NEXT_PUBLIC_*` variable.

### Stored Data

Each submitted label stores:

- file name
- brand display value
- extracted label text
- public image preview URL/path
- OCR status, progress, message, and confidence
- AI review status, message, confidence, and structured result
- application fields as JSON
- deterministic analysis result as JSON
- created timestamp

Image previews are compressed before upload. The original browser file is used for OCR and AI Review during the active session but is not stored as the original full-resolution file.

## OpenRouter Setup

AI Review is optional. Without `OPENROUTER_API_KEY`, OCR and deterministic verification still work.

Required variables:

```bash
OPENROUTER_API_KEY=...
OPENROUTER_MODEL=google/gemini-3.5-flash
```

The OpenRouter key is read only by `src/app/api/ai-review/route.ts`. The browser calls the local API route, not OpenRouter directly.

## Deploying to Vercel

### Option 1: Git Integration

1. Push the repository to GitHub.
2. Import it into Vercel as a Next.js project.
3. Use the default project root.
4. Set the build command:

```bash
pnpm build
```

5. Set the install command:

```bash
pnpm install
```

6. Add production environment variables in Vercel:

```bash
OPENROUTER_API_KEY=...
OPENROUTER_MODEL=google/gemini-3.5-flash
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_SERVICE_ROLE_KEY=...
SUPABASE_LABEL_IMAGE_BUCKET=label-images
```

7. Run `supabase/schema.sql` in Supabase before testing persistence.
8. Deploy.

### Option 2: Vercel CLI

Install and link the project:

```bash
pnpm exec vercel link
```

Add environment variables:

```bash
pnpm exec vercel env add OPENROUTER_API_KEY production
pnpm exec vercel env add OPENROUTER_MODEL production
pnpm exec vercel env add SUPABASE_URL production
pnpm exec vercel env add SUPABASE_SERVICE_ROLE_KEY production
pnpm exec vercel env add SUPABASE_LABEL_IMAGE_BUCKET production
```

Deploy to production:

```bash
pnpm exec vercel deploy --prod
```

Force a fresh production build when needed:

```bash
pnpm exec vercel deploy --prod --force
```

## Environment Variables

| Variable | Required | Scope | Purpose |
| --- | --- | --- | --- |
| `OPENROUTER_API_KEY` | Optional | Server only | Enables AI Review. |
| `OPENROUTER_MODEL` | Optional | Server only | Model id, defaulting to `google/gemini-3.5-flash`. |
| `SUPABASE_URL` | Optional | Server only | Supabase project URL. Required for shared persistence. |
| `SUPABASE_SERVICE_ROLE_KEY` | Optional | Server only | Server-side key for Postgres and Storage access. Never expose publicly. |
| `SUPABASE_LABEL_IMAGE_BUCKET` | Optional | Server only | Storage bucket name. Defaults to `label-images`. |
| `NEXT_PUBLIC_SITE_URL` | Optional | Public | Used as OpenRouter HTTP referer when set. |

## API Routes

### `POST /api/ai-review`

Accepts a base64 image data URL, application fields, file metadata, and OCR text. Returns structured AI-extracted text and concerns. The deterministic matcher reruns on the result client-side.

### `GET /api/submissions`

Loads the shared submitted-label queue from Supabase.

### `POST /api/submissions`

Creates or upserts a submitted label and optional compressed image preview.

### `PATCH /api/submissions`

Updates OCR, AI Review, application, text, and analysis state for an existing submitted label.

## Validation Behavior

The matcher checks:

- Brand name: loose token/case/punctuation tolerant match.
- Class/type: loose token/case/punctuation tolerant match.
- Alcohol content: numeric percentage comparison.
- Net contents: mL/L normalization.
- Producer/bottler: loose token/case/punctuation tolerant match.
- Country of origin: loose token/case/punctuation tolerant match.
- Government warning: exact normalized text check against the required 27 CFR 16.21 warning text.

The app returns:

- `Pass`: no errors or warnings.
- `Needs Review`: one or more non-critical errors/warnings.
- `Fail`: critical government warning error.

## UX Notes

- The app starts with blank application fields and no selected row.
- Shared submitted labels load into the queue but do not auto-fill the intake form.
- The sample dataset loads only when the agent clicks `Load Sample`.
- Real uploads do not inherit sample application values.
- AI Review is manual, not automatically triggered on upload.
- Clicking a row restores that row's stored application fields for review.
- Clicking a thumbnail or selected image opens a zoomable modal.

## Tradeoffs and Limitations

- This is a prototype, not a legal approval system.
- It does not integrate with COLA.
- It rejects PDFs because Tesseract.js does not directly OCR PDF files in this setup.
- OCR accuracy varies with image quality, glare, angle, and resolution.
- The AI pass is optional and depends on outbound access to OpenRouter.
- The prototype checks warning text content and casing, but it cannot prove visual bold styling from plain text.
- The shared queue has no authentication by design, so all users can see submitted labels.
- Supabase stores compressed image previews, not the original full-resolution upload.
- For a government production environment, traineddata and AI endpoints should be reviewed against network, retention, security, and compliance requirements.

## Troubleshooting

### `Supabase schema is not installed yet`

Run `supabase/schema.sql` in the Supabase SQL editor, then refresh the app.

### Submitted labels remain local

Check that these Vercel/local env vars are set:

```bash
SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY
SUPABASE_LABEL_IMAGE_BUCKET
```

Also confirm the `label_submissions` table and `label-images` bucket exist.

### AI Review returns a configuration error

Set:

```bash
OPENROUTER_API_KEY
OPENROUTER_MODEL
```

### OCR is slow or fails

Use a smaller, clearer image. For production, consider replacing `src/lib/ocr-client.ts` with an approved OCR provider such as Azure AI Vision, AWS Textract, or another internal model endpoint.

## Useful Commands

```bash
pnpm install
pnpm dev
pnpm lint
pnpm build
pnpm start
pnpm exec vercel deploy --prod
```

## Security Notes

- `.env*` files are ignored by git.
- Never commit API keys or Supabase service role keys.
- Rotate any service role key that has been pasted into chat, logs, or screenshots.
- The browser never receives the Supabase service role key.
- OpenRouter and Supabase calls go through server-side Next.js routes.
