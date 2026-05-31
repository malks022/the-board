# The Board — AI-Powered Decision Engine

> *"Decision boards work best when they surface tension, not consensus."*

**Live app → [the-board-app.netlify.app](https://the-board-app.netlify.app)**

---

## What is it?

The Board is an AI-powered decision engine that gives you five expert perspectives on any decision or challenge you're facing — career moves, business ideas, life choices, strategy questions, anything.

Instead of going back and forth in your own head, The Board runs a short interview to fully understand your situation, then five AI personas deliberate in parallel and a Chairman delivers a clear, reasoned verdict.

---

## How it works

**1. Interview** — You describe your decision. The Board generates 5 personalised follow-up questions tailored specifically to your situation to build full context.

**2. The Board convenes** — Five expert AI personas analyse your situation simultaneously, each from a completely different angle:

| Persona | Role |
|---------|------|
| 🔬 The Researcher | Evidence-first analysis — what do we actually know? |
| ⚡ The Sceptic | Stress-tests the decision — what could go wrong? |
| 🎯 The Strategist | Long-term view — how does this look in 3 years? |
| 🔧 The Operator | Execution reality — what does this actually take? |
| 💡 The Creative | The third path — what option hasn't been considered? |

**3. The Verdict** — A Chairman synthesises all five perspectives into a peer review, clear options, a bold recommendation, and the deal-breakers to address first.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML, CSS, JavaScript |
| AI | Anthropic Claude API (claude-sonnet-4-5) |
| Backend | Netlify Serverless Functions (Node.js) |
| Hosting | Netlify |
| Fonts | Syne, Instrument Sans, JetBrains Mono (Google Fonts) |

---

## Project Structure

```
the-board/
├── public/
│   ├── index.html        # Full frontend — UI, interview flow, results rendering
│   └── favicon.ico       # Custom B logo favicon
├── netlify/
│   └── functions/
│       └── board.js      # Serverless function — proxies Anthropic API calls
└── netlify.toml          # Netlify build config and redirects
```

---

## Running Locally

### Prerequisites
- Node.js 18+
- Netlify CLI: `npm install -g netlify-cli`
- An Anthropic API key from [console.anthropic.com](https://console.anthropic.com/keys)

### Setup

```bash
# Clone the repo
git clone https://github.com/malks022/the-board.git
cd the-board

# Create a local environment file
echo "ANTHROPIC_API_KEY=your_key_here" > .env

# Start local dev server with functions
netlify dev
```

Then open `http://localhost:8888`

---

## Deploying Your Own Instance

### 1. Fork this repo

### 2. Deploy to Netlify
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

### 3. Add your API key
In your Netlify dashboard:
- Go to **Site configuration → Environment variables**
- Add `ANTHROPIC_API_KEY` with your key from [console.anthropic.com](https://console.anthropic.com/keys)

### 4. Redeploy
Trigger a redeploy and you're live.

> ⚠️ **Your API key is stored as a server-side environment variable and is never exposed to the browser.**

---

## Security

- The Anthropic API key is stored exclusively as a Netlify environment variable
- All API calls are proxied through the serverless function — the key never touches the client
- No user data is stored or logged anywhere
- Each Board session is stateless and private

---

## Roadmap

- [ ] Save and revisit past Board verdicts
- [ ] Share verdict as a link
- [ ] Custom persona selection
- [ ] Native mobile app (iOS & Android via Capacitor)
- [ ] Usage tiers / monetisation

---

## Built By

**Malcolm Fernandes**

Designed, built, and deployed from scratch — including the AI interview engine, serverless backend, and full UI.

---

## License

MIT — free to use, fork, and build on.
