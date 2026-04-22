Documented changes to requirements, architecture, and design:
The core requirements established in Deliverable 1 remained consistent throughout development. No features were removed from the original backlog. Two architectural changes were identified and accommodated during Sprint 1 and the final sprint:

Database schema change (identified during Sprint 1): The original design stored university name as a plain text field in the profiles table. During implementation we shifted to a normalized universities table with integer foreign keys, which allows email domain validation to query the database directly rather than rely on hardcoded strings in the frontend. This was identified when writing the Supabase schema and accommodated immediately before any profile data was inserted.


Supabase shared account (identified during setup): Because the free tier of Supabase does not support multiple collaborators on one project, the entire team collaborated on the database schema, RLS policies, and SQL setup under a single shared project account. All schema design decisions were made together before any frontend code was written, and the final schema is committed to the repository as supabase_setup.sql and insert_universities.sql.

No changes were made to the feature list, user stories, or sprint plan from Deliverable 1.