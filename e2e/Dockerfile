FROM node:26-bookworm-slim@sha256:0042e17d232a87a2cd485be1da7900fca4d10a4ad11b29e9285da1d2e54798c9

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
