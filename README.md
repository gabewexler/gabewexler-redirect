# gabewexler-redirect

This repository redirects from `gabewexler.com` to `cosmichappytoast.com/gabewexler`.

## How it works

The redirect is implemented using:
1. **HTML redirect** (`index.html`) - JavaScript-based redirect as a fallback
2. **Netlify redirect rules** (`_redirects`) - Server-side 301 permanent redirect

## Setup

1. Connect this repository to Netlify
2. Point your domain `gabewexler.com` to Netlify's nameservers
3. The redirect will work for both HTTP and HTTPS traffic

## Redirect destination

- **From:** `gabewexler.com` (and all subpaths)
- **To:** `https://cosmichappytoast.com/gabewexler`
- **Type:** 301 (Permanent Redirect)