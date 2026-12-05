# CLAUDE.md: Ishika Arora portfolio, design system rules

This is a single-page static portfolio for Ishika Arora (Program Manager, Academics at Masters' Union, and PhD scholar). The layout was inspired by the "Veloura" Dribbble hero: a centred two-tone headline, a portrait anchored to the bottom, corner captions and a cursor element that reveals an alternate portrait. The user asked for it **not** to be a copy and rejected both the grey and slate look and a sage and green palette as "not premium". It now uses the **lavender and plum palette the user picked from a screenshot**: near-white background, deep plum headline and text, a grey second headline line, a translucent lavender lens and deep purple for strong surfaces. An interactive dot field sits in the background. The hero keeps the interactive **glass lens** (the user likes it) but with **no labels, tags or hint text** on it or around it. Keep the layout and don't drift back toward the reference's grey, contour lines or blob. Treat Figma MCP output as a reference to adapt to these patterns, never as code to paste in.

## User preferences (learned the hard way)
- Light, neutral and premium. No saturated multi-colour palettes and no dark page backgrounds.
- The fonts must look professional. Syne and Manrope were rejected.
- The user rejected a cartoon 3D avatar of her. Use her **real photo**, presented as in the reference.
- Content must make her profile instantly understandable: role, experience grouped by area, research, education and skills.

## 1. Project structure
```
index.html                 # whole site: <style>, markup, one classic <script>
assets/ishika.png          # original photo (source only, not used on the page)
assets/ishika-arch.png     # hero portrait: cropped, enlarged 3x, arch-shaped alpha with a bottom fade
assets/ishika-scan.png     # pre-rendered deep-plum dot version of the portrait, same size and alpha (pre-rendered because getImageData fails on file://)
assets/Ishika_Arora_Resume.pdf
```
There's no framework, build step or package.json; open `index.html` directly.

## 2. Tokens (`:root` in `index.html`)
```css
--bg:#F4F3F5; --card:#FCFBFD; --ink:#2E1A47; --soft:#77737D; --mute:#5C5864; --line:#E5E1EA;
--slate:#3B2260; --slate2:#7C6A96; --mist:#ECE4F8; --chip:#ECE8F1; --gold:#9B7FD1;
--sans:'Geist',system-ui,sans-serif; --serif:'Instrument Serif',Georgia,serif;
```
- `--slate` is deep purple (buttons, icons, the dark research card). `--gold` (the name is historical) is now **lavender**, a detail colour used for status dots, flow arrows, and the dots near the cursor and in ripples.
- **Type**: Geist 400/500 for everything. Instrument Serif *italic* is used only for the logo. Headings are weight 400 with tight tracking (`-.035em`) and two tones: the first line in `--ink`, then `<span>` on its own line in `--soft`. That pattern is used for every `h2`.
- The shader repeats colour values in JS: `bg` is `vec3(.957,.953,.961)`; the dots are `vec3(.82,.80,.85)`, turning lavender `vec3(.61,.50,.82)` near the cursor. The lens tint is `rgba(206,190,238,.62)` to `rgba(178,154,226,.74)`, and the scan dots are deep plum `#3B2260`, baked into `ishika-scan.png`.

## 3. Components (plain CSS classes)
| Pattern | Markup |
|---|---|
| Nav | `header.nav` (three columns: links, centred `.logo`, `.pill`). Gets `.solid` after the hero, and the current link gets `.on`. |
| Section header | `.sh` > `small` (side label) + `h2` (two-tone) + optional `p` |
| Card | `.card` (translucent `--card`, 1px `--line` border, radius 20px). No drop shadows. |
| Facts strip | `.facts > .fact` (`small`, `strong`, `em`), cells divided by hairlines |
| Pillars | `.card.pillar` with `.ico` (slate square, inline SVG), `h3`, `p`, `.when` |
| Experience row | `article.job` = `.meta` (dates and `.status`) + body (`h3`, `.org`, `.sum`, `.groups > .card.group`, `.with`) |
| Research | `.studies > .card.study` (`.dark` variant) with a `.flow` three-step diagram |
| Education row | `.deg` (`.yr`, `h3`/`p`, `.status`) |
| Skills | `.card.sk` with `li` chips; `.card.cert` |
| Buttons | `.btn` (slate) and `.btn.ghost` (light grey), radius 10px |
| Reveal on scroll | add `.rv` |

## 4. Libraries (CDN, pinned)
Lenis 1.1.13 (smooth scroll), GSAP 3.12.5 and ScrollTrigger. The topo background is raw **WebGL2** with no three.js. Three.js or a framework such as Next.js may be added if the user wants more, but keep the single-file setup unless they ask.

## 5. Hero mechanics
- `#topo` is a fixed full-screen WebGL2 **dot field**: a 24px grid whose dot size ripples in slow waves. A magnifying distortion follows the cursor, a click sends out a ripple (uniform `C`), and the field shifts with scroll.
- `#photo` (the arch PNG) is centred at the bottom. `heroParallax()` moves `.portrait` a few pixels using the CSS `translate` property. GSAP animates `#photo` for the intro and the scroll zoom.
- **Lavender brush** (`drawLens()` on the fixed, full-viewport `#blob` canvas, z-index 3, **site-wide**): a 28-point spring trail drawn as an opaque mask on `mk`. The layer `ly` draws `#photo` 1:1 (so her face stays visible), then a translucent lavender gradient (alpha .55 to .62), then `ishika-scan.png` at alpha .6, and is masked with `destination-in`. The user rejected an opaque brush that hid her face. Section content sits above it (`section.block .wrap` and the footer are z-index 4), so the brush flows behind text and cards. The shader's cursor bulge follows the brush head via `lensScreen`. **No labels.** When idle in the hero it rests left of the portrait; elsewhere it drifts on the right.

## 6. Responsive and accessibility
Breakpoints: 900px (grids stack), 820px (nav links hidden, side labels stack), 700px (hint hidden, smaller portrait). Keep the `:focus-visible` ring, `prefers-reduced-motion` handling (no reveals, a static shader) and alt text on the portrait.

## 7. Verifying visually
Take headless Chrome screenshots with `--headless --virtual-time-budget=4000 --window-size=1440,900 --screenshot=...`. Hash-anchor screenshots come out blank. To review lower sections, render a temporary copy with `.hero{height:900px}` and `.rv{opacity:1;transform:none}` at a tall window size, then delete the copy.
