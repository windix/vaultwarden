# Vault Sort by Last Modified — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a sortable "Last Modified" column to the individual vault list, and make the Name column sortable too.

**Architecture:** All changes live in `apps/web/src/app/vault/` inside the `bitwarden-clients` repo at `/Users/windix/learn/bitwarden-clients`. No backend (Vaultwarden) changes are needed. The feature follows the exact same pattern as the existing `sortByGroups` / `sortByPermissions` columns: a `bitSortable` header, a sort function, a `showX` input, and a conditional `<td>` in the row component.

**Tech Stack:** Angular 19, TypeScript, Tailwind CSS via Bitwarden's component library (`@bitwarden/components`). Tests use Jest + Angular TestBed. Run tests from `/Users/windix/learn/bitwarden-clients`.

---

## File Map

| File | Action | What changes |
|---|---|---|
| `apps/web/src/app/vault/components/vault-items/vault-items.component.ts` | Modify | Add `@Input() showLastModified`, update `showExtraColumn`, add `sortByLastModified` |
| `apps/web/src/app/vault/components/vault-items/vault-items.component.html` | Modify | Make individual-vault Name sortable; add Last Modified `<th>`; pass `[showLastModified]` to row components |
| `apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.ts` | Modify | Add `@Input() showLastModified: boolean` |
| `apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.html` | Modify | Add conditional `<td>` with date cell |
| `apps/web/src/app/vault/components/vault-items/vault-collection-row.component.ts` | Modify | Add `@Input() showLastModified: boolean` |
| `apps/web/src/app/vault/components/vault-items/vault-collection-row.component.html` | Modify | Add blank `<td>` (keeps column count consistent) |
| `apps/web/src/app/vault/individual-vault/vault.component.html` | Modify | Pass `[showLastModified]="true"` to `<app-vault-items>` |
| `apps/web/src/locales/en/messages.json` | Modify | Add `"lastModified"` i18n key |
| `apps/web/src/app/vault/components/vault-items/vault-items.component.spec.ts` | Modify | Add `sortByLastModified` unit tests |
| `apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.spec.ts` | Modify | Add `showLastModified` render test |

---

## Task 1: Add `sortByLastModified` to VaultItemsComponent (with tests)

**Files:**
- Modify: `apps/web/src/app/vault/components/vault-items/vault-items.component.ts`
- Modify: `apps/web/src/app/vault/components/vault-items/vault-items.component.spec.ts`

- [ ] **Step 1: Write the failing tests**

Open `apps/web/src/app/vault/components/vault-items/vault-items.component.spec.ts`.

After the existing `describe("filter change handling", ...)` block (around line 251), add:

```typescript
describe("sortByLastModified", () => {
  const makeItem = (revisionDate: Date | null, name = "Item"): VaultItem<CipherView> => ({
    cipher: Object.assign(new CipherView(), { name, revisionDate }) as CipherView,
  });

  const makeCollection = (name = "Collection"): VaultItem<CipherView> => ({
    collection: { id: "col-1", name } as CollectionView,
  });

  it("sorts newer items before older items in asc direction (oldest first)", () => {
    const older = makeItem(new Date("2024-01-01"));
    const newer = makeItem(new Date("2025-01-01"));

    const result = component["sortByLastModified"](older, newer, "asc");

    expect(result).toBeLessThan(0);
  });

  it("sorts older items before newer items in desc direction (newest first)", () => {
    const older = makeItem(new Date("2024-01-01"));
    const newer = makeItem(new Date("2025-01-01"));

    const result = component["sortByLastModified"](newer, older, "desc");

    expect(result).toBeLessThan(0);
  });

  it("falls back to name sort when dates are equal", () => {
    const sameDate = new Date("2025-01-01");
    const a = makeItem(sameDate, "Alpha");
    const b = makeItem(sameDate, "Beta");

    const result = component["sortByLastModified"](a, b, "asc");

    expect(result).toBeLessThan(0);
  });

  it("places collections before ciphers regardless of direction", () => {
    const cipher = makeItem(new Date("2025-01-01"), "ZZZ");
    const collection = makeCollection("AAA");

    const resultAsc = component["sortByLastModified"](collection, cipher, "asc");
    const resultDesc = component["sortByLastModified"](collection, cipher, "desc");

    expect(resultAsc).toBeLessThan(0);
    expect(resultDesc).toBeLessThan(0);
  });

  it("treats null revisionDate as epoch (sorts last when ascending)", () => {
    const withDate = makeItem(new Date("2025-01-01"));
    const withNull = makeItem(null);

    const result = component["sortByLastModified"](withDate, withNull, "asc");

    expect(result).toBeGreaterThan(0);
  });
});
```

- [ ] **Step 2: Run the tests to confirm they fail**

```bash
cd /Users/windix/learn/bitwarden-clients
npx jest apps/web/src/app/vault/components/vault-items/vault-items.component.spec.ts --no-coverage 2>&1 | tail -20
```

Expected: `sortByLastModified is not a function` (or similar — tests fail because the method doesn't exist yet).

- [ ] **Step 3: Add `showLastModified` input and `sortByLastModified` to the component**

Open `apps/web/src/app/vault/components/vault-items/vault-items.component.ts`.

After the `@Input() showPermissionsColumn = false;` block (around line 108), add the new input (following the existing FIXME comment pattern):

```typescript
  // FIXME(https://bitwarden.atlassian.net/browse/CL-903): Migrate to Signals
  // eslint-disable-next-line @angular-eslint/prefer-signals
  @Input() showLastModified = false;
```

After the `showExtraColumn` getter (line ~261), update it to include `showLastModified`:

```typescript
  get showExtraColumn() {
    return this.showCollections || this.showGroups || this.showOwner || this.showLastModified;
  }
```

After the `sortByPermissions` arrow function (after line ~698), add:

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

    return aDate - bDate;
  };
```

- [ ] **Step 4: Run the tests to confirm they pass**

```bash
cd /Users/windix/learn/bitwarden-clients
npx jest apps/web/src/app/vault/components/vault-items/vault-items.component.spec.ts --no-coverage 2>&1 | tail -20
```

Expected: all tests pass, including the 5 new `sortByLastModified` tests.

- [ ] **Step 5: Commit**

```bash
cd /Users/windix/learn/bitwarden-clients
git add apps/web/src/app/vault/components/vault-items/vault-items.component.ts \
        apps/web/src/app/vault/components/vault-items/vault-items.component.spec.ts
git commit -m "feat(vault): add sortByLastModified sort function and showLastModified input"
```

---

## Task 2: Update vault-items template (column headers + row bindings)

**Files:**
- Modify: `apps/web/src/app/vault/components/vault-items/vault-items.component.html`

- [ ] **Step 1: Make the individual vault Name column sortable**

In `vault-items.component.html`, find the `<!-- Individual vault -->` `@else` block (lines 30–35):

```html
        <!-- Individual vault -->
        @else {
          <th bitCell [class]="showExtraColumn ? 'tw-w-3/5' : 'tw-w-full'">
            {{ "name" | i18n }}
          </th>
        }
```

Replace it with:

```html
        <!-- Individual vault -->
        @else {
          <th
            bitCell
            bitSortable="name"
            [fn]="sortByName"
            [class]="showExtraColumn ? 'tw-w-3/5' : 'tw-w-full'"
          >
            {{ "name" | i18n }}
          </th>
        }
```

- [ ] **Step 2: Add the Last Modified column header**

After the `@if (showOwner)` `<th>` block (lines 36–40):

```html
        @if (showOwner) {
          <th bitCell class="tw-hidden tw-w-2/5 lg:tw-table-cell">
            {{ "owner" | i18n }}
          </th>
        }
```

Add the new Last Modified header immediately after:

```html
        @if (showLastModified) {
          <th
            bitCell
            bitSortable="lastModified"
            default="desc"
            [fn]="sortByLastModified"
            class="tw-hidden tw-w-1/5 lg:tw-table-cell"
          >
            {{ "lastModified" | i18n }}
          </th>
        }
```

- [ ] **Step 3: Pass `showLastModified` to the collection row**

In the `<tr bitRow appVaultCollectionRow ...>` block (around line 136–154), after `[showGroups]="showGroups"` add:

```html
            [showLastModified]="showLastModified"
```

- [ ] **Step 4: Pass `showLastModified` to the cipher row**

In the `<tr bitRow appVaultCipherRow ...>` block (around line 161–190), after `[showGroups]="showGroups"` add:

```html
            [showLastModified]="showLastModified"
```

- [ ] **Step 5: Commit**

```bash
cd /Users/windix/learn/bitwarden-clients
git add apps/web/src/app/vault/components/vault-items/vault-items.component.html
git commit -m "feat(vault): add Last Modified sortable column header to vault-items template"
```

---

## Task 3: Add `showLastModified` input to VaultCipherRowComponent (with test)

**Files:**
- Modify: `apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.ts`
- Modify: `apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.spec.ts`

- [ ] **Step 1: Write a failing test for the date cell render**

Open `vault-cipher-row.component.spec.ts`.

Find the `beforeEach` where the component is set up (around line 55–100). After the last `it(...)` block in the file, add a new `describe` block:

```typescript
describe("showLastModified", () => {
  it("renders the revision date cell when showLastModified is true", () => {
    const revDate = new Date("2025-05-20");
    component.cipher = Object.assign(new CipherView(), {
      name: "Test",
      revisionDate: revDate,
    }) as CipherViewLike;
    component.showLastModified = true;
    fixture.detectChanges();

    const cell = fixture.nativeElement.querySelector("[data-testid='last-modified-cell']");
    expect(cell).not.toBeNull();
    expect(cell.textContent).toContain("2025");
  });

  it("does not render the revision date cell when showLastModified is false", () => {
    component.showLastModified = false;
    fixture.detectChanges();

    const cell = fixture.nativeElement.querySelector("[data-testid='last-modified-cell']");
    expect(cell).toBeNull();
  });
});
```

- [ ] **Step 2: Run the tests to confirm they fail**

```bash
cd /Users/windix/learn/bitwarden-clients
npx jest apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.spec.ts --no-coverage 2>&1 | tail -20
```

Expected: `showLastModified` property does not exist / cell not found.

- [ ] **Step 3: Add `showLastModified` input to VaultCipherRowComponent**

Open `vault-cipher-row.component.ts`.

After the `@Input() showGroups: boolean;` block (around line 67), add (following the FIXME comment pattern):

```typescript
  // FIXME(https://bitwarden.atlassian.net/browse/CL-903): Migrate to Signals
  // eslint-disable-next-line @angular-eslint/prefer-signals
  @Input() showLastModified: boolean;
```

- [ ] **Step 4: Run the tests to confirm they still fail (cell not in HTML yet)**

```bash
cd /Users/windix/learn/bitwarden-clients
npx jest apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.spec.ts --no-coverage 2>&1 | tail -20
```

Expected: property exists now but the cell is still null — test still fails.

- [ ] **Step 5: Add the Last Modified cell to the row template**

Open `vault-cipher-row.component.html`.

After the `@if (showOwner)` block (lines 65–75):

```html
@if (showOwner) {
  <td bitCell [ngClass]="RowHeightClass" class="tw-hidden lg:tw-table-cell">
    ...
  </td>
}
```

Add immediately after:

```html
@if (showLastModified) {
  <td
    bitCell
    [ngClass]="RowHeightClass"
    class="tw-hidden lg:tw-table-cell tw-text-sm tw-text-muted"
    data-testid="last-modified-cell"
  >
    {{ cipher.revisionDate | date:'mediumDate' }}
  </td>
}
```

- [ ] **Step 6: Run the tests to confirm they pass**

```bash
cd /Users/windix/learn/bitwarden-clients
npx jest apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.spec.ts --no-coverage 2>&1 | tail -20
```

Expected: all tests pass including the 2 new `showLastModified` tests.

- [ ] **Step 7: Add `showLastModified` to VaultCollectionRowComponent**

Open `vault-collection-row.component.ts`.

After the `@Input() showPermissionsColumn: boolean;` line (around line 75), add:

```typescript
  // FIXME(https://bitwarden.atlassian.net/browse/CL-903): Migrate to Signals
  // eslint-disable-next-line @angular-eslint/prefer-signals
  @Input() showLastModified: boolean;
```

- [ ] **Step 8: Add blank Last Modified cell to collection row template**

Open `vault-collection-row.component.html`.

After the `@if (showOwner)` block (around lines 53–63):

```html
@if (showOwner) {
  <td bitCell [ngClass]="RowHeightClass" class="tw-hidden lg:tw-table-cell">
    ...
  </td>
}
```

Add immediately after:

```html
@if (showLastModified) {
  <td bitCell [ngClass]="RowHeightClass" class="tw-hidden lg:tw-table-cell"></td>
}
```

- [ ] **Step 9: Commit**

```bash
cd /Users/windix/learn/bitwarden-clients
git add apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.ts \
        apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.html \
        apps/web/src/app/vault/components/vault-items/vault-cipher-row.component.spec.ts \
        apps/web/src/app/vault/components/vault-items/vault-collection-row.component.ts \
        apps/web/src/app/vault/components/vault-items/vault-collection-row.component.html
git commit -m "feat(vault): add showLastModified input and cells to cipher and collection row components"
```

---

## Task 4: Wire up in individual vault template + add i18n key

**Files:**
- Modify: `apps/web/src/app/vault/individual-vault/vault.component.html`
- Modify: `apps/web/src/locales/en/messages.json`

- [ ] **Step 1: Add the i18n key**

Open `apps/web/src/locales/en/messages.json`.

Find the block that contains `"owner"` (search for `"owner":`) and add `"lastModified"` nearby in alphabetical order (around the `"l"` entries). Add:

```json
  "lastModified": {
    "message": "Last Modified"
  },
```

- [ ] **Step 2: Pass `[showLastModified]="true"` to `<app-vault-items>`**

Open `apps/web/src/app/vault/individual-vault/vault.component.html`.

Find the `<app-vault-items>` block (around lines 54–73). After `[showGroups]="false"` add:

```html
      [showLastModified]="true"
```

The block should now read:

```html
    <app-vault-items
      #vaultItems
      [ciphers]="ciphers"
      [collections]="collections"
      [allCollections]="allCollections"
      [allOrganizations]="allOrganizations"
      [disabled]="refreshing"
      [showOwner]="true"
      [showCollections]="false"
      [showGroups]="false"
      [showLastModified]="true"
      [showPremiumFeatures]="canAccessPremium"
      [showBulkMove]="showBulkMove"
      [showBulkTrashOptions]="filter.type === 'trash'"
      [useEvents]="false"
      [showAdminActions]="false"
      [showBulkAddToCollections]="true"
      [userCanArchive]="userCanArchive$ | async"
      [enforceOrgDataOwnershipPolicy]="enforceOrgDataOwnershipPolicy$ | async"
      (onEvent)="onVaultItemsEvent($event)"
    >
    </app-vault-items>
```

- [ ] **Step 3: Run the full vault-items test suite to confirm nothing is broken**

```bash
cd /Users/windix/learn/bitwarden-clients
npx jest apps/web/src/app/vault/components/vault-items/ --no-coverage 2>&1 | tail -30
```

Expected: all tests pass.

- [ ] **Step 4: Commit**

```bash
cd /Users/windix/learn/bitwarden-clients
git add apps/web/src/app/vault/individual-vault/vault.component.html \
        apps/web/src/locales/en/messages.json
git commit -m "feat(vault): enable Last Modified column in individual vault"
```

---

## Task 5: Build and verify

- [ ] **Step 1: Build the web app**

```bash
cd /Users/windix/learn/bitwarden-clients
npx nx build web 2>&1 | tail -30
```

Expected: build succeeds with no TypeScript errors.

- [ ] **Step 2: Run the full web app test suite**

```bash
cd /Users/windix/learn/bitwarden-clients
npx jest --projects apps/web/jest.config.js --no-coverage 2>&1 | tail -20
```

Expected: all tests pass.

- [ ] **Step 3: Serve the app locally and verify in browser**

```bash
cd /Users/windix/learn/bitwarden-clients
npx nx serve web
```

Open `http://localhost:8080` (or whatever port Nx reports). Log in, navigate to `#/vault`.

Verify:
- "Name" column header in the individual vault is now clickable and sorts A→Z / Z→A
- "Last Modified" column is visible at large screen width, hidden when the browser window is narrowed to mobile
- Clicking "Last Modified" sorts newest-first (▼ arrow shown)
- Clicking again sorts oldest-first (▲ arrow shown)
- Dates display in "May 20, 2025" format

- [ ] **Step 4: Final commit if any fixes were needed**

```bash
cd /Users/windix/learn/bitwarden-clients
git add -p  # stage only what changed
git commit -m "fix(vault): address build/verify issues with last-modified column"
```

---

## Notes

- `new Date(cipher.revisionDate)` is safe for both `CipherView` (where `revisionDate` is already a `Date`) and `CipherListView` (where it is an ISO string) — `new Date(Date)` returns the same timestamp.
- `default="desc"` on the `<th bitSortable>` means the first click activates descending sort (newest first). The direction modifier applied by `TableDataSource` handles reversing the comparator — the sort function itself always returns `aDate - bDate` (ascending order).
- The `showExtraColumn` getter now includes `showLastModified` so the Name column gets its narrower `tw-w-3/5` class when Last Modified is showing.
- The collection row (`VaultCollectionRowComponent`) does not need a Last Modified cell — `[showLastModified]` is passed through but collections already leave extra cells blank (as with the existing `showOwner` pattern).
