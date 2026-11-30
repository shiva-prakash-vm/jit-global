# JIT Global

Marketing website for JIT Global, an enterprise cloud and IT infrastructure consultancy. The pages cover cloud migration, infrastructure management, cybersecurity, data, application development, and DevOps, plus industry pages, success stories, a blog, and a contact form.

## Live site

**https://shiva-prakash-vm.github.io/jit-global/**

GitHub Pages publishes the `main` branch from the repository root. The last build completed successfully, and the homepage, inner pages, shared styles, and shared script all return HTTP 200.

The previous address, `https://shivavmprakash390-tech.github.io/jit-global/`, returns **404**. It stopped working when the GitHub account was renamed from `shivavmprakash390-tech` to `shiva-prakash-vm`. GitHub Pages does not redirect a `github.io` hostname after a username change. Use the address above.

`https://jitglobal.net/` is a different deployment. It is not served from this repository. The copy, image paths, and page structure on that domain do not match these files.

## Pages

| Page | File | What it is |
|---|---|---|
| Home | [index.html](index.html) | Homepage: services, process, industries, proof points, tech stack, FAQ, and the assessment form. |
| Cloud migration | [cloud-migration-modernization.html](cloud-migration-modernization.html) | Service page for migration and modernization. |
| AWS | [aws.html](aws.html) | AWS solutions page. |
| Healthcare | [healthcare-life-sciences.html](healthcare-life-sciences.html) | Healthcare and life sciences page. |
| Success stories | [success-stories.html](success-stories.html) | Customer-story page. |
| About | [about.html](about.html) | About page linked from the navigation. |
| About (alternate) | [aboutus.html](aboutus.html) | Second About page kept in the repository. The navigation uses `about.html`. |
| Blog | [blog.html](blog.html) | Article index. |
| Article | [articles/cloud-infrastructure-ai-era.html](articles/cloud-infrastructure-ai-era.html) | The one article file currently in the repository. |
| Contact | [contact.html](contact.html) | Contact page. |

Published contact details on the site:

- sales@jitglobal.net
- +91 78100 99942

## What is not on the live site yet

`blog.html` links to nine article URLs that have no file in `articles/`. Those cards open a GitHub Pages 404:

- `articles/multi-cloud-strategy.html`
- `articles/cloud-security-identity.html`
- `articles/infrastructure-as-code.html`
- `articles/cloud-migration-disruption.html`
- `articles/zero-trust-security.html`
- `articles/ai-workloads-infrastructure.html`
- `articles/devops-operating-model.html`
- `articles/cloud-cost-optimization.html`
- `articles/ai-ready-data-platforms.html`

Some navigation items for Azure, Google Cloud, and individual technology topics use `href="#"`. They do not open a page.

## How the site is built

This is a static site. There is no build step and no package install.

- `index.html` is a single-file homepage. Local images are inlined as data URIs, so that file is about 4.7 MB. A comment at the top records it as generated on 24 August 2026.
- The other pages share `chrome/chrome.css` and `chrome/chrome.js`. `chrome/nav.html` and `chrome/footer.html` are the navigation and footer sources. The script handles the year, scroll state, mobile menu, and mega-menus.
- Styling uses the Tailwind CDN (`https://cdn.tailwindcss.com`) plus Google Fonts (Inter, Space Grotesk, Roboto Mono). Opening a page without a network connection leaves it unstyled.
- Links are relative (`success-stories.html`, `chrome/chrome.css`). Keep them relative. This is a project site, so it is served from `/jit-global/`, not from the domain root. A link that starts with `/` will miss the project folder.
- Homepage figures (10+ years, 100+ migrations, 50+ customers, 99.99% availability) start at `0` and count up when that section scrolls into view.

## Preview locally

Open `index.html` in a browser. The Tailwind CDN and Google Fonts need a network connection. Inner pages need to be opened from this folder so `chrome/chrome.css` and `chrome/chrome.js` resolve.

## Publish

1. Commit the change on `main`.
2. Push to `origin`.
3. GitHub Actions runs the Pages workflow `pages-build-deployment`. Pages is configured as a legacy build from branch `main`, path `/`.
4. Check the result at https://shiva-prakash-vm.github.io/jit-global/.

The repository homepage field on GitHub points at that same URL.

Files whose names start with `_` are local deploy notes (`_deploy_status.txt`, `_agent_push_deploy.js`, and similar). GitHub Pages uses Jekyll for this repository, and Jekyll does not publish underscore-prefixed files. They are not part of the live site. `_deploy_status.txt` still records the old `github.io` address from a deploy on 2 September 2026.

## Repository layout

```
index.html
about.html
aboutus.html
aws.html
blog.html
contact.html
cloud-migration-modernization.html
healthcare-life-sciences.html
success-stories.html
articles/
  cloud-infrastructure-ai-era.html
chrome/
  chrome.css
  chrome.js
  nav.html
  footer.html
```

Root images such as `logo.png`, `hero-bg.jpg`, and the `svc-*.jpg` / `process-*.jpg` files are the source pictures. The homepage inlines them. The inner pages reference the files directly.
