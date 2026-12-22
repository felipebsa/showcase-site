# Showcase Site

[Português](README.pt-BR.md)

My website for local businesses: it shows the projects I can build for them, each one as a full-screen scene that opens as you scroll.

Built with Astro, Tailwind CSS, GSAP and Lenis. The transition between scenes is a small WebGL shader with no library.

## Run it on your computer

You need Node.js 22 or newer.

```bash
npm install      # first time only
npm run dev      # opens http://localhost:4321
npm run build    # builds the site into dist/
```

## Pages

| Page | Content |
|------|---------|
| `index` | The showcase |
| `lsa` | Website for LSA, a custom furniture shop |
| `lsa-sistema` | Demo of the workshop management system |
| `links` | Link page for the Instagram bio |

The LSA pages also live in their own repository, [woodshop-lsa](https://github.com/felipebsa/woodshop-lsa). The copy here keeps the showcase links working until that site is published.

## Where to change things

| What | File |
|------|------|
| Contact (WhatsApp, email, Instagram) | `src/config.ts` |
| Projects shown (`ativo: false` hides one) | `src/data/projetos.ts` |
| Animated covers | `src/scripts/capas.ts` |
| Scene transition effect | `src/scripts/vidro.ts` |

The barbershop demo is in `public/barbearia/`: payment is simulated and any password opens the dashboard. With reduced motion turned on, the covers stay still, and without WebGL the scenes are simply stacked.

## Instagram link page

`src/pages/links.astro` opens at `/links`, the address that goes in the bio. "Clientes" leads to the showcase and "Emprego" to the technical portfolio. To enable "Estudo", fill in its `href` in the list at the top of the file and replace "Em breve".

## Publishing on Netlify

The simplest option for this site: Add new site, Import an existing project, and pick this repository. `netlify.toml` already says how to build it.

## Publishing on Railway

1. New Project, then Deploy from GitHub repo, and pick this repository. Railway finds the `Dockerfile`.
2. In Settings, Networking, click Generate Domain, then deploy again so the link preview image gets the right address.
3. With your own domain, create the `SITE_URL` variable with the full address and deploy again.

No database or password is needed.
