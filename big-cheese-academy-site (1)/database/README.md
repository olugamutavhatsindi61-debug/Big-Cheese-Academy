# Big Cheese Academy database setup (about 10 minutes)

The database is PostgreSQL on Supabase (free plan is enough).

1. Create a project at supabase.com.
2. Open **SQL Editor**, paste all of `schema.sql` and click **Run**.
3. Open **Project Settings > API**. Copy the **Project URL** and the **anon public** key into `js/config.js`.
   Never use the `service_role` key in the website.
4. Upload the site. New enrolments and tutor applications now appear in **Table Editor**
   (`enrolments`, `tutor_applications`). Applicants\u2019 documents (transcript, matric results, motivation letter, CV) are in **Storage > applications** (private); the file names are in the `*_path` columns.
5. Change the `status` column as you work through them (enrolments: new, contacted, enrolled, declined;
   applications: new, reviewing, interview, accepted, rejected) and use `notes` for your own comments.

Tables: `subjects`, `offerings`, `packages`, `tutors`, `tutor_subjects` (what you offer, readable by the site),
`enrolments`, `tutor_applications` (form submissions, write-only for visitors).
