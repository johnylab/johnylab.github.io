# johnylab.github.io — instruções para sessões de IA

Site pessoal do **João Ferreira** (Santos, SP): https://johnylab.com.br. Jekyll + GitHub Pages
(`kramdown`, `jekyll-paginate`, `jekyll-sitemap`). Home e páginas bilíngues (EN e PT-BR); **blog só em português**.

## Comandos
- `bundle exec jekyll serve` — preview local (http://127.0.0.1:4000)
- `bundle exec jekyll s -w --livereload` — preview com recarga automática
- `bundle exec jekyll build` — build; deve terminar sem erro antes de qualquer commit
- **Erro no Mac** `incompatible library version ... eventmachine / http_parser .bundle` (LoadError): as gems nativas em `vendor/bundle` foram compiladas com outro Ruby (ex.: rbenv 3.1.2 vs rvm 3.1.5). Correção: `bundle pristine` (recompila todas). Se faltar OpenSSL: `bundle config build.eventmachine "--with-cppflags=-I$(brew --prefix openssl@3)/include --with-ldflags=-L$(brew --prefix openssl@3)/lib"` e repita.
- `_site/` é artefato de build (gitignored): **nunca editar nem commitar**.

## Estrutura
- `index.html` (EN, `/`) e `pt/index.html` (PT-BR, `/pt/`) — home bilíngue: ambas só incluem `_includes/home.html`, que lê os textos de `_data/i18n.yml` (`en` e `pt-BR`). **Para mudar texto/carreira, edite `_data/i18n.yml` nas DUAS línguas.** O seletor EN/PT no header e as tags `hreflang` vêm do `ref: home` + `lang_label` no front matter. Blog continua só em PT.
- `_config.yml` — título/descrição/SEO. `_data/vcard.yml` — contato e redes.
- `_posts/AAAA-MM-DD-slug.md` — blog (front matter: title, excerpt, date, tags, categories, image.path/alt).
- `_layouts/`, `_includes/`, `css/`, `img/` — tema e mídia. `_drafts/` — rascunhos de posts.
- `media-src/` (originais, fora do build) + `scripts/optimize-media.sh` — regeram as imagens otimizadas.
- `docs/` — `divulgacao-posts.md` (cronograma de divulgação) e `docs/ai/` (memória, auditoria e planos).

## Regras (obrigatórias)
1. **Nunca inventar fato.** Carreira, datas, cargos e números vêm do currículo, fonte da verdade:
   `~/Github/johnylab/job-search/resumes/resume.md` (repo `job-search`). Se faltar dado, pergunte.
2. **Nada de dado sensível no site:** CPF/RG/PIS, endereço, telefone pessoal, documentos. E-mail só o de `_data/vcard.yml`.
3. **Commit e push direto na branch padrão, sem pedir OK** (autorizado pelo João; vale a regra global em `~/.claude/CLAUDE.md`). Se o build do Pages falhar ou houver regressão, corrija ou reverta na hora.
4. **Não reaproveitar a história "async-events/billing" do Dappier** — nunca aconteceu (ver `docs/ai/memory.md`).
5. Decisões editoriais já tomadas pelo João (não reverter): removeu "married" e "Family oriented"; mantém "father of three".
6. Posts de blog: sempre **rascunho primeiro** (arquivo em `_drafts/`), em PT, tom direto e prático; só vai para `_posts/` com a aprovação do João.
7. Acessibilidade e performance importam: `alt` em toda imagem, respeitar `prefers-reduced-motion`.
8. Pronomes: se não declarados, use they/them para terceiros.

## Skills e comandos (`.claude/`)
- `site-sync-career` — sincroniza Career Summary/Tech Expertise com o currículo.
- `blog-post` — rascunha post PT com o front matter do repo.
- `site-audit` — checklist de SEO, acessibilidade, links e performance.
- `/preview` e `/audit` — atalhos para build/serve e auditoria.

## Memória e contexto
Fatos duráveis sobre o João e o site: `docs/ai/memory.md`. Atualize quando aprender algo novo (e remova o que ficar errado). Planos em `docs/ai/` têm banner de situação no topo; confira antes de executar.
