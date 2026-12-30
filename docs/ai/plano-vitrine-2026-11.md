# Plano da vitrine do site (2026-11)

> **Situação 18/12/2026:** o João parou cursos, mentorias, vídeos, monetização, marca e campanhas; o foco é conteúdo no site e conversa no WhatsApp. Continuam válidos os destaques open source (seção 1), as fotos (seção 2, se o João quiser) e a divulgação dos posts (`../divulgacao-posts.md`).

Complementa `audit-2026-10-15.md` (itens abertos). Próximas ações: `tarefas.py listar` em `~/.claude` (projeto `johnylab`). Regras do site: `CLAUDE.md`.

## 1. Destaques (código aberto e experimentos)
- **Onde:** nova seção "Open source & experiments" em `projects/index.md` (EN) e `pt/projetos/index.md` (PT), depois de "Selected work". Fonte única da lista: os pins do GitHub (`johnylab`); o site resume com 1 linha por projeto e link, sem copiar README.
- **Conteúdo:** car-catalog-nestjs-graphql, octobusca (demo), br-input-masks (npm), threejs-surveillance-camera (demo + `docs/demo.gif` do repositório), claude-code-usage-monitor.
- **Home:** só um link "Open source" no bloco de abertura ou na lista de CTAs; sem duplicar a lista.
- **Aceite:** build ok; links testados; as duas línguas atualizadas juntas (`_data/i18n.yml` quando for texto da home).

## 2. Fotos
Em 2026-11-04 o João mandou remover `joao-ferreira.webp` (rodapé) e `johnylab-at-google.webp` (home); a home e o rodapé estão sem foto. Resta em `img/`: `og-image.jpg` (compartilhamento), `johnylab-at-google-wall.webp`, duas fotos de 2022 (`in-my-office.jpg`, `dts-modern-workshop.jpg`).
- **O João fornece 3 fotos:** retrato (rosto, fundo limpo, ≥1200 px), trabalhando (mesa/tela) e uma de evento ou palestra. Sem crianças e sem documentos à vista.
- **Eu processo:** avatar WebP ~600 px (≤40 KB), `og-image.jpg` 1200×630 (≤120 KB; hoje 242 KB), versões para a página `/work/`; remover EXIF (localização); `alt` descritivo; atualizar `photo_alt` em `_data/i18n.yml`; só apagar as antigas depois de conferir o site.
- **Aceite:** prévia de link no LinkedIn e no WhatsApp com a imagem nova (testar com o link em uma conversa), soma de `img/` menor que hoje.

## 3. Vídeo do topo da home
Removido em 2026-11-03 por decisão do João; a home não terá mais vídeo.

## 4. Serviços
Superado em 18/12/2026. `/work/` e `/pt/trabalhe-comigo/` seguem voltados a vagas e contratos.

## 5. Anunciar
Fonte do calendário: repo `job-search` (`networking/drafts/`). Gatilhos:
- site atualizado (destaques, fotos novas);
- monitor de consumo público;
- continuação da série "IA para iniciantes" (roteiro em `ia-para-iniciantes/index.md`; textos em `_drafts/`).
Canais: LinkedIn (perfil e post), grupo de WhatsApp da Gift, README do GitHub, rodapé de e-mail. Cada anúncio linka a página, não repete o texto dela.

## Ordem
Em 11/2026 o João planejava migrar o site para o Laravel (`johnylab-site`) na raiz `johnylab.com.br`; por isso, neste Jekyll, só o que é barato. Já feito: vídeo e fotos removidos e textos da home reescritos em EN e PT. Destaques open source: se a migração demorar, publicar no Jekyll.
