# BuyButton.js

> The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", and "MAY" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here.

## What this codebase does

BuyButton.js is a public, MIT-licensed browser library. Merchants embed it on their own websites to
show products, collections, a cart and a checkout button. A merchant pastes embed code that loads
the bundle from Shopify's CDN (`sdks.shopifycdn.com/buy-button/`) or installs
`@shopify/buy-button-js` from npm. The embed calls `ShopifyBuy.buildClient` with the shop domain and
the public storefront access token, then `ShopifyBuy.UI.init(client)` and `createComponent`. The
library is plain JavaScript (Babel, Rollup) with Mustache templates and morphdom. It reads products
and carts through the JS Buy SDK (`shopify-buy`), which calls the Storefront API. It renders most
components into iframes that have no `src`, so each iframe has the host page's origin. A component
with `iframe: false` renders into the host page itself. Checkout opens in a popup or in the same
window. GitHub Actions publishes the npm package with provenance. A Shipit deploy uploads the
bundles to the CDN. The repository also holds the documentation site that GitHub Pages serves.

## Auth shape

- The library has no login and no session. The storefront access token is the public Storefront
  API token. It identifies the shop, and it is meant for browsers.
- The Storefront API, the cart and checkout make every price, stock, discount and payment
  decision. The library shows prices and totals, and sends the buyer to the `webUrl` that the
  Storefront API returns.
- The cart id is a bearer value. `Cart` stores it in `localStorage` under
  `<storefrontAccessToken>.<domain>.checkoutId`, and removes it when the checkout completes.
- `UI._bindPostMessage` MUST act on a `message` event only when `isCheckoutPopupMessage` passes:
  the sender MUST be a window whose `opener` is this window, and its origin MUST be a checkout
  origin that `trackCheckoutUrl` recorded in `sessionStorage`, or the shop's configured domain.
  The only action is a page reload (`syncCart`, or the thank-you page).
- Mustache double-brace tags escape values. The default templates use triple-brace tags only for
  HTML that the library builds itself, for the merchant's product `descriptionHtml`, and for CSS
  values, which come from the library or from the merchant's `customStyles`.

## Threat model

Data with Low or High impact on confidentiality, integrity or availability is `In scope`, and data
with no impact is `Out of scope`.

### Data model

Lists the relevant data owned by this application. Data listed as "In scope" is considered during agentic security review. Adjust to "Out of scope" to remove from consideration.

| Data asset                                                                                                                        | Backing store or transit                                                     | Lifecycle                                                              | Scope                                                               |
| --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Host page origin: its DOM, cookies, storage and the buyer's session on the merchant's website                                     | Browser; the component iframes share this origin                             | Each page view                                                         | In scope: script that runs here acts as the merchant's website      |
| Buyer's cart: cart id, line items, quantities, checkout URL                                                                       | `localStorage`; Storefront API through the JS Buy SDK                        | Until checkout completes or the cart is removed                        | In scope                                                            |
| Recorded checkout popup origins                                                                                                   | `sessionStorage`                                                             | Browser session                                                        | In scope: they decide which messages the page trusts                |
| Release and deploy credentials: CDN upload keys, the release GitHub App token, the npm trusted-publishing identity, the CLA token | EJSON (decrypted only in the Shipit deploy); GitHub Actions secrets and OIDC | EJSON keys until rotated; GitHub App token 2 hours; OIDC token one run | In scope                                                            |
| Published bundles: CDN files (versioned and `latest`) and the npm package                                                         | CDN bucket; npm registry with provenance                                     | Each release                                                           | In scope: every merchant website that embeds them runs this code    |
| Published catalog content: products, variants, collections, prices, images                                                        | Storefront API response                                                      | Each request                                                           | Out of scope: public storefront content that the library only reads |
| Storefront access token                                                                                                           | Embed code, page source                                                      | Until the merchant changes it                                          | Out of scope: public by design                                      |

### Actors

| Actor (target, upstream, or downstream)                       | Trust level                                       | Required authorization                                                                                                                                                                             | Intended capabilities                                                                                                                                      |
| ------------------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Merchant who writes the embed code (target)                   | Trusted on their own website                      | The shop's public storefront access token                                                                                                                                                          | Sets options, text, custom templates, custom styles, `DOMEvents` handlers, `buttonDestination` functions, tracker and error reporter integrations          |
| Buyer who visits the website (target)                         | Untrusted                                         | None                                                                                                                                                                                               | Views products, selects variants and quantities, changes the cart, opens checkout. MUST NOT run script on the host page or choose the checkout destination |
| Other scripts, frames and windows on the host page (target)   | Untrusted                                         | Their messages MUST pass `isCheckoutPopupMessage`                                                                                                                                                  | Send `message` events to the host window                                                                                                                   |
| Checkout popup that the library opened (target)               | Trusted after the opener and origin checks        | Opener is this window; origin is a recorded checkout origin or the shop domain                                                                                                                     | Asks the host page to reload                                                                                                                               |
| Storefront API through the JS Buy SDK (upstream)              | Trusted service; its content is merchant-authored | Public storefront access token                                                                                                                                                                     | Returns products, collections, carts and checkout URLs                                                                                                     |
| Buy Button sales channel app (upstream)                       | Trusted                                           | The merchant's Shopify admin login                                                                                                                                                                 | Depends on `@shopify/buy-button-js`. Its embed code loads `buy-button-storefront.min.js` on merchant websites                                              |
| Google WebFont loader (upstream)                              | Trusted third party                               | None                                                                                                                                                                                               | Loads fonts, from a fixed URL, only when the merchant sets `googleFonts`                                                                                   |
| Contributors who open pull requests, also from forks (target) | Untrusted                                         | None                                                                                                                                                                                               | CI on `pull_request` runs their code. It MUST NOT get release secrets                                                                                      |
| Maintainers, the CODEOWNERS team (target)                     | Trusted                                           | GitHub write access and review                                                                                                                                                                     | Merge pull requests and the `[ci] release` pull request, run the Shipit deploy                                                                             |
| GitHub Actions Release and CLA workflows (target)             | Trusted pipeline                                  | Release runs only on pushes to `main` in the Shopify org, with `contents`, `pull-requests` and `id-token` write. CLA runs on `pull_request_target` and MUST NOT check out or run pull request code | Publish to npm with provenance, open the release pull request, check the CLA                                                                               |
| Shipit production deploy (target)                             | Trusted pipeline                                  | Shipit access to the stack                                                                                                                                                                         | Decrypts EJSON, builds, uploads the built bundles to the CDN as public files                                                                               |
| Merchant websites and npm consumers (downstream)              | Consumers                                         | None                                                                                                                                                                                               | Load and run the published bundles                                                                                                                         |

### Out of scope

- The Storefront API, carts, checkout and payments. Shopify Core and Checkout own them.
- The JS Buy SDK source, in `Shopify/js-buy-sdk`.
- The Buy Button sales channel app, in `Shopify/buy-button`.
- The merchant's website, its other scripts, and the templates, styles and handlers that the
  merchant writes.
- Vendored Sass in the documentation site.

## Project-specific patterns to flag

- A new triple-brace Mustache tag, `innerHTML`, `updateNode` or template literal that receives a
  value that a buyer or another site controls: the cart note, quantities, the page URL, the
  referrer, `localStorage`, `sessionStorage` or a `message` event. The same applies to a Storefront
  API field other than `descriptionHtml`. Such values MUST be escaped.
- A `message` listener that acts without `isCheckoutPopupMessage`, takes a trusted origin from the
  message or from page input, or does more than reload the page.
- `window.open` or a `location` assignment with a URL that does not come from the Storefront API
  (`webUrl`, `onlineStoreUrl`), or a URL that can carry a `javascript:` scheme.
- Buyer personal data written to `localStorage` or `sessionStorage`, or sent to the tracker or the
  error reporter. Today `localStorage` holds only the cart id, and `sessionStorage` only the
  checkout origins.
- In the release path: a workflow that `pull_request_target`, `issue_comment` or `workflow_run`
  starts and that checks out or runs pull request code, gets a secret or gets `id-token: write`; a
  third-party action in the Release workflow that is not pinned to a commit; a deploy step that
  prints decrypted EJSON values or uploads files other than the built bundles.

## Known false-positives

- `descriptionHtml` renders as HTML on purpose. The merchant writes it in the Shopify admin, as for
  the Online Store.
- Merchant options are the merchant's own code on their own page: custom templates, `customStyles`
  values in the styles template, `styleOverrides`, `DOMEvents` and `buttonDestination` functions.
- The storefront access token in embed code, demo pages and tests is the public token.
- The `public-read` ACL in the CDN deploy. The bundles are public files.
- `insecure-crypto` hits on words such as `destroy`, `styleOverrides` and `buttonDestination`.
  The library does no cryptography.
- The iframes have no `src` and no `sandbox` attribute on purpose. They isolate styles, not
  security.
- The CLA workflow runs on `pull_request_target` and `issue_comment`, but it checks out no code. It
  is Shopify's standard CLA check.
