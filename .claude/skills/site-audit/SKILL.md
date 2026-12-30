---
name: site-audit
description: Auditoria do site: SEO, acessibilidade, links quebrados, performance de mídia e consistência de conteúdo. Gera relatório, não altera sem pedir.
---

Checklist (rode build primeiro, `bundle exec jekyll build`):
- **SEO:** `<title>` e meta description por página, Open Graph/Twitter, sitemap (jekyll-sitemap), `robots.txt`, canonical, `lang`.
- **Acessibilidade:** `alt` em todas as imagens, contraste, foco visível, ordem de headings, `prefers-reduced-motion` em animações, `aria-label` nos links de ícone.
- **Performance:** peso de `img/*` (preferir WebP/AVIF; regerar com `scripts/optimize-media.sh`), CSS/JS desnecessários, lazy-loading.
- **Links:** externos e internos (`_site`), incluindo LinkedIn/GitHub e `blog/`.
- **Conteúdo:** home vs. currículo (use `site-sync-career`), posts antigos com código desatualizado, última data do blog.
Entregue: lista priorizada (impacto × esforço) com o arquivo/linha de cada item. Aplique só o que o João aprovar.
