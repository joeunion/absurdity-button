# Technical Plan: The Absurdity Button

## Tech Stack

**Next.js** - A React-based web framework that handles both frontend and backend
- Frontend: React components for the button and display area
- Backend: API route to call the AI service securely
- Why: Keeps API key secure on the server, easy to deploy, all in one codebase

**AI Service: Claude API (Anthropic)**
- Why: Great at creative, absurd content generation
- Alternative: OpenAI API if you prefer (both work similarly)

**Styling: Tailwind CSS**
- Why: Makes it easy to create a clean, modern UI quickly
- The button needs to be big, red, and compelling—Tailwind makes this simple

**Deployment: Vercel**
- Why: Made by the Next.js team, deploys in minutes, free tier is generous

## Project Structure

```
claude_code_101/
├── src/
│   ├── app/
│   │   ├── page.js          # Main page (the button + display)
│   │   ├── layout.js        # Root layout
│   │   └── api/
│   │       └── generate/
│   │           └── route.js # Backend API route that calls Claude
│   └── components/
│       └── AbsurdityButton.js # The button component
├── .env.local               # API key stored here (never committed)
├── .gitignore               # Makes sure .env.local isn't committed
├── package.json             # Project dependencies
└── docs/                    # Your spec and plans
```

## How It Works

### 1. User Interaction (Frontend)
- User sees the big red button on `page.js`
- When they click it, the button component triggers an API call to our own backend

### 2. API Call to Our Backend
- Frontend calls `/api/generate` (our Next.js API route)
- This happens on our server, not in the user's browser
- Why: Keeps the Claude API key secret and secure

### 3. Generate Absurd Content (Backend)
- `route.js` receives the request
- Randomly picks a category (fake product, band name, startup pitch, conspiracy theory)
- Sends a prompt to Claude API asking for absurd content in that category
- Claude API returns the generated text

### 4. Display to User (Frontend)
- Backend sends the generated content back to the frontend
- Frontend displays it below the button
- User can click again for more absurdity

## APIs & External Services

### Claude API (Anthropic)
**What it does**: Generates creative, absurd text based on prompts we send

**How to get access**:
1. Sign up at console.anthropic.com
2. Get an API key from the dashboard
3. Store it in `.env.local` file as `ANTHROPIC_API_KEY=your_key_here`

**Authentication**: API key sent in request headers
- We'll use the official `@anthropic-ai/sdk` package
- Key goes in Authorization header automatically when configured

**Rate limits**: Free tier has limits, but plenty for personal use
- If you hit limits, the API returns an error and we can handle it gracefully

**Cost**: Pay-as-you-go, but very cheap for small personal projects
- Each button press costs fractions of a cent

**Security**:
- API key stored in `.env.local` (environment variable)
- `.env.local` is in `.gitignore` so it never gets committed to git
- Only the backend can access this key—browser never sees it
- When we deploy, we'll add the key to Vercel's environment variables

### Random Category Selection
- We'll define categories in code: `['product', 'band', 'startup', 'conspiracy']`
- Pick one randomly on each button press
- Send category-specific prompts to Claude

## Data Storage

None needed! Each button press generates fresh content. Nothing is saved between sessions or button presses. The app is completely stateless.

## Deployment

### Vercel
**What it is**: A hosting platform that runs your app on the internet

**Why Vercel**:
- Built for Next.js (made by the same company)
- Deploy by connecting your GitHub repo
- Automatically rebuilds when you push code
- Free tier is great for personal projects

**How it works**:
1. Push your code to GitHub
2. Connect your GitHub repo to Vercel
3. Add `ANTHROPIC_API_KEY` to Vercel's environment variables (in settings)
4. Vercel builds and deploys your app
5. You get a public URL like `absurdity-button.vercel.app`

**Environment variables in production**:
- Just like we use `.env.local` for development (running on your computer)
- We'll add the same API key to Vercel's environment variable settings
- This keeps the key secure in production too

## Development Workflow

1. **Setup**: Install Node.js, create Next.js project, install dependencies
2. **Get API key**: Sign up for Claude API, get key, add to `.env.local`
3. **Build frontend**: Create the button and display components
4. **Build backend**: Create the `/api/generate` route that calls Claude
5. **Test locally**: Run on `localhost:3000`, press button, see absurdity
6. **Fix bugs**: Test edge cases, handle errors gracefully
7. **Deploy**: Push to GitHub, connect to Vercel, add environment variables, go live

## Error Handling

What could go wrong and how we'll handle it:
- **API key missing/invalid**: Show error message, don't break the app
- **API rate limit hit**: Show friendly message: "Too many button presses! Try again in a minute."
- **Network issues**: Show "Couldn't reach the AI service. Check your connection."
- **Slow API response**: Show loading state while waiting (spinner or text like "Generating absurdity...")

## Summary

Simple architecture: A frontend button triggers a backend API call, which asks Claude for absurd content, then displays it. The key insight is keeping the API key on the backend (server-side) so it stays secure. Everything else is straightforward—click button, get nonsense, repeat.
