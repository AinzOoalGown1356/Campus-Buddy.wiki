| Layer | Technology | Role |
|-------|-----------|------|
| UI Framework | React 19 | Component-based frontend, state management with useState/useEffect hooks |
| Auth & Backend | Supabase Auth | Email verification, session management, JWT tokens |
| Database | Supabase PostgreSQL | Stores profiles, universities, study groups, events, textbook listings |
| Storage | Supabase Storage | Profile photo and textbook image uploads (avatars, textbook-images buckets) |
| Data Access Pattern | Repository Pattern (via Supabase JS client) | Each component queries Supabase directly, separating data access from UI logic |
| Design Pattern | Component Composition | Dashboard routes to feature pages; modals are composed into parent components |
| Design Pattern | Observer Pattern | `onAuthStateChange` listens for session changes and triggers profile fetch |
| Design Pattern | Computed State (useMemo) | Filtering and sorting are derived from state rather than stored separately |
| Theming System | CSS custom properties + universityThemes.js module | Per-university color themes applied dynamically based on email domain |
| Version Control | Git + GitHub | Source control, issue tracking, project board, wiki |