# Product Requirements Document (PRD) – Next.js & Supabase Tech Blog

**Version:** 1.0  
**Date:** 2024-08-12  
**Author:** Arnav Choudhary

---

## 1. Introduction & Vision

This document outlines the product requirements for a modern, performant, and scalable tech blog platform built with **Next.js** for the frontend and **Supabase** for backend services (Auth, Database, Storage). The goal is to create a high-quality platform for sharing technical content, providing an excellent experience for both readers and authors.

**Vision:**

* A space for developers, students, and tech enthusiasts to share tutorials, articles, and opinions.
* Focus on performance, scalability, SEO, and an intuitive content publishing workflow.

---

## 2. Goals & Objectives

* **Primary Goal:** Build a fully functional tech blog where authors can publish articles in `.mdx` format and users can read them.
* **Performance:** Achieve excellent Core Web Vitals and Lighthouse scores (>90).
* **Developer Experience:** Provide a streamlined workflow for creating and publishing blogs.
* **SEO:** Ensure content is discoverable by search engines.
* **Scalability:** Handle growth in both traffic and content volume.

---

## 3. Target Audience

* **Readers:** Developers, students, and IT professionals seeking technical content.
* **Authors/Admins:** Technical writers and developers creating/managing content.

---

## 4. Features & Functionality

### 4.1 Public Features

* **Homepage:** Paginated list of recent posts with title, summary, author, and date.
* **Blog Post Page:**

  * Renders `.mdx` content with custom React components.
  * Displays metadata (author, date, tags).
  * Syntax highlighting for code.
* **Tags System:** Filter posts by tag.
* **Search:** Keyword search by title or content.
* **Responsive Design:** Mobile-first UI.
* **SEO:** Metadata tags, Open Graph support, sitemap.xml, robots.txt.

### 4.2 Authenticated Features

* **Author Dashboard:**

  * Create, edit, delete blogs.
  * Upload `.mdx` file and fill in metadata.
  * View own published and draft posts.
* **Draft Support:** Save posts as drafts before publishing.

### 4.3 Admin Features

* Approve or reject posts.
* Manage users and roles.
* Edit or delete any post.

### 4.4 Content Management (MDX)

* `.mdx` for rich formatting and React components.
* `.mdx` stored in **Supabase Storage**.
* Metadata in `posts` table.

### 4.5 Authentication

* Email/password and GitHub OAuth support.
* Role-based access control.
* JWT-based session handling.

---

## 5. Technical Stack

| **Component**  | **Technology**        | **Rationale**                  |
| -------------- | --------------------- | ------------------------------ |
| Frontend       | Next.js               | SSG/ISR, SEO, DX               |
| Styling        | Tailwind CSS          | Utility-first, rapid UI dev    |
| UI Components  | shadcn/ui             | Accessible, composable UI      |
| Backend        | Supabase              | Integrated Auth, DB, Storage   |
| Database       | PostgreSQL (Supabase) | Robust & scalable              |
| Authentication | Supabase Auth         | Secure, supports social logins |
| File Storage   | Supabase Storage      | Store `.mdx` files             |
| Content Format | MDX                   | JSX in Markdown                |

---

## 6. Functional Requirements

* Store `.mdx` in Supabase Storage.
* Metadata in `posts` table with fields: `id`, `title`, `slug`, `author_id`, `tags`, `published_at`, `summary`, `status`.
* Role-based permissions with Supabase RLS.
* Full-text search capability (future enhancement).
* SEO-optimized static generation of published blogs.
* Image optimization via `next/image`.
* Draft and publish states for blogs.
* Admin approval workflow for published blogs.

---

## 7. Non-Functional Requirements

* **Performance:** Pages statically generated (SSG) or ISR for speed.
* **Security:**

  * Supabase RLS for database tables.
  * Keep API keys in environment variables.
* **Accessibility:** WCAG 2.1 AA compliance.
* **SEO:**

  * Sitemap.xml and robots.txt.
  * Semantic HTML.
  * SEO-friendly slugs.

---

## 8. Future Scope (v2+)

* Comments section.
* Newsletter subscription.
* PostgreSQL full-text search.
* Author public profiles.
* Analytics dashboard.

---

## 9. Timeline (MVP)

| Week | Tasks                                     |
| ---- | ----------------------------------------- |
| 1    | Project setup, Supabase integration, Auth |
| 2    | Blog storage in `.mdx` + retrieval API    |
| 3    | Blog listing & detail pages (public)      |
| 4    | Author dashboard + CRUD                   |
| 5    | Admin features, SEO, polish               |

---

## 10. Risks & Mitigation

* **Large `.mdx` parsing times** → Pre-render with Next.js.
* **Unauthorized edits** → Enforce RLS policies.
* **Slow search performance** → Implement indexing or caching.
* **SEO performance drops** → Use ISR and proper metadata handling.

---

## 11. Success Metrics

* 90%+ uptime.
* Average load time < 2 seconds.
* 50+ published posts in first 3 months.
