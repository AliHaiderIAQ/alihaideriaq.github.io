# Muhammad Ali Haider’s academic portfolio

[View the live portfolio](https://alihaideriaq.github.io/) · [Fork this repository](https://github.com/AliHaiderIAQ/alihaideriaq.github.io/fork)

This portfolio uses Jekyll, AcademicPages and GitHub Pages. You can reuse the layout for your own research, teaching or engineering work. The quickest way to edit it is through GitHub in your browser.

## 1. Make your own copy

1. Sign in to GitHub and select **Fork** above. Choose your own account as the owner.
2. Name the repository `YOUR-USERNAME.github.io`, replacing `YOUR-USERNAME` with your GitHub username. For example, the account `alexchen` would use `alexchen.github.io`. If you already have a site at that address, keep it and use the project site option below.
3. Select **Create fork**. In your copy, open a file, select the pencil icon, edit the text and choose **Commit changes**. Repeat for the files below.

A public fork is visible immediately. Keep private documents, API keys and unpublished data out of the repository.

## 2. Personalize the homepage

In [`_config.yml`](_config.yml), edit the existing fields. Keep the other settings and the indentation. This example uses a fictional profile.

```yaml
title: "Alex Chen"
name: &name "Alex Chen"
description: &description "Researcher in building science"
url: "https://alexchen.github.io"
baseurl: ""
repository: "alexchen/alexchen.github.io"
```

In the existing `author:` block, update your name, email, GitHub username, biography, avatar and academic profiles. Clear unused values and remove their links from the homepage.

**Project site option.** For a repository named `portfolio`, use the same `url` above, set `baseurl` to `"/portfolio"` and set `repository` to `"alexchen/portfolio"`. Your site will open at `https://alexchen.github.io/portfolio/`.

| What to change | Where to edit |
| --- | --- |
| Biography, interests, languages, software and equipment | [`_pages/about.md`](_pages/about.md) |
| Portrait | Upload your photo to [`images/`](images/), then replace `/images/haider.webp` in `_pages/about.md`. Update the image description too. Changing `author.avatar` alone leaves the homepage unchanged. |
| Portfolio name and footer | [`_layouts/profile.html`](_layouts/profile.html). Change both the visible header name and its `aria-label`. |
| Degrees, work and awards | [Education](_pages/education.md), [Experience](_pages/experience.md), [Awards](_pages/awards.md) |
| Research and events | [Publications](_pages/publications.md), [Projects](_pages/projects.md), [Conferences](_pages/conferences.md) |
| CV and contact information | Replace the Google Drive links in [`_pages/cv.md`](_pages/cv.md) and check [`_pages/contact.md`](_pages/contact.md). |
| Menu order and labels | [`_data/navigation.yml`](_data/navigation.yml) |
| Colours, fonts and spacing | [`assets/css/portfolio.css`](assets/css/portfolio.css) |

Before publishing, search your copy for `Haider`, `Ali&rsquo;s Portfolio`, `engineeralihaider751`, `alihaideriaq` and `drive.google.com`. Replace personal details, research claims, images, document links and this README with your own. Review analytics settings and remove any unused pages. Removing a menu link alone leaves its page accessible by URL.

## 3. Add a page

For example, create `_pages/teaching.md` with this content. Keep the opening lines at the very top of the file.

```html
---
layout: profile
title: Teaching
heading: Teaching
permalink: /teaching/
---

<section>
  <h2>Courses</h2>
  <div>
    <h3>Introduction to Building Science</h3>
    <p>I teach students how to measure ventilation in classrooms.</p>
    <a href="{{ site.baseurl }}/projects/">View related projects</a>
  </div>
</section>
```

Append this entry under the existing `main:` list in `_data/navigation.yml`. Match the indentation of the other entries.

```yaml
  - title: "Teaching"
    url: /teaching/
```

## 4. Preview and publish

**Optional local preview.** With Ruby and Bundler installed, run these commands from the repository folder.

```bash
bundle install
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```

Open the local URL printed by Jekyll. Restart the server after changing configuration files.

**Publish on GitHub.** In your repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The free plan requires a public repository. Check **Actions** for the deployment result. [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Open your new site on a phone and a computer. Check the portrait, navigation, CV, contact links and any external resources. Test the CV in a signed-out browser to confirm visitors can open it.

## Credits and reuse

This site builds on [AcademicPages](https://github.com/academicpages/academicpages.github.io) and [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes). Keep the copyright and permission notice in the [MIT license](LICENSE) when reusing the code. Use your own personal content and check permissions for third-party figures, logos, photographs and book covers.
