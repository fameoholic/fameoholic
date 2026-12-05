![Fameoholic](https://fameoholic.in/logo-horizontal-color.svg#gh-light-mode-only)![Fameoholic](https://fameoholic.in/logo-horizontal-white.svg#gh-dark-mode-only)

**One platform to manage and market every social account.**
Set a target. The platform works toward it.

[fameoholic.in](https://fameoholic.in) — [team@fameoholic.in](mailto:team@fameoholic.in)

## What we are building

Most people running more than one social account are running a mess: one tool for scheduling, another for analytics, a spreadsheet for the agency, and a separate login for every platform. The work that actually moves a number gets whatever time is left over.

Fameoholic puts every account in one place and changes the unit of work. Instead of a calendar you have to keep fed, you set a target, and you keep control of the scope, the budget and the pace.

- **One library** — link an account once and its content arrives here, organised, every post carrying the same promote control
- - **One wallet** — a single balance funds work across every account, and nothing is spent until you set a target
  - - **One set of controls** — whole account, selected posts, or a single post, with budget and pace changeable mid-campaign
   
    - Built for creators, influencers, celebrities, and the agencies and managers around them.
   
    - ## Status
   
    - **Pre-launch.** No published results, customer counts or case studies exist yet, so any figure attributed to Fameoholic did not come from us.
   
    - ## Stack
   
    - - **Site** — Astro, prerendered to static HTML
      - - **Styling** — design tokens, self-hosted Archivo and Inter
        - - **Backend** — Supabase for Postgres, auth, storage and edge functions
          - - **Hosting** — Cloudflare Workers
            - - **CI** — GitHub Actions running build, type check and a crawlability gate
             
              - The marketing site ships zero JavaScript by default and is readable without it. GPTBot, ClaudeBot, PerplexityBot and the social preview bots do not execute JavaScript, and a single-page app serves them an empty root element.
             
              - ## How we ship
             
              - Product repositories are private. Work happens in a development repo and is promoted to a production mirror by a manual, confirmed action that runs the type check, the build and the content gates before anything moves. Cloudflare builds the mirror and publishes it.
             
              - ## Contact
             
              - - General — team@fameoholic.in
                - - Support — support@fameoholic.in
                 
                  - Made in India.
                  - 
