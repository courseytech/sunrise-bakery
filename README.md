# Sunrise Bakery

The demo site from **Zero to Live, E09** on the [Coursey channel](https://www.youtube.com/@courseytech). It's a small static site built with [Astro](https://astro.build), and you can use it to put your first website online for free.

- 🎬 [E09: How to deploy a static website](https://youtu.be/8wdwO6R7-eQ)
- 🖥️ [E09 Hands-on: Netlify and Cloudflare on real screens](https://youtu.be/iM_8dDZq7OM)
- 📦 [Download the finished folder (`dist.zip`)](https://github.com/courseytech/sunrise-bakery/releases/latest/download/dist.zip)

## Fastest way: no code, no GitHub

1. Download `dist.zip` and unzip it.
2. Drag the `dist` folder onto Netlify or Cloudflare, as shown in the hands-on episode.

## Get your own copy of the code

1. Click **Use this template** → **Create a new repository** at the top of this page.
2. Pick a name, and choose **Public** or **Private**. Both work.

Sign in to GitHub first if you don't see the button.

## Build it on your computer

You need [Node.js](https://nodejs.org) 22 or newer.

```bash
npm install
npm run dev      # work on it locally
npm run build    # finished files go to dist/
```

## Connect it to a host

After this, every push to `main` puts a new version online.

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Output folder | `dist` |

**Netlify:** import your repository, check the two settings above, and deploy. If visitors are asked to log in, make the project public in its settings.

**Cloudflare:** connect your repository and use the same build command. The output folder is already set in `wrangler.jsonc`, so you shouldn't hit the first-deploy error from the video. If you give your Cloudflare project another name, change `name` in `wrangler.jsonc` to match it.

## Test it like a visitor

Open your address in a private window and on your phone, without a VPN. When we recorded this in December 2026, Netlify sites didn't open from Egypt without a VPN, while the Cloudflare address did.

## License

[MIT](LICENSE). Use it, change it, and share it. The bakery isn't real.
