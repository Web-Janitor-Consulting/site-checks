# site-checks

Accessibility and speed checks for static sites, in Chrome, Safari and Firefox's engines. Each
site installs this at a fixed version, lists its own pages, and runs the checks before it deploys.

Playwright, axe and Lighthouse do the hard part. This is one file of checks and one of setup.

## What it checks

| Check | Where | Has to be |
| --- | --- | --- |
| axe's full default rules, plus link and button size | all four | no violations |
| Contrast of text over pictures, measured from a picture of the page | Chrome | WCAG AA |
| Autofill hints on name, email and phone fields | all four | present |
| No script errors | all four | none |
| Sideways scrolling on a 320px screen | desktop Chrome | none |
| Tab through the page: visible, not covered, looks focused, not stuck | desktop Chrome | every stop |
| Jump when the web fonts replace the fallback | desktop Chrome | 0.01 or less |
| Lighthouse as a slow phone, middle of three runs | Chrome | the limits the site sets |

"All four" is desktop Chrome, a phone in Chrome, Safari's engine as an iPhone, and Firefox.

Things axe isn't sure about are listed in the report as "look at this". They don't fail.

The font check expects every page to load at least one web font, and fails if none does.

## Set up a site

1. Install it, and the browsers once per computer:

   ```sh
   npm i -D @playwright/test github:Web-Janitor-Consulting/site-checks#v1.0.1
   npx playwright install chromium webkit firefox
   ```

   Then add `allow-git=root` to the site's `.npmrc`. npm 12 won't install from GitHub without it.

2. Add `checks/playwright.config.js`, with the command that serves the build:

   ```js
   import { siteConfig } from "site-checks/config";

   export default siteConfig({ command: "npx wrangler dev --port 8790" });
   ```

   It runs from the site's root folder. For Cloudflare Pages it's
   `npx wrangler pages dev <build folder> --port 8790`. To use another port, change it in the
   command and add `port`: `siteConfig({ command: "…", port: 8795 })`.

3. Add `checks/site.spec.js`, with one of each kind of page:

   ```js
   import { everyPage, speed } from "site-checks";

   const pages = ["/", "/about/"];
   everyPage(pages);
   speed(pages, { score: 90, lcp: 3000, tbt: 300, cls: 0.1 });
   ```

   `speed` can also limit `totalKB` and `scriptKB`.

4. Add the scripts, and put the checks in front of the deploy:

   ```json
   "check": "npm run build && playwright test -c checks",
   "check:live": "BASE_URL=https://www.example.com playwright test -c checks --grep-invert @speed",
   "deploy": "npm run check && wrangler deploy"
   ```

5. Add `.check/` to `.gitignore`. The report goes there.

6. Run it, fix what it finds, then lower the speed limits to just above what you got. If one
   trips later, the page got heavier. Fix the page before raising the limit.

## Check what only your site has

axe only sees what's showing. When something on a page opens, sends or changes, write a test for
it in `site.spec.js` and check the page again afterward:

```js
import { expect, test } from "@playwright/test";
import { accessible, open } from "site-checks";

test("the menu opens", async ({ page }) => {
  await open(page, "/");
  await page.getByRole("button", { name: "Menu" }).click();
  await expect(page.getByRole("navigation")).toBeVisible();
  await accessible(page);
});
```

`open(page, "/not-a-page/", 404)` expects a different status.
`accessible(page, { except: ["target-size"] })` turns a rule off by name.

## Run part of it

```sh
npx playwright test -c checks -g "keyboard" --project=desktop
npx playwright test -c checks --project=desktop --project=phone   # skips the slow half
npx playwright show-report .check/report                          # what failed, with the Lighthouse reports
```

## GitHub Actions

Add `npx playwright install --with-deps chromium webkit firefox` before the checks. `.check/` is a
hidden folder, so uploading the report needs `include-hidden-files: true`.

The font check depends on the fonts installed on the machine. A Linux runner needs fallback fonts
that name its own (Liberation Sans, not Arial).

## What it can't tell you

- **Whether a screen reader makes sense of the site.** Go through it with one before a big change.
- **Whether real visitors get a fast page.** That takes real-visitor data, such as Cloudflare Web
  Analytics.
- **Whether the words are any good.**

## Change it

Every site stays on the version it installed until someone changes the number, so a new check can't
stop a deploy somewhere else.

1. Make the change and try it on a real site.
2. Raise `version` in `package.json`: the last number for a fix, the middle one for a new check or
   a stricter one, the first if sites have to change their own files.
3. Commit, tag it `v` plus the version, and push both.
4. In each site, when you're next working on it, install the new tag and run the checks.
   npm refuses to change the version without a flag:
   `npm i -D --allow-git=all github:Web-Janitor-Consulting/site-checks#v1.0.1`

Checks that belong to one site go in that site's `site.spec.js`, not here.
