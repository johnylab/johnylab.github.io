# Compressão de mídia do site (concluída em 2026-10-15)

- GIFs do blog em WebP animado com `loading="lazy"` (3,3 MB → 1,4 MB); capturas e avatar em WebP; `og:image` em `img/og-image.jpg` 1200×630.
- Originais em `media-src/` (excluída do build); regerar com `scripts/optimize-media.sh`.
- Vídeos: a recompressão foi rejeitada pelo João (qualidade) e, em 2026-11-03, os vídeos saíram da home.
- O histórico do git mantém os binários antigos; não reescrever.
