# The Wormhole

**A searchable library of every recipe in the cookbooks you own, tagged by what's in season where you live.**

Most of us own more cookbooks than we can remember. A farmer comes home with a crate of kohlrabi and has no idea which book has a good recipe for it. The Wormhole is a cookbook index built to answer that: *what's in season, and where in my shelves is a recipe for it?*

> This repository is a public description of the project. The application and its data are private.

## The idea

1. **Digitize the shelf.** Scan the books you own, then use OCR (Google Cloud Vision) to turn the pages into text.
2. **Parse into recipes.** Claude reads the OCR text and separates it into individual recipes with titles, ingredients and steps.
3. **Index, don't just archive.** Every recipe gets editorial tags (cuisine, technique, occasion) and a structured ingredient list, with AI-suggested tags that a person approves before they count.
4. **Connect it to the seasons.** A regional produce calendar says what is in season where you live, so the library can answer "what should I cook with this week's harvest?"

## What's built so far

- A web app (Next.js, Supabase with row-level security) with a browsable library, search and dark mode
- A multi-step OCR pipeline with shared job state, so more than one person can scan and process books from different computers
- A human review queue: nothing the AI parses or tags goes in until a person approves it
- "Recipe Detective," which finds the web version of a book recipe, scores how well it matches, and pulls in ingredient data
- A seasonal-availability data model, with a produce-by-region-by-month calendar covering 27 vegetables and 1,620 month-region entries so far
- Support for original or zine recipes alongside book recipes

## Where it's going

- Finish the seasonal calendar and verify its entries against real regional sources
- Browse by produce item: "it's May in the Pacific Northwest, here's asparagus and where to find it in my books"
- Reliable batch tagging across whole books
- A native iPhone and iPad app for use in the kitchen and at the market

## Design principles

- **Human in the loop.** AI suggests, a person approves. Every tag and parsed recipe passes review.
- **Source-aware.** Each recipe and each seasonality fact records where it came from (book, web, AI inference, manual), and inferred data is labeled as inferred.
- **Cost-aware.** Indexing a cookbook costs a few dollars of API usage, and the expensive steps run only when someone asks for them.
- **Documented.** Architecture decisions and a numbered build guide for each step live alongside the code.

## Stack

Next.js 16 · TypeScript · Supabase (Postgres, Auth, Storage) · Python (OCR and parsing scripts) · Google Cloud Vision · Claude API · Modal · Vercel

## About

Built since May 2026 by a two-person team, with Claude Code as an AI pair-programmer.
