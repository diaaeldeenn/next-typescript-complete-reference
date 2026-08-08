<p align="center">
  <img src="./assets/banner.png" alt="Next.js & TypeScript Complete Reference Guide Banner" width="100%">
</p>

<h1 align="center">📚 Next.js & TypeScript Complete Reference Guide</h1>

<p align="center">
A complete Next.js & TypeScript reference built from real sessions - covering rendering strategies, file-system routing, authentication with NextAuth.js, middleware, server actions, and a full TypeScript foundation. Designed for developers who want to understand the why, not just the how.
</p>

<p align="center">
  <a href="https://github.com/diaaeldeenn">
    <img src="https://img.shields.io/badge/GitHub-diaaeldeenn-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://linkedin.com/in/diaaelseady">
    <img src="https://img.shields.io/badge/LinkedIn-Diaa%20Elseady-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</p>

<p align="center">

![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey?style=flat-square)

</p>

---

# 👋 About

Hi, I'm **Eng. Diaa Elseady**, a **Full Stack Developer** specializing in:

- React.js
- Next.js
- Node.js
- Express.js
- NestJS
- MongoDB
- TypeScript

This is the **third reference in the series** - following the [JavaScript & Bootstrap](https://github.com/diaaeldeenn/javascript-complete-reference-guide) and [React & Tailwind CSS](https://github.com/diaaeldeenn/react-tailwind-complete-reference) guides.

It covers Next.js from the ground up through production-level authentication patterns, plus a complete TypeScript session - all written from scratch, structured from real sessions, and designed to be the only resource you need.

---

# ✨ Features

- 📖 Progressive learning path from fundamentals to advanced
- 💻 Real code examples from actual projects
- 🎯 Interview-focused explanations on every major topic
- ⚡ Covers all 5 rendering strategies (CSR, SSR, SSG, ISR, PPR)
- 🔐 Production-level auth with NextAuth.js, Middleware, and Server Actions
- 🧠 Deep dives into Server vs Client Components and Hydration
- 🔷 Complete TypeScript foundation with generics and utility types
- 🚀 Beginner-friendly structure, senior-level depth

---

# 📚 Sessions

| # | Session | Level | Status |
|---|---------|-------|--------|
| 01 | [Rendering Strategies & Core Concepts](./sessions/01%20-%20Rendering%20Strategies%20%26%20Core%20Concepts.md) | 🟡 Intermediate | ✅ |
| 02 | [Routing, API Calls & Project Structure](./sessions/02%20-%20Routing%2C%20API%20Calls%20%26%20Project%20Structure.md) | 🟡 Intermediate | ✅ |
| 03 | [Authentication, Middleware & Server Actions](./sessions/03%20-%20Authentication%2C%20Middleware%20%26%20Server%20Actions.md) | 🔴 Advanced | ✅ |
| 04 | [TypeScript](./sessions/04%20-%20TypeScript.md) | 🟢 From Zero To Hero | ✅ |

---

# 📖 Topics Covered

<details>

<summary><b>Click to Expand</b></summary>

## Session 01 - Rendering Strategies & Core Concepts

- Why Next.js? CSR problems (SEO, initial load)
- SSR - Server Side Rendering
- Server Components vs Client Components
- Hydration
- CSR vs SSR vs SSG vs ISR vs PPR
- SSG - Static Site Generation
- ISR - Incremental Static Regeneration
- PPR - Partial Prerendering
- Suspense for streaming dynamic content
- How to create a Next.js app

---

## Session 02 - Routing, API Calls & Project Structure

- File-system based routing
- Creating routes and non-route components
- Grouping folders with ()
- Nested routes
- URL redirection (in component and in next.config.ts)
- Dynamic routing in Server and Client Components
- Active Navbar with usePathname
- Server Component vs Client Component rule
- API calls with fetch and the service folder pattern
- Controlling rendering strategy via fetch options
- Loading UI with loading.tsx
- Not Found page with not-found.tsx
- Image component and remote image configuration
- Environment variables and NEXT_PUBLIC prefix

---

## Session 03 - Authentication, Middleware & Server Actions

- NextAuth.js overview and HTTP-only cookie session storage
- Installation and environment setup
- Type declarations for NextAuth (next-auth.d.ts)
- Auth configuration with Credentials provider
- jwt and session callbacks
- Route handler ([...nextauth])
- Login page with signIn and redirect: false
- SessionProvider and AuthProvider setup
- Using the session in Server Components (getServerSession)
- Using the session in Client Components (useSession, signOut)
- Middleware for route protection (proxy.ts)
- Getting the token for API requests (authToken utility)
- Server Actions with protected requests
- Full authentication flow summary

---

## Session 04 - TypeScript

- What is TypeScript and TS = JS + Types
- Type Inference vs Type Annotation
- Primitive types (string, number, boolean, null, undefined, any, unknown, never, void)
- Arrays and Tuples
- Enums
- Functions (parameter types, return types, optional parameters)
- Interfaces
- Type Aliases
- Interface vs Type Alias
- Optional and readonly properties
- Union and Intersection types
- Type Narrowing (typeof, instanceof, in)
- Generics
- Utility Types (Partial, Required, Readonly, Pick, Omit, Record, ReturnType, Parameters)

</details>

---

# 💡 Interview Questions Covered

- What is the difference between CSR and SSR?
- What is Hydration and when does it happen?
- When should a component be a Server Component vs a Client Component?
- What is the difference between SSG and ISR?
- What is PPR and how does Suspense enable it?
- How does file-system routing work in Next.js?
- What is the difference between redirect() in a component and redirects in next.config.ts?
- Why use redirect: false in signIn?
- How does the jwt callback differ from the session callback in NextAuth?
- What is the purpose of Middleware in Next.js and when does it run?
- Why are Server Actions more secure than client-side API calls?
- What is the difference between Type Inference and Type Annotation?
- Interface vs Type Alias - when to use each?
- What are Generics and why are they useful?
- What is Type Narrowing?
- Partial vs Required vs Readonly - what does each do?

---

# 🎯 Who Is This Guide For?

✅ React developers moving into Next.js

✅ Junior developers preparing for interviews

✅ Senior developers preparing for interviews

✅ Developers adding TypeScript to their stack

✅ Full Stack developers building production Next.js apps

---

# 🚀 How to Use

1. Read the sessions in order — each one builds on the previous.
2. Type every code example yourself, don't copy-paste.
3. For Session 03, follow the steps sequentially — the auth setup has a specific order that matters.
4. For Session 04 (TypeScript), revisit it after building a Next.js project to see the types in a real context.
5. Review the interview questions at the end of each session.

---

# 📂 Repository Structure

```text
📦 next-typescript-complete-reference

├── assets/
│   └── banner.png
│
├── sessions/
│   ├── 01 - Rendering Strategies & Core Concepts.md
│   ├── 02 - Routing, API Calls & Project Structure.md
│   ├── 03 - Authentication, Middleware & Server Actions.md
│   └── 04 - TypeScript.md
│
└── README.md
```

---

# 📈 Roadmap

- ✅ [JavaScript & Bootstrap Reference](https://github.com/diaaeldeenn/javascript-complete-reference-guide)
- ✅ [React & Tailwind CSS Reference](https://github.com/diaaeldeenn/react-tailwind-complete-reference)
- ✅ Next.js & TypeScript Reference
- 🚧 Node.js & Express.js Reference
- 🚧 NestJS Reference
- 🚧 MongoDB Reference

---

# 🤝 Contributing

Contributions are always welcome!

If you'd like to improve this guide:

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Open a Pull Request.

---

# 📄 License

This project is licensed under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)**.

**In simple terms:**
- ✅ You can view, download, and share this guide freely
- ✅ You must give credit to the author (Eng. Diaa Elseady)
- ❌ You cannot use this guide for commercial purposes
- ❌ You cannot modify or distribute modified versions

For full license details, see the [LICENSE](./LICENSE) file.

---

# ⭐ Support

If you found this repository useful, please consider giving it a **⭐ Star**.

It helps the guide reach more developers and motivates me to keep building free references for the community.

---

# 🌐 Connect With Me

<p align="center">

<a href="https://linkedin.com/in/diaaelseady">
<img src="https://img.shields.io/badge/LinkedIn-Diaa%20Elseady-0077B5?style=for-the-badge&logo=linkedin&logoColor=white">
</a>

<a href="https://github.com/diaaeldeenn">
<img src="https://img.shields.io/badge/GitHub-diaaeldeenn-181717?style=for-the-badge&logo=github">
</a>

</p>

---

<p align="center">

### ❤️ Happy Coding!

**Made with passion by Eng. Diaa Elseady**

</p>
