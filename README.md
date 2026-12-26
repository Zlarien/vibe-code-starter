# Vibe Code Starter

A command line tool that turns a one-line app idea into a coding prompt, a stack list and ordered build steps, for beginners.

```console
$ npm start --silent -- "An app that helps freelancers send invoices automatically"
{
  "idea": "An app that helps freelancers send invoices automatically",
  "targetAudience": "Beginner vibe coders",
  "perfectPrompt": "You are a senior product engineer and pragmatic startup CTO.\n\nTask: Build ...",
  "recommendedStack": [ "Next.js 15", "TypeScript", "Tailwind CSS", "Supabase", "Vercel", "PostHog" ],
  "orderedSteps": [ "Define the smallest useful version (MVP) and one measurable user outcome.", ... ],
  "monetization": { "freePlan": "Free tier with ads", "proPlan": "€7/month Pro (...)" }
}
```

🇫🇷 Un outil en ligne de commande : vous décrivez une application en une phrase, il rend un prompt de code, une liste de technologies et des étapes dans l'ordre.

## Try it

Node.js 20 or later, no dependency to install. Same commands on Windows and Linux.

```bash
git clone https://github.com/Zlarien/vibe-code-starter.git
cd vibe-code-starter
npm start --silent -- "A community app for beginner coders"
```

It prints JSON like the block above. Paste `perfectPrompt` into Cursor, Lovable or Bolt.

## How it works

No AI model is called: the prompt is a text template, and the stack is picked by keyword matching.

```mermaid
flowchart LR
  A[One-line idea] --> B[cli.js]
  B --> C[Input checks]
  C --> D[Keyword match on stack]
  D --> E[Prompt template]
  E --> F[JSON output]
```
Read first: [src/index.js](src/index.js), [src/cli.js](src/cli.js), [test/generator.test.js](test/generator.test.js).

## Tests

```console
$ npm test
ℹ tests 3
ℹ pass 3
ℹ fail 0
```

## Limits

- Keywords match inside words: "An email reminder for my garden" gets the AI stack because "email" contains "ai".
- The audience (beginners) and the pricing in the prompt (free with ads, or 7 € per month) are fixed in the code.
- The eight build steps are the same for every idea, and the prompt is in English.
