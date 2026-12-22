# Mega Menu for Magento 2

Mega Menu replaces the theme's top menu with one you build in the Admin. The menu follows your catalogue: it takes
category names and links from it, and leaves out a category where a visitor has nothing to buy. You edit a draft beside
a live preview of your own storefront. Visitors keep the published menu until you publish the draft or its date comes.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/editor.png">
  <img src="docs/images/editor.webp" width="1200" alt="The editor: a click on Men in the preview opens its settings, a click on the banner opens its form, a new heading is typed and the preview follows it, the menu is checked on a phone, and the publishing drawer opens">
</picture>

*Click a part of the menu in the preview, change it, and the preview follows. Nothing is live yet.*

## How it works

1. **Create a menu.** **New menu** asks for a name and store views. Start from your catalogue and the bar is filled
   for you.
2. **Edit the draft.** **Items** holds the tree. Drag a part to move it, or click it in the preview to open its
   settings. **Design** and **Placement** hold the look of the menu and the store views that show it.
3. **Check it as a visitor.** **View as** redraws the preview for a customer group, a page and a day. **Screen**
   shows the phone drawer and each width of the theme's bar. **Checks** lists what to look at before you publish.
4. **Publish.** Publish now, set a time, or schedule a campaign that takes over for a sale and hands back by itself.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/storefront.png">
  <img src="docs/images/storefront.webp" width="1200" alt="The storefront: a panel with categories, products and a banner opens under Men, tabs with products open under Tops, and a dropdown with icons opens under Help">
</picture>

*One menu, three kinds of submenu: a panel of columns, tabs and a dropdown.*

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/phone.png">
  <img src="docs/images/phone.webp" width="320" alt="The same menu on a phone: the drawer opens, and a submenu slides to a screen of its own">
</picture>

*The same menu on a phone.*

## Features

- **Three kinds of submenu**: a dropdown, a panel of columns on a 12-part grid, and tabs with one tab for each
  subcategory.
- **Six kinds of block**: category groups, links, filter links with swatches and counts, products, banners and CMS
  blocks.
- **A menu that follows the catalogue.** A renamed, hidden or sold-out category changes the menu without an edit. The
  figures are counted in the background, so no page request queries the catalogue for them.
- **Display rules** for any part, by customer group, page type, category page, CMS page and date. The editor shows who
  sees the part before you apply the rule.
- **Design** of the whole menu and of a single part, with icons and pictures beside titles.
- **Checks** for links to switched-off pages, banners without alternative text, low contrast, untranslated titles, heavy
  panels, a bar that wraps to a second line, and addresses outside the shop that do not answer.
- **Versions**: compare a draft with the live menu, restore an earlier version, and see what comes next.
- **Campaigns** with a start and an end. Each holds only its own changes, laid over the regular menu.
- **Clicks and suggestions**: which links visitors use, and changes proposed from the shop's own figures for you to
  accept or decline.
- **Keyboard and screen reader support**, a version of the menu for browsers that run no script, and no animation for
  visitors who ask for less motion.
- **Export and import** of menus between shops, with a preview of what the file holds.
- **Extension points** for kinds of block and submenu, product sources, themes, script adapters, checks and
  suggestions.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 – 2.4.9. Built and tested on 2.4.9.
- PHP 8.1 – 8.5 with the `intl` and `mbstring` extensions.
- A **Luma-based** theme. For a Hyvä theme, add the bridge listed under *Optional integrations*.
- Magento cron, running every minute.

## Installation

Run the commands from the Magento root.

```bash
composer require hryvinskyi/magento2-mega-menu-pack
bin/magento setup:upgrade
bin/magento setup:di:compile  # production mode only
bin/magento setup:static-content:deploy -f  # production mode only
bin/magento cache:flush
```

Composer needs releases of `hryvinskyi/magento2-admin-ui` (`^1.6`), `hryvinskyi/magento2-icons` (`^1.0`) and
`hryvinskyi/magento2-ui-form-elements` (`^1.4`). If you have switched modules off by hand, enable the family before
`setup:upgrade`, in the order that [the Developer Guide](docs/developer-guide.md#install-with-composer) gives.

The storefront does not change yet. Every store view keeps its theme's own menu until you publish one.

## Publish your first menu

1. Wait a minute for cron to count the catalogue, or count it at once with
   `bin/magento hryvinskyi:category-availability:refresh`. A category that is not counted yet is left out of the menu.
2. Open **Content** > **Elements** > **Mega Menu** and select the **Menus** tab. The role needs **See the module** to
   open it, **Change menus** to edit and **Publish and schedule** to go live.
3. Click **New menu**. In **Name**, enter *Main menu*. Its identifier, `main-menu`, appears below. Keep **The header**,
   select the store views, keep **The catalogue, as the theme shows it** and click **Create and open**.
4. Click **Publish**, then **Publish now**. Or publish from the command line instead:

   ```bash
   bin/magento hryvinskyi:mega-menu:publish main-menu
   ```

   ```text
   Published version 1 of “Main menu”.
   ```

5. Open a page of the store view. The menu looks much like the theme's own until you change it. To confirm that it is
   yours, find `data-mm="main-menu"` in the page source.

To change the store views of a menu, name all of them, with one `--store` for each:

```bash
bin/magento hryvinskyi:mega-menu:place main-menu --store=<store_view_code>
```

To take a menu out of the header and print it with
[a widget or a layout block](docs/developer-guide.md#place-a-menu-by-hand) instead:

```bash
bin/magento hryvinskyi:mega-menu:place main-menu --manual
```

## Documentation

| Read | To |
|---|---|
| [User Guide](docs/user-guide.md) | Build, preview, publish and schedule menus. For store owners and staff. |
| [Developer Guide](docs/developer-guide.md) | Install, configure, operate and extend the module. |

## The packages

| Package under `hryvinskyi/` | What it does |
|---|---|
| `magento2-mega-menu-api` | The published contracts: menus, versions, the tree, export and import, and the registries that other modules fill. |
| `magento2-mega-menu` | The engine: versions, schedule, display rules, the written menu of each store view, permissions, cron jobs and commands. |
| `magento2-mega-menu-frontend` | The storefront menu, its widget and layout block, and the page the editor's preview shows. |
| `magento2-mega-menu-admin-ui` | The Admin pages: **Overview**, **Menus**, the editor, **Versions**, **Suggestions**, **Clicks** and **Settings**. |
| `magento2-expression-tree` | The stored form of a display rule and its evaluation. |
| `magento2-category-availability` | How many products each category lists, and how many of them can be bought. |

Composer adds the shared packages they build on.

### Optional integrations

Install these by name when the shop uses them.

| Package under `hryvinskyi/` | What it adds | Needs |
|---|---|---|
| `magento2-mega-menu-hyva` | The menu in a Hyvä header, started through Alpine.js. Try it on a development copy of your theme first. | A Hyvä theme |
| `magento2-mega-menu-cookie-consent` | Counts clicks by the statistics choice a visitor made in the cookie banner. | Cookie Consent |
| `magento2-mega-menu-data-layer` | Sends `menu_click` events to the data layer. | Data Layer, PHP 8.3 – 8.4 |
| `magento2-mega-menu-llm` | Asks an AI model for wording and translations, which a person accepts or declines. | PHP 8.4.1 or later, AI Models |

The shop counts clicks and stores the words visitors search for from the start, without a record of who the visitor is.
To stop this, set **Count Clicks** to **No** and **Look for Suggestions** to **Never**. Without a consent integration,
everything is counted.

**Also Send to the Data Layer** is set to **Yes** and takes effect once its package is installed. **Use AI Models** is
set to **Yes** too, and also needs a connected model and **Menu suggestions** switched on in AI Models. Review
**Settings** before you install either package.

## Limits

- **Cron must run.** Scheduled publishes, campaigns, orders, imports and large product updates reach the menu from cron.
  Most other changes saved in the Admin reach it within seconds.
- **Preview.** The Admin and the store view must share one address: the same scheme, host and port. Otherwise the browser
  blocks the preview.
- **Submenus: When first needed** leaves submenu links out of the page's HTML. A search engine that runs no script does
  not see them there. The default, **With the page**, keeps every link.
- **Open and Close With: None** starts no script. A phone then shows one list with every submenu open.
- **Prices.** A menu with a products block carries prices, so with the built-in page cache a product change rebuilds the
  pages that show it. **When first needed** avoids that.
- **Banner pictures** are not part of an export. Copy the files to the same media paths in the other shop.
- **Languages.** The dictionaries cover 26 locales. Apart from English they are machine-made, so have a native speaker
  read the wording before launch.

The [Developer Guide](docs/developer-guide.md#limits) has the full list.
