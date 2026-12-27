# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-27

### Changed
- Install the menu engine, storefront, Admin editor and Expression Tree at 1.1.*. The menu API and Category Availability remain at 1.0.*.
- The editor and storefront now share preview services with Content Slider. Enable Hryvinskyi_StorefrontPreview and Hryvinskyi_StorefrontPreviewAdminUi on upgrade and rebuild compiled dependency injection.
- Install magento2-mega-menu-media-manager to see which menus use a picture before moving or renaming it.

## [1.0.0] - 2026-12-22

### Added
- The pack installs `hryvinskyi/magento2-mega-menu-api`, `-mega-menu`, `-mega-menu-frontend` and `-mega-menu-admin-ui`,
  and the two blocks `hryvinskyi/magento2-expression-tree` and `hryvinskyi/magento2-category-availability`, `1.0.*` each.
- It suggests `hryvinskyi/magento2-mega-menu-hyva` for shops on a Hyvä theme, and the integrations
  `hryvinskyi/magento2-mega-menu-cookie-consent`, `-mega-menu-data-layer` and `-mega-menu-llm`. None of them is installed
  by the pack.
- A README that shows the menu in motion, a user guide and a developer guide.
