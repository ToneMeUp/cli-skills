# Illumify — data through `@illumify/sdk`

Everything your page reads goes through `@illumify/sdk`: framework-agnostic, zero runtime
dependencies, plain `fetch`. Load this **before you plan a feature**, not before you write the fetch —
several of the constraints below decide whether a feature is possible at all.

**The package's own `README.md` is the API reference**, and it ships with the package:
`node_modules/@illumify/sdk/README.md`. Its TypeScript types are the contract, synchronised field by
field against the backend's generated response classes. This skill does not restate the signatures; it
carries what is true about the *platform* and what you would otherwise discover late.

## The whole surface

```ts
import {
  getSession, getItems, getItem, getFilters,   // the catalog reads
  getPackages,                                 // one product's packages, when the seller sells them
  createItemPager,                             // walking the catalogue safely
  recommendedOffer, offerPrice,                // the offer model, made compile-checked
  customerOffers,                              // a group link: one store's offers
  IllumifyApiError,                            // every failure
  CatalogRevisionChangedError,                 // 409 — restart the walk
  CatalogCursorRejectedError,                  // 400 InvalidCursor — a new query is a new walk
} from "@illumify/sdk";
```

Five `GET`s, and that is the entire data contract:

```ts
getSession(options?):            Promise<CatalogSession>
getItems(query?, options?):      Promise<CatalogItemsResponse>
getItem(skuId, options?):        Promise<CatalogItemDetailResponse>
getFilters(query?, options?):    Promise<CatalogFiltersResponse>
getPackages(query, options?):    Promise<CatalogPackagesResponse>
```

There is no sixth and **no write of any kind in this package**. `options` is `{ signal }`, ordinary
cancellation.

**The cart and the checkout are not here, and they are not missing either.** They live on the injected
global as `getCart`, `replaceCart`, `prepareCheckout` and `checkout`, because a write has to carry a
request header and an `Origin` that only the platform's own injected adapter can supply — a package
that offered you `addToCart()` would be offering a `403`. `illumify skills get app` and
`src/storefront.d.ts` are the reference for those four. Everything below about offers, revisions and
prices is what you need in order to *call* them correctly.

**The package builds no URL and holds no credential.** Every read is appended to
`window.IllumifyStorefront.config.apiBaseUrl`, which already carries the request's authority. There is
no origin resolution, no environment detection, no path assembly, no authority branching, and no
`Authorization` header on any request in any environment — all four are enforced by checks in the
package's own build.

**It does not wrap `navigate`, `login` or `logout`.** Those are injected on the global and driven by
the `data-illumify-storefront-*` attributes with no JavaScript at all. `illumify skills get app` has
them.

## Read this before you plan anything

Nine facts. None of them is something the SDK can work around, and each one has a design behind it
that will otherwise be discovered after the page is built.

### 1. The same theme is served under four different bases

`apiBaseUrl` differs depending on how the shopper arrived — anonymous, a customer link
(`/c/{token}`), a signed-in account (`/_account`), or a hosted preview (`/preview/{capability}`).

**Build every call from the injected `apiBaseUrl`; a hand-built path silently serves one audience the
wrong data.** A customer link's token in the URL *is* its authority — there is no identity cookie and
no shopper session anywhere in this contract — so a URL you recomposed from a slug strips the token and
the server answers public pricing where it meant customer pricing. Nothing errors and nothing looks
wrong.

The SDK never composes one, which is why you cannot make this mistake through it. You can still make
it with a raw `fetch`, so do not write one.

All five **reads** exist under all four authorities with identical shapes, **including preview**. A
theme is written once and never branches on the authority for data. The cart and checkout writes are
the exception, and they are not in this package: they exist under three of the four, and a document
served with `accessMode: "Preview"` has **none of** the four cart methods on its runtime at all — so a
preview can read a catalogue and cannot write a cart. See `illumify skills get app`.

### 2. `409 CatalogRevisionChanged` is an instruction, not a failure

**The catalogue moved or the cursor is older than 15 minutes, and the walk restarts.** Cursors are
keyset positions pinned to a revision, not offsets, so there is no way to resume — and the server maps
"expired" and "the catalogue changed" to the *same* 409 on purpose, so you cannot tell which happened
and must not write a message claiming one.

What a theme must do is two things, and the second is the one that gets forgotten:

1. restart from **no cursor**;
2. **discard everything already accumulated** before appending the new first page.

Skip the second and you render the start of the catalogue twice, under a live shopper, at prices that
may have just changed — and nothing about the page looks broken.

**`createItemPager` exists for this.** It owns the accumulated list, so you render `pager.items` and
never append; it pins its query at construction, so a filter cannot change mid-walk; and it serialises
`loadMore()`, so a double-clicked button cannot fetch the same window twice.

```ts
const pager = createItemPager({ search: "gelato", sort: "priceAsc" });

button.onclick = async () => {
  const page = await pager.loadMore();
  render(pager.items);                       // never `items.push(...)`
  button.hidden = !page.hasMore;
  if (page.restarted) toast("Prices changed — the list was refreshed.");
};
```

It absorbs two restarts by default (`maxRestarts`) and then rethrows, at which point your own error
state is the right answer. A `404`, a `400 InvalidQuery` and a `503` are not restartable and pass
straight through.

`CatalogCursorRejectedError` (`400 InvalidCursor`) is a **different** failure: the cursor is not
stale, it belongs to a different walk. Almost always that means a filter, the search text or the sort
changed while the cursor was kept. A new query is a new walk — and a new pager.

Use `getItems` directly only for a one-shot read or when you are certain there is one page. It hands
you the raw `nextCursor`, and the two ways to lose with it are the two above.

**An empty catalogue is a valid answer.** `items: []` with `nextCursor: null` means this storefront has
no live-priced SKUs, not that anything failed. Render the empty state.

Do not branch page-exhaustion off `deliveryMode`. `"complete"` means the whole filtered catalogue came
back in one response and `"windowed"` means a keyset window, but a windowed response can be the last
one. The signal for "there is more" is a non-`null` `nextCursor`.

### 3. An offer is facility-neutral merchandise identity

The full identity is `site + skuId + batchId? + unitOfMeasureId + stockCompanyId`. Different UOMs,
item/batch grains and seller sources are separate offers; the buyer facility is not. One offer has one
`offerId`, `offerRevision`, price and `availableQuantity` whatever destination later receives it. Offers
no longer carry `customerFacilityKey`.

`offerId`, `offerRevision` and `stockCompanyKey` are opaque. Never parse or compose them. `offerId` is
stable commercial identity; `offerRevision` is context-bound change detection; the envelope `revision`
is a hash of that response's own content for a complete items list, detail or filters response.
Only a windowed items response carries the dependency revision its cursor is checked against.
Revisions from different endpoints are not interchangeable. A known customer's `customerFacilityKey` comes only from
`session.facilityList` and goes on each cart line byte-for-byte.

**A batch can have its own class.** A batch offer carries `batchClassId` and `batchClassName`: the
batch's own class (Indica, Sativa, …), set in the ERP on the batch. It is **not** the item's class, and
the server never falls back to it: an item-grain offer (`batchId: null`), a batch with no class and a
batch whose class was deleted all have `null`. Read it as `offer.batchClassName ?? null` (an older
environment omits both fields), render it only when it is not `null`, and never copy the item's class
onto batch rows. The `classIds` filter and the `classes` facet still use the **item's** class, so an item
with a Sativa batch is not found under Sativa unless the item itself is. Cart lines carry no batch class.

**A batch offer can have a harvest date.** `offer.harvestDate` is a `"yyyy-MM-dd"` string: the
earliest harvest start in the batch's lineage. It is `null` on an item-grain offer, for a batch with
no dated harvest, and when the lookup failed. Read it as `offer.harvestDate ?? null` (an older
environment omits it). The strings sort correctly as text; put `null` last. It is display data: it is
not part of `offerRevision`, and cart lines do not carry it.

### 4. Missing money is `null` and never `0`

`unitPrice` is **gross**. `discountPercent` is resolved independently and stays separate — do not
collapse them. `effectiveUnitPrice` is the server-rounded display **net**. All three come from the
platform's shared pricing calculator, which owns commercial rounding: **display them, never recompute
them.** A net price you recalculate in JavaScript will disagree at the cent with the one an order
would be written at.

**A legitimate zero price is `0`. `null` means there is no price, and an offer with no price is
non-orderable.** So `unitPrice ?? 0` renders an unpriced item as free.

`offerPrice(offer)` makes that impossible to write by returning a discriminated union:

```ts
const price = offerPrice(offer);

if (price.kind === "unpriced") {
  label.textContent = "Call for pricing";           // price.orderabilityCode says why, when it can
} else {
  label.textContent = format(price.effectiveUnitPrice, session.currencyCode);
}
```

`msrp` and `availableQuantity` are `null` when absent on the same terms. `availableQuantity` is
advisory in that offer's own UOM and is **not reserved** — it can be gone by the time an order is
placed.
`availableQuantity: null` means unknown, never "no limit". `overOrderAllowed: true` means orders above stock are
allowed: do not cap at `availableQuantity`, keep showing it. Older servers omit the flag; treat it as `false`.

### 5. The recommended offer comes from `recommendedOfferId` — never from the lowest price

The server orders a SKU's offers and names one explicitly. **A theme must not infer the
recommendation** — not the cheapest, not `offers[0]`, not the largest pack. A guess agrees with the
server exactly often enough that nobody notices it is wrong.

`recommendedOffer(item)` matches the named id and returns `undefined` rather than falling back to
anything. `undefined` is worth rendering as "choose a size", not as a default. The two price sorts
(`priceAsc`, `priceDesc`) sort on this offer, so rendering it shows the number the list was ordered
by.

`item.available` is the server's own answer, computed as "at least one offer is orderable". **Render
off it and do not re-derive it.** A visible-but-unavailable SKU stays in the catalogue on purpose, so
render the unavailable state rather than filtering it out.

**`offers` can be `[]`, with `recommendedOfferId: null` and `available: false`**, on `getItems` and
`getItem` alike. That is a product whose only sellable stock is single packages of a batch the seller
turned off (Packages, below). A theme must neither crash on it (`offers[0]` is `undefined`) nor hide it.

### 6. Signing in is not a discount

**`shopperContext: "Identified"` means an identity resolved, not that it matched a seller customer.**
The separate field is `pricingContext`, and it is the one that answers the pricing question:

| | |
| --- | --- |
| `shopperContext` | `"Anonymous"` or `"Identified"` — did the server resolve an identity |
| `pricingContext` | `"Public"` or `"Customer"` — which price basis it applied |

A shopper can be `"Identified"` on `"Public"` pricing, and that is a normal outcome. Licence matching
normalises the licence and its jurisdiction and then: **no match leaves an identified shopper on base
pricing, one match selects the seller's customer, and ambiguity fails closed.** There is no default
pricing segment to rescue them.

**A page promising a discount for signing in will be wrong for every shopper whose licence matched
nothing.** The honest wording is the platform's own: the licence lets the seller apply existing
customer pricing, if they have a record for it.

Two more consequences:

- **Do not gate a price display on either field.** Render whatever came back — the number is already
  resolved correctly for whoever asked, before and after a sign-in.
- **Do not try to tell which customer they matched.** There is no customer id, no segment id, no
  reason code and no price basis anywhere in these responses. The page is told what this shopper pays
  and is given no way to learn for whom. That is the design, it is enforced rather than incidental,
  and it is not something to expect relaxed.
- **Do not render an enrolment form of your own.** The platform owns first-login onboarding, including
  which buyers see it and when, and a second one would collect details nothing reads.

### 7. Every shopper failure is the same bare 404

The catalog API answers **`404` with an empty body** for every ownership failure, deliberately, so a
probe cannot tell them apart. Indistinguishable: an unknown or inactive slug, a storefront with no
assigned theme, a revoked or rotated customer-link token, an expired preview capability, and a `skuId`
outside this catalogue.

`error.body` is `undefined` and `error.code` is `undefined`. **Write handling that does not branch on
the cause, because it cannot.** The SDK's message names all five possibilities for whoever reads the
console.

The failures that *do* carry a code:

| | |
| --- | --- |
| `409 CatalogRevisionChanged` | restart the walk — fact 2 (and for `getPackages`, Packages below) |
| `400 InvalidCursor` | the cursor belongs to a different walk — fact 2 |
| `400 InvalidQuery` | a malformed or non-positive id, an unknown sort, a repeated scalar parameter; on `getPackages` a missing or bad `skuId`, `batchId` or `limit` |
| `503 CatalogCapacityExceeded` | this storefront's catalogue is past the bounds the API will hydrate. A seller-side data condition, not a transient outage: retrying answers the same. Narrow the query |

Every failure throws `IllumifyApiError` with `status`, `code` and `body` — the server's body exactly as
received, reshaped by nothing. `status` is `0` when the request never got a response. The SDK **never**
touches `window.location`, never redirects and never retries; reacting to a failure is your page's
business.

### 8. Your page cannot call any third-party API

`connect-src 'self'`, and `script-src`/`img-src`/`font-src` are `'self'` too — so a CDN script does not
even load. The full policy, and what it means for a design, is in `illumify skills get app`. **Plan for
a page whose only data source is this SDK.**

`illumify dev` sends no CSP, so an external call works in a preview and fails deployed.

### 9. Facilities are per-line destinations over one catalogue

A known customer's `facilityList` contains opaque `{ customerFacilityKey, name }` choices. Read the
catalogue once without a facility parameter: pricing, availability, offer identity and revisions do not
vary by destination. Main ignores a stray `customerFacilityKey` query parameter, but do not send one.
Changing a selector is local UI state and must not restart a pager or refetch detail or filters.

Every known-customer cart line must carry one exact session key and no `guestAllocationKey`. Its identity
is `(offerId, customerFacilityKey)`, so the same offer may be sent to several facilities as separate
lines. Those quantities share the offer's one `availableQuantity`; exceeding the sum rejects the whole
replacement with `409 InsufficientInventory`. Key drafts by the compound identity or one destination
will silently overwrite another.

## Product media exists, and it arrives as a complete URL

**Product images are a contract field.** They come from real ERP document mappings, as same-origin
URLs served with immutable public caching:

```ts
item.primaryImage         // CatalogProductImage | null — also imageList[0] on a detail
detail.item.imageList     // the full list, detail endpoint only
```

Each carries `url`, `alt`, `contentType`, `width`, `height` and `contentHash`. **Render `url`
directly.** `width` and `height` are `null` when the ERP document carries no dimensions, so a layout
that needs them must handle their absence.

**A theme cannot construct one of these URLs**, and must not try: media is never inferred from a
filename, a `skuId`, or anything in the theme's own assets. `assetBaseUrl` serves **this theme's own
files** and never product media. If the photo you show is `null` (`item.primaryImage` for an item view,
`offerImage(item, offer)` for a picked offer), there is no image — render a placeholder you shipped in
the theme.

**A batch can have its own photos.** `getItems()` and `getItem()` items carry
`batchImages: { batchId, primaryImage, imageList }[]`. Read it as `item.batchImages ?? []`: an older
environment omits it. An entry exists only for a batch that has a Marketplace photo **and** an offer in the
same item, and `batchId` matches `CatalogOffer.batchId`. The list sends only the batch's first photo
(`imageList: []`); the detail sends all of them, with `imageList[0]` equal to `primaryImage`. Use `url` as
is, as above.

**Let the SDK apply the fallback.** `offerImage(item, offer)` returns the batch's `primaryImage`, or
`item.primaryImage` when the offer has no entry or is item stock (`batchId: null`); `null` still means a
placeholder. `offerImageList(item, offer)` does the same for a gallery: the batch's `imageList` (or
`[primaryImage]` when the list sent none), else the item's own. Both take `null` for no offer.

- **A card with no batch selected keeps `item.primaryImage`.** Never pick a batch photo for the shopper.
- **The product page carousel follows the selected offer**: `offerImageList(detail.item, selectedOffer)`.
  Reset the carousel position when the list changes.
- **Packages carry no batch photos.** A package row or view keeps the item photo.

## Filtering and search

```ts
const pager = createItemPager({ sort: "nameAsc" });
const firstPage = await pager.loadMore();
const { filters } = firstPage.response;
// Render pager.items and these facets; a shopper's filter change starts a new pager.
```

- **OR within one group, AND across groups.** `categoryIds: [4, 9]` means either category;
  `categoryIds` plus `brandIds` means both must hold. An empty array is the same as an absent one: no
  constraint.
- Facet groups: `categories`, `brands`, `inventoryCategories`, `classes`, `tags`. Each value has
  `id`, a stable machine `key`, a display `name`, `itemCount` and `sortOrder`. Prefer `key` over
  `name` for anything you persist.
- **`tags` is empty for every storefront today** — the ERP has no authoritative SKU-tag relationship,
  so the facet is empty and a requested `tagId` matches nothing. A known limitation, not a bug to
  work around.
- **Counts are global** within the resolved catalogue scope, whatever query you pass: the filters endpoint
  validates the query and uses it only to separate the cache entry, and `response.filters` on
  `getItems` is global too. Do not expect counts to co-vary with the applied filters.
- `getItems` already returns the same facets on `response.filters`, so a first paint needs one request
  rather than two. `getFilters` only fills a missing facet UI gap after the page's own data read;
  it is not an app-root read or a prerequisite for the first `getItems`.
- **`getFilters` rejects `cursor` and `sort`** with `400 InvalidQuery` rather than ignoring them.
  Neither member exists on its query type, so that refusal is a compile error instead of a runtime
  one.
- Sorts, and this is the whole accepted set: `default` · `nameAsc` · `nameDesc` · `priceAsc` ·
  `priceDesc`. `default` is deterministic name plus `skuId` — **there is no merchandising order and no
  "featured" sort to ask for.** Anything else is `400 InvalidQuery`.
- **Promotional items are a filter, not a sort.** An item carries `promotional`, the seller's one
  Promotional mark (the same for every buyer; it never changes which items a buyer sees); older
  environments omit it, so read `item.promotional ?? false`. `promotional: true` on `getItems` /
  `createItemPager` keeps only those items and `false` only the others, before paging; omit it for all.
  A "Featured" row is `createItemPager({ promotional: true })`. Needs `@illumify/sdk` 0.2.9.
- **`potencySummary: "highest" | "average"`** on `getItems` / `createItemPager` / `getItem` adds a
  SKU-level lab summary: `item.potency` and `item.potencySummaryMode` (`"Highest"` / `"Average"`), both
  `null` when not asked for, or when no in-stock, unexpired batch has lab data. It is separate from each
  batch offer's own `potency`, and changing it means a new pager.
- Search text is normalised server-side (Unicode FormKC, case, whitespace), so send the shopper's text
  unchanged.
- **Search is capped at 400 characters, and the cap is a refusal rather than a truncation** — a longer
  term is `400 InvalidQuery`, not a search on the first 400. It is measured **after** normalisation, so
  the number is not the length of what the shopper typed: whitespace collapses, and a composed sequence
  can grow. Cap your input at 400 and you are inside it either way; if you show a counter, count the
  raw text and treat the limit as approximate.

`getItem(skuId)` takes **no query parameters at all** — filters, search and sort are ignored there
rather than rejected. It adds `description` and the full `imageList` over what the list projects;
everything else is identical, so a detail view does not need the list response. A non-integer or
non-positive `skuId` throws a `RangeError` locally rather than reaching the server as a 404 that would
read as "no such product".

## `getSession()` — call it for the six things the global does not carry

`shopperContext` and `themeKey` are already on `window.IllumifyStorefront.config`, so a page that reads
only those does not need this call. (`slug` is **not** on the injected config — nothing there names the
site. It arrives here, and it is a label rather than something to build a URL from: every URL you need
is already on `config`.) These six are the reason to call:

| | |
| --- | --- |
| `pricingContext` | `"Public"` or `"Customer"` — the field to reason about prices with |
| `currencyCode` | ISO 4217 for every money value in the catalogue |
| `accessPolicy` | `customerLinkEnabled`, `signInEnabled`, `signInRequiresInvite` |
| `facilityList` | Known-customer cart destinations, each `{ customerFacilityKey, name, salesRep }` plus the optional `address`, `licenseNumber` and `buyerContact` below; empty for a public shopper. See fact 9 |
| `businessName`, `buyerContact` | The matched customer's own name and buyer contact, or `null`. Below |
| `stateList` | The US states a **guest** may name a destination in, each `{ id, name, shortName }`, ordered by name. Submit the chosen `id` as `guestFacilityList[n].stateId`. **Empty for a signed-in or customer-link shopper** — they cannot submit a guest destination — so read its length before rendering the field. `illumify skills get app` has the whole rule |
| `salesRep` | The rep on the seller's customer record the shopper matched: `{ name, email, phone }` with `email` and `phone` each nullable and no ids, or `null`. Below |
| `salesRepOptionList` | On a public site whose company turned the pick on, the reps an anonymous shopper may pick, each `{ key, name }`; otherwise `[]`. Below |

### The sales rep

`session.salesRep` is the rep of the customer the shopper matched, and each `facilityList` entry carries
its own `salesRep`: the facility's own rep when one is assigned, otherwise the customer's. The server
resolves that rule; never repeat it. Use the selected facility's `salesRep`, else the session's.

**Read it as `session.salesRep ?? null`.** An environment older than the change omits the key, and
`null` means show nothing, never an empty block. It is `null` for an anonymous shopper, a shopper who
matched no customer, and a rep that is missing, deleted, nameless or from another company tree. A
facility whose own rep is unusable is `null` and does **not** fall back to the customer's. There is no
seller fallback.

Its use is an "Ask my rep" link on an offer with `orderabilityCode: "MissingPrice"`: `mailto:` when there
is an `email`, with the item name and SKU in an `encodeURIComponent`-encoded subject, `tel:` when there
is only a `phone`. It is display data, and nothing about pricing or availability may branch on it.
`illumify dev --fixtures facilities` gives three destinations with an own rep, a fallback rep and a
phone-only rep; an anonymous fixture session has `salesRep: null`.

### The sales rep pick

On a public site `session.salesRepOptionList` is `{ key, name }[]`, at most 200, ordered by name, but only
when the company turned on Company Settings > Sales > "Let Storefront Buyers Pick a Sales Rep" (off
by default). Every other site, and a company with the setting off, gets `[]`; a `salesRepKey` sent then
is ignored and the order is still created. **Read it as `session.salesRepOptionList ?? []`**, because an older environment
omits the key. Show a "Sales rep (optional)" select only when the list is not empty **and**
`session.salesRep` is `null`, with "No preference" as the default.

Send the chosen `key` on `checkout` as `salesRepKey`, never the `name`; the key is opaque, so do not
parse it, and omit the field when nothing is picked. An assigned rep wins over the pick, and a bad, stale
or foreign key never fails the order — the order just has no picked rep. There is no contact detail in
the list; "Ask my rep" still reads `session.salesRep`.

### The buyer's own account data

A customer-link or signed-in shopper who matched a customer can see their own details, so order review
can say more than "Your account":

| Where | Field | Value |
| --- | --- | --- |
| session | `businessName` | The customer's name |
| session | `buyerContact` | The customer's buyer contact |
| each `facilityList` entry | `name` | The facility name (as before) |
| each `facilityList` entry | `address` | `{ line1, line2, city, state, postal }`, the headquarters address; `state` is the state code |
| each `facilityList` entry | `licenseNumber` | The facility's licence, read-only |
| each `facilityList` entry | `buyerContact` | That facility's own buyer contact; no fallback to the customer's |

A `buyerContact` is `{ name, firstName, lastName, email, phone }`. `name` is the display name; use
`firstName` and `lastName` only as the two inputs of an edit form. It is the same type as `salesRep`,
where `firstName` and `lastName` are always `null`.

**Every new field is optional** (the facility `name` is not new and stays as before). Read each as
`value ?? null` and render nothing for `null`; a theme that ignores them keeps working. They are all
`null` for an anonymous shopper, a signed-in shopper who matched no customer, and every Preview (also
a customer preview). A single value is `null` when it is blank or not on file, and each part of an address can be `null` on its own. On a
group link the session-level `businessName` and `buyerContact` are `null`: the store name is
`buyingScope.customerList[n].customerName`, and each destination carries its own data. There are no
ids. Cart and checkout responses carry no address: join a line's `customerFacilityKey` to
`session.facilityList`.

The shopper can ask the seller to correct the business name, a facility address and the buyer
contact, with `requestAccountChange` on the injected global (not in this package, like the cart).
`illumify skills get app` has it: "Asking the seller to change account details".

**`session.themeKey` is `null` under `illumify dev --fixtures`** — nothing has been uploaded, and a
made-up 64-hex value would name nothing while reading as an answer. The type says `string`, so a page
rendering it prints `null` with no compile error. `IllumifyStorefront.config.themeKey` is declared
optional and is the one to read.

`currencyCode` is **always `"USD"` today**, because the ERP has no authoritative per-storefront
currency source. Read it rather than hardcoding it, but do not build a currency switcher on it.

`accessPolicy` is how you decide whether to render a sign-in affordance at all. **Treat
`signInEnabled && signInRequiresInvite` as "sign-in is not available yet"**: invite administration and
claiming are not implemented, so that combination admits nobody and a login button there cannot
succeed.

## Packages: one exact, whole package

A package is one physical unit of a batch — one tag. A buyer can buy it instead of an amount of the
batch: the flow is **product → batch → packages**, the cart quantity of a package is always `1`, and the
price is the batch offer's price times the package size, with the batch discount applied. Only
unreserved packages are for sale. Packages are not offers on `getItem`; they come from their own read.

### What the seller lists

**The session carries no package setting: `getPackages` itself is the opt-in.** A theme that wants packages
calls it on the product page, with the product and the batch the buyer picked, and never from the grid.
**`items: []` means show no package section and no package controls.**

The seller decides which packages appear — a hidden batch hides its packages — and that can change
without a theme change. Render what comes back: do not filter it, and do not second-guess a package that
is absent.

### A product with packages and no offers

A seller can turn a batch off and still list single packages of it. If those are all a product has,
`/items` and `/items/{skuId}` return it with `offers: []`, `recommendedOfferId: null` and
`available: false`, and `getPackages` is the only way to buy it. The same happens in part: a package can
belong to a batch that has **no offer** on the page, so never look a package's `batchId` up in `offers`
and treat a miss as an error.

### `getPackages`

```ts
const page = await getPackages({ skuId: item.skuId, batchId: offer.batchId, limit: 50 });
// page.items: CatalogPackage[]    page.nextCursor: string | null — null on the last page
```

**Call it on the product page, never on the grid** — on a grid that is one request per card. `skuId` is
required. `batchId` narrows to the batch the buyer picked (`CatalogOffer.batchId` is `number | null`, so pass
`offer.batchId ?? undefined`); omit it only to list every batch of the product, ordered by batch and
then by package. `limit` is 1 to 100, 50 by default. A `skuId` or `batchId` that is not a positive
integer, or a `limit` outside that range, throws a `RangeError` before anything is sent.

**Which card prices a batch's packages.** `CatalogOffer.packagesPricedHere` is `true` on exactly one offer
per batch: the card whose price a whole package of that batch is sold at (the same rule `getPackages` uses, so
they always agree). Put the batch's packages under that card. It is **not** `isDefault`, the product-wide pick,
which can be true on several offers or none of a batch. An offer with no batch is always `false`.

**Packages of batches without a card.** `getPackages({ skuId, batchesWithoutOffers: true })` returns only the
packages of batches that have no visible offer for the shopper, in one paged read, so a theme need not page
through every package of the product to find them. Never combine it with `batchId`: that is
`400 InvalidQuery`, and the SDK throws a `RangeError` first. Its cursors are separate: a cursor from the
normal read is `400 InvalidCursor` here, so keep one cursor per mode. Without the option nothing changes.

**Every optional field is present and `T | null`; none is ever absent.** Test for `null`, not for
`undefined`.

| `CatalogPackage` field | What to know |
| --- | --- |
| `offerId`, `offerRevision` | Opaque. They go on the cart line as `offerId` and `observedOfferRevision`; never parse or compose them |
| `batchId` | The same id as the batch offers on `getItem`, so it matches the batch the buyer picked |
| `label` | The package's tag, or its name when it has no tag; `null` only when it has neither, so keep a fallback such as `batchName` |
| `packageQuantity`, `packageUom` | The physical size, e.g. `2000.5` `"g"`. The quantity is a number; the unit can be `null` |
| `pricingQuantity`, `pricingUom` | The same size in the unit `unitPrice` is quoted in, e.g. `70.5` `"oz"`. **It can carry many decimals: round it for display**, and never price from it |
| `unitPrice` | The batch offer's gross price per `pricingUom` |
| `discountPercent`, `effectiveUnitPrice` | As on an offer: the discount stays separate, and the net unit price is server-rounded |
| `subtotal`, `discountAmount`, `packagePrice` | The **whole package**: before discount, the discount, and what the buyer pays. Display them; do not recompute |
| `available`, `orderabilityCode` | `available: false` means the money fields are `null`. Offer Add only when `available`. The code says why: `Available`, `InsufficientInventory`, `MissingPrice`, `Expired`, `InvalidConversion` or `InvalidQuantity` — **and the pricing calculator can name others, or send `null`, so keep a default branch** rather than an exhaustive switch |
| `testResult` | `null` when there is none. `source` is `"package"` for the package's own test and `"sourcePackage"` when it is the test of the package it was split from — say so. `expiresOn` is `yyyy-MM-dd` or `null`; `potency` has the shape it has on batch offers |

Money is `null` and never `0` here exactly as in fact 4: `packagePrice ?? 0` renders an unpriced package
as free.

**Paging is yours: there is no pager for packages, so the theme walks `nextCursor` by hand.** It is
`null` on the last page; otherwise send it back as-is, with the same `skuId`, `batchId`, `batchesWithoutOffers` and `limit`, to
get the next page. A batch can hold thousands of
packages, so fetch the next page on demand and never walk them all up front. A different `batchId` or
`limit` is a new walk and starts with no cursor.

| Answer | Meaning | What the page does |
| --- | --- | --- |
| `200`, `items: []` | The product is visible and has no package for sale | Hide the package section; the buyer buys from the batch as before |
| `404`, empty body | The product is hidden for this shopper, or the site is unknown | Handle it as `getItem`'s 404 |
| `409 CatalogRevisionChanged` (`CatalogRevisionChangedError`) | The cursor is older than 15 minutes, or this buyer's prices changed (a new customer group, say) | Reload **once** from the first page and **discard what was accumulated**, as in fact 2. A second `409` straight after is an error state, not another reload |
| `400 InvalidCursor` (`CatalogCursorRejectedError`) | The cursor belongs to a different query, including the other `batchesWithoutOffers` mode | A theme bug: send it back unchanged with the same query |
| `400 InvalidQuery` | A missing or bad `skuId`, `batchId` or `limit`, or `batchesWithoutOffers: true` with a `batchId`, the SDK did not already refuse with a `RangeError` | A theme bug |

### Adding a package, and what the cart says back

The cart request is the one in the section below, with the package's own values and **`quantity: 1`
always**:

```ts
{ offerId: pkg.offerId, observedOfferRevision: pkg.offerRevision, quantity: 1, customerFacilityKey }
```

plus the destination like any other line (`guestAllocationKey` for a guest). A package can be in the cart
once, whatever the destination.

Three fields are new on **every** cart line, `PUT` and `GET`, and are `null` on item and batch lines:
`packageLabel`, `packageQuantity` and `packageUom`. On a package line `quantity` is `1`,
`subtotal`, `discountAmount` and `extendedAmount` are the whole package, and `grossPrice` is the price per
unit.

| Answer | Meaning | What the page does |
| --- | --- | --- |
| `400 InvalidQuantity` | A quantity other than `1` on a package line | A theme bug: always send `1` |
| `400 DuplicateOffer` | The same package on two lines | A theme bug |
| `409 PricingChanged` | The price or size moved since the list | As for any offer: show the new number and let the buyer decide |
| `409 OfferUnavailable` | The package was sold, reserved or put on hold, or is now larger than the free stock | Tell the buyer, drop the line, offer to reload the package list. `GET /cart` keeps such a line with `isOrderable: false` and `lineErrorCode: "OfferUnavailable"`, and with `packageLabel`, `packageQuantity` and `packageUom` all `null` — the backend does not repopulate them, so those fields cannot identify a vanished package line; render it like any unavailable line |
| `409 InsufficientInventory` | The package and the other lines of its batch exceed the batch's stock | As for any offer |

**The cart does not hold a package.** Two buyers can have the same package in their carts; the first
checkout gets it and the second is refused with `409 OfferUnavailable`. So a package in a cart is not a
reservation, and a page must not word it as one.

## Selling groups: one link, several stores

A **group link** is a private customer link for a selling group of several stores (separate customers),
and it is the only session with `session.buyingScope`. Everything below is absent on every other
response, which is byte-identical to before. The group-mode rule for a theme is in `illumify skills get
app` ("A group link").

- **`session.buyingScope.customerList`**: one `{ customerKey, customerName?, destinationList }` per store,
  in store order. `customerKey` is opaque: send it back, never parse it. `facilityList` holds every store's
  destinations together; there is no group name.
- **`item.customerOfferGroupList`** (list and detail): `{ customerKey, offerList }[]`, one entry per store
  that can buy the item. On a group link `offers` is `[]` and `recommendedOfferId` is `null`, so
  `recommendedOffer(item)` is `undefined`: there is no recommendation. **A store with no entry cannot buy
  the item: show "Not available"** for it.
- **`customerOffers(item, customerKey)`** returns that store's `offerList`, or `[]` when it has no entry.
  `offerImage(item, offer)` works with a store's offer.
- **`getPackages({ skuId, customerKey })`**: one store per call. `customerKey` is required on a group link
  (missing or unknown is `400 InvalidQuery`; a cursor from another store is `400 InvalidCursor`) and must be
  omitted otherwise (an empty string throws `RangeError`). The response has today's shape, priced for that
  store.
- **`getItems` on a group link returns the complete list with `nextCursor: null`**; totals and filters cover
  all stores together, and a price sort uses the first store's price.
- **The cart line's `customerFacilityKey` (a destination of that store) picks the store.** Send the
  `offerId` from that store's offer group; each line is priced and checked for its destination's store, and
  a whole package can sit in one store's cart lines only. `checkout` returns one order per store location:
  show all of `orderList`.

## Request budget: every read lands on the seller's ERP

Every shopper's reads cost the seller server and database work. Conditional requests still cost
work. Plan and count reads per view before choosing the layout.

| view | reads |
| --- | --- |
| home, list or grid, first paint | one `getItems`; `getSession()` once per document when needed |
| each further list page | one `getItems`, only when the shopper presses "Load more" |
| product | one `getItem`; at most one `getFilters` for missing displayed facet ids; `getPackages` only when the shopper opens packages |
| cart | one `getCart`; coalesce a burst of edits into one `replaceCart` |
| `/print` | the whole catalogue, one page after another; the only view allowed to walk it automatically |

- **Don't read filters at the app root or on every page.** A list takes facets from its own first
  `getItems().filters`, including after full document navigation. A page with no facet UI reads none.
  A detail page first uses facets already held in the same scope; only if a displayed category,
  brand or other facet id is missing may it call `getFilters` once, after `getItem`. With a full
  reload and no provably scoped saved facets, that one gap-filling read is allowed on the detail
  page. It is never a root initializer or a prerequisite for the list. Full reloads are supported,
  but each creates a new document: "one session read per document" does not justify a filters read
  on every navigation. The caching rules below define when a saved facet copy can cross documents.
- **Don't fan out reads per item or per facet value.** No detail, filters or packages read per card,
  row or offer, and no `getItems` per category, brand or other facet value on render, hover or scroll.
  A home page sends one `getItems` and groups the returned items by `categoryId` in the browser.
  Per-category reads multiply expensive catalogue work even when sent together. If `nextCursor` is
  non-null, this is only the first window of up to 100 items (for example above 5,000 items or 1 MB
  compressed). Show that window as returned and link to category pages; do not auto-page or fill
  category rows with extra reads.
- **Don't run catalogue reads in parallel.** `getItems`, `getFilters`, `getItem` and `getPackages`
  run one at a time, including recovery; no `Promise.all` over them. Parallel reads compete for the
  seller's database and can make every read slower. `getSession` alongside the first catalogue read
  is fine. Confirming `OfferUnavailable` for unsaved edits uses at most one detail read per distinct
  `skuId`, sequentially; saved lines use the cart's attached state first.
- **Don't compare items/detail revisions with saved facets.** Each complete list, detail and filters
  response hashes its own content; a windowed list carries its cursor's dependency revision. These
  are separate revision domains, so a mismatch does not mean filters changed. Adopt `response.filters`
  whenever a list returns them. On detail, only missing displayed facet ids justify the one filters
  read; never "revision changed → refetch filters".
- **Don't walk the whole catalogue outside `/print`.** Other list pages load the next window only on
  "Load more"; no infinite scroll, automatic chaining, prefetching, or walks to calculate totals,
  facets or price ranges. The first page already carries counts and facets.
- **Don't send a request per keystroke or click.** Debounce search about 300 ms, require 2–3 characters,
  coalesce facet/sort changes and cart edits, and abort obsolete reads with `signal`. Cancelling does
  not guarantee the server skipped the work, so debounce before sending.
- **Don't poll by default.** No refresh on focus or `visibilitychange`. An all-day buyer menu may
  refresh its first page at most every 15 minutes, only while visible. Skip hidden ticks rather than
  making them up when shown; never walk the catalogue on a tick.
- **Don't build retry loops.** Direct SDK reads never retry. `createItemPager` owns at most one recovery
  fetch per `loadMore` and two revision restarts per pager by default; don't wrap it in another retry.
  Ordinary 5xx reads wait for a shopper's "Try again". `503 CatalogCapacityExceeded` requires a narrower
  query instead: the same query fails again. Checkout follows `app`, including its idempotency rules.
- **Don't read the session per component or client-side route.** Share one read per document. Read it
  again only on explicit retry after failure, or once when a shopper action proves it stale (such as
  a destination becoming invalid); never from a timer or an automatic refresh effect.
- **Don't sign off on fixtures or a faked server value.** An injected old revision proves only that
  recovery runs, not that it stays quiet with real, unchanged data. Fixtures also hide the cost of
  fan-out. In `illumify dev`, count requests to the injected `apiBaseUrl` for home, list and product
  against this table with the catalogue unchanged. When the linked site is `AnonymousAllowed`, use
  that real site. For the hosted check, first verify the upload target theme has no live assignment
  serving it unpinned: an unpinned assignment serves the newest upload immediately. Upload there,
  using `--preview-as-customer <id>` for customer pricing, and count the same views in the hosted
  preview before shoppers receive the change. Record observed counts separately from simulated tests.

## Caching: prices are not cacheable

`session` is served `private, no-store`. The list, detail, filters and packages reads are `private, no-cache`
with weak ETags. **Never persist priced items, offers, availability, carts or whole response envelopes
in `localStorage`, `sessionStorage` or a service worker.** Prices are resolved per request, for whoever
asked; service workers are also forbidden by the CSP.

**A facets-only copy contains no prices and may be saved per tab only with proof of scope.** Save
only the `filters` object, never its priced parent response. Bind it to the exact origin and injected
`apiBaseUrl`, plus documented, server-issued scope evidence that the new document can validate for
the same site, shopper authority and pricing scope. Invalidate it on any scope change, sign-in or
sign-out; replace it whenever the page's list returns `response.filters`. A slug, equal URLs alone,
`shopperContext: "Identified"`, `pricingContext: "Customer"`, matching facet ids or an items/detail
revision do not prove the same customer or pricing scope across page loads.

The supported bootstrap/session currently exposes no stable identity-and-pricing scope marker that
proves all of those facts across documents. Do not invent a field, infer a scope digest, or add reads
just to validate a cache. Without that proof, keep facets in document memory only, scoped to the exact
injected API base, and discard them with the document or any authority change. A direct detail load
may then make its one gap-filling `getFilters` read; a list still uses its own `response.filters`.

## The cart is real, and it is not in this package

**A cart and a checkout exist**, and a checkout produces genuine Sales Orders in the seller's ERP. They
are reached through `getCart`, `replaceCart`, `prepareCheckout` and `checkout` on
`window.IllumifyStorefront` — not through this package, because a cart write must carry a request header
and an `Origin` only the platform's injected adapter supplies. `illumify skills get app` is the
reference, and `src/storefront.d.ts` in your project has every field.

What this package is for is getting the values those calls need **right**, and three of the facts above
are the ones a cart depends on:

- A cart line is `{ offerId, quantity, observedOfferRevision }` plus exactly one destination: an opaque
  session `customerFacilityKey` for a known customer, or your `guestAllocationKey` for an anonymous line. **A client-composed SKU, batch, UOM, conversion
  or price is never trusted**, so there is nothing to be gained by sending one. Hold the `offerId` and
  the `offerRevision` from the read the shopper actually saw (facts 3 and 5).
- A stale `observedOfferRevision` is refused with **`409 PricingChanged`**, nothing is mutated, and the
  refreshed cart arrives on the error. That is the same shape of instruction as `409
  CatalogRevisionChanged` (fact 2), and a theme that treats either as an error is broken in the same
  way: show the new number, do not retry the refused body.
- All destinations of one offer share stock, and line identity includes the destination key (fact 9).
- A **package** line carries `quantity: 1` and holds nothing: see Packages, above.

Invites and buyer enrolment remain outside this phase.

## You never hold a credential

The SDK reads no credential — not from `import.meta.env`, not from `process.env`, not from a config
object you pass in. Anything the SDK could read, a bundler inlines as text into the built bundle, and
a credential the SDK can read is a credential that ships to every visitor.

**There is no `Authorization` header on any request this package makes, in any environment, ever.**
There is nothing to attach: customer-link authority is the URL, account authority is the browser's own
Illumify identity on `/_account`, and there is no identity cookie and no shopper session in this
contract at all. (The platform does set exactly one cookie — the **anonymous cart's** lookup token,
storefront-scoped and `HttpOnly`, stored server-side as a hash. It finds a cart and nothing else: it
carries no identity and never changes which shopper the server resolves. These four reads neither send
nor need it.) `fetch`'s own `same-origin` default is exactly right, and the package deliberately
sets no `credentials` option so nobody "fixes" it to `include`.

`illumify dev` attaches nothing on the shopper lane either, and that is deliberate: a bearer there is
at best ignored and at worst changes which shopper the server resolves — a preview showing different
prices than production, with nothing anywhere saying so.

**If you need to reach an Illumify service operation that is not one of these five reads, that is not
a storefront theme's job.** A deployed shopper holds no ERP session, so such a call cannot work for the
audience the site is for. `illumify dev` can credit one during development from the owner's
`ILLUMIFY_API_KEY` — the same key `upload` uses — **and `illumify skills get deploy` has that key's
rules, which matter**; do not read the value, do not fill it in, and do not weaken error handling you wrote for a
buyer in order to make your own preview work.

## Local development reads real data, unless you ask for fixtures

`illumify dev` proxies to whatever `ILLUMIFY_API_HOST` names. Nothing is faked and it is not a
sandbox: what you read is that environment's real catalogue. Pointed at a shared environment, that is
somebody's live data.

**`illumify dev --fixtures` is the other mode**, and it answers the catalogue plus an in-memory cart and
checkout inside the CLI process: no link, credential, or request leaving the machine. Reach for it to build
against shapes a live catalogue will not hand you on demand — `--fixtures empty` for the empty state,
`--fixtures restart` for the `409` walk restart in fact 2, **`--fixtures facilities` for fact 9**,
`--fixtures packages` for the package list and its cart answers (Packages, above), and
`--shopper-context identified` for customer pricing (which really changes the numbers there, unlike
against a real environment).

**`--fixtures facilities` serves a known customer with three destinations over one fully priced
catalogue.** Offers contain no facility key. Use the same offer in two cart lines with different session
keys to exercise compound identity and shared stock. The fixture cart and checkout run in memory;
`pricing-change`, `low-stock`, `facility-removed` and `pending-checkout` expose recovery paths.

One thing to know while writing code against it: `session.themeKey` is `null`, and the type says
otherwise. `illumify skills get deploy` has the scenarios and the rest of the divergences.

## Verification uses the linked environment

Generated contracts establish shapes, not a theme's real request count or hosted behavior. Record
what was actually measured against the linked site and hosted preview, as described in Request
budget. A fixture run or a substituted response is useful for a recovery branch, but cannot prove
that the real, unchanged catalogue stays within budget. A redirect or unexpected bare 404 is a failed
check to investigate, not proof that every shared environment lacks shopper routing.

## The SDK is not a security boundary

An endpoint is anonymous because of where it is mounted, not because of anything in this library. The
SDK is ergonomics and forward-compatibility. Do not reason about safety from the fact that a method
exists or does not.
