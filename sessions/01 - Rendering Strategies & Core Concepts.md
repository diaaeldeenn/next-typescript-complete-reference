# Next.js Session 01

---

## Why Next.js?

React works with **CSR (Client Side Rendering)**, meaning the browser receives an almost empty HTML file and JavaScript builds the entire page on the client side. This is fast for navigation but has two big problems: slow initial load and terrible SEO because search engine crawlers cannot read JavaScript-rendered content.

**Next.js** is a framework built on top of React by the Vercel team. It solves both problems by working with **SSR (Server Side Rendering)** and offering multiple rendering strategies depending on what each page needs.

Next.js is currently the best framework for SEO in the React ecosystem.

---

## SSR - Server Side Rendering

In Next.js, when you create a page, it lives on the server from the moment you deploy it. When a user makes a request to that page, the server builds the complete HTML and sends it back already fully rendered.

The browser receives a complete, readable HTML page immediately, not a skeleton that JavaScript has to fill in afterward.

The only thing that happens on the client side is CSS styling being applied. The content is already there.

```
User makes request
        ↓
Server builds the full HTML page
        ↓
Sends complete HTML to browser
        ↓
Browser displays it immediately (fast initial render)
```

### The Tradeoff

Next.js has a very fast initial render compared to React. However, navigation between pages (after the first load) is slightly slower than React, because each page transition involves the server building and sending a new page.

---

## Server Components vs Client Components

In Next.js, every component is one of two types.

### Server Component (Default)

Every component in Next.js is a Server Component by default. Server Components run entirely on the server. They can fetch data directly, access databases, and use server-only resources. They never send JavaScript to the browser, which makes them faster and lighter.

```tsx
// This is a Server Component by default (no "use client" at the top)
async function ProductsList() {
  // You can fetch directly here on the server
  const response = await fetch("https://my-pet-store-api.vercel.app/products");
  const products = await response.json();

  return (
    <ul>
      {products.map((product) => (
        <li key={product._id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

### Client Component

A Client Component is needed when you have code that requires the browser to run it: event handlers, `useState`, `useEffect`, or any interactivity.

Add `"use client"` at the very top of the file to mark it as a Client Component.

```tsx
"use client";

import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
```

### Why Does a Server Component Need “use client” for Events?

Think about it this way: if your component has an `onClick` handler, that event only makes sense on the browser. The user is the one clicking, not the server.

If a component with event listeners ran only on the server, there would be no way for it to respond to what the user does in the browser. That is why event-driven code must run on the client side.

But here is the important part: **Client Components still render on the server too**, just as HTML only. The JavaScript and event handling part is what gets sent to the browser separately, and that is where Hydration comes in.

- **Server Component →** Its JavaScript code is **not sent to the browser**. It runs on the server and generates the HTML.
- **Client Component →** Its JavaScript **is sent to the browser** so React can **hydrate** the component and enable **interactivity** such as `useState`, `useEffect`, and event handlers.

---

## Hydration

Hydration happens in Client Components. The server sends the rendered HTML to the browser, then React uses the JavaScript of the Client Component to attach event handlers and make the HTML interactive.

When Next.js renders a Client Component, here is what actually happens:

1. The server renders the component as plain HTML and sends it to the browser
2. The browser displays the HTML immediately (fast first paint)
3. The server also sends the JavaScript file separately, but it arrives empty of the HTML content
4. The browser then “hydrates” the page by attaching the event listeners and hooks to the already-displayed HTML

This process of attaching JavaScript behavior to server-rendered HTML is called **Hydration**.

```
Server sends:  complete HTML (visible immediately)
               +
               JavaScript file (events and hooks, attached afterward)

Browser:       displays HTML first → then attaches JS behavior (hydration)
```

Hydration only happens in Client Components. Server Components never go through this process because they have no JavaScript to attach.

---

## The 5 Rendering Strategies

### 1. CSR - Client Side Rendering

The original React approach. The server sends an empty HTML shell and JavaScript builds everything in the browser.

```
Server → empty HTML + JS bundle → Browser builds the page
```

**Good for:** apps where SEO does not matter (dashboards, admin panels, internal tools)

**Bad for:** SEO, initial load speed

---

### 2. SSR - Server Side Rendering

The server builds the full HTML on every request and sends it to the browser.

```
User request → Server builds HTML → Sends complete HTML → Browser displays
```

**Good for:** pages that need fresh data on every request and need good SEO

**Bad for:** high server load (every request rebuilds the page), slightly slower navigation between pages

```tsx
// In Next.js App Router, every async Server Component is SSR by default
async function ProductPage({ params }) {
  const product = await fetch(
    `https://my-pet-store-api.vercel.app/products/${params.id}`,
    { cache: "no-store" } // tells Next.js to never cache this, always fetch fresh
  );
  const data = await product.json();

  return <h1>{data.name}</h1>;
}
```

---

### 3. SSG - Static Site Generation

The page is built once at build time (when you run `next build`) and stored as a static HTML file on the server. Every user gets the exact same pre-built file instantly, no server work needed per request.

```
Build time → Next.js builds all pages → Stores as static HTML files
User request → Server sends pre-built file instantly
```

**Good for:** content that rarely or never changes (blog posts, documentation, marketing pages, about us pages)

**Bad for:** data that changes frequently, because if the data changes you must redeploy the entire application to update the static file

```tsx
// SSG in Next.js App Router - fetch without cache: "no-store"
async function BlogPost({ params }) {
  const response = await fetch(
    `https://my-pet-store-api.vercel.app/posts/${params.id}`
    // no cache option = Next.js caches this at build time (SSG)
  );
  const post = await response.json();

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

---

### 4. ISR - Incremental Static Regeneration

ISR solves the main problem with SSG. Instead of rebuilding the entire site when data changes, ISR lets you rebuild individual pages automatically after a set amount of time.

The page starts as a static file (fast like SSG), but after the time you specify expires, the next request triggers a background rebuild of just that page with fresh data.

```
Build time → Pages built as static HTML
User request → Gets static file (fast)
After X seconds → Next request triggers background rebuild
Next user → Gets updated static file
```

**Good for:** pages that need to be fast but also need somewhat fresh data (product pages, news articles, prices)

```tsx
async function ProductPage({ params }) {
  const response = await fetch(
    `https://my-pet-store-api.vercel.app/products/${params.id}`,
    { next: { revalidate: 60 } } // rebuild this page every 60 seconds if requested
  );
  const product = await response.json();

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.price} EGP</p>
    </div>
  );
}
```

`revalidate: 60` means the static version is kept for 60 seconds. After that, the next request triggers a background rebuild and all subsequent users get the fresh version.

---

### 5. PPR - Partial Prerendering

PPR is a newer Next.js feature that combines SSG and SSR in a single page. The idea is that most of a page is static and can be pre-built, but some parts need live data on every request.

Instead of choosing one strategy for the whole page, PPR lets different parts of the same page use different strategies.

```
One page:
├── Header (static, same for everyone)     → pre-rendered at build time
├── Product details (static)               → pre-rendered at build time
└── Personalized recommendations (dynamic) → rendered on every request
```

The static parts are delivered instantly. The dynamic parts stream in as they load, showing a loading state while they are being fetched.

```tsx
import { Suspense } from "react";

// This part is static - built at build time
async function ProductDetails({ id }) {
  const response = await fetch(
    `https://my-pet-store-api.vercel.app/products/${id}`
  );
  const product = await response.json();

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.price} EGP</p>
    </div>
  );
}

// This part is dynamic - fetched on every request
async function PersonalizedRecommendations({ userId }) {
  const response = await fetch(
    `https://my-pet-store-api.vercel.app/recommendations/${userId}`,
    { cache: "no-store" }
  );
  const recommendations = await response.json();

  return (
    <ul>
      {recommendations.map((item) => (
        <li key={item._id}>{item.name}</li>
      ))}
    </ul>
  );
}

// The page combines both
export default function ProductPage({ params }) {
  return (
    <div>
      {/* Static part loads instantly */}
      <ProductDetails id={params.id} />

      {/* Dynamic part streams in, shows loading while waiting */}
      <Suspense fallback={<p>Loading recommendations...</p>}>
        <PersonalizedRecommendations userId="diaa123" />
      </Suspense>
    </div>
  );
}
```

`Suspense` is the key to PPR. It wraps the dynamic part and shows a fallback while the dynamic content is being fetched. The static content is already visible to the user while the dynamic part loads in the background.

**Good for:** pages that are mostly static but have one or two personalized or real-time sections (e-commerce product pages with personalized recommendations, news pages with live comment counts)

---

## CSR vs SSR vs SSG vs ISR vs PPR

| Strategy | When HTML is built | Data freshness | Best for | Main drawback |
| --- | --- | --- | --- | --- |
| CSR | In the browser on every visit | Always fresh (fetched by browser) | Dashboards, internal tools, apps where SEO does not matter | Bad SEO, slow initial load |
| SSR | On the server on every request | Always fresh | Pages needing fresh data with good SEO | Server load, slightly slower page transitions |
| SSG | Once at build time | Only updates on redeploy | Blogs, docs, marketing pages | Data goes stale until redeploy |
| ISR | At build time, then rebuilt periodically | Fresh after revalidation window | Product pages, news, prices | Slight delay before fresh data appears |
| PPR | Static parts at build time, dynamic parts per request | Static parts cached, dynamic parts always fresh | Pages with mostly static content and some personalized sections | Newer feature, requires careful architecture |

---

## How to Create a Next.js App

```bash
npx create-next-app@latest
```

During setup, you will be asked several questions: project name, TypeScript, ESLint, Tailwind CSS, src directory, App Router, and import alias. Choose what fits your project.

### Fix tsconfig.json

After creating the project, open `tsconfig.json` and add `.next` to the `exclude` array to prevent TypeScript from trying to type-check Next.js’s internal build files.

```json
{
  "exclude": ["node_modules", ".next"]
}
```

---

*End of Next.js Session 01*