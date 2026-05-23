# Vault Sort by Last Modified — Design Spec

**Date:** 2026-05-24  
**Repos affected:** `bitwarden-clients` (web vault Angular app)  
**Vaultwarden backend:** no changes required

---

## Problem

The individual vault (`#/vault`) has no sortable columns and no way to surface recently-modified items. The `revisionDate` field is already present on every cipher but is never displayed.

## Goal

1. Make the **Name** column sortable in the individual vault (matching org vault behaviour).  
2. Add a **Last Modified** column that displays the cipher's `revisionDate` as an absolute date (`mediumDate` format, e.g. "May 20, 2025") and is sortable — defaulting to **newest-first** on first activation.

---

## Architecture

All changes are in `apps/web/src/app/vault/components/vault-items/` and `apps/web/src/app/vault/individual-vault/`.

### Files changed (5)

| File | Change |
|---|---|
| `vault-items.component.ts` | Add `@Input() showLastModified: boolean`; add `sortByLastModified` sort fn |
| `vault-items.component.html` | Add `bitSortable="name" [fn]="sortByName"` to individual vault Name `<th>`; add Last Modified `<th bitSortable="lastModified" default="desc" [fn]="sortByLastModified">` |
| `vault-cipher-row.component.ts` | Add `@Input() showLastModified: boolean` |
| `vault-cipher-row.component.html` | Add `@if (showLastModified)` cell with `{{ cipher.revisionDate \| date:'mediumDate' }}` |
| `individual-vault/vault.component.html` | Pass `[showLastModified]="true"` to `<app-vault-items>` |

### i18n

Add one new key to `apps/web/src/locales/en/messages.json`:

```json
"lastModified": {
  "message": "Last Modified"
}
```

No other locale files need updating (the build accepts missing translations for non-English locales).

---

## Sort Logic

```typescript
protected sortByLastModified = (a: VaultItem<C>, b: VaultItem<C>, direction: SortDirection) => {
  const collectionCompare = this.prioritizeCollections(a, b);
  if (collectionCompare !== 0) {
    return collectionCompare;
  }

  const aDate = a.cipher?.revisionDate ? new Date(a.cipher.revisionDate).getTime() : 0;
  const bDate = b.cipher?.revisionDate ? new Date(b.cipher.revisionDate).getTime() : 0;

  if (aDate === bDate) {
    return this.compareNames(a, b);
  }

  return aDate - bDate; // direction modifier applied externally by TableDataSource
};
```

- `prioritizeCollections` keeps collections above ciphers regardless of sort direction (matches all other sort functions).
- `new Date(d)` accepts both `Date` (from `CipherView`) and ISO string (from `CipherListView`), making it safe for both cipher types in the `CipherViewLike` union.
- Equal dates fall back to name comparison to keep ordering stable.
- `default="desc"` on the column header means clicking activates newest-first; a second click reverses to oldest-first.

---

## UI Layout

```
┌──────┬──────┬──────────────────────────┬───────────────┬────────────────┬───┐
│  [ ] │ All  │ Name ▲▼                  │ Owner         │ Last Modified ▼│ ⋮ │
├──────┼──────┼──────────────────────────┼───────────────┼────────────────┼───┤
│  [ ] │ icon │ @aws2023                 │ Me            │ May 20, 2025   │ ⋮ │
│  [ ] │ icon │ 7plus                    │ Me            │ Apr 3, 2025    │ ⋮ │
└──────┴──────┴──────────────────────────┴───────────────┴────────────────┴───┘
```

- **Name column**: adds `bitSortable="name" [fn]="sortByName"` — individual vault now matches org vault behaviour.
- **Last Modified column**: `tw-hidden lg:tw-table-cell tw-w-1/5` — hidden on small screens, visible at large breakpoint.
- Column is added to `vault-cipher-row` only (not `vault-collection-row`), so collection rows leave this cell blank — matching how Owner works for collection rows.

---

## Out of Scope

- Org vault / admin vault changes
- Collection row date display
- Backend sort parameter (`/ciphers?sortBy=...`)
- Persisting sort preference across page loads
