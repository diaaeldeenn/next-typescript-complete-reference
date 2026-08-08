# Next.js Session 02

---

## Next.js Routing

Next.js uses a **file-system based router**. The folder structure inside the `app` directory directly maps to your application's URLs. No configuration needed.

### How to Create a Route

1. Create a folder inside the `app` directory with the route name
2. Inside that folder, create a file named `page.tsx`

```
app/
├── page.tsx              → /          (Home page)
├── about/
│   └── page.tsx          → /about
├── products/
│   └── page.tsx          → /products
└── contact/
    └── page.tsx          → /contact
```

```tsx
// app/about/page.tsx
export default function AboutPage() {
  return <h1>About Us</h1>;
}
```

### Important Rules

- Route folder names are **case-sensitive**: `About` and `about` are two different routes
- Always use **lowercase** for route folder names as a best practice

---

## Creating Components That Are NOT Routes

If you create a folder inside `app`, Next.js treats it as a route. But sometimes you need to put component files inside `app` without them becoming routes. There are 2 ways to do this.

### Way 1: Prefix the folder name with `_`

Any folder starting with `_` is ignored by the router.

```
app/
├── _components/
│   ├── Navbar.tsx        → not a route, just a component
│   └── Footer.tsx        → not a route, just a component
└── page.tsx              → /
```

### Way 2: Put the folder outside `app` but inside `src`

```
src/
├── app/
│   └── page.tsx
└── components/           → not inside app, so not a route
    ├── Navbar.tsx
    └── Footer.tsx
```

---

## Grouping Folders with ()

Route groups let you organize routes into logical groups without affecting the URL structure. The folder name wrapped in `()` is ignored in the URL.

```
app/
└── (pages)/
    ├── about/
    │   └── page.tsx      → /about  (not /pages/about)
    └── products/
        └── page.tsx      → /products  (not /pages/products)
```

The `(pages)` folder exists only for organization. It does not appear in the URL at all.

---

## Nested Routes

Create nested folders to create nested URLs.

```
app/
└── (pages)/
    └── products/
        └── page.tsx              → /products
        └── electronics/
            └── page.tsx          → /products/electronics
            └── phones/
                └── page.tsx      → /products/electronics/phones
```

```tsx
// app/(pages)/products/electronics/page.tsx
export default function ElectronicsPage() {
  return <h1>Electronics</h1>;
}
```

---

## URL Redirection

### Redirect Inside a Component

Use the `redirect` function from Next.js to redirect from inside a Server Component.

```tsx
import { redirect } from "next/navigation";

export default async function ProductsPage() {
  const isLoggedIn = false;

  if (!isLoggedIn) {
    redirect("/login"); // immediately redirects, no return needed after this
  }

  return <h1>Products</h1>;
}
```

### Redirect in next.config.ts

For permanent URL redirects (like when you rename a route), add them to `next.config.ts`. This handles the redirect at the server level before any page even loads.

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/products",           // old URL
        destination: "/products/all",  // new URL
        permanent: true,               // 308 permanent redirect (good for SEO)
      },
      {
        source: "/old-about",
        destination: "/about",
        permanent: false,              // 307 temporary redirect
      },
    ];
  },
};

export default nextConfig;
```

`permanent: true` sends a 308 status code, which tells search engines to update their index to the new URL. `permanent: false` sends a 307, which means the redirect is temporary.

> **Important:** After any change to `next.config.ts`, you must restart the development server for the changes to take effect.
> 

---

## Dynamic Routing

Dynamic routes handle URLs where part of the path is a variable, like a product ID or a blog post slug.

Create a folder with the parameter name wrapped in square brackets `[id]`.

```
app/
└── (pages)/
    └── products/
        ├── page.tsx              → /products
        └── [id]/
            └── page.tsx          → /products/1, /products/2, /products/abc ...
```

### In a Server Component (Recommended)

```tsx
// app/(pages)/products/[id]/page.tsx
interface PagePropsI {
  params: Promise<{ id: string }>;
}

export default async function ProductPage({ params }: PagePropsI) {
  const { id } = await params;

  const response = await fetch(
    `https://my-pet-store-api.vercel.app/products/${id}`
  );
  const data = await response.json();
  const product = data.data;

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.price} EGP</p>
    </div>
  );
}
```

In the App Router, `params` is a Promise and must be awaited before you can use it.

### In a Client Component

```tsx
"use client";

import { use } from "react";

interface PagePropsI {
  params: Promise<{ id: string }>;
}

export default function ProductPage({ params }: PagePropsI) {
  const { id } = use(params); // use() unwraps a Promise in a Client Component

  return <div>Product ID: {id}</div>;
}
```

In a Client Component, you cannot use `await` directly (because it is not async), so you use React's `use()` hook to unwrap the Promise instead.

---

## Active Navbar

### In React

In React, we use `NavLink` from `react-router-dom` which automatically adds an `active` class.

```jsx
import { NavLink } from "react-router-dom";

function Navbar() {
  return (
    <nav>
      <NavLink to="/" className={({ isActive }) => isActive ? "active" : ""}>Home</NavLink>
      <NavLink to="/about" className={({ isActive }) => isActive ? "active" : ""}>About</NavLink>
    </nav>
  );
}
```

### In Next.js

Next.js does not have `NavLink`. Instead, use the `usePathname` hook to get the current URL path and compare it manually.

```tsx
"use client"; // usePathname is a hook, so this must be a Client Component

import Link from "next/link";
import { usePathname } from "next/navigation";

const links = [
  { href: "/", label: "Home" },
  { href: "/products", label: "Products" },
  { href: "/about", label: "About" },
];

export default function Navbar() {
  const pathname = usePathname(); // returns the current path, e.g. "/products"

  return (
    <nav>
      {links.map((link) => (
        <Link
          key={link.href}
          href={link.href}
          className={pathname === link.href ? "active" : ""}
        >
          {link.label}
        </Link>
      ))}
    </nav>
  );
}
```

`usePathname()` returns the current path as a string. You compare it to each link's `href` to decide which one should be marked as active.

---

## Important Rule: Keep Components as Server Components

Always keep components that contain important application content as **Server Components** unless you specifically need client-side features (events, hooks, browser APIs).

Server Components are better for SEO because search engines can read their HTML directly. They are also faster because they do not send JavaScript to the browser.

Only add `"use client"` when you actually need:

- Event handlers (`onClick`, `onChange`, etc.)
- React hooks (`useState`, `useEffect`, `useRef`, etc.)
- Browser-only APIs (`localStorage`, `window`, etc.)

```tsx
// Good: Navbar content is server-rendered for SEO
// But the interactive part (usePathname) is isolated in a small Client Component

// app/_components/NavLinks.tsx
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";

export default function NavLinks() {
  const pathname = usePathname();
  // ... interactive nav logic
}

// app/_components/Navbar.tsx (Server Component)
import NavLinks from "./NavLinks";

export default function Navbar() {
  return (
    <nav>
      <h1>Pet Store</h1>
      <NavLinks /> {/* only the interactive part is a Client Component */}
    </nav>
  );
}
```

---

## API Calls in Next.js

Next.js uses `fetch` natively, with extra options for controlling caching behavior.

### Service Folder Pattern

Organize all API functions in a `services` folder so they are reusable across multiple pages.

```
src/
├── app/
└── services/
    ├── products.service.ts
    └── auth.service.ts
```

```tsx
// src/services/products.service.ts
const API_URL = process.env.NEXT_PUBLIC_API_URL;

export async function getAllProducts() {
  try {
    const response = await fetch(`${API_URL}/products`);
    const data = await response.json();
    return data;
  } catch (error) {
    console.log(error);
  }
}

export async function getProductById(id: string) {
  try {
    const response = await fetch(`${API_URL}/products/${id}`);
    const data = await response.json();
    return data;
  } catch (error) {
    console.log(error);
  }
}
```

```tsx
// app/(pages)/products/page.tsx
import { getAllProducts } from "@/services/products.service";
import { ProductI } from "@/types/product.types";

export default async function ProductsPage() {
  const { data } = await getAllProducts();
  const products: ProductI[] = data;

  return (
    <ul>
      {products.map((product) => (
        <li key={product._id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

### POST, PUT, PATCH Requests

```tsx
// src/services/auth.service.ts
export async function signUp(formData: RegisterSchemaT) {
  const response = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/auth/signup`, {
    method: "POST",
    body: JSON.stringify(formData),
    headers: { "Content-Type": "application/json" },
  });
  const data = await response.json();
  return data;
}

export async function updateProfile(id: string, formData: ProfileSchemaT) {
  const response = await fetch(
    `${process.env.NEXT_PUBLIC_API_URL}/users/${id}`,
    {
      method: "PUT",
      body: JSON.stringify(formData),
      headers: { "Content-Type": "application/json" },
    }
  );
  const data = await response.json();
  return data;
}
```

---

## Controlling Rendering Strategy via fetch

Next.js lets you control SSR, SSG, and ISR by passing options to `fetch`.

### SSR (Always Fresh - Default)

```tsx
const response = await fetch(`${API_URL}/products`, {
  cache: "no-store", // never cache, always fetch fresh on every request
});
```

### SSG (Build Time Only)

```tsx
const response = await fetch(`${API_URL}/products`, {
  cache: "force-cache", // cache once at build time, never refetch
});
```

### ISR (Rebuild After Time)

```tsx
const response = await fetch(`${API_URL}/products`, {
  next: { revalidate: 60 }, // rebuild after 60 seconds when next request comes in
});
```

---

## Loading UI

Create a `loading.tsx` file in any route folder and Next.js automatically shows it while the page data is loading.

```
app/
├── loading.tsx              → shown while / is loading
└── products/
    ├── loading.tsx          → shown while /products is loading
    └── page.tsx
```

```tsx
// app/loading.tsx
export default function Loading() {
  return (
    <div className="flex justify-center items-center min-h-screen">
      <div className="animate-spin rounded-full h-12 w-12 border-t-2 border-blue-500" />
    </div>
  );
}
```

---

## Not Found Page

Create a `not-found.tsx` file to show a custom 404 page when a route does not exist.

```tsx
// app/not-found.tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div className="flex flex-col items-center justify-center min-h-screen gap-4">
      <h1 className="text-4xl font-bold">404</h1>
      <p className="text-gray-500">The page you are looking for does not exist.</p>
      <Link href="/" className="text-blue-500 hover:underline">
        Go back home
      </Link>
    </div>
  );
}
```

You can also trigger the not-found page manually from inside a page when data is not found.

```tsx
import { notFound } from "next/navigation";

export default async function ProductPage({ params }) {
  const { id } = await params;
  const response = await fetch(`${API_URL}/products/${id}`);
  const data = await response.json();

  if (!data || !data.data) {
    notFound(); // renders the not-found.tsx page
  }

  return <h1>{data.data.name}</h1>;
}
```

---

## Image Component in Next.js

Next.js provides an `<Image>` component that extends the native HTML `<img>` element with automatic optimizations.

**What it does automatically:**

- Serves correctly sized images for each device
- Converts to modern formats like WebP
- Prevents layout shift while images load
- Lazy loads images (only loads when entering the viewport)
- Supports blur placeholders while loading

```tsx
import Image from "next/image";

// Local image with known dimensions
function ProductCard({ product }) {
  return (
    <div>
      <Image
        src={product.image}
        alt={product.name}
        width={400}
        height={300}
      />
      <h2>{product.name}</h2>
    </div>
  );
}
```

### Using fill

`fill` makes the image take the full width and height of its parent. The parent must have `position: relative` and a defined size.

```tsx
<div className="relative w-full h-64">
  <Image
    src={product.image}
    alt={product.name}
    fill
    className="object-cover"
  />
</div>
```

### Allowing Remote Images

By default, Next.js only allows images from your own domain. To allow images from an external API or CDN, add the hostname to `next.config.ts`.

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "s3.amazonaws.com",
        pathname: "/my-bucket/**",
      },
      {
        protocol: "https",
        hostname: "my-pet-store-api.vercel.app",
      },
    ],
  },
};

export default nextConfig;
```

> **Remember:** After changing `next.config.ts`, restart the server.
> 

---

## Common Components Folder

Components used in more than one place (like Navbar, Footer, Button, Card) go in a folder called `common`.

```
src/
├── app/
└── components/
    └── common/
        ├── Navbar.tsx
        ├── Footer.tsx
        ├── Button.tsx
        └── Card.tsx
```

---

## Environment Variables in Next.js

Environment variables let you store sensitive data (like API URLs and secret keys) outside your code.

### Create the .env file

```
src/
├── .env.local        → for local development (not committed to Git)
├── .env              → shared defaults
└── .env.production   → for production
```

```bash
# .env.local
NEXT_PUBLIC_API_URL=https://my-pet-store-api.vercel.app
SECRET_API_KEY=your-secret-key-here
```

### NEXT_PUBLIC prefix

- Variables starting with `NEXT_PUBLIC_` are exposed to the **browser** (client side)
- Variables WITHOUT the prefix are only available on the **server**

```tsx
// Available on both server and client
const apiUrl = process.env.NEXT_PUBLIC_API_URL;

// Only available on the server - never sent to the browser
const secretKey = process.env.SECRET_API_KEY;
```

```tsx
// Server Component - can use both types
export default async function ProductsPage() {
  const response = await fetch(process.env.NEXT_PUBLIC_API_URL + "/products");
  const secretKey = process.env.SECRET_API_KEY; // works fine here
  // ...
}
```

```tsx
"use client";

// Client Component - can only use NEXT_PUBLIC_ variables
function SearchBar() {
  const apiUrl = process.env.NEXT_PUBLIC_API_URL; // works
  const secret = process.env.SECRET_API_KEY;      // undefined in the browser, never exposed
}
```

### Add .env.local to .gitignore

```
# .gitignore
.env.local
.env*.local
```

Never commit environment files containing real API keys or secrets to Git.

---

*End of Next.js Session 02*