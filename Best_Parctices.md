# Best Practices Guide

## Next.js, Supabase, and Tailwind CSS Blog

**Version:** 1.0
**Date:** 2024-08-12

---

### 1. Introduction

This document provides technical guidelines and best practices for developing the tech blog. Adhering to these practices will ensure the codebase is maintainable, performant, and secure. This guide is a living document and should be updated as the project evolves.

---

### 2. General Development Workflow

#### Git & Version Control

* **Branching Strategy:**

  * `main`: Production-ready, deployable code.
  * `develop`: Integration branch for features.
  * `feature/<feature-name>`: Branch for new features.
* **Pull Requests (PRs):** All code must be reviewed before merging.
* **Commit Messages:** Follow the conventional commits format.

#### Environment Variables

* Store all secrets in `.env.local`, never commit them.
* Use `.env.example` for template purposes.
* Use `NEXT_PUBLIC_` prefix only for variables that need client-side access.

#### Code Quality

* Use **ESLint** and **Prettier**.
* Run lint/format checks pre-commit using **Husky**.

---

### 3. Next.js Best Practices

#### Project Structure

```
/src
├── /app
├── /components
│   ├── /ui
│   ├── /layout
│   └── /features
├── /lib
├── /styles
└── /types
```

#### Data Fetching

* Use **Static Rendering** for blog posts.
* Use **ISR** for dynamic pages like home or tags.
* Default to **Server Components**, use Client Components only when needed.

#### Image Optimization

* Always use `<Image>` from `next/image`.

#### SEO

* Use Next.js Metadata API for meta tags.
* Generate `sitemap.xml` dynamically.

---

### 4. Supabase Best Practices

#### Row Level Security (RLS)

* Enable RLS on all tables.
* Example policies:

```sql
CREATE POLICY "Published posts are publicly readable"
ON posts FOR SELECT
USING (is_published = true);

CREATE POLICY "Authors can create their own posts"
ON posts FOR INSERT
WITH CHECK (auth.uid() = author_id);
```

#### Data Access & Auth Helpers

* Use `@supabase/auth-helpers-nextjs`.
* Never expose `service_role` in client-side code.

#### Storing MDX Content

* Store metadata in `posts` table.
* Store `.mdx` files in Supabase Storage bucket.

---

### 5. Styling (Tailwind CSS & shadcn/ui)

* Define theme in `tailwind.config.js`.
* Use `cn` utility for merging Tailwind classes.
* Use Tailwind Prettier plugin for class sorting.

---

### 6. Security Checklist

* [ ] RLS enabled on all tables.
* [ ] No `service_role` keys on client.
* [ ] All secrets in `.env.local`.
* [ ] Sanitize user input.
* [ ] Using Supabase Auth Helpers for session management.

---

### 7. Additional Functional Best Practices

* **Accessibility:**

  * Use semantic HTML.
  * Test with screen readers.
* **Performance:**

  * Minimize JavaScript bundle size.
  * Use lazy loading for non-critical content.
* **Testing:**

  * Unit tests for components.
  * Integration tests for API routes.

---

### 8. Risks & Mitigation

| Risk                                | Impact                           | Mitigation                                              |
| ----------------------------------- | -------------------------------- | ------------------------------------------------------- |
| Misconfigured RLS policies          | Data leaks or unauthorized edits | Test policies in staging, peer reviews for SQL policies |
| Secret key exposure                 | Security breach                  | Restrict keys to server-side, use environment variables |
| Slow page loads for large blogs     | Poor user experience & SEO       | Use ISR, image optimization, and caching                |
| Broken builds due to schema changes | Downtime                         | Use database migrations and version control for schema  |
