# Example 1 — Software Engineering: Google OAuth sign-in

## Initialization (interview)

User:

> Add Google login to our app.

You:

> 1. Which providers do you want? A) Google only B) Google + GitHub C) Google + email magic link
> 2. What should happen when an existing email-account user signs in with Google? A) link the accounts automatically and keep their role B) block it and require the old login C) create a separate user
> 3. How should sessions be stored? A) JWT cookie B) database sessions
> 4. Where must it work? A) local dev only B) local + staging C) local + staging + production

User:

> 1. A
> 2. A
> 3. A
> 4. C

## 1. Determine — the end goal

> 1. Add Google OAuth sign-in to the Next.js app so that new users can sign up with Google, existing email users are linked automatically while keeping their roles, and the flow works in local, staging, and production with JWT cookie sessions.

## 2. Split + 3. Visualize — level 1

> 1. Add Google OAuth sign-in to the Next.js app so that new users can sign up with Google, existing email users are linked automatically while keeping their roles, and the flow works in local, staging, and production with JWT cookie sessions.
> 1.1 Understand the current auth and user model
> 1.2 Set up Google OAuth credentials
> 1.3 Implement the sign-in flow
> 1.4 Test it
> 1.5 Roll it out

## 3. Visualize — level 2

> ...
> 1.1 Understand the current auth and user model
> 1.1.1 Read the current session handling and middleware
> 1.1.2 Document the users table schema and role field
> 1.2 Set up Google OAuth credentials
> 1.2.1 Create the Google Cloud project and OAuth consent screen
> 1.2.2 Create the OAuth client with redirect URIs for dev and prod
> 1.2.3 Store credentials in `.env` and document them in README
> 1.3 Implement the sign-in flow
> 1.3.1 Install and configure the auth library
> 1.3.2 Add a sign-in page with a Google button
> 1.3.3 Handle account linking by email while preserving the role
> 1.3.4 Add the callback route and JWT session creation
> 1.4 Test it
> 1.4.1 Unit tests for account linking
> 1.4.2 Manual tests
> 1.5 Roll it out
> 1.5.1 Set production environment variables
> 1.5.2 Deploy to staging and verify
> 1.5.3 Deploy to production and monitor

## 3. Visualize — level 3

> ...
> 1.1.1 Read the current session handling and middleware
> 1.1.1.1 Locate the auth middleware and list routes it protects
> 1.1.1.2 Document how JWT cookies are issued, verified, and cleared
> 1.1.2 Document the users table schema and role field
> 1.1.2.1 List columns, constraints, and indexes on the users table
> 1.1.2.2 Identify allowed role values and where roles are checked
> 1.2.1 Create the Google Cloud project and OAuth consent screen
> 1.2.1.1 Create the project and configure consent screen (app name, support email, email/profile scopes)
> 1.2.1.2 Add dev test accounts as test users
> 1.2.2 Create the OAuth client with redirect URIs for dev and prod
> 1.2.2.1 Create the dev client with localhost redirect URIs
> 1.2.2.2 Create the prod client with production-domain redirect URIs
> 1.2.3 Store credentials in `.env` and document them in README
> 1.2.3.1 Add variables to `.env.example` and local `.env`
> 1.2.3.2 Add an auth setup section to README
> 1.3.1 Install and configure the auth library
> 1.3.1.1 Install and pin the package version
> 1.3.1.2 Configure the Google provider with client id/secret and JWT session strategy
> 1.3.2 Add a sign-in page with a Google button
> 1.3.2.1 Build the page layout and button
> 1.3.2.2 Wire the button to `signIn("google")`
> 1.3.3 Handle account linking by email while preserving the role
> 1.3.3.1 Implement the signIn callback lookup by email
> 1.3.3.2 Link the Google sub to the existing user and keep role; create a new user with default role otherwise
> 1.3.4 Add the callback route and JWT session creation
> 1.3.4.1 Implement the callback route handler
> 1.3.4.2 Put user id and role into the JWT and session callbacks
> 1.4.1 Unit tests for account linking
> 1.4.1.1 Test that an existing email user keeps their role
> 1.4.1.2 Test that a new Google user gets the default role
> 1.4.2 Manual tests
> 1.4.2.1 Test new signup, existing sign-in, and logout flows
> 1.4.2.2 Verify protected routes and role-gated pages
> 1.5.1 Set production environment variables
> 1.5.1.1 Add secrets to staging and production env config
> 1.5.1.2 Verify redirect URIs match deployed domains
> 1.5.2 Deploy to staging and verify
> 1.5.2.1 Deploy and run a smoke-test sign-in with a staging account
> 1.5.2.2 Check logs for errors and fix
> 1.5.3 Deploy to production and monitor
> 1.5.3.1 Deploy and smoke-test sign-in in production
> 1.5.3.2 Watch error logs for 24h and record rollback steps

## 4. Visualize — level 4

> ...
> 1.1.1.1 Locate the auth middleware and list routes it protects — read middleware file, list route matchers and handlers
> 1.1.1.2 Document how JWT cookies are issued, verified, and cleared — read token helper and sign-out path
> 1.1.2.1 List columns, constraints, and indexes on the users table — read schema/migrations
> 1.1.2.2 Identify allowed role values and where roles are checked — grep role checks and admin guards
> 1.2.1.1 Create the project and configure consent screen — project name, support email, email/profile scopes
> 1.2.1.2 Add dev test accounts as test users — add the two developer Google accounts
> 1.2.2.1 Create the dev client with localhost redirect URIs — add `http://localhost:3000/api/auth/callback/google`
> 1.2.2.2 Create the prod client with production-domain redirect URIs — add staging and prod callback URLs
> 1.2.3.1 Add variables to `.env.example` and local `.env` — GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, AUTH_SECRET
> 1.2.3.2 Add an auth setup section to README — steps to create credentials and run locally
> 1.3.1.1 Install and pin the package version — add dependency and lockfile entry
> 1.3.1.2 Configure the Google provider and JWT session strategy — provider config plus secret and cookie settings
> 1.3.2.1 Build the page layout and button — accessible button with Google logo, loading state
> 1.3.2.2 Wire the button to `signIn("google")` — click handler and redirect callback URL
> 1.3.3.1 Implement the signIn callback lookup by email — normalize email, look up existing user
> 1.3.3.2 Link the Google sub and keep role; create default-role user otherwise — update provider/sub fields, insert if missing
> 1.3.4.1 Implement the callback route handler — handle code exchange and error redirects
> 1.3.4.2 Put user id and role into the JWT and session callbacks — session callback returns id, email, role
> 1.4.1.1 Test that an existing email user keeps their role — mock user row, assert role unchanged
> 1.4.1.2 Test that a new Google user gets the default role — mock empty lookup, assert created user
> 1.4.2.1 Test new signup, existing sign-in, and logout flows — run the three flows locally
> 1.4.2.2 Verify protected routes and role-gated pages — check anonymous redirect and admin guard
> 1.5.1.1 Add secrets to staging and production env config — set env vars in hosting dashboards
> 1.5.1.2 Verify redirect URIs match deployed domains — compare Google console with deployed URLs
> 1.5.2.1 Deploy and smoke-test sign-in in staging — deploy build and sign in with a staging test account
> 1.5.2.2 Check staging logs for errors and fix — inspect logs, patch, redeploy if needed
> 1.5.3.1 Deploy and smoke-test sign-in in production — deploy build and sign in with a real account
> 1.5.3.2 Watch error logs for 24h and write rollback steps — review logs and document revert procedure

## 5. Repeat — smallest units

Level 4 is the smallest unit for every branch (each leaf is a single file edit, config change, or test run).

## 6. Execution plan

> Step 1 (parallel): 1.1.1.1, 1.1.1.2, 1.1.2.1, 1.1.2.2
> Step 2 (parallel): 1.2.1.1, 1.2.1.2
> Step 3 (parallel): 1.2.2.1, 1.2.2.2, 1.2.3.2
> Step 4 (parallel): 1.2.3.1, 1.3.1.1
> Step 5 (parallel): 1.3.1.2, 1.3.2.1
> Step 6 (parallel): 1.3.2.2, 1.3.3.1
> Step 7 (parallel): 1.3.3.2, 1.3.4.1
> Step 8: 1.3.4.2
> Step 9 (parallel): 1.4.1.1, 1.4.1.2, 1.5.1.1
> Step 10 (parallel): 1.4.2.1, 1.4.2.2, 1.5.1.2
> Step 11: 1.5.2.1
> Step 12: 1.5.2.2
> Step 13: 1.5.3.1
> Step 14: 1.5.3.2
