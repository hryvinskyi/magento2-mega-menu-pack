# Mega Menu for Magento 2

Metapackage that installs the mega menu: a storefront menu that takes the place of the theme's top menu, built from the catalogue, with dropdowns, panels of columns, tabs and blocks (category groups, links, filter links, products, banners, CMS blocks). A category with nothing a visitor can buy can be left out of the menu, without a query of the catalogue on any page request. The admin creates a menu on the **Menus** page, edits it in an editor with a preview of the storefront drawing it, and sets the module's behaviour in its **Settings**.

```bash
composer require hryvinskyi/magento2-mega-menu-pack
bin/magento setup:upgrade
bin/magento setup:di:compile  # production mode only
bin/magento setup:static-content:deploy -f  # production mode only
bin/magento cache:flush
```

Run from the Magento root, with Magento Open Source or Adobe Commerce 2.4.x (the family is built and tested on 2.4.9 with PHP 8.4), PHP 8.1 to 8.5 with the `intl` extension, a theme built on the platform's own front-end library (the admin calls it **Luma-based**) and the platform's cron running every minute. Magento refuses to enable a module while one it requires is disabled, so on a store that disabled modules by hand enable the pack's modules together, before `setup:upgrade`, in this order: `bin/magento module:enable Hryvinskyi_Base Hryvinskyi_HeadTagManager Hryvinskyi_ThemeAssets Hryvinskyi_AdminUi Hryvinskyi_AdminSetupWizard Hryvinskyi_Clock Hryvinskyi_ExpressionTree Hryvinskyi_CategoryAvailability Hryvinskyi_MegaMenuApi Hryvinskyi_MegaMenu Hryvinskyi_MegaMenuFrontend Hryvinskyi_MegaMenuAdminUi`.

## What the pack installs

- `hryvinskyi/magento2-mega-menu-api`, the published contracts: menus, versions, the stored tree, the written menu, the visit display rules are asked about, export and import, the settings, the registries a theme module fills, and what an editor needs: what each kind says about itself, a search over what a menu can link to, and the preview address of a draft.
- `hryvinskyi/magento2-mega-menu`, the engine: menus, versions and schedule, the written menu of each store view and what rewrites it, display rules, export and import, the settings' defaults, the permissions, the cron jobs and the commands `hryvinskyi:mega-menu:publish`, `hryvinskyi:mega-menu:place` and `hryvinskyi:mega-menu:import`.
- `hryvinskyi/magento2-mega-menu-frontend`, the storefront: the header menu in place of the theme's, a menu placed by a widget or a layout block, the markup, the styles and the script, submenus loaded with the page or when first needed, and the render of a menu's saved draft that the editor frames.
- `hryvinskyi/magento2-mega-menu-admin-ui`, the **Menus** page (create, duplicate, rename, delete, export, import), the editor of a menu's draft with its preview, and the **Mega Menu** section of the configuration.
- The two shared blocks they build on: `hryvinskyi/magento2-expression-tree` (the stored form of a display rule, and its evaluation) and `hryvinskyi/magento2-category-availability` (how many products each category lists and how many of them are in stock, kept current from cron).
- Through them: `hryvinskyi/magento2-clock`, `hryvinskyi/magento2-theme-assets`, `hryvinskyi/magento2-admin-ui`, `hryvinskyi/magento2-admin-setup-wizard` and `hryvinskyi/magento2-base`.

### Not in the pack

- **`hryvinskyi/magento2-mega-menu-hyva`**, the bridge for shops on a Hyvä theme: the Hyvä theme family, an Alpine.js adapter and the menu's place in the Hyvä header. On a Hyvä store view the family of every other theme claims it and the menu's script is never started, so a Hyvä shop installs it by name: `composer require hryvinskyi/magento2-mega-menu-hyva`. **It has not been run on a Hyvä storefront.** Its README lists what is unverified and the steps that verify it.

### What this release does not have

- **The editor changes a menu's tree and nothing else.** There is no design tab (a menu's Design arrives by import), no builder for a display rule and no way to take an item of the bar out of a menu.
- **No versions page and no scheduled publish in the admin.** A menu is published and placed from the console. A campaign arrives by import.
- **No overview and no checks, no click totals, no suggestions.**
- **A banner's picture travels by hand** between shops: an export file names it by its path in the media folder.

## Bring it into use

1. Let the figures of the categories be counted. `setup:upgrade` queues the first count, and cron counts it within a minute. To count at once: `bin/magento hryvinskyi:category-availability:refresh`.
2. Open **Content** > **Elements** > **Mega Menu**. The page needs a role with the **See the module** permission (**System** > **Permissions** > **User Roles** > **Role Resources**; **Change menus** is needed to create, and **Change the settings** under **Stores** > **Settings** > **Configuration** for the settings).
3. Choose **New menu** (or **Start from the catalogue** on an empty page). Name it (a name such as "Main menu" gives the identifier `main-menu`), choose **The header** and tick the store views, start from the catalogue and click **Create and open**. The editor of the new menu opens. The menu is a draft: the storefront is unchanged, whatever you change in the editor.
4. Publish it from the Magento root, with the identifier the page shows:

   ```bash
   bin/magento hryvinskyi:mega-menu:publish main-menu
   ```

   It prints `Published version 1 of “Main menu”.` Open a page of the store view: the theme's own top menu is gone and the mega menu stands in its place. A cached page shows the menu after the publish without a manual cache flush.
5. To move a menu to other store views, or to print it by hand:

   ```bash
   bin/magento hryvinskyi:mega-menu:place main-menu --store=<store view code>
   bin/magento hryvinskyi:mega-menu:place main-menu --manual
   ```

   A menu placed by hand is printed where a layout block or a widget names its identifier (`menu_code`); the storefront package's README has both, with an example.
6. Look at **Stores** > **Settings** > **Configuration** > **Hryvinskyi Extensions** > **Mega Menu**: **Submenus** (with the page, or when first needed), **Pictures in a Panel**, the two settings that leave out links to switched-off things and to categories without products, and **Keep Published Versions**. A setting saved in the admin cleans the cached pages of its scope. One saved with `bin/magento config:set` does not: flush the page cache afterwards.
7. Read the limits below before the store relies on the menu.

Run each command with `--help` to see its options.

## Limits

- **Cron must run.** Everything that follows the catalogue and the schedule runs from cron every minute: a renamed category, a category that ran out of stock, a campaign's start. While cron is down the written menus and the figures stay as they were last written. **Settings** shows when cron last ran.
- **"Submenus: When first needed" leaves the links of the submenus out of the page's HTML.** A visitor whose browser runs no script, and a search engine that runs none, get the links of the bar only. The default, **With the page**, keeps every link in the HTML. A browser keeps the submenus it was answered with for five minutes.
- **A menu with a Products block** prints prices and carries product cache tags. Under the built-in page cache, **When first needed** keeps a product change from rebuilding pages.
- **"Open and Close With: None"** starts no script. On a theme built on the platform's own front-end library, nothing then opens the theme's phone drawer.
- **The bar starts at the theme's own breakpoint** (768 pixels) on such a theme. A menu whose Design names another breakpoint is shown as a list in the header's strip in between.
- **Categories with nothing to buy are left out** of a menu as the availability package counts them: an enabled, catalogue-visible product of the store view's website that the platform's stock calls salable. A landing category that is not an anchor stays while a subcategory has something to buy.
- **Translations.** The wording ships in `en_US` and 25 more locales: the official languages of the European Union, Norwegian Bokmål and Ukrainian. They are machine-made and no native speaker has read them.

Each package's README describes its settings, commands, registrations and extension points.
