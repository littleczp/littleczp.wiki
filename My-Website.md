My website: nonocai.com

```
Domain: Ali cloud
DNS: Cloudflare
Deploy: Vercel
Frontend: Next.js
UI: Cloudflare
Blog: MDX / Markdown
```

```
                    Domain
                       │
                       ↓
                 Cloudflare DNS
                       │
                       ↓
                     Vercel
                       │
                ┌──────┴──────┐
                ↓             ↓
             Next.js        API
                │             │
         ┌──────┼──────┐      ↓
         ↓      ↓      ↓    AI API
       Blog   Tools  Projects
         │
       MDX
```


```
app/
├── page.tsx
├── blog/
│   └── [slug]/
├── tools/
│   ├── ai-1/
│   ├── ai-2/
│   └── ai-3/
└── projects/
```