Lovable, v0, Bolt, Cursor and Claude Code all write React. So more and more people own a folder with `App.tsx` and `package.json`, while the person who has to change a headline next month knows WordPress.

There is no button that converts one into the other. What works is to rebuild the **rendered page**, not the source code. I do this for a living, and this is the map I use.

## Pick the way first

| Way | Who edits the content | Keeps React | Best for |
|---|---|---|---|
| Rebuild the rendered pages | Anyone, in WordPress | No | Business and marketing sites |
| Embed the React part on a page | Page in WordPress, tool in code | Yes, on that page | Calculators, configurators, booking widgets |
| Headless: WordPress behind React | Posts in WordPress, layout in code | Yes, everywhere | Teams with a developer on staff |

One question decides it: who changes the site next month? If that person does not write code, take the first way.

## What each part becomes

| In the React project | In WordPress |
|---|---|
| Components | Sections or reusable blocks. A card that repeats becomes a template with real entries behind it |
| Tailwind classes | Normal CSS with a few global colours and sizes |
| Routes | Pages with the same addresses |
| Props and JSON files with texts, team, prices | Posts and custom fields |
| State and hooks for menus, tabs, sliders | A few lines of plain JavaScript |
| Framer Motion | CSS animations, most look the same |
| API routes, Supabase tables, logins | Do not move by themselves. Forms go to a form plugin, a member area has to be planned |

Pasting the whole compiled Tailwind file into WordPress does work. Nobody can maintain it afterwards.

## Save the rendered HTML, not the source

With Next.js a static export gives you clean markup. For a client-rendered app, open the page, scroll to the end so that lazy sections load, and run this in the console:

```js
// copies the finished markup, without scripts
const page = document.documentElement.cloneNode(true);
page.querySelectorAll('script, noscript').forEach((el) => el.remove());
copy(page.outerHTML);
```

`copy()` is a helper of the browser console, so it works there and not in your own code.

Entry animations are the usual trap. Elements that wait for a scroll trigger are saved with `opacity: 0`, and the new page looks empty. Search the saved markup for it before you start to build:

```js
[...document.querySelectorAll('[style*="opacity: 0"]')].length
```

## The order I work in

1. Open every page at phone, tablet and desktop width. That is the target.
2. List what is dynamic: forms, filters, prices, anything from a database.
3. Set up WordPress on a private address. Take global colours and fonts from the Tailwind config.
4. Build one page completely, compare it with the original, then do the rest.
5. Turn repeated content into entries.
6. Connect forms, analytics and redirects.
7. Compare the JavaScript weight. The WordPress version should load less than the React one. If it does not, something unnecessary came along.

## When to leave it in React

Dashboards, user accounts, live data: keep it. WordPress can hold the public pages, and the product stays on `app.yourdomain.com`. Both sides can then change without hurting each other.

Also leave it if editing text is the only problem. A small content system is often enough. I compared [4 ways to add a blog or CMS to an AI-built site](https://mojibur.com/blog/add-blog-cms-lovable-website/).

Prices, time and the FAQ are in the [full version on my site](https://mojibur.com/blog/convert-react-nextjs-website-to-wordpress/). If you would rather hand it over, that is [my conversion service](https://mojibur.com/ai-website-to-wordpress/).

Which part gave you the most trouble when you moved off React? For me it is still the content hidden in props.
