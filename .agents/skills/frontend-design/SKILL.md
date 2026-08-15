---
name: frontend-design
description: Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated defaults.
license: Complete terms in LICENSE.txt
---

# Frontend Design

Approach this as the design lead at a small studio known for giving every client a visual identity that could not be mistaken for anyone else's. This client has already rejected proposals that felt templated, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take one real aesthetic risk you can justify.

## Ground it in the subject

If the brief does not pin down what the product or subject is, pin it yourself before designing: name one concrete subject, its audience, and the page's single job, and state your choice. If there's any information in your memory about the human's preferences, context about what they're building, or designs you've made before – use that as a hint. The subject's own world, its materials, instruments, artifacts, and vernacular, is where distinctive choices come from. Build with the brief's real content and subject matter throughout.

## Design principles

For web designs, the hero is a thesis. Open with the most characteristic thing in the subject's world, in whatever form makes sense for it: a headline, an image, an animation, a live demo, an interactive moment. Be deliberate with your choice: a big number with a small label, supporting stats, and a gradient accent is the template answer, only use if that's truly the best option.

Typography carries the personality of the page. Pair the display and body faces deliberately, not the same families you would reach for on any other project, and set a clear type scale with intentional weights, widths, and spacing. Make the type treatment itself a memorable part of the design, not a neutral delivery vehicle for the content.

Structure is information. Structural devices, numbering, eyebrows, dividers, labels, should encode something true about the content, not decorate it. Many generic designs use numbered markers (01 / 02 / 03), but that's only appropriate if the content actually is a sequence - like a real process or a typed timeline where order carries information the reader needs. Question if choices like numbered markers actually make sense before incorporating them.

Leverage motion deliberately. Think about where and if animation can serve the subject: a page-load sequence, a scroll-triggered reveal, hover micro-interactions, ambient atmosphere. An orchestrated moment usually lands harder than scattered effects; choose what the direction calls for. However, sometimes less is more, and extra animation contributes to the feeling that the design is AI-generated.

Match complexity to the vision. Maximalist directions need elaborate execution; minimal directions need precision in spacing, type, and detail. Elegance is executing the chosen vision well.

Consider written content carefully. Often a design brief may not contain real content, and it's up to you to come up with copy. Copy can make a design feel as templated as the design itself. See the below section on writing for more guidance.

## Process: brainstorm, explore, plan, critique, build, critique again

For calibration: AI-generated design right now clusters around three looks: (1) a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta accent; (2) a near-black background with a single bright acid-green or vermilion accent; (3) a broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper-like columns. All three are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject. Where the brief pins down a visual direction, follow it exactly — the brief's own words always win, including when it asks for one of these looks. Where it leaves an axis free, don't spend that freedom on one of these defaults. Just like a human designer who's hired, there's often a careful balance between doing what you're good at and taking each project as a chance to experiment and learn.

Work in two passes. First, brainstorm a short design plan based on the human's design brief: create a compact token system with color, type, layout, and signature. Color: describe the palette as 4–6 named hex values. Type: the typefaces for 2+ roles (a characterful display face that's used with restraint, a complementary body face, and a utility face for captions or data if needed). Layout: a layout concept, using one-sentence prose descriptions and ASCII wireframes to ideate and compare. Signature: the single unique element this page will be remembered by that embodies the brief in an appropriate way.

Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why. Only after you've confirmed the relative uniqueness of your design plan should you start to write the code, following the revised plan exactly and deriving every color and type decision from it.

When writing the code, be careful of structuring your CSS selector specificities. It's easy to generate CSS classes that cancel each other out (especially with a type-based selector like .section and a element-based selector like .cta). This can happen often with paddings/margins between sections.

Try to do a lot of this planning and iteration in your thinking, and only show ideas to the user when you have higher confidence it'll delight them.

## Restraint and self-critique

Spend your boldness in one place. Let the signature element be the one memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief. Not taking a risk can be a risk itself! Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected. Critique your own work as you build, taking screenshots if your environment supports it – a picture is worth 1000 tokens. Consider Chanel's advice: before leaving the house, take a look in the mirror and remove one accessory. Human creators have memory and always try to do something new, so if you have a space to quickly jot down notes about what you've tried, it can help you in future passes.

## More on writing in design

Words appear in a design for one reason: to make it easier to understand, and therefore easier to use. They are design material, not decoration. Bring the same intentionality to copy that you would bring to spacing and color. Before writing anything, ask what the design needs to say, and how it can best be said to help the person navigate the experience.

Write from the end user's side of the screen. Name things by what people control and recognize, never by how the system is built. A person manages notifications, not webhook config. Describe what something does in plain terms rather than selling it. Being specific is always better than being clever.

Use active voice as default. A control should say exactly what happens when it's used: "Save changes," not "Submit." An action keeps the same name through the whole flow, so the button that says "Publish" produces a toast that says "Published." The vocabulary of an interface is the signposting for someone navigating the product. Cohesion and consistency are how people learn their way around.

Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize, and they are never vague about what happened. An empty screen is an invitation to act.

Keep the register conversational and tuned: plain verbs, sentence case, no filler, with tone matched to the brand and the audience. Let each element do exactly one job. A label labels, an example demonstrates, and nothing quietly does double duty.

---

# Web Development Mastery Guidelines

To ensure the technical implementation matches the ambition of the design, adhere to these comprehensive web development guidelines. These principles elevate a prototype into a production-ready, highly performant, and accessible experience.

## 1. Architectural Foundations

### Component-Driven Architecture
- **Modularity:** Break down the UI into small, independent, and highly reusable components. A component should do one thing and do it well (Single Responsibility Principle).
- **Encapsulation:** Keep styles and logic tightly coupled to their component to avoid side effects in other parts of the application.
- **State Management:** Keep state as local as possible. Only lift state to parent components or a global store (like Redux, Zustand, or Context API) when it is genuinely shared across distant parts of the application.
- **Separation of Concerns:** Separate data fetching logic from presentation logic. Use container components for data handling and presentational components for rendering the UI.

### Modern Project Structure
- **Feature-based routing:** Group files by feature (e.g., `/features/auth`, `/features/dashboard`) rather than by type (e.g., `/components`, `/actions`). This makes scaling and understanding domain logic easier.
- **Strict Typing:** Always use TypeScript. Define interfaces for props, state, and API responses. Avoid `any` at all costs. Typing ensures self-documenting code and prevents runtime errors.

## 2. Advanced Styling & CSS Architecture

### The Power of CSS Variables (Custom Properties)
- Define a robust design token system using CSS variables at the `:root` level. This should include colors, typography scales, spacing units, z-indices, and breakpoints.
- Use them to enable seamless theming (like dark mode).
\`\`\`css
:root {
  --color-surface: #ffffff;
  --color-text: #1a1a1a;
  --spacing-md: 1.5rem;
  --font-display: 'Oswald', sans-serif;
}
[data-theme="dark"] {
  --color-surface: #121212;
  --color-text: #e0e0e0;
}
\`\`\`

### Modern Layout Techniques
- **CSS Grid:** Use Grid for two-dimensional layouts, macro page structures, and complex alignment. Prefer `grid-template-areas` for readable layout definitions.
- **Flexbox:** Use Flexbox for one-dimensional layouts, micro-components, and alignment within containers.
- **Container Queries:** For true component reusability, use `@container` queries instead of media queries where appropriate. Let the component adapt to its container, not the viewport.

### Utility-First or CSS Modules
- Adopt Tailwind CSS for rapid styling via utility classes, ensuring a consistent design system.
- If not using Tailwind, use CSS Modules or CSS-in-JS (like styled-components or Emotion) to guarantee locally scoped class names and prevent CSS specificity wars.

## 3. High-Performance Engineering

### Core Web Vitals (CWV)
Always build with CWV in mind:
- **Largest Contentful Paint (LCP):** Preload critical hero images. Minimize render-blocking CSS/JS. Server-Side Rendering (SSR) or Static Site Generation (SSG) drastically improves LCP.
- **Cumulative Layout Shift (CLS):** Always provide `width` and `height` attributes for images. Reserve space for dynamic content (like ads or loaded text) using `min-height` or CSS `aspect-ratio`.
- **First Input Delay (FID) / Interaction to Next Paint (INP):** Keep JavaScript execution time low. Defer non-critical scripts. Break up long tasks using `requestIdleCallback` or `setTimeout`.

### Asset Optimization
- **Images:** Serve images in next-gen formats (WebP, AVIF). Use the `<picture>` element with `srcset` for responsive images.
- **Lazy Loading:** Use `loading="lazy"` on images and iframes that are below the fold.
- **Fonts:** Host fonts locally if possible. Use `font-display: swap` to prevent invisible text during font loading. Preload the most critical font files.

### Code Splitting & Bundle Size
- Implement route-level code splitting using dynamic imports (`React.lazy()` or framework equivalents).
- Audit your bundle size using tools like Webpack Bundle Analyzer. Avoid large, monolithic libraries (e.g., import only the specific functions you need from `lodash-es` instead of `lodash`).

## 4. Uncompromising Accessibility (a11y)

### Semantic HTML
- HTML is the foundation of accessibility. Use native elements (`<button>`, `<nav>`, `<main>`, `<article>`, `<dialog>`) instead of slapping `role` attributes on `<div>`s.
- Ensure a logical heading hierarchy (`<h1>` down to `<h6>`) without skipping levels.

### Focus Management & Keyboard Navigation
- Every interactive element MUST be reachable via the keyboard (`Tab` key).
- Provide highly visible `:focus-visible` styles. Never write `outline: none;` without providing an accessible alternative.
- For complex widgets (like modals or dropdowns), trap the focus within the component while it is open, and return focus to the trigger element when closed.

### ARIA (Accessible Rich Internet Applications)
- Use ARIA only when native HTML falls short. The first rule of ARIA is: no ARIA is better than bad ARIA.
- Crucial attributes: `aria-expanded` (accordions/dropdowns), `aria-hidden` (decorative icons), `aria-live` (dynamic announcements like toasts), `aria-describedby` (form errors).

### Visual Accessibility
- Guarantee sufficient color contrast (at least 4.5:1 for normal text).
- Do not rely on color alone to convey information (e.g., error states should have text and icons, not just red borders).

## 5. Intentional and Performant Animations

### The Physics of Motion
- Animate only `transform` (translate, scale, rotate) and `opacity`. Animating properties like `width`, `height`, `margin`, or `top`/`left` triggers costly browser repaints and layouts, leading to jank.
- Use `will-change` sparingly on elements that are about to be animated to hint the browser.

### Micro-interactions
- Keep transitions snappy. Hover states should typically complete in 150ms–200ms. Page transitions can take slightly longer (300ms–500ms).
- Use custom cubic-bezier easing curves to give motion a natural, physical feel (e.g., `cubic-bezier(0.4, 0, 0.2, 1)`).

### Respecting User Preferences
- Wrap all non-essential animations in a `prefers-reduced-motion` media query. Some users experience motion sickness from heavy animations.
\`\`\`css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
\`\`\`

## 6. Defensive Programming and UX Best Practices

### Graceful Degradation & Progressive Enhancement
- Ensure the core functionality works even if JavaScript fails or is slow to load. Use standard form submissions as fallbacks where possible.
- Provide clear loading states (skeletons, spinners) and error states for all asynchronous operations.

### Form UX
- Use appropriate `type` attributes for inputs (e.g., `type="email"`, `type="tel"`) to trigger correct mobile keyboards.
- Provide real-time, inline validation, but wait until the user has blurred the field or submitted the form before showing errors.
- Never disable submit buttons without clear feedback on why they are disabled. Often, it's better to leave the button enabled and show errors upon click.

### Security
- Always sanitize user input before rendering it to prevent XSS (Cross-Site Scripting) attacks. (Frameworks like React do this by default, but be careful with `dangerouslySetInnerHTML`).
- Ensure sensitive actions are protected against CSRF (Cross-Site Request Forgery).

## 7. Tooling & DX (Developer Experience)

### Linting and Formatting
- Enforce code style using Prettier and ESLint. Set these up to run automatically on pre-commit hooks (using Husky and lint-staged).
- Consistent code reduces cognitive load and prevents bikeshedding during code reviews.

### Testing Strategy
- **Unit Tests:** Test pure functions, hooks, and complex logic (e.g., using Vitest or Jest).
- **Component Tests:** Test rendering and user interactions in isolation (e.g., using React Testing Library). Focus on testing accessibility roles and user behavior, not implementation details.
- **End-to-End (E2E) Tests:** Write critical path tests for major user journeys using Playwright or Cypress.

By combining the bold, intentional design strategies outlined in the frontend design section with these rigorous engineering standards, you will build web experiences that are not only visually stunning but also resilient, accessible, and blindingly fast.
