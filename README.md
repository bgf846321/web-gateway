# Netlify Edge Site Template

A minimal Netlify Edge Function project for routing requests to a backend service that you own or are authorized to use.

## Persian Guide

Persian version: [README_FA.md](./README_FA.md)

## Important Notice

Use this project only with your own domain/server or with explicit permission. Do not use third-party domains for `address`, `host`, or `sni` unless you are authorized to do so.

## Features

- Netlify Edge Function route handler
- Simple setup for Netlify website and Netlify CLI
- Backend target configured by environment variable
- Supports target domain with explicit port

## Project Structure

```txt
.
├── netlify/
│   └── edge-functions/
│       └── relay.js
├── public/
│   └── index.html
├── netlify.toml
├── package.json
├── README.md
└── README_FA.md
```

## Required Environment Variable

Set:

```txt
TARGET_DOMAIN=https://your-domain.com:443
```

The value must include protocol and port.

Correct examples:

```txt
https://example.com:443
https://sub.example.com:443
https://api.example.com:8443
```

Wrong examples:

```txt
https://example.com
example.com:443
http://example.com:443
localhost:443
127.0.0.1:443
```

## Deploy with Netlify Website

1. Go to Netlify: `https://app.netlify.com`
2. Choose: `Add new project → Import an existing project`
3. Select your repository
4. Use these build settings:

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Publish directory | `public` |

5. Add environment variable:

```txt
Key: TARGET_DOMAIN
Value: https://your-domain.com:443
```

6. Redeploy after changing environment variables:

```txt
Deploys → Trigger deploy → Deploy site
```

## Deploy with Netlify CLI

```bash
npm install -g netlify-cli
cd path/to/project
netlify login
netlify init
netlify env:set TARGET_DOMAIN "https://your-domain.com:443" --scope functions --context production
netlify deploy --prod
```

If the site already exists on Netlify, use `netlify link` instead of `netlify init`.

## Debug

Check deploy logs:

```txt
Site → Deploys → Latest deploy → View logs
```

Check Edge Function logs:

```txt
Site → Edge Functions → relay → Logs
```

Check environment variables:

```bash
netlify env:list
netlify env:get TARGET_DOMAIN --context production
```

Test your backend first:

```bash
curl -I "https://your-domain.com:443"
```

## Common Errors

| Error | Reason | Fix |
|---|---|---|
| `dns error` | Domain cannot be resolved | Check DNS |
| `connection refused` | Port is closed | Open the port or use the correct port |
| `SSL/TLS error` | Certificate/SNI problem | Use a valid certificate and correct domain |
| Old target still loads | Old deploy/env | Set env again and redeploy |
| `404` | Route problem | Check `netlify.toml` |

## Checklist

- [ ] `TARGET_DOMAIN` is set
- [ ] `TARGET_DOMAIN` starts with `https://`
- [ ] `TARGET_DOMAIN` includes port
- [ ] Backend domain resolves publicly
- [ ] Backend port is open
- [ ] Site was redeployed after env changes

## License

MIT License
