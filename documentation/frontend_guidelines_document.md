# Frontend Guideline Document – project_nextjs

Welcome to the frontend guideline for the `project_nextjs` starter template. This document walks you through the architecture, design approach, styling, component structure, and other key frontend details. Whether you’re new to the project or onboarding a teammate, you’ll find everything you need to understand and work with our frontend setup.

## 1. Frontend Architecture

**Frameworks and Libraries**
- **Next.js (App Router)**: Provides file-based routing, server-side rendering (SSR), static site generation (SSG), and API routes in one framework.  
- **React**: Powers our UI in both server and client components.  
- **TypeScript**: Enforces types across components, pages, and API routes.  
- **Tailwind CSS**: Offers utility-first styling for rapid UI building.  
- **shadcn/ui**: Supplies accessible, Radix-based React components styled with Tailwind.  
- **next-themes**: Manages light/dark/system theme switching.  

**How It Supports Our Goals**
- **Scalability**: File-based routing and modular folders (`app/`, `components/`, `lib/`) make it easy to grow features without tangled imports.  
- **Maintainability**: TypeScript catches errors early, ESLint and Prettier keep code consistent, and a clear folder structure separates concerns (UI, auth, data).  
- **Performance**: SSR/SSG, automatic code splitting, and Tailwind’s JIT mode reduce page load times and bundle sizes.

## 2. Design Principles

**Key Principles**
1. **Usability**: Clean layouts, clear calls to action (buttons and links), and intuitive forms.  
2. **Accessibility**: shadcn/ui components are built on Radix, which follows WAI-ARIA guidelines. We add proper labels, role attributes, and keyboard support.  
3. **Responsiveness**: Mobile-first breakpoints in Tailwind ensure layouts adapt seamlessly from phones to desktops.  

**How We Apply Them**
- Forms include visible labels and error messages.  
- Buttons have focus and hover states for keyboard and mouse users.  
- Layout components (`app/layout.tsx`, `dashboard/layout.tsx`) use flex and grid utilities to adapt to varying screen sizes.

## 3. Styling and Theming

**Styling Approach**
- **Utility-First CSS**: Tailwind CSS classes live alongside JSX, promoting rapid iteration.  
- **Global Styles**: Defined in `app/globals.css` for base resets and custom CSS variables.  
- **Component-Level Styles**: Any custom CSS lives in its component directory or in `styles/` if shared across multiple components.

**CSS Methodology**
- We rely on Tailwind’s conventions rather than BEM or SMACSS. Conditional class names are managed via a `cn()` helper from `lib/utils.ts`.

**Theming**
- **next-themes** wraps the entire app in a `ThemeProvider` (in `app/layout.tsx`).  
- Users toggle themes with the `ThemeToggle` component; preferences persist in local storage.  
- Tailwind’s dark mode (`class` strategy) switches styles based on the applied theme class on `<html>`.

**Visual Style**
- **Overall Style**: Modern, flat design with subtle shadows and rounded corners.  
- **Color Palette**:
  • Primary: Indigo 600 (`#4F46E5`)  
  • Secondary: Purple 600 (`#6D28D9`)  
  • Accent: Emerald 500 (`#10B981`)  
  • Neutral Light: Gray 100 (`#F3F4F6`)  
  • Neutral Dark: Gray 800 (`#1F2937`)  
  • Background Light: White (`#FFFFFF`)  
  • Background Dark: Gray 900 (`#111827`)  

- **Font**: ‘Inter’, sans-serif. Loaded via a global import in `app/globals.css` or via Next.js `<Head>`.

## 4. Component Structure

**Organization**
- `/components`: Reusable pieces, grouped by feature (e.g., `ui/` for shadcn components, `auth-buttons.tsx`, `app-sidebar.tsx`, `theme-toggle.tsx`).  
- `/app`: Page and layout components follow Next.js conventions (e.g., `/app/dashboard/page.tsx`, `/app/layout.tsx`).

**Reusability**
- Components are small and focused: each does one thing (e.g., `AuthButtons` handles sign in/out UI).  
- Shared UI logic (like class name merging) is abstracted in `lib/utils.ts`.

**Benefits**
- Easier to test and debug a single component.  
- Clear boundaries let multiple developers work concurrently without conflict.

## 5. State Management

**Current Approach**
- **Local State**: Managed via React’s `useState` or server components for simple cases.  
- **Authentication State**: Handled by `better-auth` on the client (`auth-client.ts`) and exposed via hooks.  
- **Theme State**: Managed automatically by `next-themes` (provides `useTheme` hook).

**Future Expansion**
- For larger apps, consider a lightweight global store (e.g., Zustand or Jotai) to share user preferences or global caches beyond auth and theming.

## 6. Routing and Navigation

**Routing**
- **App Router**: File-system routing under `/app`.  
- **Nested Layouts**: Create persistent UI (headers, sidebars) with `layout.tsx` files in subfolders (e.g., `/app/dashboard/layout.tsx`).

**Navigation**
- **Next.js `<Link>`** component for client transitions.  
- **AppSidebar** component in the dashboard provides links to protected pages.  
- Protected pages check sessions server-side; unauthorized users get redirected to sign-in.

## 7. Performance Optimization

**Built-In Next.js Optimizations**
- **SSR & SSG**: Render pages on the server or at build time for fast initial loads.  
- **Automatic Code Splitting**: Each page only loads the JS it needs.  
- **Image Optimization**: Use Next.js `<Image>` for automatic resizing and lazy loading.

**Additional Strategies**
- **Lazy Loading**: Dynamically import heavy components (e.g., charts or maps) using `next/dynamic`.  
- **Tailwind JIT**: Generates only the CSS classes you use, keeping payload small.  
- **Bundle Analysis**: Use `next-bundle-analyzer` to spot large dependencies and optimize.

## 8. Testing and Quality Assurance

**Linting & Formatting**
- **ESLint**: Enforces code style and catches errors early. Configuration in `.eslintrc.json`.  
- **Prettier**: Auto-formats code based on rules in `.prettierrc.json`.

**Testing Strategy (Recommended)**
1. **Unit Tests**: Use Vitest or Jest with React Testing Library to test components like `AuthButtons` and utility functions (e.g., `cn`).  
2. **Integration Tests**: Validate API routes (e.g., `/app/api/auth/[...all]/route.ts`) with supertest or similar.  
3. **End-to-End Tests**: Automate flows (sign-up, sign-in, dashboard access) with Cypress or Playwright.  

**Continuous Integration**
- Integrate tests into a CI pipeline (GitHub Actions or similar) to run lint, unit, and E2E tests on each pull request.

## 9. Conclusion and Overall Frontend Summary

This frontend setup centers on a modern, modular, and scalable foundation:  
- **Next.js App Router** for flexible rendering and routing.  
- **React + TypeScript** for type-safe UIs.  
- **Tailwind CSS + shadcn/ui** for fast, accessible styling.  
- **Better-auth** and **Drizzle ORM** for secure, type-safe auth and data.  
- **next-themes** for smooth theme toggling.  

Together, these tools and practices ensure a performant and maintainable codebase that aligns with best practices. Whether you’re building a simple prototype or scaling to a full-blown application, this guideline helps you deliver a consistent, accessible, and polished user experience.

Happy coding!