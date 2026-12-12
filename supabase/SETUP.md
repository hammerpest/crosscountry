# Setting up Supabase for cross country (XC Opt 15)

About 10 minutes. Cost: $0 (free plan). Made-up data only until the principal and ICT approve real names.

The free plan allows only 2 active projects, and swimming and athletics use them. So everything cross country puts in
Supabase starts with `xc_` (tables, functions, the live channel). It can go in the athletics project
(`ccas-athletics-staging`) without changing anything athletics uses, or in a project of its own (Jordan decides).

**In the athletics project:** skip steps 1 and 2 (already done there) and start at step 3.

1. Make the project at https://supabase.com: name `ccas-crosscountry-staging`, region **Asia-Pacific (Sydney)**, plan
   Free. Save the generated database password in your password manager. Do not share it.
2. **Authentication**, then **Sign In / Providers**: turn on **Allow anonymous sign-ins**. Then **Rate Limits**: set the
   anonymous limit to **100**.
3. **SQL Editor**, then **+ New query**: paste all of `supabase/01-setup.sql` and press **Run**. It should say Success.
   It is safe to run again.
4. **SQL Editor**, then **+ New query**: paste all of `supabase/02-parent-results.sql` and press **Run**.
5. **Project Settings**, then **Data API**: copy the **Project URL**. Then **API Keys**: copy the **publishable** key
   (starts `sb_publishable_`). Send both to Claude, or put them in `js/config.js` (`url` and `key`).
   Never use the secret or service_role key.
6. Test PINs while testing (6 digits since XC Opt 15.4): Recorder 111111, Results 222222, Carnival Organiser 999999.
   Change them in Setup, Job PINs, before staff use the app.
7. Load the student list in Setup (paste from the sport list). For now use made-up names only.

Add `?mode=local` to the address for test mode with no Supabase (this device only, made-up data).

## Moving to 6-digit PINs (XC Opt 15.4)

For a project set up before XC Opt 15.4 (4-digit PINs). Do steps 1 to 3 together, in one sitting: once the SQL has run,
the old page's 4-digit keypad cannot sign in until the new page is pushed.

1. **SQL Editor**, then **+ New query**: paste all of the new `supabase/01-setup.sql` and press **Run**. It should say
   Success. Every job moves to its 6-digit test PIN (above). Any PIN changed before is reset to its test PIN too,
   because a 4-digit PIN can no longer be typed. Running it again changes nothing.
2. Push the XC Opt 15.4 page to staging and main straight away, in the same sitting.
3. Sign in with 999999, open Setup, Job PINs, and set new real 6-digit PINs for every job.
