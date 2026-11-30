# Saudi Arabia e-Visa: Website & Blog

**Live site:** [saudi-me.netlify.app](https://saudi-me.netlify.app/)

A responsive marketing website and blog for a visa-services business. I built it from a Figma design using Next.js, TypeScript, Tailwind CSS and the Sanity content management system.

The main feature is the blog. **Anyone on the team can write and publish a post from a simple online editor. They don't need a developer, any code, or a new release of the website.**

### What this project shows I can do

- **Turn a design into a working product.** I built a Figma design into a site that matches it closely on phones, tablets, laptops and large screens.
- **Give non-technical people control of their content.** I connected the website to a content management system (CMS), so editors publish posts themselves.
- **Build features people expect from a modern blog.** Live search, topic filters, page numbers, an automatic table of contents, and link previews for Google and social media.
- **Handle the details that make a site feel finished.** Loading states, empty results, error pages, missing images, and a working back button.

---

## How the blog works, in plain English

There are three parts:

```
  Editor (Sanity Studio)      →      Content store (Sanity)      →      The website
  where posts are written            where posts are saved              where readers find them
```

### For the person writing a post

1. **Log in** to Sanity Studio, an online editor that works like filling in a form.
2. **Fill in the post:** title, cover image, topics, author, publish date, a short summary and the main text. The main text can have headings, paragraphs, quotes, bullet lists, links and images. The post's web address is created automatically from the title.
3. **Pick a layout:**
   - **Short-form:** a quick read, such as news or an update.
   - **Long-form:** an in-depth guide. It gets a table of contents built automatically from its headings.
4. **Click Publish.** The post goes live on the blog without a developer.

### What readers get

- **A blog page** that lists 10 posts per page with page numbers.
- **Keyword search.** Results update as you type, and posts with the keyword in the title rank above posts that only mention it in the text.
- **Topic filters.** Tick one or more topics, such as *Tourism Visa*, *Business Visa* or *Umrah Visa*, to narrow the list.
- **Shareable results.** The search, the chosen topics and the page number are all saved in the web address. You can bookmark or share a filtered view, and the browser's back button works as expected.
- **A smooth wait.** Placeholder cards appear while results load, and a clear message appears when nothing matches.
- **Easy navigation on long posts.** The table of contents follows you as you scroll and highlights the section you're reading. Click a heading to glide to it.
- **Good previews when shared.** Every post has its own title, description and image for Google results and for links shared on WhatsApp, LinkedIn or X.
- **Fresh content in the footer.** The "Latest News" section always shows the four newest posts, with no manual updates.

---

## From Figma design to a blog anyone can update

1. **Built the layout from the Figma file.** I matched spacing, typography (DM Sans), brand colours and imagery. The layout adapts across four screen sizes, and phones get a slide-out menu.
2. **Split the design into reusable building blocks.** About 25 components, including the header, footer, post card, FAQ accordion, author box and pagination. A change in one place updates everywhere it's used.
3. **Designed the content structure.** I decided which fields a post needs (title, image, topics, author, layout type, date, summary, body) so the editor's form matches what the design displays.
4. **Connected the website to Sanity.** I wrote the queries that list, search, filter, count and load posts.
5. **Built the reader features.** Search, topic filters, pagination, the table of contents, and search-engine and social-media previews.
6. **Handled the edge cases.** Loading screens, a friendly error page, a "post not found" page, empty search results, and posts with no cover image.
7. **Deployed it** to Netlify, where it's live.

**The result:** the business owns its content. Publishing a new article takes minutes in the editor instead of a request to a developer.

---

## Technical deep dive

Each decision below includes a plain-English note on why it matters.

### Tech stack

| Tool | What it's used for |
|---|---|
| **Next.js 16 (App Router)** | Page routing, rendering pages on the server, and page metadata for search engines |
| **React 19 + TypeScript** | Interface components, with type checking to catch mistakes early |
| **Tailwind CSS 4** | Styling and the responsive layout for each screen size |
| **Sanity** (`next-sanity`, GROQ) | The CMS editors use, and the query language for fetching posts |
| **Portable Text** | Turns the editor's rich text into styled headings, quotes, lists, links and images |
| **Sanity image CDN** + `next/image` | Fast, correctly sized images |
| **Netlify** | Hosting |

### Key engineering decisions

**1. One query handles search, filtering, ranking and pagination**
The blog sends a single GROQ query to Sanity. The query searches the title and body, keeps only posts in the selected topics, and ranks results by relevance: title matches count 3× more than body matches. It then returns only the 10 posts for the current page. A separate count query works out the total number of pages.
*Why it matters: the browser never downloads more posts than it shows, so the page stays fast as the blog grows.*

**2. The web address is the single source of truth**
Search terms, topics and page number live in the URL (for example `/blog?q=umrah&category=Tourism+Visa&page=2`). The server reads the URL and renders the right results.
*Why it matters: every view can be shared, bookmarked and reached with the back button, and search engines can read the pages.*

**3. Search that feels instant without overloading the server**
Typing waits for a short pause (900 ms) before searching, and topic clicks wait 300 ms. Placeholder cards appear on the first keystroke, so the page responds immediately. A shared React context coordinates the loading state between the search box, the filters and the results.
*Why it matters: the site feels quick but doesn't send a request for every letter typed.*

**4. Fixed a race condition in the topic filter**
If someone clicks several topics quickly, a slow page update could arrive late and undo their newer clicks. The filter remembers which updates it made itself and ignores them when they arrive late. It still reacts to genuine outside changes, such as the back button.
*Why it matters: the checkboxes always show what the user actually picked.*

**5. Sticky table of contents with section tracking**
The table of contents is generated from each post's headings. The same function creates each heading's anchor ID and its table-of-contents link, so they always match. An `IntersectionObserver` highlights the section in view, and a `ResizeObserver` keeps the sidebar the right height as content loads.
*Why it matters: long guides are easy to navigate, and editors don't have to build anything by hand.*

**6. Server and client components used deliberately**
Data fetching happens in server components, so database queries never run in the visitor's browser. Only interactive parts are client components: the search box, filters, menu and table of contents. React's `cache()` loads each post once, even though both the page and its preview metadata need it.
*Why it matters: less JavaScript sent to the visitor and no duplicate database calls.*

**7. Search-engine and social-media metadata**
Every page has a title built from a shared template ("Post title | Saudi Arabia e-Visa"). Each post produces its own description and a 1200×630 share image, the size social platforms expect.
*Why it matters: posts look professional in Google results and in shared links.*

**8. Images sized for the job**
Images are cropped and resized by Sanity's image CDN to the exact size each spot needs, served in modern formats, and lazy-loaded by `next/image`.
*Why it matters: faster pages, especially on mobile data.*

### Project structure

```
app/
├── page.tsx                 Home page
├── about/                   About page
├── blog/
│   ├── page.tsx             Blog list with search, filters and pagination
│   ├── [slug]/page.tsx      A single post (chooses short- or long-form layout)
│   ├── loading.tsx          Loading screen
│   ├── error.tsx            Friendly error page
│   └── not-found.tsx        "Post not found" page
├── component/               Reusable building blocks (header, post list, filters, TOC…)
├── lib/sanity/              Sanity connection, queries and image helper
└── studio/schemaTypes/      The post structure editors fill in
```

### Run it locally

```bash
npm install
```

Create a `.env.local` file with your Sanity project details:

```
NEXT_PUBLIC_SANITY_PROJECT_ID=your_project_id
NEXT_PUBLIC_SANITY_DATASET=production
```

Then start the development server and open [http://localhost:3000](http://localhost:3000):

```bash
npm run dev
```
