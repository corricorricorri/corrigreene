# corrigreene.com

Corri Greene's portfolio. Plain HTML, CSS and JavaScript: nothing to install or build.

## What's here

| File | What it's for |
| --- | --- |
| `projects.js` | **The one you'll edit most.** Project text, credits, captions, image order, blog list |
| `index.html` | Layout and styles, plus the Info and Contact text |
| `img/` | Every image, as WebP |
| `share.jpg` | The picture that shows when someone shares the link |
| `inter-tight.woff2` | Backup font, used where Helvetica Neue isn't installed |

## See it while you edit

Double-click `index.html` to open it in a browser, and refresh after each save.

Or, in VS Code, install the **Live Server** extension (VS Code suggests it when you open this folder) and click **Go Live** at the bottom right. The page then refreshes every time you save.

## Common edits

**Change project text.** Open `projects.js`, search for the project's name, and edit the text between the `'quotes'`. Use a curly apostrophe (’) inside text. A straight one (') ends the text early and breaks the page.

**Add a blog post.** In `projects.js`, find `const POSTS` and add a line at the top of the list:

```js
['008','Your Post Title','Jan 2027'],
```

It links to `corricorricorri.com/blog/post008.html`.

**Change the order of the home page.** In `projects.js`, find `const HOME`. Each line is one row. The number after each project is how wide it is compared with its neighbors.

**Add or replace an image.**

1. Export it as WebP at two widths, 800 px and up to 1900 px, and name the files `project-name-800.webp` and `project-name-1900.webp`.
2. Put both in `img/`.
3. In `projects.js`, add it to `const IMG` with its widths and the height of the larger file: `"project-name":[[800,1900],1267],`
4. Add a short description to `const ALT`: `'project-name':'What the picture shows',`
5. Use it in a project's `rows`: `{k:'project-name',c:'Optional caption.'}`

**Change the home page to gray.** On the second line of `index.html`, change `data-grid="color"` to `data-grid="gray"`.

## Save your changes to GitHub

In VS Code, open **Source Control** in the left bar, type a short note about what you changed, click **Commit**, then **Sync Changes**. If the site is live on GitHub Pages, it updates by itself shortly after.

## Go live at corrigreene.com

1. On GitHub, open the repository, then **Settings > Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**. On a free GitHub account the repository has to be public for this.
3. On the same page, type `corrigreene.com` under **Custom domain** and click **Save**. Do this before step 4. GitHub adds a file called `CNAME`; in VS Code, click **Sync Changes** to bring it into your folder.
4. Where you bought the domain, open its DNS settings. Remove any default website records for `@` and `www`, but leave the email records (MX and TXT) alone. Then add:

   | Type | Name | Value |
   | --- | --- | --- |
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | YOUR-GITHUB-USERNAME.github.io |

5. Back in **Settings > Pages**, turn on **Enforce HTTPS** once it lets you. DNS changes can take up to 24 hours.

GitHub's own guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

studio@corrigreene.com is separate from the website. Set it up with your domain company or an email provider.
