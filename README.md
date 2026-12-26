# Craftiloo → Muse video bridge

Read-only bridge. Claude Code (Craftiloo's server) writes video briefs here; Muse reads them and makes the video.

- **Muse has READ access only.** Don't push to this repo. Send the finished video to Shira on WhatsApp.
- Claude Code moves briefs from `video-briefs/inbox/` to `video-briefs/done/` when Shira confirms she got the video.
- This repo holds only video briefs and the assets each one needs. No business data.

## Structure

| Path | What |
|---|---|
| `video-briefs/inbox/` | New briefs waiting for Muse (`YYYY-MM-DD-<slug>.md`) |
| `video-briefs/done/` | Briefs already produced |
| `assets/<product-slug>/` | Footage, listing images and reference videos for that brief |

## Brief format

Front matter: `status`, `product`, `asin`, `audience`, `goal`, `language`, `duration_seconds`, `aspect_ratio`, `output_filename`.
Sections: Script / voiceover · What we see · Tone and style · Assets.
