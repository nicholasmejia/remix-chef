# RemixChef  
A Next.js + Supabase Recipe Remixing and Cooking Technique Platform

RemixChef is a recipe-sharing platform built with **Next.js** and **Supabase** that emphasizes structured cooking techniques, culinary science, and remix-based competition. Users can create recipes, interact socially, categorize by rich metadata, and compete in remix challenges powered by technique-based recipe structures.

---

# 📘 Overview

## Product Summary
RemixChef allows users to:
- Create and share recipes  
- Interact through likes, comments, and bookmarks  
- Categorize recipes using structured tags and technique metadata  
- Participate in competitive remix contests  
- Build toward a future “recipe remix engine” that analyzes compatibility between recipes based on technique and ingredient science  

Backend and authentication are powered by **Supabase**, and the full-stack frontend/backend is powered by **Next.js**.

## Core Value Proposition
- Technique-centric data modeling  
- Structured metadata for chemical reactions, prep methods, temperatures, etc.  
- Quantified social interactions  
- A remix engine foundation enabling future AI/ML features  
- Competitive judging and recipe remix contests  

---

# 🎯 Goals & Objectives

## Primary Goals
- Provide a high-quality recipe creation and discovery platform.
- Emphasize cooking techniques and scientific methodology.
- Track user interactions for ranking and discovery.
- Establish the data foundation for an algorithmic “remix compatibility” system.
- Enable competitive remix contests and user rankings.

## Secondary Goals
- Foster a vibrant cooking community.
- Encourage creativity through remixing.
- Support long-term cooking skill development.

---

# 👤 User Personas

### Casual Cook
Wants quick recipes, simple discovery, and bookmarking.

### Hobby Chef
Values detailed steps and technique explanations.

### Culinary Scientist
Focuses on chemical reactions, temperature curves, and precision.

### Competitor
Participates in remix contests, cares about rankings and feedback.

---

# ⚙️ Functional Requirements

## 1. Authentication & User Profiles
Powered by Supabase Auth:
- Email/password and OAuth sign-in  
- User profile with: username, bio, avatar  
- Dashboard with:
  - User’s recipes  
  - Bookmarks  
  - Contest history  
  - Interaction statistics  

---

## 2. Recipe Creation & Management

### Core Fields
- Title  
- Description  
- Images  
- Ingredients list  
- Step-by-step instructions  

### Categorization Tags
- Dish type  
- Cultural style  
- Ingredients  
- Diet type  
- Cooking technique(s)  

### Technique Metadata (Key Platform Feature)
- Ingredient preparation (julienne, marination, etc.)  
- Chemical reactions (Maillard, emulsification, etc.)  
- Critical temperatures and time requirements  
- Required tools  
- Difficulty rating  
- Recipe “signature hash” for remixing (future feature)

### Publishing Features
- Draft mode  
- Private or public visibility  
- Edit/delete capability for recipe owners  

---

## 3. Social Interactions

Users can:
- Like  
- Comment  
- Bookmark  
- Share via public URLs  

All interactions are:
- Quantified  
- Timestamped  
- Tied to recipe and user statistics  

---

## 4. Search, Tags, & Discovery

### Users can search or filter by:
- Keyword  
- Ingredient  
- Technique  
- Cultural style  
- Dish type  

### Discovery Views
- Trending recipes  
- Newest recipes  
- (Future) Personalized recommendations  

---

## 5. Remix Engine Foundations (Phase 1)

Data requirements collected early:
- Ingredient metadata  
- Technique metadata  
- Prep methods  
- Chemical process tags  
- Temperature/time curves  
- Versioned “recipe signature” objects  

These allow a future ML-based:
- “Compatibility score”  
- “Remix potential” metric  

---

## 6. Remix Contest System

### Contest Structure
- Contests are based on a “base recipe”
- Users create remix variations using a “fork recipe” flow
- Contest pages show:
  - Base recipe  
  - Rules  
  - Deadlines  
  - Voting/judging methods  

### Judging Modes
1. **Judges Panel**
   - Scores for:
     - Flavor  
     - Technique  
     - Creativity  

2. **Community Voting**
   - Weighted likes  
   - Bookmark influence  
   - Direct votes (if enabled)  

### Contest Output
- Leaderboard  
- Final score per submission  
- Time-stamped judge feedback  

---

# 🗄 Database Schema (Simplified)

## `users`
- id  
- username  
- bio  
- avatar_url  
- created_at  

## `recipes`
- id  
- user_id  
- title  
- description  
- photo_url  
- ingredients (JSON)  
- steps (JSON)  
- tags (ARRAY)  
- techniques (JSON)  
- prep_methods (JSON)  
- chemistry (JSON)  
- temperatures (JSON)  
- parent_recipe_id (nullable for remixes)  
- created_at  

## `interactions`
- id  
- user_id  
- recipe_id  
- type (`like`, `bookmark`, `comment`)  
- comment_text  
- created_at  

## `contests`
- id  
- title  
- base_recipe_id  
- scoring_method  
- start_date  
- end_date  

## `contest_submissions`
- id  
- contest_id  
- submitted_by_user  
- recipe_id  
- final_score  
- created_at  

## `judges_scores`
- id  
- submission_id  
- judge_id  
- score_flavor  
- score_technique  
- score_creativity  
- created_at  

---

# 🔄 User Flows

## Recipe Creation
1. User opens Create Recipe  
2. Enters metadata and technique details  
3. Uploads images  
4. Publishes  

## Recipe Interaction
1. User opens a recipe  
2. Likes, bookmarks, or comments  
3. Interaction counters update  

## Contest Entry
1. User selects a contest  
2. Forks the base recipe  
3. Edits recipe to create remix  
4. Submits remix  
5. Contest leaderboard updates  

---

# 🧱 Technical Architecture

## Frontend
- Next.js (App Router)
- React Server Components
- Server Actions for backend operations
- TailwindCSS or shadcn/ui

## Backend
- Supabase:
  - Auth  
  - PostgreSQL  
  - Storage  
  - Edge Functions  

## Hosting
- Vercel (frontend + serverless)
- Supabase Cloud

---

# 📈 Analytics & Metrics

### Platform Metrics
- DAU / WAU  
- Recipe interaction rates  
- Contest participation  
- Bookmark-to-like ratios  
- Time-to-first-interaction  

### Content Quality Metrics
- Engagement velocity  
- Community scoring  
- Future: remix compatibility matrix  

---

# 🧭 Roadmap

## Phase 1 — MVP
- Auth  
- Recipe CRUD  
- Interactions  
- Tags + basic search  

## Phase 2
- Technique metadata  
- Advanced filtering  
- Recipe signature generation  

## Phase 3
- Remix contest system  
- Forking & scoring  
- Leaderboards  

## Phase 4
- AI-powered remix engine  
- Compatibility scoring  
- Flavor/technique synergy suggestions  

---

# 📄 License
MIT License (or specify your own)

---

# 🤝 Contributing
Pull requests welcome. Please open an issue first for major changes.

---

# 📬 Contact
For questions, suggestions, or contributions, feel free to open an issue or reach out!

