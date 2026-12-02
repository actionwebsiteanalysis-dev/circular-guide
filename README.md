# Action Circular Guide · Supplier hub

A responsive supplier hub, styled to match the Action Circular Guide.

## Destinations

- **Copilot**: describe a product, choose a focus and prepare a guide-based question. Copy it and continue in your own Copilot account. Relevant guide references are included. No model is called from this website; form entries are not stored or transmitted automatically.
- **Standalone walkthrough**: opens the separately hosted guided walkthrough.
- **ChatGPT** and **Claude**: currently placeholder links on the hub.

## Update the hub links

Edit the matching `data-url=""` attribute in `index.html` to the final URL. The page activates that destination automatically.

## Hosting

GitHub Pages publishes `main`, repository root (`/`). Both HTML pages are self-contained: CSS, JavaScript and SVG artwork are inline. No dependencies or build step are needed to host them.

The full PDF, internal source documents, private supplier data and credentials are not included. Copilot guide references link to the separately published guide.
