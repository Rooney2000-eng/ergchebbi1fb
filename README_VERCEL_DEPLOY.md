Vercel settings:
- Root Directory: ./
- Install Command: npm install --legacy-peer-deps --include=dev
- Build Command: npm run build
- Output Directory: build/client

Important:
- Do not set NODE_ENV in Vercel Environment Variables.
- Leave DATABASE_URL empty if you do not have a real PostgreSQL/Neon URL yet.
- Set ADMIN_EMAIL and ADMIN_PASSWORD in Vercel if you want fallback admin login.
