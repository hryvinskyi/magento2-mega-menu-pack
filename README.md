# Mega Menu for Magento 2

Metapackage that installs the mega menu: a storefront menu that takes the place of the theme's top menu, built from the catalogue, with dropdowns, panels of columns, tabs and blocks (category groups, links, filter links, products, banners, CMS blocks). A category with nothing a visitor can buy can be left out of the menu, without a query of the catalogue on any page request. The admin creates a menu on the **Menus** page, edits it in an editor with a preview of the storefront drawing it, and sets the module's behaviour in its **Settings**.

Before installing the pack, check that your Composer repository offers releases of `hryvinskyi/magento2-admin-ui` (`^1.6`) and `hryvinskyi/magento2-icons` (`^1.0`). The corresponding working versions are 1.6.0 and 1.0.0.

```bash
composer require hryvinskyi/magento2-mega-menu-pack
bin/magento setup:upgrade
bin/magento setup:di:compile  # production mode only
bin/magento setup:static-content:deploy -f  # production mode only
bin/magento cache:flush
```

Run the commands from the Magento root with Magento Open Source or Adobe Commerce 2.4.6 to 2.4.9, PHP 8.1 to 8.5 with `intl`, a **Luma-based** theme and Magento cron running every minute. If you have disabled modules, check the [platform requirements and enable order](docs/developer-guide.md#installation) before `setup:upgrade`. The display rule builder requires `Magento_Ui` and `Magento_Rule`.

## What the pack installs

- `hryvinskyi/magento2-mega-menu-api`, the published contracts: menus, versions, the stored tree, the written menu, the visit display rules are asked about, export and import, the settings, the registries a theme module fills, and what an editor needs: what each kind says about itself, a search over what a menu can link to, and the preview address of a draft.
- `hryvinskyi/magento2-mega-menu`, the engine: menus, versions and schedule, the written menu of each store view and what rewrites it, display rules, export and import, the settings' defaults, the permissions, the cron jobs and the commands `hryvinskyi:mega-menu:publish`, `hryvinskyi:mega-menu:place` and `hryvinskyi:mega-menu:import`.
- `hryvinskyi/magento2-mega-menu-frontend` renders the header menu, menus placed by widget or layout block, and the editor's live Storefront preview. It loads submenus with the page or when first needed.
- `hryvinskyi/magento2-mega-menu-admin-ui` provides **Overview**, **Menus**, the editor, **Versions**, **Suggestions**, **Clicks** and **Settings**.
- The two shared blocks they build on: `hryvinskyi/magento2-expression-tree` (the stored form of a display rule, and its evaluation) and `hryvinskyi/magento2-category-availability` (how many products each category lists and how many of them are in stock, kept current from cron).
- Composer also installs `hryvinskyi/magento2-clock`, `hryvinskyi/magento2-head-tag-manager`, `hryvinskyi/magento2-theme-assets`, `hryvinskyi/magento2-icons`, `hryvinskyi/magento2-admin-ui`, `hryvinskyi/magento2-ui-form-elements`, `hryvinskyi/magento2-admin-setup-wizard` and `hryvinskyi/magento2-base`.

### Optional integrations

- `hryvinskyi/magento2-mega-menu-hyva` places the menu in a Hyvä header and starts it through Alpine.js. Check the bridge with your production theme on a development copy.
- `hryvinskyi/magento2-mega-menu-cookie-consent` applies the shop's statistics choice to clicks.
- `hryvinskyi/magento2-mega-menu-data-layer` publishes `menu_click` events when enabled. Requires PHP 8.3–8.5.
- `hryvinskyi/magento2-mega-menu-llm` offers proposed changes through AI Models. Requires PHP 8.4.1 or later in the PHP 8 series.

Model requests and data layer events are off by default. Local click totals are on. Without an active consent integration, all eligible clicks qualify. Review **Settings > Clicks** before enabling a storefront.

### Editing and publishing

In the editor you can add or remove parts, build display rules, change **Design** and **Placement**, and review **Checks** alongside the Storefront preview. Publish the saved draft immediately or schedule it. Open **Versions** to compare changes, review the schedule and manage campaigns.

See the [Developer Guide](docs/developer-guide.md) for role permissions, draft and campaign lifecycles, preview requests and nightly address checks.

## Bring it into use

1. Let the figures of the categories be counted. `setup:upgrade` queues the first count, and cron counts it within a minute. To count at once: `bin/magento hryvinskyi:category-availability:refresh`.
2. Open **Content** > **Elements** > **Mega Menu**. The role needs **See the module** to open the page, **Change menus** to create and edit menus, and **Publish and schedule** to publish or set dates. Configuration requires **Change the settings**.
3. Use **Overview** to check header assignments. Open **Menus**, choose **New menu**, enter a name, choose **The header** and select store views. Start from the catalogue and choose **Create and open**. The editor opens the draft. The published menu stays in place.
4. For immediate publication, choose **Publish** and confirm with **Publish now**. From the Magento root you can also publish by identifier.

   ```bash
   bin/magento hryvinskyi:mega-menu:publish main-menu
   ```

   For the first publication the command prints `Published version 1 of “Main menu”.` Open a page of the selected store view and check that the mega menu appears in the header. Publishing clears the affected cache entries.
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

- **Banner pictures.** Exports record paths under the media folder. Copy the files to the same paths on the destination shop.

- **Cron must run.** The schedule, and every change no person makes in the Admin, are followed from cron every minute: a campaign's start, an import, an order that sells the last product of a category. A change saved in the Admin is in the menu as soon as the Admin has answered. **Settings** shows when cron last ran.
- **"Submenus: When first needed" leaves the links of the submenus out of the page's HTML.** A visitor whose browser runs no script, and a search engine that runs none, get the links of the bar and one link to the page of each item with a submenu. The default, **With the page**, keeps every link in the HTML. A browser keeps the submenus it was answered with for five minutes.
- **A menu with a Products block** prints prices and carries product cache tags. Under the built-in page cache, **When first needed** keeps a product change from rebuilding pages.
- **"Open and Close With: None"** starts no script. On a phone the menu then opens as one list with every submenu open, the bag of the bottom bar carries no number, and on a theme built on the platform's own front-end library a screen reader does not reach the menu until the theme's template of its sections is changed.
- **Categories with nothing to buy are left out** of a menu as the availability package counts them: an enabled, catalogue-visible product of the store view's website that the platform's stock calls salable. A landing category that is not an anchor stays while a subcategory has something to buy.
- **Translations.** English, German and Ukrainian cover the current menu screens. Other locales fall back to English where a translation is missing. Review wording in the target shop before rollout.

Each package's README describes its settings, commands, registrations and extension points.
