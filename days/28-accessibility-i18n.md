# Day 28 — Accessibility and i18n

**Category:** System design

**Goal:** WCAG 2.1 AA, ARIA roles, Angular CDK a11y, TranslateModule, RTL support.

## Question

How do you make a custom dropdown accessible, and what breaks when you add RTL and translations?

## Answer

**Accessible dropdown:** focusable trigger, `aria-expanded`, `aria-controls`, listbox/options roles (or native `<select>` when possible), arrow-key navigation, Escape to close, focus restore. Use Angular CDK `ListKeyManager` / `FocusTrap` rather than reinventing keyboard behavior. Visible focus styles; do not rely on color alone.

**i18n / RTL:** externalize strings (ngx-translate or Angular i18n). Expect text growth; avoid fixed widths. For RTL, flip layout with `dir="rtl"` and logical CSS (`margin-inline-start`, not only `margin-left`). Icons that imply direction (chevrons) should mirror; brand logos often should not. Date/number formatting must follow locale.

## Code

```html
<button
  type="button"
  [attr.aria-expanded]="open"
  aria-haspopup="listbox"
  aria-controls="acct-list"
  (click)="toggle()"
>
  {{ selectedLabel | translate }}
</button>
<ul id="acct-list" role="listbox" *ngIf="open">
  <li
    role="option"
    *ngFor="let opt of options"
    [attr.aria-selected]="opt.id === selectedId"
    (click)="select(opt)"
  >
    {{ opt.label | translate }}
  </li>
</ul>
```

## More questions
