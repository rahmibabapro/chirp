# chirp

Full-stack Twitter clone built with Next.js, TypeScript, Tailwind CSS, tRPC, Prisma, NextAuth, and Supabase.

## Features

- **Authentication:** OAuth and credentials login powered by NextAuth.js.
- **Tweets & Threads:** Create tweets with media attachments, reply to threads, like, retweet, and bookmark posts.
- **Profiles & Social Graph:** Customizable user profiles, avatar/banner uploads, verification badges, and follower/following feeds.
- **Direct Messages & Navigation:** Responsive Twitter-style 3-column layout with sidebar navigation, search, suggestions, and DM interface.
- **End-to-End Type Safety:** tRPC API routers backed by Prisma ORM and PostgreSQL.

## Tech Stack

- **Framework:** Next.js, React, TypeScript
- **API & Data:** tRPC, Prisma ORM, PostgreSQL (Supabase), Supabase Storage
- **Auth & Styling:** NextAuth.js, Tailwind CSS, Framer Motion

## Requirements

- **PostgreSQL Database:** Create a PostgreSQL instance (e.g. Supabase) and configure `DATABASE_URL` in `.env`.
- **Supabase Storage:** Create a public storage bucket and add an insert policy for image uploads:
  ```sql
  CREATE POLICY "<policy name>" ON storage.objects FOR INSERT TO public WITH CHECK (bucket_id = '<bucket-name>');
  ```

## Local Development

```bash
git clone https://github.com/rahmibabapro/chirp.git
cd chirp
cp .env.example .env
npm install
npx prisma db push
npm run build
npm start
```

> Note: Built as a full-stack Twitter clone reference application and not hardened for production deployment.

## License

MIT License — based on [KryptXBSA/t3-twitter-clone](https://github.com/KryptXBSA/t3-twitter-clone/tree/82fb33fb885ffbd0edd5319b6c76319ce6ccf74f). See [LICENSE](./LICENSE) for the original copyright and license text.
