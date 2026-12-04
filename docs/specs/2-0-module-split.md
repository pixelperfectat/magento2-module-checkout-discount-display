# 2.0: one core that installs anywhere, companions for Amasty Affiliate and GraphQL

Status: draft, for the owner's approval.

## Problem

1.0 does not install cleanly on every shop:

- **Amasty Affiliate:** the affiliate resolver takes an Amasty Affiliate class in its constructor. `di.xml`
  passes `null`, but `setup:di:compile` reads the constructor's type, not the value, so a shop without Amasty
  Affiliate can fail to compile. Affiliate messages are off unless a shop overrides that argument in its own
  `di.xml`.
- **GraphQL:** the schema extends a type from Magento's quote GraphQL module. Shops that disable Magento's
  GraphQL modules still get the schema and its resolvers.
- **Theme:** the cart item template is wired in the default layout handle but is written for the Hyvä theme,
  and it is a copy of a Hyvä theme template. Luma shops get a template that cannot render there, and the
  copied code does not belong in an MIT repo.

## Intent

The module follows the packaging rule: one core that every shop can install, and a companion for each package a
shop may not have.

- **Goals:** the core installs and compiles on any Magento 2.4.7+ shop with Luma or Hyvä; Amasty Affiliate
  shops get affiliate messages by installing one companion, with no `di.xml` override; headless shops get the
  same GraphQL fields by installing one companion; strikethrough pricing in the cart in both themes.
- **Non-goals:** new messages or new discount logic; issue #6 (the "is better than" message), which ships
  separately.
- **Anti-goals:** a check for installed modules at runtime; any Amasty or Hyvä class name in the core;
  theme template code copied into this repo.

## Approaches considered

- **Keep the Amasty class in the core, pass `null`:** what 1.0 does. Compile still reads the type. Rejected.
- **Check `class_exists()` at runtime and create the class through the ObjectManager:** hides the dependency
  and breaks the framework-internals rule. Rejected.
- **A second Magento module inside the same composer package:** it would be enabled on shops without Amasty
  Affiliate and fail compile the same way. Rejected.
- **Chosen:** the core keeps the `AffiliateDiscountResolverInterface` seam with a null default; a companion
  swaps in the Amasty implementation. GraphQL moves to its own companion. This is the packaging rule.

## Design

### Core: `pixelperfectat/magento2-module-checkout-discount-display` 2.0.0

- `AffiliateDiscountResolverInterface` stays as it is: it is the seam companions bind to.
- New default implementation, `NullAffiliateDiscountResolver`: no affiliate rule IDs, a 0 discount for every
  item. With it, the message service shows no affiliate message and counts the whole discount as coupon
  discount, which is what 1.0 does by default today.
- The Amasty-aware resolver, its test and the Amasty test stub leave the core.
- The GraphQL schema and its three resolvers leave the core.
- **Cart strikethrough pricing, both themes:**
  - Luma: wired in the default layout handle.
  - Hyvä: wired in the `hyva_` layout handle, which replaces or removes the Luma block.
  - Both templates are written for this module from scratch. They render the price data the existing
    `CartItemPriceData` view model provides. No theme template is copied or overridden whole.
- The core's `composer.json` drops the Hyvä theme `suggest` and lists both companions in `suggest`.
- The cart drawer section data plugin, the per-item messages observer, configuration and translations stay
  unchanged.

### Companion: `pixelperfectat/magento2-module-checkout-discount-display-amasty-affiliate`

- Magento module `PixelPerfect_CheckoutDiscountDisplayAmastyAffiliate`, sequenced after `Amasty_Affiliate` and
  the core.
- Holds the Amasty-aware resolver, moved from the core with the same behaviour: it reads the affiliate rule IDs
  for the current quote once per request, sums the item's discounts from those rules, and logs a failure and
  treats it as no affiliate rules.
- One `<preference>` binds `AffiliateDiscountResolverInterface` to it.
- Requires the core `^2.0`. Declares the Amasty Affiliate package in `suggest` (CI cannot install a
  commercial module; the test stub stays in this repo's tests). The README says it requires Amasty Affiliate.

### Companion: `pixelperfectat/magento2-module-checkout-discount-display-graphql`

- Magento module `PixelPerfect_CheckoutDiscountDisplayGraphQl`, sequenced after `Magento_QuoteGraphQl` and the
  core.
- Holds the schema and the three resolvers, moved unchanged: `regular_price`, `has_discount` and
  `discount_messages` on `CartItemPrices`. Queries written for 1.0 work again once it is installed.
- Requires the core `^2.0` and `magento/module-quote-graph-ql`.

### Upgrading from 1.x (changelog and README)

- Headless shops: install the `-graphql` companion.
- Amasty Affiliate shops: install the `-amasty-affiliate` companion, and remove any `di.xml` override of the
  old resolver's `affiliateQuoteResolver` argument.
- A shop that overrides this module's cart template: the template path changes.

## Left to the builder

- Where the strikethrough hooks into the cart row in each theme (a child block, the price renderer, or a small
  template beside the price), provided both themes are covered and no theme template is copied.
- The exact Amasty Affiliate composer package name, as Amasty's repository lists it.
- Tests: the null resolver; the message service with the null resolver (no affiliate message, the whole
  discount counted as coupon); the moved resolver's existing tests in the companion; the packaging check
  passing on all three repos; a lab check of the cart in Luma and in Hyvä, with and without a discount.

## Release

- Core 2.0.0 first. A major release: the GraphQL fields and the affiliate messages move out of the core.
- Then each companion's first release, requiring the core `^2.0`.
- The two companion repos are created on the owner's go; free modules, MIT, published like the core.
