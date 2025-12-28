# AnyRide – Technical Wiki

Welcome to the AnyRide technical wiki. This space documents **how the codebase works**, the **architectural decisions**, and **implementation details** that are intentionally kept out of the README.

The goal of this wiki is to provide a single source of truth for engineers working on or reviewing the AnyRide frontend.

---

## 📌 Scope of This Wiki

This wiki covers:

* Application architecture and design decisions
* Routing and navigation structure
* State management approach
* Environment configuration
* Known issues and technical limitations
* Planned improvements

This wiki does **not** cover:

* Marketing or product copy
* Legal documents (Terms of Service, Privacy Policy)
* End‑user guides

---

## 🧱 Architecture Overview

AnyRide is built using **Next.js App Router**, leveraging server components, route groups, and modern React patterns.

### Key Principles

* Clear separation of concerns
* Feature‑based component organization
* Scalable routing for rider and driver flows
* Production‑ready defaults

The architecture is designed to support future backend integration, authentication, and real‑time features without major refactoring.

---

## 🧭 Routing & Navigation

The application uses **Next.js App Router** with route groups to organize pages logically without affecting URL structure.

### Route Groups

* `(home)` – Public landing and informational pages
* `rider` – Rider‑specific views and flows
* `driver` – Driver‑specific views and flows

This approach allows shared layouts while keeping flows isolated.

### Navigation Rules

* Each navigation link must map to a valid route
* No dead or placeholder routes should exist in production
* Static informational pages (About, Contact, Terms, Privacy) are implemented as standalone routes

---

## 🧠 State Management

Global state is managed through a centralized store located in the `store/` directory.

### Responsibilities

* UI state (navigation, toggles)
* User session placeholders
* Shared application data

Local component state is preferred where global access is not required.

---

## 🔑 Environment Configuration

Environment variables are used for:

* API base URLs
* Third‑party integrations (e.g. maps)
* Environment‑specific configuration

All required variables are documented in the README and must be set in both local and production environments.

---

## ⚠️ Known Issues & Constraints

* Backend services are not yet integrated
* Some flows use placeholder data
* Authentication is not implemented

These constraints are intentional and aligned with the current project phase.

---

## 🔮 Future Improvements

Planned enhancements include:

* Backend and authentication integration
* Internationalization (EN, FR, SW)
* Improved error handling
* Testing strategy (unit + integration)
* Performance monitoring

---

## 📣 Contribution Notes

All major technical decisions should be documented in this wiki before implementation to ensure clarity and alignment.

For setup, deployment, and usage instructions, refer to the **README.md**.
