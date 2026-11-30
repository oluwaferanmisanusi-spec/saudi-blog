@AGENTS.md

# Project notes

A marketing website and blog for a Saudi Arabia e-Visa service. Built with Next.js 16 (App Router), React 19, TypeScript and Tailwind CSS 4. Blog content comes from Sanity CMS. Hosted on Netlify.

## Project map

- `app/` — pages (home, about, contact, blog, blog post)
- `app/component/` — reusable UI components
- `app/lib/sanity/` — Sanity client, GROQ queries and image URL helper
- `app/studio/schemaTypes/` — the post schema editors fill in (keep it in sync with the hosted Sanity Studio)

## Content rules

- Blog posts come from Sanity. Never hard-code blog content in components.
- Editors publish from the hosted Sanity Studio, so every change must keep working without a developer.
- A post's layout is set by `postType`: `"long"` → `LongFormPost` (with sticky table of contents), `"short"` → `ShortFormPost`.
- Add new GROQ queries to `app/lib/sanity/queries.ts`, and build image URLs with `urlFor()` from `app/lib/sanity/image.ts`.

## Design rules

- Match the Figma design. Don't invent new spacing, colours or fonts.
- Font: DM Sans (`--font-dm-sans`). Colours: `brand-primary` and `brand-secondary` from `app/globals.css`.
- Use the existing responsive breakpoints (`max-sm`, `max-md`, `max-lg`, `max-xl`) and the page padding pattern `px-[8.125rem] max-xl:px-[5rem] max-sm:px-[2rem]` inside `max-w-[1400px]`.

## Code conventions

- Fetch data in server components. Add `"use client"` only to interactive parts.
- Blog search, topic filters and page number must stay in the URL (`q`, `category`, `page`) so views stay shareable and the back button works.
- Keep the loading state (`SearchContext` + `PostsSkeleton`) working when changing search or filters.
- `params` and `searchParams` are Promises in Next.js 16. Always `await` them.

## Safety

- Never commit `.env.local` or Sanity tokens. Required env vars: `NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET`.

## Before saying work is done

- Run `npm run lint` and `npm run build` and fix any errors.
- Check the change at phone and desktop widths.
