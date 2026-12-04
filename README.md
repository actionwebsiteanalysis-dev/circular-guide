# Action Circular Guide · Supplier hub

A responsive supplier hub, styled to match the Action Circular Guide.

## Destinations

- **Standalone walkthrough**: find your product type and explore the circularity strategies.
- **Explore with AI** (`ai/`): describe your product and prepare a guide-based question. Review and copy it (or download it as a .txt file for assistants that accept uploads), then paste it into your preferred AI assistant using your own account. A button fills in an example, and a link points to the walkthrough for choosing a strategy. Relevant guide references and a link to the separately published PDF are included.

The former `copilot/` address redirects to `ai/`. Separate provider cards have been removed.

No model, sign-in or AI API is embedded. The builder does not store form entries, include them in URLs or send them automatically. Your chosen AI service handles the conversation under your own account and usage limits.

## Build and preview

Requires Python 3; no dependencies.

```sh
python3 build.py
python3 -m http.server 8765 --bind 127.0.0.1 --directory publish
```

Open http://127.0.0.1:8765/. The build creates `publish/index.html`, `publish/ai/index.html`, `publish/copilot/index.html` (redirect), and `publish/README.md`. These four public files are published in `repository/`.

## Hosting

GitHub Pages publishes `main`, repository root (`/`). Both application pages are self-contained: CSS, JavaScript and SVG artwork are inline. No dependencies or build step are needed to host them.

Only public website files belong in the repository. The full guide PDF is hosted in the separately published walkthrough; internal notes, supplier information and credentials are excluded from this repository.

## Visual identity

The page follows the Action Circular Guide: deep blue, cyan, white, the original vector Action logo and the four strategy accents. No external fonts are loaded. The four strategy labels provide context rather than navigation.

## Navigation

The AI page has homepage links above and below the form, links to the walkthrough and guide map, and a visible Back to my route link when opened from a completed walkthrough. Only validated generic route parameters are accepted; product text is never included. Links into the questionnaire retain the chosen product type and scope. The retired Copilot URL continues to redirect to the general AI page. The PDF remains hosted in the walkthrough repository and opens separately.

## Final guide (4 December 2026)

The AI page uses the final37page Circular Guide. The canonical PDF is in the walkthrough repository at `guide/Circular-Report-Action.pdf`. Main strategy chapter numbers remain unchanged; the former durability appendix has been removed. The prompt names the final edition rather than3.1.
