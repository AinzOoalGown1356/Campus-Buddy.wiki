# Use Case Diagram

## Campus Buddy System

The diagram below shows all interactions between the three actors and the Campus Buddy system.
Students interact with every core feature after verifying their university email.
Platform Admins moderate content to keep the platform safe.
Supabase handles all authentication and data storage in the background.

<img width="1020" height="686" alt="DiagramWiki" src="https://github.com/user-attachments/assets/575fdde0-fb24-4f9c-aa3f-f7949eb1e58b" />

---

## Actors

| Actor | Description |
|-------|-------------|
| **Student** | Primary user. Registers with a university email and accesses all four core features after verification. |
| **Platform Admin** | Moderates posted content. Can remove inappropriate listings, events, or study group posts. |
| **Supabase (Auth + DB)** | External system. Handles university email verification, session management, and all data storage. |

---

## Use Cases

### Use Case 1: Register Account
*(Issues: #1, #8, #9, #10, #11, #12)*

Students create an account using their official university email address. The system verifies the domain against a list of supported universities and places the student into their campus-specific network. A profile is created with name, major, academic year, and photo.

**Supported domains:** @gmu.edu, @vt.edu, @virginia.edu, @jmu.edu, @vcu.edu, @wm.edu, @odu.edu

> **Use Case 1a: Verify University Email** `<<includes>>`
> Included automatically by both Register Account and Log In. Supabase checks the submitted email domain against the approved list. Unsupported domains are rejected with a clear error message.

---

### Use Case 2: Log In
*(Issues: #1, #13, #14, #15)*

Students log in using their verified university email and password. Supabase Auth manages the session token. Expired sessions redirect the student back to the login page. Students can log out at any time to clear their session.

---

### Use Case 3: Create Study Group
*(Issues: #2, #18, #19)*

Students create a course-specific study group by providing a course code, group name, meeting time, and location. The group is stored in the database and is immediately visible to other verified students at the same university. Only the creator can edit or delete the group.

---

### Use Case 4: Browse & Join Groups
*(Issues: #2, #18, #20)*

Students browse open study groups filtered to their university. Each listing shows the course code, meeting time, and location. Students can join a group with one click, creating a membership record in the database. Joined groups show a Leave button instead.

---

### Use Case 5: Post Campus Event
*(Issues: #3, #21, #22)*

Students post campus events with a title, description, date, time, and location. Events are visible only to verified students at the same university. The event feed is sorted by date so upcoming events appear first.

---

### Use Case 6: Browse & RSVP Events
*(Issues: #3, #21, #22)*

Students browse upcoming events at their university. Clicking RSVP creates an attendance record in the database and updates the RSVP count on the event card. Students can un-RSVP at any time.

---

### Use Case 7: List Textbook for Sale
*(Issues: #4, #23, #24)*

Students list a textbook for sale by providing a course code, book title, price, and condition. The listing is stored in the database and visible only to verified students at the same university. Sellers can mark a listing as sold once the transaction is complete, hiding it from search results.

---

### Use Case 8: Browse & Contact Seller
*(Issues: #4, #23, #24)*

Students browse textbook listings filtered to their university. Listings can be filtered by course code or price. Clicking a listing shows the seller's profile so the buyer can reach out directly to arrange a meetup.

---

### Use Case 9: Moderate Content
*(Issues: #25)*

Platform Admins review reported posts, events, and listings. Admins can remove any content that violates community guidelines regardless of who posted it. Regular students do not have access to moderation controls — this is enforced by Supabase Row Level Security policies.

> **Use Case 9a: Remove Listing** `<<extends>>`
> Extends Moderate Content. Admin removes a specific listing, event, or study group post. The record is deleted from Supabase and no longer appears in any browse view.

---

## Relationships Summary

| Relationship | Type | Description |
|---|---|---|
| Register Account → Verify University Email | `<<includes>>` | Every registration automatically triggers email domain verification |
| Log In → Verify University Email | `<<includes>>` | Every login automatically triggers email domain verification |
| Remove Listing → Moderate Content | `<<extends>>` | Removing a listing is a specific extension of the general moderation action |
| Create Study Group / Post Campus Event | Generalization | Both are specializations of "Create Content" — a verified student posting something new to the platform |

# Campus Buddy – Deliverable 4 Wiki Sections
 
---
 
## Change Log
 
**Documented changes to requirements, architecture, and design:**
 
The core requirements established in Deliverable 1 remained consistent throughout development. No features were removed from the original backlog. Two architectural changes were identified and accommodated during Sprint 1 and the final sprint:
 
1. **Database schema change (identified during Sprint 1):** The original design stored university name as a plain text field in the profiles table. During implementation we shifted to a normalized universities table with integer foreign keys, which allows email domain validation to query the database directly rather than rely on hardcoded strings in the frontend. This was identified when writing the Supabase schema and accommodated immediately before any profile data was inserted.
2. **Supabase shared account (identified during setup):** Because the free tier of Supabase does not support multiple collaborators on one project, the entire team collaborated on the database schema, RLS policies, and SQL setup under a single shared project account. All schema design decisions were made together before any frontend code was written, and the final schema is committed to the repository as `supabase_setup.sql` and `insert_universities.sql`.
No changes were made to the feature list, user stories, or sprint plan from Deliverable 1.
 
---
 
## Technology Used
 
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
 
---
 
## Contributions and Design Decisions
 
### Work Distribution
 
All database schema design was done collaboratively as a team using a shared Supabase account, since the free tier does not support multi-user project access. Frontend implementation was divided by feature, with each team member responsible for their assigned component(s), the four design diagrams for that feature, and the corresponding GitHub issue.
 
| Team Member | Feature | Source Files | Design Diagrams |
|-------------|---------|-------------|-----------------|
| Shayan Khan | Authentication + Dashboard | `Auth.js`, `App.js`, `Dashboard.js`, `universityThemes.js` | `shayan_1` through `shayan_4` |
| Kayla Suttihprapa | Profile Setup + Profile Edit | `ProfileSetup.js`, `ProfileEdit.js` | `kayla_1` through `kayla_4` |
| Enoch M Ogunfiditimi | Study Group Organizer | `StudyGroups.js` | `enoch_1` through `enoch_4` |
| Aser Eshetu | Campus Events | `CampusEvents.js` | `aser_1` through `aser_4` |
| Noe Flores | Textbook Marketplace | `TextbookMarketplace.js` | `noe_1` through `noe_4` |
 
### Design Decisions
 
**Authentication (Shayan):** The domain validation logic reads from the universities table at runtime rather than hardcoding supported domains in the frontend. This allows new universities to be added by inserting a row in the database without any code changes. The `universityThemes.js` module maps domains to per-university color themes and is imported by Auth, Dashboard, ProfileSetup, and ProfileEdit to maintain visual consistency.
 
**Profile (Kayla):** Profile setup is a separate component that renders immediately after the first login if no profile name exists. This gate is enforced in `App.js` by checking `!profile || !profile.name` before rendering Dashboard. Photo upload to Supabase Storage is optional and fails silently if the avatars bucket is unavailable, preventing the form from being blocked by a missing storage configuration.
 
**Study Groups (Enoch):** Member counts are computed client-side by querying all `study_group_members` rows on load and building a count map, avoiding the need for a server-side aggregation query. The join/leave toggle uses optimistic UI updates — the Set and count map are updated immediately in local state before the Supabase call completes, making the UI feel instant.
 
**Campus Events (Aser):** Events are split into upcoming and past sections using client-side date comparison against `new Date()`. The RSVP toggle follows the same optimistic update pattern as Study Groups. Filtering by All/Mine/RSVPd is implemented as a `useMemo` computed value derived from the events array and rsvps Set.
 
**Textbook Marketplace (Noe):** Listings are split into Available and Sold tabs, each fetched in a parallel `Promise.all` call to minimize load time. The contact seller flow does not require in-app messaging — instead a ContactModal surfaces the seller's university email with a copy button and a `mailto:` link pre-filled with the book title. This avoids the need for a real-time messaging feature while still satisfying the user story.
 
---
 
## Software Reuse
 
### Reused Code and Libraries
 
| Element | Source | Used In | Beneficial? |
|---------|--------|---------|-------------|
| Supabase JS Client (`@supabase/supabase-js`) | [supabase.com/docs](https://supabase.com/docs/reference/javascript) | All components — auth, database queries, storage uploads | Yes — eliminates the need for a custom backend server entirely |
| React hooks (`useState`, `useEffect`, `useMemo`) | React 19 built-ins | All components | Yes — useMemo especially avoids redundant filter/sort recalculations on every render |
| CSS custom properties for theming | Custom pattern adapted from MDN docs | `App.css`, all components via inline `style` props | Yes — a single theme object passed as CSS vars means no prop drilling for colors |
| `Promise.all` for parallel queries | JavaScript standard | `StudyGroups.js`, `CampusEvents.js`, `TextbookMarketplace.js` | Yes — cuts data load time roughly in half vs sequential awaits |
| `navigator.clipboard.writeText` | Web API | `TextbookMarketplace.js` ContactModal | Yes — one line instead of a custom copy implementation |
| `mailto:` href pattern | Standard HTML | `TextbookMarketplace.js` ContactModal | Yes — opens the user's native email client with subject and body pre-filled, no backend needed |
 
### Shared Internal Patterns
 
The optimistic UI update pattern (update local state immediately, then call Supabase) was developed for `StudyGroups.js` and reused identically in `CampusEvents.js`. The modal pattern (overlay div, click-outside-to-close, accent bar, form layout) was written once for `ProfileEdit.js` and reused in `CreateGroupModal`, `PostEventModal`, `PostModal`, and `ContactModal` with minimal variation. The `filtered` useMemo pattern for search + filter + sort was written for `TextbookMarketplace.js` and adapted for `StudyGroups.js` and `CampusEvents.js`.
 
Reuse was beneficial in all cases — it kept component code consistent, reduced bugs from divergent implementations, and made the UI feel cohesive across all four features.
 
---
 
## Implementation Summary
 
| File | Description |
|------|-------------|
| `App.js` | Root component. Manages global session and profile state. Routes between Auth, ProfileSetup, and Dashboard based on auth state. |
| `supabaseClient.js` | Initializes the Supabase JS client with project URL and anon key. Exported and imported by all components. |
| `universityThemes.js` | Maps email domains to university name, colors, gradients, and campus background images. Exported as `UNIVERSITY_THEMES`, `DEFAULT_THEME`, `getThemeFromEmail`, `getThemeFromDomain`. |
| `Auth.js` | Sign up, log in, and forgot password UI. Queries the universities table to validate email domains in real time. Applies per-university theme on email input. |
| `ProfileSetup.js` | Post-registration profile form. Queries universities table to resolve university_id from email domain. Upserts to profiles table. Supports optional avatar upload. |
| `Dashboard.js` | Main landing page after auth. Shows profile summary, university badge, and feature cards. Routes to StudyGroups, CampusEvents, or TextbookMarketplace on card click. |
| `ProfileEdit.js` | Modal for updating name, major, year, and avatar. Updates profiles table via PATCH. Includes password reset via `supabase.auth.updateUser`. |
| `StudyGroups.js` | Full study group feature. Lists groups filtered by university_id. Supports create (modal), join/leave (toggle), delete (owner only), search, and filter tabs. |
| `CampusEvents.js` | Full campus events feature. Lists events filtered by university_id, split into upcoming and past. Supports post (modal), RSVP toggle, delete (owner only), search, and filter tabs. |
| `TextbookMarketplace.js` | Full textbook marketplace. Lists available and sold listings filtered by university_id. Supports post listing (modal with optional image), mark as sold, delete, contact seller (copy email + mailto), search, condition filter, and sort. |
 
---