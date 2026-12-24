# Changelog

## [0.10.4](https://github.com/ldonnez/memo-web/compare/v0.10.3...v0.10.4) (2026-12-24)


### Miscellaneous Chores

* update deps ([7ca7de0](https://github.com/ldonnez/memo-web/commit/7ca7de0c2ccc20fc278806df64f3dceaafeb5b4c))

## [0.10.3](https://github.com/ldonnez/memo-web/compare/v0.10.2...v0.10.3) (2026-12-14)


### Miscellaneous Chores

* prepare release 0.10.3 ([766bc03](https://github.com/ldonnez/memo-web/commit/766bc03669a4353942c07b533a091f7a8fd22c6b))

## [0.10.2](https://github.com/ldonnez/memo-web/compare/v0.10.1...v0.10.2) (2026-12-13)


### Miscellaneous Chores

* **main:** update dependencies ([4bb9058](https://github.com/ldonnez/memo-web/commit/4bb905820ba4e2693a693d8eb0765b4fa9a0d82a))

## [0.10.1](https://github.com/ldonnez/memo-web/compare/v0.10.0...v0.10.1) (2026-11-27)


### Miscellaneous Chores

* **main:** update dependencies ([0298911](https://github.com/ldonnez/memo-web/commit/0298911f04f3a8db637132dada1038b514e2efa4))

## [0.10.0](https://github.com/ldonnez/memo-web/compare/v0.9.6...v0.10.0) (2026-11-06)


### Features

* improve mobile UI ([a7b1b3a](https://github.com/ldonnez/memo-web/commit/a7b1b3ab9341ab206ff2afd0fd9dc50b7d0cfd2d))

## [0.9.6](https://github.com/ldonnez/memo-web/compare/v0.9.5...v0.9.6) (2026-10-31)


### Bug Fixes

* make the ios status bar strip opaque ([9740d5b](https://github.com/ldonnez/memo-web/commit/9740d5bc67e32eb5f53fe7784223b008725b6dc4))

## [0.9.5](https://github.com/ldonnez/memo-web/compare/v0.9.4...v0.9.5) (2026-10-31)


### Bug Fixes

* clear offline cache when switching repos ([4eaa7d3](https://github.com/ldonnez/memo-web/commit/4eaa7d34dd6d8b87db2314a0c1f096365a09e80f))
* ios 27 blur topbar fix ([2c4fd64](https://github.com/ldonnez/memo-web/commit/2c4fd645962eef0a19f4c1f294281e102be6073d))
* offline cache issues ([7cd6ad8](https://github.com/ldonnez/memo-web/commit/7cd6ad8a6861629c845e4aa0c32609a2b76dc4a5))
* preserve offline blobs and merge bases across sync ([f5c26c0](https://github.com/ldonnez/memo-web/commit/f5c26c0cf3517249ba8fdebceb9f7e1dea9b77a0))
* type the walk cancellation callback in specs ([92e406e](https://github.com/ldonnez/memo-web/commit/92e406ee4df59a2657e04767c1c7dc6e04637d82))

## [0.9.4](https://github.com/ldonnez/memo-web/compare/v0.9.3...v0.9.4) (2026-10-30)


### Miscellaneous Chores

* **deps:** update dependencies ([8ee773d](https://github.com/ldonnez/memo-web/commit/8ee773dd88abca11340521fe561caa441222ea61))

## [0.9.3](https://github.com/ldonnez/memo-web/compare/v0.9.2...v0.9.3) (2026-10-21)


### Miscellaneous Chores

* **deps:** update dependencies ([5b69e12](https://github.com/ldonnez/memo-web/commit/5b69e126adc905425c3e6e88dff18c7e64886a79))

## [0.9.2](https://github.com/ldonnez/memo-web/compare/v0.9.1...v0.9.2) (2026-10-14)


### Miscellaneous Chores

* **main:** release 0.9.2 for dependency update ([f8c7ff6](https://github.com/ldonnez/memo-web/commit/f8c7ff66be0c4a7ee60e95ba273fdf1da46e2a04))

## [0.9.1](https://github.com/ldonnez/memo-web/compare/v0.9.0...v0.9.1) (2026-10-09)


### Miscellaneous Chores

* **main:** release 0.9.1 ([0737760](https://github.com/ldonnez/memo-web/commit/07377605a2abd54ceb0b7b44f013dde70c209817))

## [0.9.0](https://github.com/ldonnez/memo-web/compare/v0.8.0...v0.9.0) (2026-10-06)


### ⚠ BREAKING CHANGES

* default save to .asc extension
* typescript 7 with oxlint
* update to CodeMirror 6 and use Vite

### Features

* add timeouts to github requests ([071d721](https://github.com/ldonnez/memo-web/commit/071d72150a542a4a8563ffb45a39385bb8b7e2ed))
* **ci:** add release please ([1185b98](https://github.com/ldonnez/memo-web/commit/1185b98cc148b1aa2c61cad24c9858acb0ef005e))
* heading button now adds single header ([8b88fe2](https://github.com/ldonnez/memo-web/commit/8b88fe21ca4d2c3d20b6a3f8a1ba2d59caee58e5))
* keep last opened note when closing app ([c9a2fc5](https://github.com/ldonnez/memo-web/commit/c9a2fc53d261e896a8ec87269245b51acce4b5fb))
* load offline/cached notes first on startup ([b0327b7](https://github.com/ldonnez/memo-web/commit/b0327b7c73ca47bd5bb24e86f181d0665a8b72d8))
* show the warning button when newer remote version exists ([53ce7c4](https://github.com/ldonnez/memo-web/commit/53ce7c40c01153ba079228d484991292ddc50f57))


### Bug Fixes

* auto-update clean notes instead of warning on every remote change ([9bd1f67](https://github.com/ldonnez/memo-web/commit/9bd1f67cf40c6867606bc7e9a1e7e6ccc0a85b44))
* correctly set note count notes and offline navigating ([eb7156d](https://github.com/ldonnez/memo-web/commit/eb7156d5f5e4d1217896c0dc5e3dfc21d64a9f51))
* don't show whitespace when keyboard pulls up ([19010da](https://github.com/ldonnez/memo-web/commit/19010da5003564040ec75b6bd32f6463ee0aabb1))
* ensure cache never holds a stale SHA ([0facceb](https://github.com/ldonnez/memo-web/commit/0facceb72a7d7b64dbe46858dc644ac06a625fd7))
* ensure correct basePath ([a0e66f4](https://github.com/ldonnez/memo-web/commit/a0e66f4e6cbfe270563faed9cf78939c55a6ef5c))
* ensure offline subdir navigation ([75504d8](https://github.com/ldonnez/memo-web/commit/75504d8f67a862b01c12d23c3d1c26381bd04577))
* note navigation in subdirectory ([c8f3e67](https://github.com/ldonnez/memo-web/commit/c8f3e67c78fc0d5b4cfbaa884338e6eb5ecbff3b))
* remove keyboard viewport calculations ([7253aff](https://github.com/ldonnez/memo-web/commit/7253affd781944253eb9594aefac8d17adf5b43c))
* **ui:** Remove unnecessary spacing above IOS keyboard ([52f46ed](https://github.com/ldonnez/memo-web/commit/52f46edc59f73b89c4407675cc24198cea6161d2))


### Miscellaneous Chores

* **deps:** bump the dev-dependencies group across 1 directory with 3 updates ([6ea5979](https://github.com/ldonnez/memo-web/commit/6ea59790695f402e5de25d7bb9c6ce772e0a422f))
* **main:** release 0.7.2 ([c6615eb](https://github.com/ldonnez/memo-web/commit/c6615eb9b81f49e609d8ef3a68e8840d4b70e985))
* **main:** release 0.9.0 ([4254d4a](https://github.com/ldonnez/memo-web/commit/4254d4a4abafd3c368cfb2b3f6c5c531f54d10cb))


### Code Refactoring

* default save to .asc extension ([07029a2](https://github.com/ldonnez/memo-web/commit/07029a2b6bb13c55f34b6933a2c018df54d842a9))
* typescript 7 with oxlint ([811ae69](https://github.com/ldonnez/memo-web/commit/811ae69be3105d592c4d0c6df22f4523d844e675))
* update to CodeMirror 6 and use Vite ([1a3f1f4](https://github.com/ldonnez/memo-web/commit/1a3f1f434f070e895f846bda4bcb9d160118552b))

## [0.8.0](https://github.com/ldonnez/memo-web/compare/v0.7.4...v0.8.0) (2026-10-03)


### ⚠ BREAKING CHANGES

* default save to .asc extension

### Code Refactoring

* default save to .asc extension ([83c62b8](https://github.com/ldonnez/memo-web/commit/83c62b8470c11db27b67f73b446a43c5e2417a98))

## [0.7.4](https://github.com/ldonnez/memo-web/compare/v0.7.3...v0.7.4) (2026-09-29)


### Bug Fixes

* ensure offline subdir navigation ([75504d8](https://github.com/ldonnez/memo-web/commit/75504d8f67a862b01c12d23c3d1c26381bd04577))

## [0.7.3](https://github.com/ldonnez/memo-web/compare/v0.7.2...v0.7.3) (2026-09-26)


### Bug Fixes

* auto-update clean notes instead of warning on every remote change ([9bd1f67](https://github.com/ldonnez/memo-web/commit/9bd1f67cf40c6867606bc7e9a1e7e6ccc0a85b44))

## [0.7.2](https://github.com/ldonnez/memo-web/compare/v0.7.1...v0.7.2) (2026-09-26)


### Miscellaneous Chores

* **main:** release 0.7.2 ([c6615eb](https://github.com/ldonnez/memo-web/commit/c6615eb9b81f49e609d8ef3a68e8840d4b70e985))

## [0.7.1](https://github.com/ldonnez/memo-web/compare/v0.7.0...v0.7.1) (2026-09-23)


### Miscellaneous Chores

* **deps:** bump the dev-dependencies group across 1 directory with 3 updates ([6ea5979](https://github.com/ldonnez/memo-web/commit/6ea59790695f402e5de25d7bb9c6ce772e0a422f))

## [0.7.0](https://github.com/ldonnez/memo-web/compare/v0.6.1...v0.7.0) (2026-09-15)


### Features

* heading button now adds single header ([8b88fe2](https://github.com/ldonnez/memo-web/commit/8b88fe21ca4d2c3d20b6a3f8a1ba2d59caee58e5))

## [0.6.1](https://github.com/ldonnez/memo-web/compare/v0.6.0...v0.6.1) (2026-09-14)


### Bug Fixes

* ensure cache never holds a stale SHA ([0facceb](https://github.com/ldonnez/memo-web/commit/0facceb72a7d7b64dbe46858dc644ac06a625fd7))

## [0.6.0](https://github.com/ldonnez/memo-web/compare/v0.5.1...v0.6.0) (2026-09-08)


### Features

* show the warning button when newer remote version exists ([53ce7c4](https://github.com/ldonnez/memo-web/commit/53ce7c40c01153ba079228d484991292ddc50f57))

## [0.5.1](https://github.com/ldonnez/memo-web/compare/v0.5.0...v0.5.1) (2026-09-06)


### Bug Fixes

* note navigation in subdirectory ([c8f3e67](https://github.com/ldonnez/memo-web/commit/c8f3e67c78fc0d5b4cfbaa884338e6eb5ecbff3b))

## [0.5.0](https://github.com/ldonnez/memo-web/compare/v0.4.0...v0.5.0) (2026-09-06)


### Features

* keep last opened note when closing app ([c9a2fc5](https://github.com/ldonnez/memo-web/commit/c9a2fc53d261e896a8ec87269245b51acce4b5fb))


### Bug Fixes

* correctly set note count notes and offline navigating ([eb7156d](https://github.com/ldonnez/memo-web/commit/eb7156d5f5e4d1217896c0dc5e3dfc21d64a9f51))

## [0.4.0](https://github.com/ldonnez/memo-web/compare/v0.3.1...v0.4.0) (2026-09-03)


### ⚠ BREAKING CHANGES

* typescript 7 with oxlint

### Code Refactoring

* typescript 7 with oxlint ([811ae69](https://github.com/ldonnez/memo-web/commit/811ae69be3105d592c4d0c6df22f4523d844e675))

## [0.3.1](https://github.com/ldonnez/memo-web/compare/v0.3.0...v0.3.1) (2026-09-02)


### Bug Fixes

* ensure correct basePath ([a0e66f4](https://github.com/ldonnez/memo-web/commit/a0e66f4e6cbfe270563faed9cf78939c55a6ef5c))

## [0.3.0](https://github.com/ldonnez/memo-web/compare/v0.2.2...v0.3.0) (2026-09-02)


### ⚠ BREAKING CHANGES

* update to CodeMirror 6 and use Vite

### Code Refactoring

* update to CodeMirror 6 and use Vite ([1a3f1f4](https://github.com/ldonnez/memo-web/commit/1a3f1f434f070e895f846bda4bcb9d160118552b))

## [0.2.2](https://github.com/ldonnez/memo-web/compare/v0.2.1...v0.2.2) (2026-09-01)


### Bug Fixes

* remove keyboard viewport calculations ([7253aff](https://github.com/ldonnez/memo-web/commit/7253affd781944253eb9594aefac8d17adf5b43c))

## [0.2.1](https://github.com/ldonnez/memo-web/compare/v0.2.0...v0.2.1) (2026-09-01)


### Bug Fixes

* don't show whitespace when keyboard pulls up ([19010da](https://github.com/ldonnez/memo-web/commit/19010da5003564040ec75b6bd32f6463ee0aabb1))

## [0.2.0](https://github.com/ldonnez/memo-web/compare/v0.1.0...v0.2.0) (2026-09-01)


### Features

* add timeouts to github requests ([071d721](https://github.com/ldonnez/memo-web/commit/071d72150a542a4a8563ffb45a39385bb8b7e2ed))
* load offline/cached notes first on startup ([b0327b7](https://github.com/ldonnez/memo-web/commit/b0327b7c73ca47bd5bb24e86f181d0665a8b72d8))


### Bug Fixes

* **ui:** Remove unnecessary spacing above IOS keyboard ([52f46ed](https://github.com/ldonnez/memo-web/commit/52f46edc59f73b89c4407675cc24198cea6161d2))

## [0.1.0](https://github.com/ldonnez/memo-web/compare/v0.1.0...v0.1.0) (2026-09-01)


### Features

* **ci:** add release please ([1185b98](https://github.com/ldonnez/memo-web/commit/1185b98cc148b1aa2c61cad24c9858acb0ef005e))
