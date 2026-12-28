# Zulvixweb

Dark-premium social networking MVP foundation.

## Setup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. Copy `public/config.example.js` to `public/config.js` and enter your Supabase project URL and anon/public key.
4. Enable email/password authentication in Supabase.
5. Deploy the `public` directory with GitHub Pages, Netlify or Vercel.

Only use the Supabase anon/public key in browser code. Never expose a service-role key. This starter provides account authentication, profiles, a text feed, likes and one-to-one messaging. Media upload, production moderation tools and scalable live streaming are later milestones.
