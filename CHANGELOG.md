# Changelog

## [0.4.1](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.4.0...fluentreads-v0.4.1) (2026-12-10)


### Bug Fixes

* **a11y:** resolve responsive interaction issues ([#45](https://github.com/sandovaldavid/fluentreads/issues/45)) ([c0f1e67](https://github.com/sandovaldavid/fluentreads/commit/c0f1e677f49103057bf2d6526bc999fe539f0675))
* **catalog:** replace placeholder demo data with plausible values ([#80](https://github.com/sandovaldavid/fluentreads/issues/80)) ([d3247cb](https://github.com/sandovaldavid/fluentreads/commit/d3247cbf082f08ab0d021ca220c2206ad59e00ca))
* **checkout:** verify catalog prices and make WhatsApp order totals trustworthy ([#72](https://github.com/sandovaldavid/fluentreads/issues/72)) ([abed1f9](https://github.com/sandovaldavid/fluentreads/commit/abed1f9c4b5e273ffa553089eed5e42416a813f5))
* **ci:** restore strict astro check and trustworthy build gate ([#66](https://github.com/sandovaldavid/fluentreads/issues/66)) ([b9e91f9](https://github.com/sandovaldavid/fluentreads/commit/b9e91f998af69ca087d3cbc3a1422c22c3699427))
* **ci:** use vercel cli in deploy workflow ([#90](https://github.com/sandovaldavid/fluentreads/issues/90)) ([c959767](https://github.com/sandovaldavid/fluentreads/commit/c9597674bd56fd79b468fe4a98383ad966bcd6a7))
* **cms:** align Decap CMS publishing with main and remove stale integrations ([#68](https://github.com/sandovaldavid/fluentreads/issues/68)) ([c20391d](https://github.com/sandovaldavid/fluentreads/commit/c20391dc2fdca67958984b639912813b339231dc))
* **components:** improve navigation accessibility ([#43](https://github.com/sandovaldavid/fluentreads/issues/43)) ([8db8f79](https://github.com/sandovaldavid/fluentreads/commit/8db8f79d4c25d3a73fb42421ff997e7cd54173fe))
* **deps:** upgrade astro to 7.4.14 ([#87](https://github.com/sandovaldavid/fluentreads/issues/87)) ([92b6641](https://github.com/sandovaldavid/fluentreads/commit/92b66413cf94872e21766c2bd9913da43ed883e5))
* **forms:** make contact and newsletter submissions reliable ([#70](https://github.com/sandovaldavid/fluentreads/issues/70)) ([3c7526b](https://github.com/sandovaldavid/fluentreads/commit/3c7526b96fbd856872957a65cb8c6af620f85252))
* **navigation:** remove or implement broken catalog category routes ([#74](https://github.com/sandovaldavid/fluentreads/issues/74)) ([ea500a1](https://github.com/sandovaldavid/fluentreads/commit/ea500a10999a22daa0e679aacf3186445d2a7951))
* **pwa:** prevent stale prices and unsafe caching in the service worker ([#73](https://github.com/sandovaldavid/fluentreads/issues/73)) ([5592456](https://github.com/sandovaldavid/fluentreads/commit/5592456555114b1e370f5f10b21433947b6102b6))
* **security:** add browser security headers and harden third-party scripts ([#71](https://github.com/sandovaldavid/fluentreads/issues/71)) ([6cb05d9](https://github.com/sandovaldavid/fluentreads/commit/6cb05d9e01cabcfadbcf7767dc61e197b7321cf1))
* **seo:** correct social metadata and remove unsupported structured data claims ([#75](https://github.com/sandovaldavid/fluentreads/issues/75)) ([3c532a3](https://github.com/sandovaldavid/fluentreads/commit/3c532a340a81ba470c93553b1a2e1e44e209b1b5))


### Performance Improvements

* **catalog:** remove artificial latency and make featured content deterministic ([#76](https://github.com/sandovaldavid/fluentreads/issues/76)) ([cab5e93](https://github.com/sandovaldavid/fluentreads/commit/cab5e93f5fff003704425b591975332b36ec1aba))

## [0.1.0](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.0.1...fluentreads-v0.1.0) (2026-07-16)


### Features

* **a11y:** implement wcag accessibility guidelines for interactive components and forms ([#24](https://github.com/sandovaldavid/fluentreads/issues/24)) ([1427560](https://github.com/sandovaldavid/fluentreads/commit/1427560e83496c3905928c0c7c5ab34638be9d2f))
* **catalog:** configure numeric validations and offer hero banner preview ([#40](https://github.com/sandovaldavid/fluentreads/issues/40)) ([a42dd32](https://github.com/sandovaldavid/fluentreads/commit/a42dd32958eeceff7735826cf641ace058f198bf))
* **cms:** integrate decap cms and complete pending features (B9-B10) ([#28](https://github.com/sandovaldavid/fluentreads/issues/28)) ([0617a32](https://github.com/sandovaldavid/fluentreads/commit/0617a32fcf9fef25dcf33346b106c534b1f6a3a9))
* **config:** centralize dynamic site variables and update domain ([80a8e99](https://github.com/sandovaldavid/fluentreads/commit/80a8e99d4f30a23a93fcd3d14bcf8a09fa8ad4d3))


### Bug Fixes

* **a11y:** resolve responsive interaction issues ([#45](https://github.com/sandovaldavid/fluentreads/issues/45)) ([c0f1e67](https://github.com/sandovaldavid/fluentreads/commit/c0f1e677f49103057bf2d6526bc999fe539f0675))
* **cart:** update Comprar buttons to add to cart and redirect to checkout ([#35](https://github.com/sandovaldavid/fluentreads/issues/35)) ([73ecf82](https://github.com/sandovaldavid/fluentreads/commit/73ecf82e206994f0527fdb074390247da045eddb))
* **catalog:** resolve syntax and logic bugs in catalog and checkout ([aba75fc](https://github.com/sandovaldavid/fluentreads/commit/aba75fc4cfec37c9761932dce3b03080cdd60fd4))
* **catalog:** resolve syntax and logic bugs in catalog and checkout ([b307746](https://github.com/sandovaldavid/fluentreads/commit/b3077468f136d0baff2567514033d49d78bd3c8e))
* **ci:** add CHANGELOG.md to prettierignore to prevent CI format check errors ([#23](https://github.com/sandovaldavid/fluentreads/issues/23)) ([8f2b3ff](https://github.com/sandovaldavid/fluentreads/commit/8f2b3ff8a9773bc050f9e9ece376e69ec7bde447))
* **ci:** stop tracking .astro folder ([#37](https://github.com/sandovaldavid/fluentreads/issues/37)) ([1216617](https://github.com/sandovaldavid/fluentreads/commit/121661708750847f63c9b2d8f86a279fd861b4bf))
* **components:** improve navigation accessibility ([#43](https://github.com/sandovaldavid/fluentreads/issues/43)) ([8db8f79](https://github.com/sandovaldavid/fluentreads/commit/8db8f79d4c25d3a73fb42421ff997e7cd54173fe))
* **components:** resolve astro check errors and hints ([#42](https://github.com/sandovaldavid/fluentreads/issues/42)) ([838b589](https://github.com/sandovaldavid/fluentreads/commit/838b589287ed109dd0076c6d17c8b82da8459be3))
* **styles:** replace className with class across all Astro files ([#33](https://github.com/sandovaldavid/fluentreads/issues/33)) ([ca11ffc](https://github.com/sandovaldavid/fluentreads/commit/ca11ffc4f395d0fb7a19c61c97edb66da55844db))


### Performance Improvements

* **perf:** implement sitemap, prefetch, inline CSS and client:visible migrations ([#26](https://github.com/sandovaldavid/fluentreads/issues/26)) ([37c439b](https://github.com/sandovaldavid/fluentreads/commit/37c439b2663a530b9d40c315eea89d208256d563))

## [0.4.0](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.3.3...fluentreads-v0.4.0) (2026-07-09)


### Features

* **catalog:** configure numeric validations and offer hero banner preview ([#40](https://github.com/sandovaldavid/fluentreads/issues/40)) ([a42dd32](https://github.com/sandovaldavid/fluentreads/commit/a42dd32958eeceff7735826cf641ace058f198bf))


### Bug Fixes

* **components:** resolve astro check errors and hints ([#42](https://github.com/sandovaldavid/fluentreads/issues/42)) ([838b589](https://github.com/sandovaldavid/fluentreads/commit/838b589287ed109dd0076c6d17c8b82da8459be3))

## [0.3.3](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.3.2...fluentreads-v0.3.3) (2026-07-09)


### Bug Fixes

* **ci:** stop tracking .astro folder ([#37](https://github.com/sandovaldavid/fluentreads/issues/37)) ([1216617](https://github.com/sandovaldavid/fluentreads/commit/121661708750847f63c9b2d8f86a279fd861b4bf))

## [0.3.2](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.3.1...fluentreads-v0.3.2) (2026-07-08)


### Bug Fixes

* **cart:** update Comprar buttons to add to cart and redirect to checkout ([#35](https://github.com/sandovaldavid/fluentreads/issues/35)) ([73ecf82](https://github.com/sandovaldavid/fluentreads/commit/73ecf82e206994f0527fdb074390247da045eddb))

## [0.3.1](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.3.0...fluentreads-v0.3.1) (2026-07-08)


### Bug Fixes

* **styles:** replace className with class across all Astro files ([#33](https://github.com/sandovaldavid/fluentreads/issues/33)) ([ca11ffc](https://github.com/sandovaldavid/fluentreads/commit/ca11ffc4f395d0fb7a19c61c97edb66da55844db))

## [0.3.0](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.2.0...fluentreads-v0.3.0) (2026-07-08)


### Features

* **cms:** integrate decap cms and complete pending features (B9-B10) ([#28](https://github.com/sandovaldavid/fluentreads/issues/28)) ([0617a32](https://github.com/sandovaldavid/fluentreads/commit/0617a32fcf9fef25dcf33346b106c534b1f6a3a9))

## [0.2.0](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.1.0...fluentreads-v0.2.0) (2026-07-08)


### Features

* **a11y:** implement wcag accessibility guidelines for interactive components and forms ([#24](https://github.com/sandovaldavid/fluentreads/issues/24)) ([1427560](https://github.com/sandovaldavid/fluentreads/commit/1427560e83496c3905928c0c7c5ab34638be9d2f))


### Performance Improvements

* **perf:** implement sitemap, prefetch, inline CSS and client:visible migrations ([#26](https://github.com/sandovaldavid/fluentreads/issues/26)) ([37c439b](https://github.com/sandovaldavid/fluentreads/commit/37c439b2663a530b9d40c315eea89d208256d563))

## [0.1.0](https://github.com/sandovaldavid/fluentreads/compare/fluentreads-v0.0.1...fluentreads-v0.1.0) (2026-07-08)


### Features

* **config:** centralize dynamic site variables and update domain ([80a8e99](https://github.com/sandovaldavid/fluentreads/commit/80a8e99d4f30a23a93fcd3d14bcf8a09fa8ad4d3))


### Bug Fixes

* **catalog:** resolve syntax and logic bugs in catalog and checkout ([aba75fc](https://github.com/sandovaldavid/fluentreads/commit/aba75fc4cfec37c9761932dce3b03080cdd60fd4))
* **catalog:** resolve syntax and logic bugs in catalog and checkout ([b307746](https://github.com/sandovaldavid/fluentreads/commit/b3077468f136d0baff2567514033d49d78bd3c8e))
* **ci:** add CHANGELOG.md to prettierignore to prevent CI format check errors ([#23](https://github.com/sandovaldavid/fluentreads/issues/23)) ([8f2b3ff](https://github.com/sandovaldavid/fluentreads/commit/8f2b3ff8a9773bc050f9e9ece376e69ec7bde447))
