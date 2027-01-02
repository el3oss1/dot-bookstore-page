# Dot Bookstore: Website Overhaul Proposal

Author: Mustafa Essam Mohamed Ali · Group 3 · 1 January 2027

## 1. Today's site: what it has, and 3 problems from your audit

The client's old website is a set of hand-edited pages: the book list is out of date, it is slow on phones, and customers cannot order or ask to be notified. My published page has a sale heading, a short introduction and a book of the week. Its audit found three problems:

- The page has no meta description.
- The browser requests a missing `favicon.ico` and logs a 404 error.
- `style.css` blocks the first render (a very small effect).

## 2. Lighthouse audit

Mobile audit of https://el3oss1.github.io/dot-bookstore-page/

| Category | Score | Top finding | Fix |
|---|---|---|---|
| Performance | 100 | `style.css` blocks the first render | Inline the small CSS in the page head |
| Accessibility | 100 | No failed automated checks | Keep good contrast and test manually |
| Best Practices | 96 | Console 404 error for `favicon.ico` | Add a favicon and link it in the head |
| SEO | 90 | No meta description | Add a meta description tag in the head |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Score 90+ in all four Lighthouse categories on Mobile by the end of Phase 1.
- Keep Largest Contentful Paint under 2.5 s on Mobile.
- A customer can find a book and send a "Notify me" request in under 1 minute.

## 4. Proposed site

| Page or feature | Type | Why |
|---|---|---|
| About page | Static | Its content rarely changes |
| Searchable catalogue | Full-stack | The book list changes and must be searched |
| "Notify me" form | Full-stack | Each request must be saved |

All pages will be mobile-friendly, accessible and served over HTTPS.

## 5. Tools

- HTML, CSS and JavaScript for the front end
- Node.js with Express for the API
- PostgreSQL for the database
- GitHub Pages for the static pages, and a server host for the API and database
- Git, GitHub and Lighthouse

## 6. Plan

- **Phase 1:** fast, accessible static pages over HTTPS, to fix the most urgent problems.
- **Phase 2:** the database, the API and the searchable catalogue.
- **Phase 3:** the "Notify me" form, linked to books in the catalogue.

## 7. How we work

- Each change starts on a new branch from an up-to-date `main`.
- The developer opens a pull request, and another developer reviews it.
- The author fixes the comments, and merges after approval.
- Nobody pushes directly to `main`.

## 8. Risks

- **The book list becomes out of date again:** give the owner a simple way to update it, and assign someone to check it weekly.
- **Spam or misuse of the form:** validate the input on the server and limit repeated requests.

## Part A answers

**1. Static or full-stack?** A static site serves ready-made HTML and CSS files, while a full-stack web app has a front end, an API and a database that store and return changing data. The About page should be static because its content rarely changes, so it can stay simple, fast and free to host on GitHub Pages. The catalogue should be full-stack so the owner can update the book list in a database and customers can search the latest books. The "Notify me" form also needs to be full-stack because each request must be saved, and GitHub Pages cannot run server code or a database.

**2. The three most important problems** First, the 2.4 MB hero photo causes a 7.8 s Largest Contentful Paint, which hurts customers on phones and slow connections, so we would resize and compress it and serve it as WebP. Second, the site loads over http://, which puts every visitor at risk because their data can be read or changed on the way, so we would serve it only over HTTPS. Third, light grey text on white and book covers without alt text hurt people with low vision and screen reader users, so we would use darker text and describe each cover. The missing meta description matters less because it mainly affects how the site appears in search results, not whether customers can use it.

**3. The plan** First, the team would build fast, mobile-friendly and accessible static pages served over HTTPS, because this fixes the most urgent problems without needing a server. Second, we would add the database, the API and the searchable catalogue, because customers need an up-to-date book list and the next feature depends on this data. Third, we would add the "Notify me" form, which saves each request and links it to a book in the catalogue. Each developer would work on a separate branch created from an up-to-date main and open a pull request for every change. Another developer reviews it before it is merged, and any conflicts are resolved on the branch, so no one's work is overwritten.
