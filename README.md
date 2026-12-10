# E7 Notícias (Astro)

Site estático com Início, Sobre, Serviços e Contato.

## Como usar
```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # gera /dist
```

## Antes de publicar
1. Edite `src/config.ts` (e-mail, telefone, WhatsApp, redes sociais, formAction).
2. Troque o domínio em `astro.config.mjs` e `public/robots.txt`.
3. Confirme que `public/og.png` (1200x630) é a imagem de compartilhamento desejada.

## SEO e schema incluídos
- Title, description, canonical, robots, hreflang, theme-color
- Open Graph e Twitter Card
- JSON-LD (@graph): NewsMediaOrganization, WebSite, WebPage/AboutPage/ContactPage, BreadcrumbList
- Serviços: ItemList + Service. Início: FAQPage
- sitemap-index.xml automático e robots.txt
