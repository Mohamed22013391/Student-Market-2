# Student MarketPlace: student peer-to-peer marketplace

A web app where students buy and sell items with each other. Staff moderate listings.

- **Frontend:** React (Vite) and React Router
- **Backend and database:** Supabase (Postgres database, login, photo storage, live chat)
- **No separate server to run.** The security rules live in the database (see `supabase/schema.sql`).

## Features

- Student, staff and admin login, student sign-up (optional university-email check)
- Forgot password: get an email link and choose a new password
- Browse items with search, category filter and price sorting
- Sell an item with a photo
- My listings: edit, mark as sold or delete
- Message the seller (chat updates live, no refresh needed)
- Help chatbot: answers FAQs and finds items ("find a bike under 150")
- Staff moderation: reports queue, remove any listing
- Guests can browse and search without an account (sellers stay hidden)
- Graduation Sale: graduating students add a moving-out date, and buyers see those items first
- Saved items: a private list for each student
- Seller ratings: 1 to 5 stars and a review, after the seller has replied in chat
- Admin page: user and item totals, change roles, suspend accounts
- Clean light design, works on phones

## User types

| User | Can do |
|---|---|
| Guest | Browse and search items |
| Student | Buy, sell, save, message, report, rate sellers |
| Staff | Review reports, remove listings and reviews |
| Admin | Everything staff can do, plus manage users and see totals |

## Run it on your computer

1. Install Node.js (version 18 or newer) from nodejs.org.
2. Create a free project at supabase.com.
3. In Supabase, open **SQL Editor**, paste all of `supabase/schema.sql` and run it.
   (Already ran the Day 1 schema? Run `supabase/upgrade_from_day1.sql` instead.)
   Then run `supabase/add_unread_notifications.sql` once (unread message counts), and
   `supabase/upgrade_admin_guest_saved_ratings.sql` (admin, guests, saved items, ratings),
   and last `supabase/add_graduation_sale.sql` (Graduation Sale).
4. In Supabase, open **Authentication > Providers > Email** and turn off **Confirm email** while testing.
   For password reset links, also open **Authentication > URL Configuration**, set **Site URL** to
   `http://localhost:5173` and add `http://localhost:5173/` under **Redirect URLs**.
5. In Supabase, open **Project Settings > API** and copy the Project URL and the anon public key.
6. In this folder, copy `.env.example` to `.env` and paste the two values.
7. Run:

```
npm install
npm run dev
```

8. Open the address it prints (usually http://localhost:5173).

## Make the first admin

The first admin cannot be created from the app. Sign up normally, then run this in the
Supabase SQL Editor (use your own email):

```sql
update public.profiles set role = 'admin'
  where id = (select id from auth.users where email = 'you@university.edu');
```

Log out and log in again using the **Admin** tab. After that, use the Admin page to make
other people staff or admin.

## Put it online

Netlify settings are already in `netlify.toml` (build command `npm run build`, folder `dist`).

1. Push the project to a GitHub repository. Do not upload your `.env` file (it is in `.gitignore`).
2. In Netlify, choose **Add new site > Import an existing project** and pick the repository.
3. Before deploying, open **Site configuration > Environment variables** and add
   `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` with the same values as your `.env`
   (and `VITE_ALLOWED_EMAIL_DOMAIN` if you use it).
4. Deploy. Netlify gives you an address like `https://your-site.netlify.app`.
5. In Supabase, open **Authentication > URL Configuration** and set **Site URL** to that address
   and add it (ending in `/`) under **Redirect URLs**, so password reset links open the live site.

Without a GitHub repository you can instead run `npm run build` and drag the `dist` folder
onto Netlify's deploy page, but the environment variables must be set in `.env` first.

The app uses hash links (`/#/sell`), so no extra server settings are needed.

## Project map

```
supabase/schema.sql            database tables, security rules, photo storage
src/config.js                  categories, conditions, currency, settings to edit
src/context/AuthContext.jsx    login, sign-up, logout, current user
src/pages/Login.jsx            student, staff and admin login, student sign-up
src/pages/ResetPassword.jsx    choose a new password from an email link
src/pages/Browse.jsx           item list, search, filters, report, start chat
src/pages/Sell.jsx             post an item with a photo, or edit one
src/pages/MyListings.jsx       your items: mark sold, delete
src/pages/Messages.jsx         conversations and live chat
src/pages/Saved.jsx            items you saved
src/pages/Seller.jsx           a seller's ratings and reviews
src/pages/Moderation.jsx       staff: reports and all listings
src/pages/Admin.jsx            admin: totals, roles, suspend accounts
src/components/ItemGrid.jsx    item cards and their actions
src/components/ItemDialog.jsx  item pop-up with the big photo and full details
src/components/ChatBot.jsx     help chatbot
src/index.css                  all styling (colors at the top)
```

## Things you can change easily

- Categories, conditions, currency: `src/config.js` (categories must also match the
  `check` rule in `supabase/schema.sql`).
- Colors and fonts: the tokens at the top of `src/index.css`.
- Only allow one email domain: set `VITE_ALLOWED_EMAIL_DOMAIN` in `.env`.
- Chatbot answers: the `FAQ` list in `src/components/ChatBot.jsx`.

## Known limits (good to mention in your report)

- The email-domain check runs in the browser only. To enforce it for real, add a check
  to the `handle_new_user` function in the database.
- Deleting a listing or changing its photo does not delete the old photo from storage.
- Supabase's built-in email service only sends to members of your Supabase team, and only a few
  emails per hour. For password resets for everyone, set up custom SMTP in Supabase.
- The chatbot uses keyword rules, not an AI model.
- No payments: buyers and sellers agree on payment themselves.
