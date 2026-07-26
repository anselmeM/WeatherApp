

## 2024-05-24 - Search Input Keyboard Shortcut Hints
**Learning:** Adding a keyboard shortcut like `/` is a great power-user feature, but it needs an `aria-keyshortcuts` attribute on the input itself so screen readers announce it, while the visual `<kbd>` element should be hidden from screen readers using `aria-hidden="true"` to prevent redundant/confusing announcements.
**Action:** Always pair visual keyboard shortcut indicators with `aria-keyshortcuts` on the interactive element they control.

## 2024-05-24 - Icon Button Context & Dynamic Page Titles
**Learning:** `aria-label` makes icon-only buttons accessible to screen readers, but sighted users still need context for what the button does. Additionally, static page titles reduce usability for users with multiple tabs open.
**Action:** Always pair `aria-label` with a native `title` attribute on icon-only interactive elements to provide hover tooltips for sighted users. Ensure the `document.title` is updated dynamically with critical context to improve tab glanceability.

## 2024-05-24 - Dropdown Focus Loss
**Learning:** Floating UI elements (like autocomplete dropdowns) must close not just on external clicks, but also when keyboard focus moves away (e.g., via Tab key). Otherwise, keyboard users leave lingering elements that obscure the page.
**Action:** When implementing custom floating UI elements, always pair document `click` handlers with document `focusin` handlers to ensure the element correctly closes when keyboard users tab away from it.## 2024-07-26 - Missing ARIA Labels on Icon-only Buttons
**Learning:** React components utilizing icon libraries like `lucide-react` often omit text content for visual minimalism, relying heavily on native `title` attributes for tooltips but frequently missing `aria-label`s, rendering them completely inaccessible to screen readers.
**Action:** When auditing React/Vite codebases, actively grep for `<button` or `<a` tags with empty text nodes or only icon children and ensure both `title` and `aria-label` attributes are consistently paired.
