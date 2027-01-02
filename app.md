# Illumify — the storefront theme contract

What a valid Illumify **storefront theme** is, how it declares itself, and which of the platform's
rules fail silently. Load this before editing `illumify.config.ts`, adding a page, writing routing, or
reading the injected global.

## What you are building

A **theme**: an ordinary static site — HTML plus assets, built with anything or written by hand.
Illumify serves it as its own browser document under a same-origin prefix. There is no host page
around it, no iframe, and no framework of ours in the way.

- The router is yours. Real URLs, real `pushState`, any library or none.
- CSS is yours; nothing leaks in or out.
- Data calls are same-origin, so there is no CORS to fight — and, as the CSP section below shows,
  no third-party API you can call either. `illumify skills get data` owns the data surface.

The boundary is the **API, not the pages**. You own every pixel. The server owns prices,
availability, and who is looking.

## Source structure

These are Illumify rules, not a React style guide:

- **Mirror the route list.** Put one page module in `src/pages/` for each route declared in
  `illumify.config.ts`, whatever those routes are served by. The module is the unit somebody edits,
  replaces or deletes later — and "somebody" is usually a coding agent working from a description of
  one page, not a person who has read the file. A route that lives inside a shared component cannot
  be handed over that way.

  **This holds when every route declares the same `entry`.** Client-side routing is the normal case,
  not an exception to the rule: several routes serving one built `index.html` is expected, and it
  changes nothing about where the code for each of them belongs. The routing table and the file
  layout answer different questions.

  Routes also match exactly and never fall through, so mirroring keeps a route without its module,
  and a module nobody declared, visible before a preview rather than as a silent 404.
- **Keep catalogue access in one module.** Put the `@illumify/sdk` catalogue reads and the
  pager in `src/catalog/`, then have pages call that module. Its `null` money,
  `recommendedOfferId` and `409`-restart rules are sharp; copies in components eventually render the
  wrong offer or restart pagination incorrectly, only for particular facilities or cursors.
- **Read the runtime boundary once.** Read the frozen `window.IllumifyStorefront` at the application
  edge and pass what pages need explicitly. Reading an ambient global in many components hides the
  runtime dependency and makes a preview-only difference look like a page bug.

The default scaffold remains deliberately empty: these rules describe where the owner's pages and
catalogue code go once they exist; they do not choose a page, route or feature.

### A theme is a name holding immutable revisions, and uploading is not publishing

A theme carries the display name you chose and a stack of **immutable revisions**. Uploading appends
one; nothing is ever replaced or overwritten. What a shopper is served is decided by an **assignment**
on a storefront site, and moving an assignment is an administrative act performed in the ERP by whoever
owns the site. No command in this CLI can move one.

**But "uploaded never means live" is retired — changed 2026-08-28.** An assignment points at a theme,
with an *optional* pin to a particular revision. Unpinned, which is the default, it serves the newest
revision on every request. So if a site already serves this theme, appending a revision to it is live
immediately, with no assignment moved.

So do not report either way from the fact of a successful upload. `illumify upload` prints which of the
two happened — and says "cannot tell" rather than guessing when it cannot. Report what that line says.
See `illumify skills get deploy`.

### The site is not yours to create, and neither is its slug

A **storefront site** lives in the ERP. A person creates it there and sets its slug, its access
policy, its customer links, and which theme it serves. Your project builds a theme and does nothing
else to the site.

So nothing in this project names the site. `illumify link` asks the ERP and records the answer in
`illumify.link.json`, which is committed. "Not linked to a storefront site" is an expected state, not
a broken one, and no reason to stop: it blocks only real-data `dev` and `upload`, so keep building and
preview with `--fixtures`. Ask the owner for the **profit centre id** when you need to link. The ERP resolves the root company and slug; do not guess either.

## `illumify.config.ts`

The one file that is ours and yours at once. It default-exports an object whose only required member
is `pages`:

```ts
export default {
  pages: [
    { route: "/", entry: "index.html" },
    { route: "/about", entry: "about.html" },
  ],
};
```

| Field | Rules |
| --- | --- |
| `pages[].route` | Starts with `/`. A trailing slash is stripped; `/` alone is the home page, and **one page must declare it**. At most 256 characters, at most 256 pages. **Case is preserved and matching is case-insensitive**, so two routes differing only in case are one route and declaring both is an error. Rejected: `//`, `.` and `..` segments, `\`, `?`, `#`, `%`, control characters, and anything under the eight reserved first segments below |
| `pages[].entry` | Path of an `.html` or `.htm` file **in the build output** (`dist/`), not in `src/`. Relative, no `..`. Several routes may share one entry |
| `previewImage` | Optional. A path in the build output, recorded on the theme as a thumbnail. It must exist in the output or the upload is refused |
| `multiStore` | Optional boolean. `true` marks the theme as able to render a selling-group link; written to the manifest only when true. Anything but a boolean is an error. See "A group link" below |
| `build.script` | Optional. The `package.json` script that produces the static site. Defaults to `build:app` |
| `build.outDir` | Optional. Where that script writes. Defaults to `dist` |

**There is no `type`, no `slug`, no `targets` array, no `access` level and no `themeKey`**, and none
of them was renamed. A config still declaring `targets` is refused with a message saying so rather
than half-read.

**Why `access` is gone.** Whether a shopper must be identified is the *site's* access policy, set in
the ERP by whoever owns it. A file in your project has no say in it, so the field does not exist
rather than being accepted and ignored. What your page *can* read is which kind of shopper it is
serving right now — `shopperContext`, below.

**Why `themeKey` is not yours to write.** `illumify build` derives one from this file plus every byte
of the build output, and the *server* derives its own for every revision it stores — a value you cannot
compute and should never compare with the local one. Neither is a field for you to set. What is worth
knowing is the consequence: editing this file changes the theme's content identity, so a rebuild is a
new revision even when every page byte is the same.

## Route matching is EXACT, and nothing falls through

**This is the single thing about this platform that differs from every other static host, and getting
it wrong is a 404 on a page you can see working in your framework's dev server.**

The server normalises the request path and looks it up in `pages` with a case-insensitive **equality**
comparison. Not longest-prefix. So:

```ts
pages: [{ route: "/", entry: "index.html" }]
```

serves `/` and **nothing else**. `/products`, `/products/7` and `/about` are all 404 — declaring `/`
does not make them reach it.

**There is no fallthrough of any kind.** A miss does not fall back to a parent route, and it does not
fall through to a *file* either: a request for `{document}/assets/app.js` is a 404, because a theme's
files are served from a different base entirely (see below). Both halves matter — the second one used
to work on the retired platform and does not now.

A single-page app that routes client-side therefore needs **one entry per route it owns**:

```ts
pages: [
  { route: "/",         entry: "index.html" },   // the same built file
  { route: "/products", entry: "index.html" },   // answers all three
  { route: "/about",    entry: "index.html" },
]
```

That is legal and normal: one built `index.html` can answer any number of routes while your router
decides what to render. What it cannot do is answer a route nobody declared.

**A route with a path parameter has no shape you can declare.** `/products/:id` is not something the
manifest expresses, so a detail page addressed as `/products/7` needs either a declared route per id
(no) or a query string on a declared route (`/product?sku=7`), which is what to build. Query strings
are not part of route matching, so one declaration covers every value.

**A query string is welcome everywhere a route is.** `pages[].route` itself must not contain `?` — the
declaration is the path — but every runtime helper takes one: `routeUrl("/product?sku=7")` and
`navigate("/product?sku=7")` resolve the path against the document base and carry the query (and a
`#fragment`) through untouched, and `data-illumify-storefront-route="/product?sku=7"` produces an
`href` with the query on it. Nothing throws and nothing strips it. Read `location.search` on the way
in, exactly as you would anywhere else.

## PDF catalogue export: `/print` is the capability

A theme becomes PDF-exportable by declaring an ordinary page at `/print`. It is deliberately not a
reserved route. The ERP requests that exact route in a hidden same-origin frame; a 404 means the theme
is simply not exportable. Author this page for paper rather than bending the shopper catalogue toward
print: no filters, cart controls, Load more button, scroll reveal, or horizontally scrolling price
table.

During export, `IllumifyStorefront.config.exportMode` is `"catalog"` (`null` on ordinary visits).
The page owns these DOM marks:

- Stamp `data-illumify-export-state="loading"` on `document.documentElement` before loading, then
  change it to `"complete"` or `"error"`.
- Stamp `data-illumify-export-items` with the decimal number of products rendered. If the catalogue is
  incomplete, also stamp `data-illumify-export-truncated="1"`.
- Put `data-illumify-catalog-item` on every product entry's root. Sheet breaks snap upward to those
  bottom edges; without them the exporter must guess and may cut an entry in half.
- Put `data-illumify-no-export` on anything the exporter must omit.

Walk the entire catalogue with `createItemPager`; do not own cursors or hand-page `getItems`. The
capture never scrolls, so all printable content must already be visible when state becomes
`"complete"`. For layout reference at 96 dpi, A4 portrait is 794×1123 CSS px and Letter portrait is
816×1056; landscape swaps each pair.

Develop it with `illumify dev --fixtures --export-mode catalog`. The injected runtime then matches the
ERP's `exportMode`, and the development-only ruler shows the configured paper boundaries; use
`--sheet a4|letter` and `--orientation portrait|landscape`.

### Eight reserved first segments

`api` · `_auth` · `c` · `_account` · `preview` · `admin` · `internal` · `management`

A page declared under one of these is refused at upload, **and** a document request under one is
404ed before the manifest is even consulted — so such a page is unreachable twice over. `api` is your
own catalog API, `_auth` is the sign-in endpoints, and `c`, `_account` and `preview` are the prefixes
a document is served under when a customer link, a signed-in account or a hosted preview supplies the
authority. The other three the platform holds back.

Only a whole *first* segment is reserved: `/apiary`, `/account` (no underscore), `/previews` and
`/docs/api` are all fine.

## What the server injects, and where

Before any of your scripts run, the server writes two things into the document, in this order,
**immediately after the `<head …>` open tag** — ahead of your `<meta charset>` and every script you
wrote:

1. an inline `<script>` that builds `window.IllumifyStorefront`;
2. a `<base href>` pointing at **the theme's asset root**.

So a page's first inline script already sees the global, and there is nothing to wait for and no
marker comment to leave in place.

### `window.IllumifyStorefront` — the only supported browser API

Frozen, and versioned by `version`. Its full declaration ships in your project at
`src/storefront.d.ts`; read that file, it is the contract.

```ts
window.IllumifyStorefront = {
  version: 2,
  config: {
    accessMode,        // "Anonymous" | "CustomerLink" | "SignedInAccount" | "Preview"
    documentBaseUrl,   // absolute — where this document is mounted
    apiBaseUrl,        // absolute — the API for THIS authority
    assetBaseUrl,      // absolute — this theme's own files. NOT product media
    shopperContext,    // "Anonymous" | "Identified" — NOT a pricing signal
    themeKey,          // absent under `illumify dev`
    exportMode,        // "catalog" during PDF export, otherwise null
  },
  navigate,            // (route: string) => void — a full document load
  routeUrl,            // (route: string) => URL  — the same URL, without going there
  login,               // (() => void) | null
  logout,              // (() => void | Promise<void>) | null
  getCart,             // () => Promise<Cart>             — ABSENT under Preview
  replaceCart,         // (body) => Promise<Cart>          — ABSENT under Preview
  prepareCheckout,     // (body) => Promise<Prepared>      — ABSENT under Preview
  checkout,            // (body) => Promise<Result>        — ABSENT under Preview
  submitContactForm,   // (body) => Promise<{ status: "Accepted" }> — ABSENT under Preview
  requestAccountChange, // (body) => Promise<{ status, submittedOn }> — customer link and account ONLY
};
```

Four properties are worth stating rather than discovering:

- **It is frozen**, so you cannot patch or wrap any of them.
- **`version` is `2`.** Version 1 was the six above the line; 2 added the four cart and checkout
  methods and nothing else. Branch on the number rather than feature-detecting a method, because a
  version-2 runtime under `Preview` genuinely has none of the four.
- **`themeKey` is absent under `illumify dev`**, because nothing has been uploaded when previewing
  and a made-up 64-character key would name nothing while reading as an answer. Do not depend on it.
  When it *is* present it is the key of the **revision** being served, which the server minted — not
  the key `illumify build` printed, and not stable across uploads of the same theme.
- **The four cart methods are absent — not `null` — under `accessMode: "Preview"`.** A hosted preview
  cannot write a cart or place an order, by construction. Branch on `accessMode` and render a
  read-only cart; do not call and catch.
- **Two later methods did not change `version`, so feature-detect them.** `submitContactForm` is
  absent under `"Preview"`; `requestAccountChange` exists only under `"CustomerLink"` and
  `"SignedInAccount"`. Both are absent under `illumify dev` and on an environment older than the
  change, and `version` stays `2`. Test `typeof window.IllumifyStorefront?.submitContactForm === "function"`
  (and the same for `requestAccountChange`). Your project's `src/storefront.d.ts` may not declare them
  yet: see "Types for the two later methods", below.

**There is a second, underscored global on the page — `window.__ILLUMIFY_STOREFRONT__` — and a theme
MUST NOT read it.** It is how the document renderer hands its configuration to its own bootstrap and
how it detects its own prior injection: internal, unversioned, and free to change without notice.
`IllumifyStorefront` is built from it and is the contract. It is deliberately not declared in
`src/storefront.d.ts`, because a typed global is indistinguishable from a supported one.

### The same theme is served under four different bases

**Build every data call from the injected `apiBaseUrl`. A hand-built path silently serves one
audience the wrong data.**

Which authority a document was served under decides what `apiBaseUrl` and `documentBaseUrl` contain,
and your page cannot tell which it got except by reading `accessMode`:

| `accessMode` | The document is at | Its API is at |
| --- | --- | --- |
| `Anonymous` | `/storefront/{slug}` | `/storefront/{slug}/api` |
| `CustomerLink` | `/storefront/{slug}/c/{token}` | `/storefront/{slug}/c/{token}/api` |
| `SignedInAccount` | `/storefront/{slug}/_account` | `/storefront/{slug}/_account/api` |
| `Preview` | `/storefront/{slug}/preview/{capability}` | `/storefront/{slug}/preview/{capability}/api` |

(Those paths sit under a per-environment service prefix; the whole absolute URL arrives in the
injected config, which is why you never assemble one.)

**A customer link's token in the URL is the whole of its authority.** There is no identity cookie and
no shopper session anywhere in this contract — the token is resolved on every document and every
catalog request. (The one cookie the platform does set is the **anonymous cart's** lookup token,
described with the cart below. It is scoped to this storefront, `HttpOnly`, and finds a cart; it
carries no identity and never changes which shopper the server resolves.) So a URL you recomposed from a slug drops the token, and the server silently answers a
public shopper's catalogue where it meant an identified one. Same prices-look-fine, wrong-audience
failure for `_account` and `preview`.

All four endpoints exist under all four authorities with identical shapes, so a theme is written once
and never branches on `accessMode` for data.

### `<base href>` is the ASSET base, not the document base

This is the one consequence that catches people who have shipped to a static host before, and it is
the opposite of what they expect.

`<base href>` points at the theme's asset root. So `assets/app.js` written inside `pages/about.html`
resolves to `{assetBase}/assets/app.js` — **not** `{assetBase}/pages/assets/app.js`. A bundler
emitting *document*-relative URLs for a nested entry writes `../assets/app.js`, which resolves above
the theme root and 404s. Keep `base: "./"` in the bundler config at the output root; `illumify build`
resolves every link this way and explains any that climb out.

Two things follow:

- **Derive a router base from `IllumifyStorefront.config.documentBaseUrl`, not from
  `document.baseURI`.** Here those are two different URLs, and `document.baseURI` is the asset root.
- **A relative `href` is not a route link.** It resolves against the asset root, not against your
  page tree. For a link to one of your own routes use `data-illumify-storefront-route` in static
  markup, or `IllumifyStorefront.routeUrl(route)` for anything you render — both below. The same trap
  catches `history.pushState` with a relative URL.

There is also a supported literal, `__ILLUMIFY_STOREFRONT_ASSET_BASE_URL__`, which the server
replaces with the asset base **in HTML documents only**. Do not hand it to a bundler as its `base`: it
would also be written into JS chunk preloads and CSS `url()`, where nothing replaces it, and the
result is a broken theme that looks correct in the one file anybody inspects.

## The three DOM hooks: add markup, write no JavaScript

```html
<a      data-illumify-storefront-route="/products">Products</a>
<button data-illumify-storefront-login>Sign in</button>
<button data-illumify-storefront-logout hidden>Sign out</button>
```

- **`data-illumify-storefront-route`** is rewritten to a real `href` at `DOMContentLoaded`, so
  ordinary click, copy-link and open-in-new-tab all keep whichever authority the shopper arrived
  with. **For markup that is in the document at first paint.** Anything rendered later needs the
  section below — this is the one hook that is not render-safe.
- **`data-illumify-storefront-login` / `-logout`** are wired by Illumify. No click handler, no
  redirect, no token, no endpoint. The platform owns the identity round trip and the return to the
  URL the shopper was on.

**The login and logout clicks are handled by delegation on the document**, not by a listener bound to
your elements, so a button rendered later by React, Vue or a template swap still works and there is
nothing to re-run after a render. **That delegation is registered for those two attributes only**, and
the difference between them and the route attribute has its own section below.

`login` and `logout` are **`null`, not absent**, when the platform has no URL for them:

- `login` is `null` on a preview document, on an already-signed-in (`_account`) document, and on a
  site that has sign-in disabled;
- `logout` is `null` unless the document is a customer-link or an account one;
- **both are `null` under `illumify dev`**, because the auth bridge is a deployed route.

So guard before calling (`IllumifyStorefront.login?.()`), and expect the attribute's click to be
handled and do nothing in those cases. **That is not a reason to build a sign-in of your own.**

The two calls are not symmetrical, which matters if you call them rather than using the attributes:
`login` navigates and returns nothing, while `logout` on a customer-link document is `async` — it
POSTs, throws a plain `Error` on a non-2xx, then navigates. The delegated click handler discards that
promise, so a failed logout from a button is an unhandled rejection and nothing on screen.

### Which of the two buttons shows is your page's only decision

`accessMode` tells you how the shopper arrived; `IllumifyStorefront.config.shopperContext` tells you
whether an identity resolved. Either will do for the toggle. What you must not do is build a page that
only works under one site policy — the policy is the seller's and they can change it without touching
your project. `getSession()` returns the site's `accessPolicy` if you want to hide a sign-in button
the site does not offer; `illumify skills get data` has it.

### `shopperContext: "Identified"` does not mean discounted

**Signing in is not a discount.** `"Identified"` means the server resolved an identity, not that it
matched a seller customer: an identified shopper whose facility licence matched nothing gets public
prices, and this page is never told which happened. **Never write copy promising a discount for
signing in** — it will be wrong for every shopper whose licence matched nothing, and that is a normal
outcome rather than a failure. The separate field that answers the pricing question is
`pricingContext` on a `getSession()` or catalog response; `illumify skills get data` owns it.

## Route anchors are rewritten once, and that is not what the login button does

**This is the most expensive thing in this file, because it produces a page that looks finished.** An
acceptance build shipped eight product cards whose every link was dead, and a screenshot would not have
caught it.

The two hooks sit side by side in the same markup and read as if they work the same way. They do not:

| | How it is wired | Survives a re-render? |
| --- | --- | --- |
| `data-illumify-storefront-login` / `-logout` | A **delegated click listener** on the document. Nothing is written into your element | **Yes.** The element can appear at any time |
| `data-illumify-storefront-route` | A **one-time sweep** that writes an `href` **into** each element | **No.** Only elements present when the sweep ran have one |

The sweep runs **once**: at `DOMContentLoaded` if the document is still loading, otherwise immediately.
There is no `MutationObserver`, no second pass, and no way to ask for one. So an anchor a framework
draws when its fetch resolves — a grid, a filtered list, a modal, a paginated page two — carries the
attribute and **no `href`**. It is not a link. Clicking it does nothing, and:

- **no console error**, no warning, and nothing in the network tab;
- the element still looks like a link if your CSS styles it as one;
- the attribute is right there in the DOM inspector, so it reads as wired.

**The sweep fails the same silent way on a bad value.** If the attribute names a route it cannot
resolve — one that escapes this storefront — the sweep *removes* the element's `href` rather than
reporting anything. So a dead anchor means either "rendered too late" or "that route is not mine", and
the page looks identical in both cases. `routeUrl` throws for the second, which is how you tell.

### What to do, by which situation

**In markup that is in the document at first paint — keep using the attribute.** It is the right shape
there, it needs no JavaScript, and nothing below improves on it.

```html
<a data-illumify-storefront-route="/products">Products</a>
```

**For anything you render yourself — build the `href` from `routeUrl` and keep the anchor an anchor.**

```jsx
const url = window.IllumifyStorefront.routeUrl(`/product?sku=${item.skuId}`);

<a
  href={url.toString()}
  onClick={e => { e.preventDefault(); history.pushState(null, "", url); rerender(); }}
>
  {item.name}
</a>
```

**The `href` alone is a complete answer.** Drop the `onClick` and a click is an ordinary navigation:
the server serves whichever `pages` entry that route declares, and your app boots there. Add the
`onClick` only if you have a client-side router to hand the transition to.

The `href` is not optional decoration, though, and an `onClick` is no substitute for it: it is what
gives you middle-click and ⌘-click to a new tab, "copy link address", the status-bar preview on hover,
and an anchor a screen reader announces as a link. A `<div onClick>` has none of them.

**`routeUrl` returns a `URL`, not a string** — hence `.toString()`. JSX will accept the object and
stringify it, so a theme that forgets is not visibly broken; write the `.toString()` anyway, because
the next reader of that line will otherwise expect a string from the type.

It is the same function the sweep uses and the same one `navigate` uses, so the `href` you get is the
one the attribute would have produced: the shopper's authority preserved, a route outside this
storefront thrown on rather than linked to. **Do not check whether `routeUrl` exists before calling
it, and do not write a fallback** — a theme runs on the deployed runtime, and `illumify dev` injects
that same runtime's bootstrap.

If you do write the `onClick`, two things about the transition are worth knowing:

- **`IllumifyStorefront.navigate(route)` is a full document load** — `location.assign` under the hood.
  It is the programmatic equivalent of following the link, so reach for it from a button, after a form
  submit, or anywhere you have no anchor. It is not the no-reload path, and using it inside `onClick`
  makes the `preventDefault` pointless.
- **Pass a `URL` to `pushState`, not a bare path.** A relative URL there resolves against
  `document.baseURI`, which on this platform is the *asset* root — so `pushState(null, "", "product")`
  quietly moves the address bar into your asset tree. `routeUrl(route)` is absolute and correct:
  `history.pushState(null, "", routeUrl(route))`.

**Do not reach for a `MutationObserver` to re-run the rewrite.** It was considered and rejected: the
attribute is the right shape for static markup, and watching the whole document on every DOM change to
support a usage it was never meant for costs every render. `routeUrl` is the sanctioned answer.

## The cart and the checkout, and the adapter is the only way in

A cart and a real checkout exist. A shopper fills a cart, presses buy, and genuine Sales Orders land in
the seller's ERP for approval — so **the theme owns the entire cart experience**: the lines, the
quantity controls, the facility columns or selector, the guest form, the confirmation, the retry states
and the accessibility. Illumify injects no cart DOM, no shared component and no required layout. There
is nothing to match and nothing to extend.

Three routes sit under the same `apiBaseUrl` as the catalog reads:

```text
{apiBaseUrl}/cart              GET, PUT
{apiBaseUrl}/checkout/prepare  POST
{apiBaseUrl}/checkout          POST
```

**Do not call them with your own `fetch`.** A write is accepted only when it carries an
`X-Illumify-Storefront-Request` header at the value the server compares *and* an `Origin` matching the
storefront's own configured origin. The browser supplies the second; the first is the adapter's, and a
`fetch` you write does not send it — so what you get is `403 InvalidStorefrontWrite`, which reads as
"this storefront does not allow carts" and is really "you went round the adapter".

Nor is copying the header the fix. Its name and its value are the platform's, unversioned, and free to
move; a theme that hard-codes them works until the day it does not, and then fails as a `403` on a
checkout in front of a real buyer. The adapter exists so that value is never yours to track.

So the four methods on `window.IllumifyStorefront` are the whole surface, and they preserve whichever
authority the document was served under — anonymous, customer link, or signed-in account. There is no
authority to pass and none to get wrong. `src/storefront.d.ts` in your project carries every field of
every request and response; read it, it is the contract.

### The cart is replaced, never edited

`PUT` is a **full replace**. There is no add, no increment, no remove and no patch: you send the cart
you want to exist.

- **Read, apply, write.** Removing a line means sending the array without it. An empty
  `selectionList` empties the cart.
- **A `GET` creates nothing.** A shopper who has added nothing has no cart, and reading does not make
  one.
- **`cartVersion` guards the write.** It is an opaque rowversion, `null` on the first `PUT`, and a
  mismatch is `409 CartVersionConflict` — with the current cart attached, so the repair is to re-apply
  the shopper's intent to *that* and write again, never to retry the same body.
- **A line is `{ offerId, quantity, observedOfferRevision }`**, plus `customerFacilityKey` on a
  known-customer line or `guestAllocationKey` on an anonymous line. That is all a theme may send. No SKU, no batch, no UOM, no conversion, no money —
  the server re-derives every one of them from `offerId` and re-prices at cart time, again at prepare,
  and a third time inside the checkout transaction. A price your page sends is not rejected; it is not
  read.
- **The server allows at most 5,000 lines**, with quantities greater than zero and at most four
  decimal places. This counts lines, including different destinations for the same offer. **Don't
  copy the limit into theme validation**: a client cap can silently keep refusing a line after the
  server limit changes. Let the server decide. `400 TooManyOffers` returns
  `response.code === "TooManyOffers"` and a shopper `response.message`, with no cart; show that message
  (or your own copy, such as "Remove a line before adding another."). Retrying the same selection cannot
  fix it.

**The anonymous cart is found by a cookie, and that is the one cookie in this contract.** Storefront-
scoped, `HttpOnly`, and only the hash of its token is stored. It belongs to the browser profile rather
than the tab, so **two tabs deliberately share one anonymous cart** — which is why `409
CartVersionConflict` is a normal thing to handle and not an edge case. A different profile, a private
window, a cleared cookie, a different site or a different authority is a different cart.

### `409 PricingChanged` is an instruction, not a failure

Send the `offerRevision` your page actually displayed as `observedOfferRevision`. If it has moved, the
write is refused with `409 PricingChanged`, **nothing is mutated**, and the refreshed cart comes back
on the error.

This is the same shape of instruction as `409 CatalogRevisionChanged` on the catalog, and a theme that
treats either as an error is broken in the same way: show the shopper the new number and let them
decide. Do not retry with the stale revision, and never send a remembered or hand-made revision — a
stale one that happens to match is the one case the server cannot catch.

### Show the shopper the refusal message, when it happens

When a cart or checkout call is refused, the rejected error's `response` carries two fields with two
jobs:

- **`response.code` is for your code.** Branch on it to decide what the page does: adopt the attached
  cart, highlight the line, keep the form filled in. The table below says what each code needs.
- **`response.message` is for the shopper.** A short plain message written for a buyer, such as "Some
  items are no longer available. Remove them to continue." It never holds internal detail; the server
  logs the reason (which item, which account) for the seller's support team.

So, every time a call rejects:

1. **Show `error.response.message` to the shopper, at the moment it happens and next to what failed**
   (the cart line, the quantity, the checkout button or the guest form), not only in a console or a
   toast that disappears before it can be read.
2. **Render it as plain text**: a text node or `textContent`, never `innerHTML`.
3. **Never show the code, and never show `error.message`.** On this adapter `error.message` is the code
   (`"CartVersionConflict"`), kept for themes that already compare it. A buyer must not see either.
4. **Fall back to your own sentence when `message` is missing or empty**: a `404`, a network failure
   with no `response`, a server older than this field, or a code you do not handle. The fallback must
   still tell the shopper what to do next.
5. **Your own copy may replace the message for a code you handle specially**, as long as it states the
   same next step.

A cart error must lead to a corrective action, not a generic "couldn't update, try again". Adopt attached
cart state before considering another read.

| cart code | what your page does |
| --- | --- |
| `TooManyOffers` | Remove a line before adding another; don't retry the same selection. |
| `CartVersionConflict` | Adopt the attached cart, re-apply the shopper's intent under a bounded conflict recovery. |
| `PricingChanged` | Show the attached repriced cart and ask the shopper to review the new prices. |
| `InsufficientInventory` | Reduce quantities across destinations to fit available stock. |
| `OfferUnavailable`, `InvalidOffer` | Remove the unavailable line or choose a currently listed offer. |
| `FacilitySelectionRequired`, `InvalidCustomerFacility` | Choose a current destination. |
| `InvalidGuestAllocation` | Correct the delivery allocation for the affected line. |
| `InvalidQuantity` | Enter a positive quantity with at most four decimal places; a package is exactly one. |
| `InvalidOfferRevision` | Reload the affected product, review it, and add it using the revision actually displayed. |
| `DuplicateOffer` | Combine or remove duplicate lines for the same offer and destination. |
| `InvalidCart` | Review and rebuild the selection; an unchanged request remains invalid. |
| `CartCheckedOut` | Show the placed order; a deliberate new purchase starts a fresh cart. |
| `InvalidStorefrontWrite` | Report a shop problem; repeated shopper clicks cannot repair the adapter. |
| `PricingUnavailable` | Explain that prices could not be checked; let the shopper try again shortly, and contact the seller if it keeps happening. |

Checkout refusals follow the same rule. Some need the seller rather than another attempt: for
`AmbiguousGuest` (the buyer's licence matches more than one of the seller's customers) and
`SalesOrderValidationFailed`, show the message and point the shopper to the seller; do not offer to
retry. `IdempotencyConflict` means this cart was already submitted: show the message and do not place it
again. For `InvalidGuest` and `NoteTooLong`, keep what the shopper typed and show the message beside the
form.

Keep "Try again" for network failures and 5xx responses without their own handling rule. Unknown
4xx codes need a non-retry fallback asking the shopper to review the selection or contact the seller.
**Checkout is different:** a `503` carrying `orderList` means orders were placed. Show confirmation;
any checkout retry sends the identical saved body with the same `idempotencyKey`, including after an
unknown network outcome. Rebuilding the body or key can duplicate an order or cause a conflict.

### Checkout is two calls, and one checkout is several orders

`prepareCheckout` writes nothing and places no order. It returns a protected token good for **15
minutes** and the destinations this cart is allowed to ship to; `checkout` resubmits everything and
refuses if any of it has moved.

**`checkout` returns `orderList`, never a single order.** The cart is grouped by (seller source,
destination facility), because that is what has to be picked and driven somewhere — so a page that
reads `orderList[0]` shows one shipment of several. The fan-out is all-or-nothing: if one group fails,
the whole transaction rolls back.

`idempotencyKey` is yours to generate, and it is what makes a retry safe. Generate it **once per
checkout the shopper started**, not per network request: the same key with the same body returns the
same orders, and a fresh key on a retry places a second order. Save the complete body with the key; every retry
resends both unchanged.

**`checkout` also takes an optional `note`** (at most 1000 characters after trim) that goes on every
order of the checkout, and `salesRepKey` from the session's `salesRepOptionList` (`illumify skills get
data`). The server does not store the note on the cart, so keep it in the browser — `sessionStorage`
under one key per site slug — until checkout, send it trimmed, omit it when empty, and clear it after a
placed order, including a `503` that carries `orderList`. Over 1000 is `400 NoteTooLong` with no order:
keep the text and ask for a shorter one. Build the body once per attempt: the same `idempotencyKey` with
a changed `note` or `salesRepKey` is `409 IdempotencyConflict`, so an edit after a refusal is a new
attempt with a new key.

**A `503` can mean the orders were placed.** When the orders commit but the post-commit approval
workflow does not activate, the response is `503` with `finalizationStatus: "Pending"` — and because
the status is not 2xx, the call *rejects*. The orders are real. Catch it, look for `orderList` on the
error's `response`, and if it is there show the confirmation and retry by the same `idempotencyKey`;
do not send the shopper back to the cart to buy again.

After a successful checkout, `getCart()` returns that cart's **frozen snapshot** — not re-priced and not
an error — so a shopper who refreshes their confirmation page still sees what they ordered. Writing to a
checked-out cart is `409 CartCheckedOut`, so a shopper who wants to buy again starts a fresh cart with a
`null` `cartVersion`. Reading a cart that never existed or has expired is an empty cart, not an error.

### A group link: `multiStore`, and the mode is `buyingScope`

A private link for a selling group of several stores opens **only when the site's default design has
`multiStore: true`** in its config; otherwise it does not open. The same design also serves public and
one-store links, so a theme must key group mode on **`session.buyingScope` being present**, never on the
number of stores (a group with one store left still gets group screens), and keep today's screens and
requests when it is absent. Cart actions are hidden in Preview, as for any theme (a seller's Preview of a
group shows the catalogue only). One group checkout returns one order per store location, as above. The
data shapes (`buyingScope`, `customerOfferGroupList`, `customerOffers`, packages `customerKey`) are in
`illumify skills get data`; try them with `illumify dev --fixtures selling-group`.

### Two kinds of buyer, and the difference decides what you build

- **A known customer** — arriving by customer link or signed-in account — sees their negotiated
  pricing and can send **one order to several of their own facilities**. Each cart line carries the
  destination chosen for that line, so a multi-facility cart is one cart with differently allocated
  lines, not several carts. `(offerId, customerFacilityKey)` is line identity; their lines must **not**
  carry a `guestAllocationKey`. All destinations of one offer share its stock.
- **A guest** — a licensed business nobody has set up yet — enters their contact details, licence
  number and address at checkout, and **the customer record is created on the spot**. Guests are
  always priced at public list pricing, even when their licence turns out to match an existing
  customer, so never render a guest checkout as a way to reach a discount. Their lines **must** carry
  a `guestAllocationKey`: it is your own label, one per destination, and `(offerId,
  guestAllocationKey)` is the line identity, so the same offer allocated to two destinations is two
  lines. With one guest destination the allocation map may be omitted; with more than one, every line
  must be allocated and every destination used, because the server will not infer one.

### The guest destination's State is an id you were given, not a string you compose

A guest destination is one entry in `guestFacilityList`, and every field on it is text you collected
— company name, contact, licence number, address — **except one**. `stateId` is a **number**, and it
is the id of a row in the ERP's own state table. There is no spelling of `"CA"` or `"California"`
that the server will accept.

The list comes back on the session you already read:

```ts
const { stateList } = await getSession();
// stateList: Array<{ id: number; name: string; shortName: string }>
```

`id` is what you submit, `name` is what a shopper reads, `shortName` is the two-letter postal
abbreviation. The list is **US states only, ordered by name**, so render it in the order it arrives
and it is already alphabetical.

**Do not go looking for a state endpoint.** `CompanyAccess/GetStateList` exists in the ERP, and it
is not the CSP that stops you calling it — the ERP is the same origin as your document, so
`connect-src 'self'` permits the request. What stops you is authority: it is an authenticated
management operation, outside the route families the storefront's anonymous allowance covers, and a
shopper carries no credential for it. The retired preauth Storefront endpoint is gone. The session is
the only source, and it is a call your page already makes.

**Never hardcode an id.** The numbers are database rows, not a standard, and they are not guaranteed
to match between environments. A theme that reads `stateList` and posts the selected entry's `id`
back is correct everywhere; one that ships `stateId: 12` because that is what a dropdown showed
during development is wrong in every environment but the one it was built against, and nothing will
say so — the order is simply filed against the wrong state.

**Submit the same id in both phases.** `prepareCheckout` and `checkout` each carry the full
`guestFacilityList`, so the chosen `stateId` goes in both. `checkout` resubmits everything and
refuses if any of it has moved, so changing the State between the two calls invalidates the prepared
token rather than quietly updating the destination: collect the address once, then send the same
values twice.

**An empty `stateList` is the contract, not a gap.** A signed-in or customer-link shopper gets `[]`,
because they check out against facilities the seller already allowed them and cannot submit a guest
destination at all. Read its length the way you read `facilityList`'s: empty means *do not render
this field*, not *the data failed to load*. Anonymous preview sessions do return the list, so a
hosted preview exercises the real form.

**One caveat, as of 2026-08-31.** The field arrives with `Main` `77a2ae0312`, which is now on the
QA branch — but a branch carrying it and an environment running it are two things, so until the
deployment you are pointed at has picked it up, **treat an absent `stateList` exactly as you treat an
empty one**. That is the same check you already need for signed-in shoppers, so it costs nothing.

**`@illumify/sdk` has not published the type yet**, so `session.stateList` does not type-check
against the SDK's `CatalogSession`. Read it through a narrowed local type until the SDK catches up,
rather than widening it with a cast you will forget to remove. `illumify dev --fixtures` serves the
list now, on the anonymous branch only.

### Facilities are chosen per cart line, never on the catalogue

Read one catalogue with no facility parameter. Prices, revisions, availability and `offerId` are the
same for every facility a known customer owns, and offers carry no `customerFacilityKey`. Changing a
selector is local UI state; do not refetch items, detail or filters.

Every known-customer selection carries one exact opaque key from `getSession().facilityList`. The line
identity is `(offerId, customerFacilityKey)`, so one offer can appear once per destination. Key local
drafts by that pair, send the complete set on every replacement, and sum all those lines against the
offer's one shared `availableQuantity`. An absent key is `FacilitySelectionRequired`; a key no longer in
the session is `InvalidCustomerFacility`.

## Asking the seller to change account details

A known customer can see their own business name, addresses, licences and buyer contacts on the
session (`illumify skills get data`, "The buyer's own account data") and can **ask** the seller to
correct some of them. One call:

```ts
const sf = window.IllumifyStorefront;
if (typeof sf?.requestAccountChange === "function") {
  await sf.requestAccountChange(body); // { status: "Pending", submittedOn }
}
```

**Nothing changes when the call succeeds.** The seller's sales rep gets a task, and only their
approval changes the customer record. Say so on the page ("Sent to your sales rep for review"), keep
showing the current values, and do not write the requested values into your own state. There is no
read for a pending request and no notice when it is decided: after an approval the next `getSession()`
simply returns the new values. Nothing stops a second request for the same field, so disable the form
after a `200`.

Show the form only when the method exists (above) and the session carries the value to edit. A
signed-in shopper who matched no customer has no account data, and the call answers `404`.

### What can change, and what cannot

| Member of `changes` | Changes | Rule |
| --- | --- | --- |
| `businessName` | The customer's name | 1 to 256 characters |
| `address` | The headquarters address of **one** facility | Send all five parts, also the unchanged ones: the address is compared and written whole. `line1`, `city`, `state` and `postal` are required; a blank `line2` clears it. Each part up to 256 characters. `state` is the US state code, as `address.state` shows it. Needs `customerFacilityKey` |
| `buyerContact.firstName` + `lastName` | The buyer contact's name | Always send both, each up to 256 characters; one alone is refused |
| `buyerContact.email` | That contact's email | A valid address, up to 256 characters |
| `buyerContact.phone` | That contact's phone | Up to 256 characters |

**Not changeable:** the licence number, the facility name, and who the buyer contact is. A request
cannot add or replace a contact, and cannot clear an email or a phone (a blank one means "not asked").
When the facility's `address` is `null`, the `buyerContact` is `null`, or the contact's `email` is
`null`, there is nothing on file to change: the server answers `400` with "Ask your sales rep", so do
not offer that field. A `null` phone, `line2`, first name or last name on an existing contact can be
filled in.

**A name change is a correction of the same person.** Next to the name fields, show exactly:
"Is a different person your buyer now? Ask your sales rep to add them."

**`buyerContact.name` is display only.** Show it, never let the shopper edit it, never split it into
first and last. In a request, send it unchanged or leave it out; the server ignores it.

### The request

```ts
{
  clientRequestId: string,        // a new UUID per change the shopper submits
  customerKey?: string,           // group link ONLY: the store, from session.buyingScope.customerList
  customerFacilityKey?: string,   // from session.facilityList; picks the facility
  changes: { businessName?, address?, buyerContact? },
}
```

- **Send only the members the shopper edited.** The server ignores a value equal to the current one,
  and a request where nothing differs is `400`.
- **`customerFacilityKey` picks the target.** With it, `address` and `buyerContact` are that
  facility's. Without it, `buyerContact` is the session's `buyerContact` and an `address` is refused.
  `businessName` is always the customer's. One request has one target: send a second request for a
  second facility.
- **On a group link `customerKey` is required**; on every other link sending it is `400`.

```ts
// One customer (not a group link), first facility, the shopper edited the phone only.
const facility = session.facilityList[0];
if (!facility?.buyerContact) return;            // nothing on file: do not show the form
const body = {
  clientRequestId: newUuid(),                   // crypto.randomUUID() or a fallback; keep it with the body
  customerFacilityKey: facility.customerFacilityKey,
  changes: { buyerContact: { phone: "555-0100" } },
};
const sf = window.IllumifyStorefront;
if (typeof sf?.requestAccountChange !== "function") return; // see "feature-detect" above
try {
  await sf.requestAccountChange(body);
  showSent();                                   // "Sent to your sales rep for review"
} catch (caught) {
  const error = caught as IllumifyStorefrontRequestError; // a network failure has no status
  if (error.status === 400) showMessage(error.response?.message ?? "Check the form.");
  else if (error.status === 404) hideForm();
  else if (error.status === 429) showMessage("You sent several requests. Try again later.");
  else if (error.status === 409) showMessage("Reload the page and try again.");
  else if (!error.status || error.status >= 500) offerRetry(body); // the SAME body and id
}
```

### Sending twice, and the refusals

`clientRequestId` makes a retry safe. The same id with the same target and the same changes answers
`200` with the first answer, creates nothing and costs nothing. So after a network failure or an
unknown outcome, resend the **identical saved body**. A new change gets a new id.

The error is the adapter's usual one: `error.status`, and `error.response` as `{ code, message }`.

| Status and code | Meaning | What the theme does |
| --- | --- | --- |
| `400 InvalidChangeRequest` | A value is bad, nothing differs, the target is wrong, or the contact cannot be changed here: it is shared with another company, it has its own login, or the new name is already another contact's ("This contact cannot be changed here. Ask your sales rep.") | Show `error.response.message` as it is. Do not retry the same body |
| `404 NotFound` | No customer for this shopper, or the link is gone | Hide the form |
| `409 ChangeRequestConflict` | This `clientRequestId` was already used for a different change | A theme bug: make a new id for a new change. Do not retry |
| `429 TooManyChangeRequests` | Too many requests for this customer | Ask the shopper to try again later (minutes, not seconds). The adapter does not expose `Retry-After`. A replay is not counted |
| `503 ChangeRequestBusy` | The same request is still being processed | Resend the identical body after a few seconds |
| `403 InvalidStorefrontWrite` | The call went round the adapter | Never `fetch` this route yourself |

### What the seller sees

The customer's sales rep gets the task "Review storefront customer change"; with no rep it is
unassigned. It shows the current and the requested value of each asked field. **Approve** writes only
those fields to the customer record. **Reject** needs a reason. If one of the asked fields changed on
the customer record after the request, the seller cannot approve it: they correct the record
themselves and reject the request.
The theme is told none of this.

## A contact form

Any shopper can write to the seller from the theme, also an anonymous one. One call sends one email
to the seller:

```ts
const sf = window.IllumifyStorefront;
if (typeof sf?.submitContactForm === "function") {
  await sf.submitContactForm(body); // { status: "Accepted" }
}
```

By default the email goes to the seller's company email on file in Illumify (the profit center's,
else the root company's). The address is never shown to the shopper. When the seller has no address, every message is
refused with `409 ContactNotConfigured`: show the message and the seller's other contact details.

Show the form only when the method exists (above). Under `"Preview"` it is absent: show the form with
the button disabled. Under `illumify dev` both later methods are absent, so development never emails a
seller: test the form on an uploaded theme.

### The request

```ts
{
  clientRequestId: string,             // a UUID, one per message, see below
  email: string,                       // the shopper's address, up to 254 characters
  message: string,                     // up to 20,000 characters, see the limits below
  messageFormat?: "PlainText" | "Html", // default "PlainText"
  website?: string,                    // the trap field, below: send its value, normally ""
}
```

- **Do not send the customer's name, location or contact.** The server adds what it knows about a
  customer-link or signed-in shopper to the email. A theme cannot change it.
- **`clientRequestId`: make one when the shopper starts a message.** Keep it for retries of the same
  text. Make a new one when the text or the email changes, and after a success. It must be a UUID
  (both this call and `requestAccountChange` refuse anything else). `crypto.randomUUID()` is missing in
  older browsers, so use a fallback that also makes a UUID.
- **Disable the button while sending.** After `200` show "We sent your message. The seller will answer
  at {email}.", with the address the shopper typed, so a typing mistake is seen.

### Plain text or formatted text

Default: a `<textarea>` and `messageFormat: "PlainText"`. The server encodes the text and keeps line
breaks. **Never send textarea text as `"Html"`**: everything between `<` and `>` would be lost.

`"Html"` is for a rich-text editor only (for example TipTap: send `editor.getHTML()`). The server
cleans it again and keeps only simple formatting: links, images and scripts are removed.

**Limits.** The request body is at most 32 KB, the message at most 20,000 characters, and a `"Html"`
message at most 300 `<` characters. The finished email is at most 24,000 characters, and encoding (for
plain text) or cleaning (for formatted text) makes it longer than the message. So a long message, a
message with many `&` or `<`, or non-Latin text can get `413` before 20,000 characters. Put the class `ph-no-capture` on the editor so session recording does not capture it.

### The trap field

Add one text input named `website`, moved off screen with CSS (not `display: none`), with
`tabindex="-1"`, `autocomplete="off"` and `aria-hidden="true"`, and a neutral label. Send its value. A
person never fills it. When it is filled, the server answers `200` and sends nothing.

### Sending twice, and the refusals

Resend the **identical body** from the same page. Within an hour, the same `clientRequestId` with the
same email, format and text usually answers with the first answer and sends no second email; on a rare
retry a second email can still go out. The same id with a different text is
`409 ContactRequestConflict`.

Show `error.response.message`; every code below has a message written for the shopper.

| Status and code | Meaning | What the theme does |
| --- | --- | --- |
| `400 InvalidContactForm` | A field is missing or wrong, or the message is blank | Show the message. Do not resend the same body |
| `400 InvalidContactEmail` | The email is not one valid address | Show the message next to the email field |
| `403 InvalidStorefrontWrite` | The write check failed: the call went round the adapter, or came from another origin | Never `fetch` this route yourself |
| `404 StorefrontNotFound` | The store or the link is gone | Show the message |
| `409 ContactRequestConflict` | This id was used for a different message | A theme bug: make a new id for a new text |
| `409 ContactNotConfigured` | The seller has no address for the form | Show the message and other ways to reach the seller |
| `413 ContactTooLarge` | The message is too long, or has too many tags | Ask the shopper to shorten it |
| `429 TooManyContactRequests` | Too many messages: from this customer, on this store, or across all stores | Ask the shopper to wait (minutes). The same id may be sent again later |
| `503 ContactSendFailed` | The email could not be confirmed as sent | Offer a retry with the same body and id |

### Types for the two later methods

A project made before these methods has a `src/storefront.d.ts` without them, so a `typeof` check or a
call does not compile. Add a file `src/storefront-later-methods.d.ts`; it merges into the declared
global:

```ts
interface IllumifyStorefront {
  /** Absent under "Preview" and `illumify dev`. */
  submitContactForm?(body: {
    clientRequestId: string;
    email: string;
    message: string;
    messageFormat?: "PlainText" | "Html";
    website?: string;
  }): Promise<{ status: "Accepted" }>;
  /** Only under "CustomerLink" and "SignedInAccount"; absent under `illumify dev`. */
  requestAccountChange?(body: {
    clientRequestId: string;
    customerKey?: string;
    customerFacilityKey?: string;
    changes: {
      businessName?: string;
      address?: { line1: string; line2?: string | null; city: string; state: string; postal: string };
      buyerContact?: {
        name?: string | null;
        firstName?: string | null;
        lastName?: string | null;
        email?: string | null;
        phone?: string | null;
      };
    };
  }): Promise<{ status: "Pending"; submittedOn: string }>;
}
```

## Selling packages: the product page, then the cart line

A seller can sell **one exact, whole package** of a batch instead of an amount of it. `illumify skills get
data` has the contract — `getPackages` and its answers; this is how the screens fit it. It is advice, and the layout is yours.

- **A product with no offers.** When `offers` is `[]` the grid keeps the product, with neutral wording
  (no price, no "out of stock") and no `/packages` call. On its page there is no batch to pick, so call
  `getPackages({ skuId })` without a `batchId` and show the packages, buyable as usual. If that list is
  empty too, show the product as not available. A package can also belong to a batch with no offer on
  the page, so do not require a matching batch row.
- **The product page, not the grid.** Packages belong to a batch, so the section appears once the buyer
  has picked one, and `getPackages` is called there with that `skuId` and `batchId`. A grid calling it per
  card is a request per card. A new batch is a new request, with no cursor.
  Put the packages under the card whose `packagesPricedHere` is `true` (not `isDefault`). For packages
  of batches with no card, call `getPackages({ skuId, batchesWithoutOffers: true })` once for the product,
  never with a `batchId`, and keep its cursor apart from the per-batch ones.
- **A package row** shows `label`, the size (`packageQuantity packageUom`), the test result when `testResult` is
  not `null`, and `packagePrice` — the whole package, not the unit price. When `testResult.source` is `"sourcePackage"`,
  say "from source package": the test is the parent's, not the package's own. Show `expiresOn` and
  potency the way the batch rows do. `pricingQuantity` can carry many decimals, so round it (two or three
  places is plenty) and always say the unit beside it.
- **A package that is not `available`** has no price. Show why in words chosen by `orderabilityCode`,
  with a neutral default for codes you do not know, and no Add.
- **One Add per package.** No quantity input and no stepper: a package is `1`, and a second one is a
  different row. After it is added, turn that row's button into "In cart" rather than allowing another
  Add — the same package twice in the cart is `400 DuplicateOffer`.
- **Load more on demand.** Render the first page, and a "Load more" button while `nextCursor` is not `null`. A
  batch can have thousands of packages, so do not fetch the rest ahead of the buyer. On
  `409 CatalogRevisionChanged` reload once from the first page and replace the list, not append to it.
  There is no pager for packages, so the list and the cursor are your page's own state.
- **`items: []` means no package section and no package controls**: no empty state, no reserved space,
  and the buyer buys from the batch as they do today. The seller decides which packages are listed, so
  show what comes back and do not filter it or guess why one is missing.
- **The cart line** is `packageLabel` as its name and "1 package · 2,000.5 g" from `packageQuantity` and
  `packageUom` — not `quantity uom`, where `uom` is the batch price unit — with no stepper and no
  quantity field. `subtotal`, `discountAmount` and `extendedAmount` are the whole package; `grossPrice` is
  per unit, so do not multiply it. Item and batch lines have these three fields `null`, and so does a
  vanished package line: render a line with `packageQuantity !== null` as a package, and any other line
  by its own state.
- **When a package is gone** (`409 OfferUnavailable`, or a `GET /cart` line with `isOrderable: false` and
  `lineErrorCode: "OfferUnavailable"`, which comes back without its package fields) say "This package is no longer available", remove the line by
  replacing the cart without it, and offer to reload the package list, from the first page. The cart does
  not hold a package, so this can happen at checkout after a cart that looked fine: the first checkout
  wins. Do not word an added package as reserved.

## The Content Security Policy, measured

Every theme document is served with this policy, and it is stricter than most people assume:

```text
default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';
img-src 'self' data: blob:; font-src 'self' data:; media-src 'self' data: blob:;
connect-src 'self'; manifest-src 'self'; worker-src 'none'; frame-src 'none';
frame-ancestors 'none'; object-src 'none'; form-action 'self'; base-uri 'self'
```

Illumify's own analytics (PostHog) is being added to this policy: `script-src` and `connect-src` also
list `https://us.i.posthog.com https://us-assets.i.posthog.com`, and `worker-src` becomes `blob:` for its
session recorder. Those entries are for the platform's script, not for your theme: do not load anything
from them, and do not depend on a worker.

Read as instructions:

| You want to | Allowed? |
| --- | --- |
| `fetch` / `EventSource` / WebSocket to a third-party API | **No** — `connect-src 'self'` |
| Load a script or stylesheet from a CDN | **No** — `'self'` only. It does not load at all |
| Inline `<script>` and `<style>` in your own document | Yes |
| An external image, font or video by `https` URL | **No**. `data:` and `blob:` are allowed |
| Embed an `<iframe>` — a video, a map, a widget | **No** — `frame-src 'none'` |
| A web worker or service worker | **No** — `worker-src` admits only the platform's analytics recorder |
| `<object>` / `<embed>` | **No** — `object-src 'none'` |
| Submit a form to another origin | **No** — `form-action 'self'` |
| Write your own `<base>` tag | **No** — `base-uri 'self'`, and the server already injected one |

So: **ship every asset inside the theme, and plan for a page whose only data source is the catalog
API.** A dependency that phones home, loads a font from a CDN, or embeds a third-party widget cannot
work here — that is a design constraint to check before you plan a feature, not a bug to debug after.

Product images are the exception that is not an exception: they arrive from the catalog as complete
**same-origin** URLs, so `img-src 'self'` covers them. See `illumify skills get data`.

**`illumify dev` sends no CSP.** That is the widest dev/production divergence in the toolchain: a
third-party fetch or a CDN `<script>` works locally and fails deployed, with the browser console the
only place the reason appears. Do not conclude from a working preview that an external dependency is
allowed.

## Two different file-type rules, and they bite differently

**1. The archive extension allowlist — one bad file refuses the whole upload.**

Accepted: `html htm css js mjs json map svg png jpg jpeg webp gif ico woff woff2 ttf otf eot txt xml
pdf`.

Anything else fails the entire theme ZIP — one stray `.wasm`, `.avif`, `.webmanifest`, `LICENSE`,
`_headers` or `.mp4` and nothing uploads. A file with **no extension at all** is refused too.
`illumify build` says so before the archive goes up the wire.

**2. The served content-type table — has gaps, and they are fatal for the file.**

The server types an asset by extension from a fixed list. `.map`, `.txt` and `.xml` are **allowed into
the archive but have no content type**, so they come back as `application/octet-stream`. A browser
will not execute a module script or apply a stylesheet delivered that way. `illumify build` warns and
names every such file, and `illumify dev` reproduces the gaps on purpose so a file that will not work
deployed does not work locally either.

HTML is not in the asset table and does not need to be: pages are served by the document route as
`text/html; charset=utf-8`.

Other limits worth knowing: **2 MB per HTML document**, 50 MB per file, 2,000 files, 100 MB
compressed / 500 MB expanded per theme. No symlinks, no ZIP64, no encrypted entries, no
case-colliding paths.

## Project layout

```
AGENTS.md / CLAUDE.md   how the platform behaves; reference, not a brief
README.md               for the human
illumify.config.ts      your pages
illumify.link.json      storefront site plus optional remembered theme name, per environment.
                        Written by `link`/`upload`; only `displayName` is deliberately editable
vite.config.ts          one platform-owned line: base: "./"
index.html              your HTML entry
src/storefront.d.ts     the injected global's types. Read it; do not restate it
.env                    local settings, gitignored. Generated — see `illumify skills get deploy`
skills/illumify/        a discovery stub; the real content comes from `illumify skills get`
src/                    entirely yours. A plain scaffold has only an entry point that renders a
                        placeholder — nothing here decides what your pages contain
.illumify/              build output: the ZIP and a readable copy of the manifest. Not uploaded
vendor/                 the packed @illumify/sdk only when --sdk points at a local checkout
```

**`@illumify/sdk`'s own `README.md` is in `node_modules/@illumify/sdk/README.md`** and is the
reference for the data API. These skills do not restate it.

## Showing the catalogue: cards, a table, or the spreadsheet

Three answers, and which one is right depends on what the owner asked for — not on what looks
impressive.

**Cards, by default.** A catalogue of products with an image, a name and a price is a card grid.
Reach for this unless you were told otherwise. It needs no library.

**A plain HTML `<table>` when they asked for a table.** Order forms, price lists, anything read
row by row. Write the table yourself: `<table>` with real `<thead>`/`<tbody>`, and CSS. A dependency
here buys nothing a browser does not already do, and it costs every shopper the download.

**`@illumify/react-data-grid` only when they said "spreadsheet".** Frozen columns, cell editing,
fill handles, virtualised scrolling over thousands of rows — a grid someone works *in*, not a table
they read. That is the one case where the weight is worth paying.

```bash
npm i @illumify/react-data-grid @mui/material @mui/icons-material @emotion/react @emotion/styled
```

**The peers are not optional and not installed for you.** The package declares `react`,
`@mui/material`, `@mui/icons-material`, `@emotion/react` and `@emotion/styled` as peer dependencies
so a project that already has MUI does not end up with two copies — two Emotion instances mean two
style contexts, and the symptom is styles silently not applying. A scaffolded Illumify project has
none of them, so install all five or the grid will not render.

**Know what you are spending.** The package unpacks to about 860 KB before its dependencies, and it
brings `@tanstack/react-virtual`, `zustand`, `dayjs` and two `@atlaskit/pragmatic-drag-and-drop`
packages, on top of the MUI and Emotion the peers require. On a storefront that is a real cost to a
shopper on a phone, and it is the reason this is the third answer rather than the first.

**Wrap it in its own error boundary**, so a failure in the grid does not take the page with it: see the
next section.

If you are unsure which the owner meant, ask. "Table" and "spreadsheet" are different requests, and
guessing the heavy one is the expensive mistake.

## A shopper must never see a blank page

When a script fails to load, throws before the first render, or throws while rendering, the browser
shows an empty white page. The shopper gets no message, and nobody is told. Four things prevent it. A new
project has all four; **if yours lacks one, add it**, and do not remove one to simplify the project.

**1. The guard in every shopper HTML entry.** It covers what React cannot: a script that did not load, a
syntax the browser does not know, an error during import, a page still empty after 20 seconds. It must
stay an inline `<script>` in `<head>`, in old JavaScript syntax. It shows its message only while `#root`
is empty, so an error on a working page does not cover that page. You may change the words and the style;
keep the style inline, because the stylesheet may be what failed.

```html
    <script>
      // Shows #load-failed while #root is empty after an error, or after 20 seconds. Keep it inline,
      // in <head> and in old syntax, so it still runs when the app's own script cannot.
      (function () {
        var failed = false;
        function update() {
          var root = document.getElementById("root");
          var message = document.getElementById("load-failed");
          if (root && message) message.hidden = !failed || root.childElementCount > 0;
        }
        function fail() {
          failed = true;
          setTimeout(update, 0);
        }
        // The last argument also catches a script or stylesheet that fails to load: those events do not bubble.
        window.addEventListener("error", fail, true);
        window.addEventListener("unhandledrejection", fail);
        document.addEventListener("DOMContentLoaded", function () {
          new MutationObserver(update).observe(document.getElementById("root"), { childList: true });
          update();
        });
        setTimeout(fail, 20000);
      })();
    </script>
```

In `<body>`, straight after `<div id="root"></div>`:

```html
    <div id="load-failed" role="alert" hidden style="padding: 48px 16px; text-align: center; font: 16px/1.5 system-ui, sans-serif">
      <p>This page did not load. Check your connection and refresh.</p>
      <button type="button" onclick="location.reload()">Refresh</button>
      <p>If it keeps happening, update your browser or contact the store.</p>
    </div>
    <noscript>This page needs JavaScript. Turn it on and refresh.</noscript>
```

Do not add it to `print.html`: that page reports failure through `data-illumify-export-state`.

**2. An error boundary around the app, and one around each heavy part.** React removes the whole page
when a render throws and nothing catches it. `src/error-boundary.tsx` is wired in `src/main.tsx`. Put a
second `<ErrorBoundary fallback={…}>` around the spreadsheet and around any other large widget, so its
failure leaves the menu, the cart and the rest of the page working. With client-side routing, give the
boundary `key={route}`, or one failed page stays failed after the shopper moves to another.

If you write your own, implement `getDerivedStateFromError`, and call `window.reportError(error)` when it
exists in `componentDidCatch`: a caught error is otherwise invisible to error monitoring. Never show the
error's text to a shopper.

**3. Loading, empty and error states for every read.** A boundary does not catch a rejected promise or an
error in an event handler. A page that renders `null` until its data arrives is blank when the data never
does. Render something at once, say so when there are no products, and on failure show a sentence and a
button that tries again.

**4. Support for older browsers, done by the build.** One method the browser lacks is enough to blank a
page, and it is often called by a dependency rather than by your code. `@vitejs/plugin-legacy` finds the
built-ins the finished bundle uses, dependencies included, and adds the missing ones:

```ts
legacy({
  modernTargets: "chrome >= 87, edge >= 88, firefox >= 78, safari >= 14, ios >= 14",
  modernPolyfills: true,
  renderLegacyChunks: false,
}),
```

Its major version must match Vite's (`@vitejs/plugin-legacy@6` for Vite 6), and it needs `terser`
installed. `illumify build` then lists an `assets/polyfills-*.js`. `illumify dev` adds no polyfills, so a
preview in an old browser can fail where the built theme works. What the plugin does **not** cover:

- **Browser APIs.** `crypto.randomUUID`, which a checkout's `idempotencyKey` usually comes from, is
  missing before Safari 15.4; `src/polyfills.ts` adds it and must be the first import of each entry. Check
  that any other recent API exists before you call it, such as `requestIdleCallback` or
  `AbortSignal.timeout`.
- **Regular-expression lookbehind**, `(?<=…)` and `(?<!…)`. It throws before Safari 16.4. Do not use it.
- **`localStorage` and `sessionStorage`.** They can throw in private windows. Wrap every read and write in
  `try`/`catch`, and render without the value.

**Check it before you hand the theme over.** Under `illumify dev --fixtures`, make each change, look at
the page, and undo it:

| Break it | The shopper must see |
| --- | --- |
| `throw new Error("test")` as the first line inside `App` | The error boundary's message |
| `throw new Error("test")` at the top level of `src/app.tsx` | "This page did not load", with Refresh |
| The same `throw` inside the spreadsheet or another wrapped widget | Its fallback, with the rest of the page working |

## What you must not do

- **Do not declare only `/` and expect deep routes to reach it.** Matching is exact, and there is no
  fallthrough to a parent route or to a file.
- **Do not build a URL by hand — not an API path, not a route, not an asset path.** They arrive at
  runtime on `IllumifyStorefront.config`, and one theme serves whichever site it is assigned to under
  whichever authority the shopper arrived with. `routeUrl(route)` is how you get a route's URL; it is
  not "by hand", it is the platform computing it.
- **Do not put `data-illumify-storefront-route` on an anchor your code renders after first paint and
  expect a link.** The rewrite runs once. Set `href` from `routeUrl(route)` instead — this one fails
  with no error at all, and the page looks finished.
- **Do not read `window.__ILLUMIFY_STOREFRONT__`.** It is private and unversioned.
- **Do not `fetch` `cart`, `checkout/prepare` or `checkout` yourself, and do not copy the adapter's
  header to make it work.** Omitting it is `403 InvalidStorefrontWrite`, which reads as a refusal by the
  storefront rather than by the route you skipped; hard-coding it pins your theme to an unversioned
  internal value. Use `replaceCart`, `prepareCheckout` and `checkout`.
- **Do not put the seller's email address in the theme.** The contact form sends to it, and the
  shopper never needs to see it.
- **Do not show a requested account change as done.** `requestAccountChange` only asks; the seller
  approves or rejects later, and the session keeps the current values until then.
- **Do not send money, a SKU, a batch, a UOM or a conversion to the cart.** A line is `offerId`,
  its destination key, `quantity` and the `offerRevision` you displayed. Everything else is re-derived
  and re-priced.
- **Do not treat `409 PricingChanged` or `409 CartVersionConflict` as errors.** Both are instructions.
  Use `response.cart` when it is attached; when it is not (checkout calls, and some cart writes), read
  the cart again with `getCart`. Do not retry either with the body that was refused.
- **Do not show a code or `error.message` to a shopper, and do not swallow a refusal silently.** When a
  cart or checkout call rejects, show `error.response.message` as plain text next to what failed, or your
  own sentence when there is none.
- **Do not call `getPackages` from the grid**, do not filter or second-guess the packages it returns, and
  do not put a quantity input or stepper on a package. A package line is `quantity: 1`; anything else is
  `400 InvalidQuantity`.
- **Do not refetch the catalogue when a facility changes.** Facilities are per-line destinations over
  one catalogue, not pricing selectors.
- **Do not read `orderList[0]` as "the order".** One checkout produces one order per (source,
  destination) group.
- **Do not re-place an order after a `503`.** If the error's `response` carries `orderList`, the orders
  are committed; retry by the same `idempotencyKey`.
- **Do not remove `base: "./"`** from the bundler config, and do not write an absolute asset base:
  the real one contains a hash of the theme's own content and cannot be known while that content is
  being built. In particular, do not restore `base: process.env.ILLUMIFY_ASSET_BASE ?? "/"`: that
  variable is never set. A root-relative build can look fine locally while its scripts resolve to the
  origin root and the deployed document is blank.
- **Do not remove the blank-page guard, the error boundary, `src/polyfills.ts` or the `legacy()` plugin.**
  Nothing looks different without them until a shopper gets a white page.
- **Do not put a route in `pages` whose `entry` your build does not emit.** `illumify build` fails,
  and the server would refuse the upload anyway.
- **Do not design around a third-party API, a CDN script, an external image or an `<iframe>`.** The
  CSP forbids all four. Read `illumify skills get data` before planning a feature, not after.
- **Do not promise a discount for signing in.** Identified is not the same question as priced.
- **Do not put a credential in this project as an agent.** `.env` may contain the owner's
  `ILLUMIFY_API_KEY`, which `upload` and the dev proxy share; `.env` is gitignored. The key does not
  belong in a theme bundle. If you are an agent: never ask for it, read its value, or accept one pasted
  to you — see
  `illumify skills get deploy`.
- **Do not report an upload as a deployment.** Uploading creates a theme; a shopper reaches whatever
  the site's assignment names, and only an administrator can change that.
