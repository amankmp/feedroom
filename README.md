# Feedroom

A creator studio that brings planning, scripts, visual prompts, reference images, video drafts, and performance review into one workspace.

## Run locally

1. Open the project in VS Code.
2. Run `npm install`.
3. Start the API with `npm run api`.
4. Start Vite in a second terminal with `npm run dev`.

## Agent services

The protected API connects Claude for scripts, prompts, and analysis; Gemini for reference image generation; and HeyGen for video rendering. Add credentials to a local `.env` file or to Render environment variables. Never commit real API keys.

Copy `.env.example` to `.env` and set the required API credentials and Feedroom login values. Social account OAuth and automated platform publishing still require account integrations.
