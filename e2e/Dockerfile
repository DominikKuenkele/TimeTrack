FROM node:26-bookworm-slim@sha256:c54438ba7af5c051f986abcbd084d07111a0c442343f3c27941806a4dddcb57c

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
