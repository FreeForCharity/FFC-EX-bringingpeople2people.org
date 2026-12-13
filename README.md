# FFC-EX-bringingpeople2people.org

Bringing People 2 People — FFC-supported charity. Static placeholder site (GitHub Pages).

Part of the FFC Wave-1 WordPress-to-Pages program ([FFC-Cloudflare-Automation#702](https://github.com/FreeForCharity/FFC-Cloudflare-Automation/issues/702)).

## Manage this site

The "Manage this site" link in the website footer points here. Anyone on the charity's team who
wants to change the website starts with this section.

### Site owners: the charity's staff and board

You decide what the site says. You do not need to know any code. You describe a change in plain
English to an AI assistant, check the preview, and approve it.

1. **Get access.** Create a free GitHub account with two-factor sign-in turned on, then ask FFC
   to add you to this repository. Then
   [accept the repository invitation](https://ffcadmin.org/site-owner/accept-invitation/).
2. **Set up your AI assistant once.** Follow
   [Edit your charity's website](https://ffcadmin.org/site-owner/). It covers the one-time AI assistant and GitHub
   setup. When it asks which repository to use, give it `FreeForCharity/FFC-EX-bringingpeople2people.org`.
3. **Take the training.** [Site owner training](https://ffcadmin.org/site-owner/training/) covers making a first edit,
   previewing it and publishing it safely.
4. **Look up common changes.** The [common edits cookbook](https://ffcadmin.org/site-owner/common-edits/) shows how to update
   contact details, add an event, or swap a photo.

The optional FFC helper skills give your assistant FFC's rules and steps:

- Claude: <https://github.com/FreeForCharity/FFC-IN-Claude-Plugins>
- Gemini: <https://github.com/FreeForCharity/FFC-IN-Gemini-Gems/releases/download/latest/free-for-charity-helper.zip>

### Site managers: volunteers who make larger changes

You work in this repository directly, with an AI coding assistant or by hand.

- [Web developer training](https://ffcadmin.org/training/web-developer/)
- [Developer environment setup](https://ffcadmin.org/developer-environment-setup/), with separate guides for each AI coding
  tool
- [All FFC guides](https://ffcadmin.org/guides/)

### Getting help

The help section of [Edit your charity's website](https://ffcadmin.org/site-owner/) explains how to reach FFC,
including by text message. Please don't post personal details in GitHub issues; this repository
is public.

## Why a placeholder (no capture)

At migration time `bringingpeople2people.org` had **no website to capture**: the apex was a
Cloudflare-level **HTTP 301 redirect to the organization's Facebook page**
(`facebook.com/BRINGINGPEOPLE2PEOPL`), and `www.bringingpeople2people.org` did not resolve. There
was no HTML site, WordPress install, or origin content behind the domain.

Rather than clone a redirect, this repo ships a minimal, fully self-contained **"Website coming
soon"** placeholder (single `index.html`, all CSS inline, zero external assets) that:

- names the organization,
- links visitors to the org's active Facebook presence, and
- carries the FFC standard attribution footer.

## Hosting

- GitHub Pages, default URL: <https://freeforcharity.github.io/FFC-EX-bringingpeople2people.org/>
- Deploys from `.github/workflows/static.yml` on push to `main`. No custom domain / DNS at this stage.

## CI

- `static.yml` — deploys to Pages on push to `main`.
- `check-assets.yml` — fails if any asset loads from an external host (trivially green: no external assets).
- `linkcheck.yml` — lychee link check.

---

Supported by [Free For Charity](https://freeforcharity.org).
