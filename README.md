# Craftiloo → Muse video bridge

Read-only bridge. Claude Code (Craftiloo's server) writes video briefs here; Muse reads them and makes the video.

- **Muse may push ONLY into `outputs/`.** Put each finished video at `outputs/<output_filename from the brief>` and also send it to Shira on WhatsApp. Never edit or delete briefs or assets.
- Claude Code moves briefs from `video-briefs/inbox/` to `video-briefs/done/` when Shira confirms she got the video.
- This repo holds only video briefs and the assets each one needs. No business data.

## Structure

| Path | What |
|---|---|
| `video-briefs/inbox/` | New briefs waiting for Muse (`YYYY-MM-DD-<slug>.md`) |
| `video-briefs/done/` | Briefs already produced |
| `outputs/` | Finished videos from Muse (Muse writes here only) |
| `assets/<product-slug>/` | Footage, listing images and reference videos for that brief |

## Brief format

Front matter: `status`, `product`, `asin`, `audience`, `goal`, `language`, `duration_seconds`, `aspect_ratio`, `output_filename`.
Sections: Script / voiceover · What we see · Tone and style · Assets.
