FROM node:26-bookworm-slim@sha256:4a5807762790d6e489c993634938788d597859e636be4c5219f4f3690119ba2f

ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright

WORKDIR /e2e

COPY package.json package-lock.json ./

RUN npm ci

# Only the full Chromium the tests run in (playwright.config.ts), not the other browsers of Playwright's own image.
# After `npm ci`, so it is the browser of the locked @playwright/test.
RUN npx playwright install --with-deps --no-shell chromium \
    && rm -rf /var/lib/apt/lists/*

COPY . .

CMD ["npx", "playwright", "test"]
