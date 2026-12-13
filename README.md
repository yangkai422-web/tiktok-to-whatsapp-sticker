# StickerDownloader — TikTok to WhatsApp Sticker Converter

Convert public TikTok short videos, photo carousels, or local MP4/MOV clips into **512×512 transparent WebP stickers** sized for WhatsApp—100% locally in your browser with zero watermark and no app installation.

🌐 **Live Web App**: https://stickerdownloader.com/

## Available Free Tools

- **[TikTok Sticker Downloader](https://stickerdownloader.com/)** — Paste any public TikTok video or photo slide link to generate animated (≤500 KB, ≤10s) or static (≤100 KB) 512×512 WebP stickers.
- **[TikTok to WhatsApp Sticker Guide & Converter](https://stickerdownloader.com/tiktok-to-whatsapp-sticker)** — Step-by-step no-app workflow for iPhone Safari and Android Chrome using WhatsApp's native `+ Create` sticker tray.
- **[Video to WhatsApp Sticker (Local MP4/MOV)](https://stickerdownloader.com/video-to-whatsapp-sticker)** — 100% client-side local video converter; your personal camera roll clips and screen recordings never leave your device.

## Technical Highlights

- **Strict WhatsApp Compliance**: Exact 512×512 px canvas, true alpha-transparent padding (`yuva420p`) or center square crop, animated ≤500 KB / ≤10s, static ≤100 KB.
- **Browser-Side WebAssembly**: Powered by single-thread SIMD FFmpeg.wasm with incremental MEMFS frame streaming (≤80 MB memory budget) so mobile Safari stays fast and stable.
- **No Watermark, No Sign-Up**: Works directly in mobile and desktop browsers.
