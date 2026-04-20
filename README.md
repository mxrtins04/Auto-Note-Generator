# Concept Note Generator

A Spring Boot app that turns raw learning material into quick-reference notes for Java/Spring Boot concepts.

## Running locally

**Prerequisites:** Java 17+, Maven

```bash
# Set your Anthropic API key
export ANTHROPIC_API_KEY=sk-ant-...

# Run
mvn spring-boot:run
```

Then open http://localhost:8080

## Deploying to Railway

1. Push this project to a GitHub repo

2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub repo

3. Select your repo

4. Add the environment variable:
   - Key: `GEMINI_API_KEY`
   - Value: your Gemini API key (get one free at aistudio.google.com)

5. Railway auto-detects Maven and builds it. Done.

## How to use

1. Paste text from any article, Baeldung post, Spring docs page, or tutorial into the textarea
2. Optionally name the concept (e.g. "JPA Specifications")
3. Hit **Generate note**
4. Get back a structured note with:
   - What it is
   - When to use it
   - Maven dependency (if applicable)
   - Implementation steps
   - Core code pattern
   - Gotchas
   - Mental hook (analogy to jog your memory)
5. Hit **Copy as markdown** to paste into Notion, Obsidian, etc.

## Getting an Anthropic API key

1. Go to https://console.anthropic.com
2. Sign up / log in
3. API Keys → Create Key
4. Copy it and set it as `ANTHROPIC_API_KEY`
# Auto-Note-Generator
