# Measuring a screen

Run inside the page (e.g. Playwright `page.evaluate`) after the main heading is visible. Measure load time with a timer around navigation *inside one script*, never across two tool calls.

The output is **hints**, not findings: confirm each one on the screenshot before reporting it. Check `mainFound`: when it is `false` the snippet scanned `body` (the app has no `<main>`), so navigation and chrome are counted too.

```js
() => {
  const vis = (e) => { const b = e.getBoundingClientRect(); return b.width > 0 && b.height > 0; };
  const main = document.querySelector('main');
  const root = main || document.body;
  const minPx = window.innerWidth <= 768 ? 40 : 24; // touch screens vs desktop pointer
  const controls = [...root.querySelectorAll('button, a, input:not([type=checkbox]):not([type=radio]), select, [role=tab]')].filter(vis);
  const small = controls.filter((e) => e.getBoundingClientRect().height < minPx)
    .map((e) => (e.innerText || e.getAttribute('aria-label') || e.placeholder || e.tagName).trim().slice(0, 30));
  const disabledNoTitleOrDescription = [...root.querySelectorAll('button:disabled')].filter(vis)
    .filter((b) => !b.title && !b.getAttribute('aria-describedby') && !b.getAttribute('aria-description'))
    .map((b) => (b.innerText || b.getAttribute('aria-label') || '').trim().slice(0, 30));
  return {
    mainFound: !!main,
    controls: controls.length,
    minPx, underMinPx: small.length, examples: [...new Set(small)].slice(0, 6),
    disabledNoTitleOrDescription, // hint: also look at the screenshot for helper text next to the button
    horizontalOverflow: document.documentElement.scrollWidth > window.innerWidth,
    pageHeight: document.documentElement.scrollHeight,
  };
}
```

Also, once per project:
- `grep -rnE "\b(alert|confirm|prompt)\(" <src>` — native dialogs. Leads only: check which ones sit on frequent paths.
- Console errors during the walkthrough: explain each one (expected 4xx from a provoked trap is fine; say so).
- Very tall pages (>3 screens) with many controls usually mean a settings page that needs sections.
