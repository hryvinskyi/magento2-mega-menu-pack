---
title: Mega Menu
module: Hryvinskyi_MegaMenu
doc-type: Developer Guide
version: 1.0.0
lede: Install, configure, run and extend the storefront mega menu that takes the place of a Magento theme's top menu.
magento: 2.4.6 - 2.4.9
php: 8.1 - 8.5
published: 2026-12-05
publisher: Hryvinskyi
docs-url: github.com/hryvinskyi/magento2-mega-menu
edition: Magento Open Source and Adobe Commerce
---

# Start here

Mega Menu replaces the top menu of a Magento Open Source or Adobe Commerce theme with a navigation built from the
catalogue: a bar whose items open dropdowns, panels of columns, or tabs, and whose panels hold category groups,
links, filter links, products, banners and CMS blocks. A menu is published as a numbered version and written once
per store view into a table of its own, so a page prints it without a single query of the catalogue, and a category
with nothing a visitor can buy can be left out of it.

This guide is for the developer or operator who installs the family, runs it in production, extends it with a block,
a reference kind, a theme family or a display-rule fact, or styles it in a theme. The store admin's side — the
**Menus** page, what each setting does for the shop, what the customer sees — is in the **User Guide**; this guide
links to it rather than repeating it.

Every command block of this guide runs on the machine or container that serves the shop, from the Magento root (the
directory that holds `app/etc/env.php`), as the user the web server runs as — on a containerised shop, inside the
container. A block that runs somewhere else says so in its title.

| You want to | Read |
|------------------------------------------|----------------------------|
| Install the family and check it runs | *Installation* |
| Get one published menu onto the storefront | *First verified menu* |
| Understand versions, the written menu and what rewrites it | *Concepts* |
| Place a menu by hand, extend it, move menus between shops | *Recipes* |
| Print, style or restyle the menu in a theme | *The storefront* |
| Run it in production | *Operations* |
| Look up a setting, a command, a table, a contract or an extension point | *Reference* |
| Run the family's tests | *Testing* |
| Fix a failure | *Troubleshooting* |
| Know what 1.0.0 leaves to the console or to an import | *Limits* |

Table: Where to go

# Installation

## Requirements

| Requirement | Version |
|----|------------|
| Magento Open Source or Adobe Commerce | 2.4.6 – 2.4.9 (built and tested on 2.4.9) |
| PHP | 8.1 – 8.5, with the `intl` extension |
| Theme | Built on the platform's own front-end library (the admin labels such themes **Luma-based**). Another theme needs a module of its own that registers a theme family and a script adapter (*Add a theme family*). |
| Cron | The platform's cron, running every minute |
| `hryvinskyi/magento2-expression-tree` | `1.0.*`, installed by the metapackage |
| `hryvinskyi/magento2-category-availability` | `1.0.*`, installed by the metapackage |
| `hryvinskyi/magento2-base`, `-head-tag-manager`, `-theme-assets`, `-admin-ui`, `-admin-setup-wizard`, `-clock` | Pulled in by Composer through the packages above |
| Platform modules | Backend, Catalog, Catalog Inventory, CMS, Config, Cron, Customer, EAV, Page Cache, Sales, Store, Swatches, Theme, User, Widget |

Table: Requirements

## Install with Composer

The metapackage `hryvinskyi/magento2-mega-menu-pack` installs the four packages of the family and the two shared
blocks they build on.

```bash
composer require hryvinskyi/magento2-mega-menu-pack
bin/magento setup:upgrade
bin/magento setup:di:compile  # production mode only
bin/magento setup:static-content:deploy -f  # production mode only
bin/magento cache:flush
```

On a store that has disabled modules by hand, enable the family's modules together before `setup:upgrade`, in this
order. Magento refuses to enable a module while one it requires is disabled, and names the module it stopped at.

```bash
bin/magento module:enable Hryvinskyi_Base Hryvinskyi_HeadTagManager Hryvinskyi_ThemeAssets Hryvinskyi_AdminUi Hryvinskyi_AdminSetupWizard Hryvinskyi_Clock Hryvinskyi_ExpressionTree Hryvinskyi_CategoryAvailability Hryvinskyi_MegaMenuApi Hryvinskyi_MegaMenu Hryvinskyi_MegaMenuFrontend Hryvinskyi_MegaMenuAdminUi
```

The six packages the metapackage requires are the modules a store must have enabled: `Hryvinskyi_ExpressionTree`,
`Hryvinskyi_CategoryAvailability`, `Hryvinskyi_MegaMenuApi`, `Hryvinskyi_MegaMenu`, `Hryvinskyi_MegaMenuFrontend`
and `Hryvinskyi_MegaMenuAdminUi`. The other six (`Hryvinskyi_Base`, `Hryvinskyi_HeadTagManager`,
`Hryvinskyi_ThemeAssets`, `Hryvinskyi_AdminUi`, `Hryvinskyi_AdminSetupWizard`, `Hryvinskyi_Clock`) arrive through
Composer as requirements of those, and `setup:upgrade` enables every module the install did not list.

A package can also be required on its own — `hryvinskyi/magento2-mega-menu` without the storefront package gives a
store the menus, the versions and the commands and prints nothing — but a shop that shows a menu needs the engine,
the contracts, the storefront package and the admin package together.

A shop on a Hyvä theme installs the bridge by name; the metapackage only suggests it:

```bash
composer require hryvinskyi/magento2-mega-menu-hyva
```

See *Limits* before relying on it.

## What the install creates

`setup:upgrade` creates eight tables (*Reference → Tables*) and runs the data patch
`Hryvinskyi\CategoryAvailability\Setup\Patch\Data\QueueFirstCount`, which queues the first count of the catalogue's
figures. It changes no setting, adds no cache type and writes no menu. The four cron jobs of *Operations → Cron*
are declared by the modules and run as soon as the platform's cron reaches them.

## Verify the installation

```bash
bin/magento module:status Hryvinskyi_MegaMenu
```

Expected output:

```text
Hryvinskyi_MegaMenu : Module is enabled
```

```bash
bin/magento hryvinskyi:mega-menu:publish --help
```

Expected: the synopsis of the publish command, with its `identifier` argument and its `--note` option.

In the Admin, **Content** > **Elements** lists **Mega Menu**, and **Stores** > **Settings** > **Configuration** >
**Hryvinskyi Extensions** > **Mega Menu** opens the settings. No menu exists, so every store view still shows its
theme's own menu.

# First verified menu

This chapter takes a store from installed to one published menu on the storefront.

::: steps
1. Let the figures of the categories be counted. `setup:upgrade` queued the first count and cron does it within a
   minute; to count at once, run `bin/magento hryvinskyi:category-availability:refresh`. It prints
   `Store view <code>: <n> rows changed.` for each store view.
2. Open **Content** > **Elements** > **Mega Menu** as a user whose role holds **See the module** and **Change menus**
   (*Reference → Permissions*). Choose **New menu** (or **Start from the catalogue** on an empty page), name it
   `Main menu`, choose **The header**, tick the store views, and start from the catalogue. The page shows the
   identifier it worked out from the name: `main-menu`. The menu is a draft, and the storefront is unchanged.
3. Publish it:

   ```bash
   bin/magento hryvinskyi:mega-menu:publish main-menu
   ```

   Expected output:

   ```text
   Published version 1 of “Main menu”.
   ```
4. Open any page of a store view the menu serves. The theme's own top menu is gone, and the menu's `nav` stands in
   its place in the header. A page that was already cached shows the menu without a cache flush: the publish cleans
   the menu's cache tags.
:::

Check the markup from the shell, so the test does not depend on a browser:

```bash
curl -s https://<host>/ | grep -c 'data-mm="main-menu"'
```

`<host>` is the store view's host name. Expected: `1`. The `nav` that carries the attribute is the menu.

The most common failures of this first menu:

- The theme's own menu is still there: the menu is a draft (step 3 was not run), the menu serves no store view, or
  **Enabled** is **No** for this website.
- The bar prints but every panel is empty: **Submenus** is **When first needed** and no script started — see
  *Troubleshooting*.
- Categories are missing from the bar: they have no product a visitor can buy, and **A Link to a Category Without
  Products** is at its default **Leave it out until it has products**. Count the figures again (step 1).

# Concepts

## The model

| Term | Is |
|---|---|
| **Menu** | A named navigation with an identifier (`main-menu`), a place (`header`, or `manual` for a widget or a layout block), the store views it serves, and its Design defaults. |
| **Part** | A node of a menu's tree with an identifier that stays the same from version to version: an item, a category group, a column, a block. |
| **Version** | *Regular* (numbered, published, never edited), *draft* (the working copy, at most one per menu) or *campaign* (a named list of changes laid over the regular menu, with a start and an end). |
| **The live version** | At an instant: the campaign that started latest among those running, otherwise the regular version in effect. A campaign's end instant falls outside it. |
| **The written menu** | A menu's live tree answered from the catalogue for one store view: names, addresses, the entries of category groups, figures and pictures. It is stored, and a page prints it without asking the catalogue. |
| **Visit** | What the server knows of a page view: the customer group, the store's date and what the page is. |
| **Display rule** | A condition over a visit, on a part. A part whose rule fails is not written into the page at all, with everything inside it. |
| **Variant** | The set of parts a class of visits is not shown. Visits with the same variant share one cached copy. |

Table: The model

## Writing and caching

**A menu is written when something it shows changes, not when a page asks.** A page reads two rows of the engine's
own tables and queries nothing of the catalogue, CMS, inventory or customers. A written menu that is missing is
written by the first request that needs it, by the same writer as cron uses.

What marks a written menu stale, and how long it takes to follow:

| Change | Reaches the written menu |
|---|---|
| A menu published, placed, renamed or deleted | At once, in the same request. |
| A category, CMS page or CMS block saved, moved or deleted (*Reference → Events*) | Within two cron runs. A product save is no signal. |
| A category that became empty or stopped being empty | Within two cron runs. A change of a figure alone is no signal. |
| The module's own settings saved in the Admin, and the **Inventory**, **Catalog** and **Web** sections | Within two cron runs. The module's own section also cleans the cached pages of the saved scope at once. |
| A campaign's start or end | Within one cron run. |
| A day a display rule names | The menu's pages are cleaned within one cron run of the store's calendar reaching that day. |
| The nightly job (03:40) | Product counts, the products of products blocks and the values of filter links are worked out again. |

Table: What marks a written menu stale

Figures follow a slower rhythm than structure. Names, addresses, order and presence follow the catalogue within two
cron runs. Product counts, the products of a products block and the values of filter links are worked out whenever
a menu is written again: every night, at each publish, when a category or a CMS page or block is saved, and when a
category becomes empty or stops being empty. A product save, a price change or a stock change that leaves every
category as it was writes no menu again.

**The every-minute job does three things.** `hryvinskyi_mega_menu_tick` writes the menus that are marked stale,
switches a menu whose campaign started or ended, and cleans the pages of a menu whose display rule names a day that
has come.

> [!IMPORTANT]
> **Cron must run.** Everything that follows the catalogue and the schedule runs from cron. While cron is down the
> written menus and the figures stay as they were last written: a category that ran out of stock stays in the menu,
> and a campaign does not switch. The **Schedule** row of the settings screen shows when the engine's pass last ran.

**One writer at a time for one menu and store view.** Every writer — a publish, a placing, a switch, the scheduled
pass, the first request that finds the written menu missing — reads the shop (what is live, the catalogue, the
settings, the menu's name and Design) and stores what it made of it while it holds the turn of that pair, so of two
writes the one that read the newer state is the one kept. A writer waits at most two seconds for its turn. A writer
whose turn does not come gives up with `Hryvinskyi\MegaMenuApi\Api\Exception\MenuBeingWrittenException` and stores
nothing: the scheduled pass comes round every minute and the stale mark is still there, so the write is made then.
A page request whose turn does not come is served without the menu rather than held longer,
and the write that is going on cleans the store view's pages when it ends. A menu deleted while a writer waited is
not written: its deletion takes the written menus away and purges its pages.

**Cached pages are cleaned only when what they print changed.** After a rewrite the old and the new written menu are
compared, and the menu's cache tags are cleaned only when they differ: `mgm_<menu id>` when the bar changed,
`mgm_s_<menu id>` when the submenus changed. A write cleans the store view's `mgm_h_<store view id>` in three cases
only — the first write of that menu and store view, a menu that started or stopped having a display rule about the
page, and the removal of a written menu. A header changing hands is purged by the live change itself, before the
event is dispatched, not by a write (*Reference → Cache tags*).

## Categories without products

A category is **empty** when nothing a visitor can buy is in it or below it. `hryvinskyi/magento2-category-availability`
keeps two numbers and one mark for every store view and category, in a table of its own, so the question costs one
row and no catalogue query:

| Figure | Counts |
|---|---|
| **Listed** | The products the category's own page lists in that store view: enabled products of the store view's website, visible in **Catalog** or **Catalog, Search**, assigned to the category or, for an anchor category, to a category below it. It reads the platform's category index. |
| **In stock** | How many of those the platform's stock status of the store view's website calls salable. A product the stock holds no row for counts as out of stock; a configurable product counts as in stock while the stock status holds it salable. |
| **In stock in the branch** | Whether the category, or any category below it, has a listed product in stock. A landing category that is not an anchor keeps this mark while a subcategory has stock. |

Table: The figures of a category

A category never counted reads as 0, 0 and no stock. Nothing is counted in the request that changed the catalogue:
a change only queues what has to be counted again, and the job `hryvinskyi_category_availability_refresh` counts the
queue every minute, so a figure follows a change within two of its runs. What queues a recount:

| Trigger | What is queued |
|---|---|
| The platform's `clean_cache_by_tags` event for `cat_c_<id>`, `cat_c_p_<id>`, `cat_p_<id>`, and the bare `cat_c` and `cat_p` | A category, a product, or everything. These tags are the platform's announcement that something a visitor sees changed, so a product save and a stock change are covered. More than 1,000 products in one change is read as everything. |
| The event `store_add` | Everything, so a new store view is counted. |
| The data patch `QueueFirstCount`, run by `setup:upgrade` | Everything, so the first scheduled run fills the table. |
| The job `hryvinskyi_category_availability_nightly` (03:17) | Everything, every night. |
| `bin/magento hryvinskyi:category-availability:refresh` | Everything, counted at once. |

Table: What triggers a recount

One setting and one tree field decide what an empty category does: **A Link to a Category Without Products**
(`hryvinskyi_mega_menu/catalog/empty`) leaves out an item or a link that leads to one, with everything inside it,
and `hideEmpty` of a category group leaves the empty subcategories out of the group. Beside them, a tabbed submenu
has one tab for each active subcategory with stock in its branch, with no switch, and `count` of a category group
shows beside a category the number of products its page lists.

## Display rules

A display rule is a condition tree of `hryvinskyi/magento2-expression-tree`, stored in a part's `cond` field with
the group type `mega_menu/combine`. A group has an `aggregator` of `all` or `any`, holds conditions and groups, and
nests at most five deep. A group `all` holds when no child that answered said no; `any` holds when some child that
answered said yes; a rule with nothing to ask holds, so an empty rule lets everything through.

The facts the engine registers, with the operators each offers:

| Fact | Code | Operators | Values |
|---|---|---|---|
| Customer group | `customer_group` | `==`, `!=`, `()`, `!()` | Customer group ids |
| Date | `date` | `==`, `>=`, `<=`, `>`, `<` | The store's calendar day, `YYYY-MM-DD` |
| Page type | `page_type` | `==`, `!=`, `()`, `!()` | `home`, `category`, `product`, `cms`, `search`, `cart`, `account` |
| Category page | `category_page` | `==`, `!=`, `()`, `!()` | Category ids; it holds on that category's own page, not on a subcategory's |
| CMS page | `cms_page` | `==`, `!=`, `()`, `!()` | CMS page identifiers |

Table: Facts a display rule may ask about

A fact about the page is not given for a visit that is no page in particular, and a rule on it is passed over there.
Whether a menu's rules ask about the page decides how the menu is cached: a menu with no such rule is one cached
fragment for every page, and under Varnish an ESI include of its own.

## Theme families and script adapters

A **theme family** is a set of themes that share breakpoints and a way of running scripts. A store view's family is
the first, by `sortOrder`, whose `matches()` accepts the store view's theme. `Hryvinskyi_MegaMenuFrontend` registers
the family `standard` (admin label **Luma-based**) with `sortOrder` 1000, which matches every theme no other family
claims: breakpoints `xs` 480, `s` 640, `m` 768, `l` 1024, `xl` 1440, the bar from `m`, default adapter `requirejs`.

A **script adapter** is the script that opens and closes the menu. `Hryvinskyi_MegaMenuFrontend` registers
`requirejs` (**RequireJS (Luma)**) and `none` (**None**). The setting **Open and Close With** at `auto`
(**What the theme uses (detected)**) takes the family's default adapter.

A family is styled by a **presentation** and started by a **bootstrap**, both keyed by the family's or the adapter's
code. A family without a presentation prints no style; an adapter without a bootstrap starts no script. All four are
pools another module fills (*Recipes*).

# Recipes

## Place a menu by hand

A menu placed with `--manual`, or created as **Where I put it**, is printed where a layout block or a widget names
its identifier. The theme's own menu stays where it is.

```bash
bin/magento hryvinskyi:mega-menu:place service-links --manual
```

A layout block, in a layout file of your theme or module:

```xml {title="view/frontend/layout/default.xml"}
<referenceContainer name="footer">
    <block class="Hryvinskyi\MegaMenuFrontend\Block\Menu" name="service.links">
        <arguments>
            <argument name="menu_code" xsi:type="string">service-links</argument>
        </arguments>
    </block>
</referenceContainer>
```

A widget, in a CMS page or block, or through **Content** > **Elements** > **Widgets** (type **Mega Menu**,
parameter **Menu**):

```text
{{widget type="Hryvinskyi\MegaMenuFrontend\Block\Menu" menu_code="service-links"}}
```

Both print the menu named by `menu_code`, and only while it is live and the module is on in the store view;
otherwise they print nothing. The element ids of a print carry the block's name (`--<block name>`, with characters
outside `A-Za-z0-9_-` turned into `-`), so one menu can be printed twice on a page.

## Configure from the command line

`config:set` takes the stored value, not the label (*Reference → Settings*):

```bash
bin/magento config:set hryvinskyi_mega_menu/loading/submenus needed
bin/magento config:set hryvinskyi_mega_menu/general/enabled 0 --scope=websites --scope-code=<website code>
bin/magento cache:clean config
bin/magento cache:clean full_page
```

`<website code>` is the website's code, as **Stores** > **All Stores** shows it.

> [!WARNING]
> A setting saved with `bin/magento config:set` cleans no cached page and writes no menu again, because the platform
> fires no event for it. Clean the `full_page` cache afterwards, as above; the menus follow at the next nightly
> write or at the next publish. A setting saved in the Admin does both by itself.

Add `--lock-env` or `--lock-config` to keep a value in `app/etc/env.php` or `app/etc/config.php` instead of the
database. A locked setting is shown greyed out in the Admin, and the store admin cannot change it.

## Add a kind of block

A block stands in a column of a panel. The engine decides what it is and what it writes; the storefront package
prints it. A kind needs both halves, under the same code.

Implement `Hryvinskyi\MegaMenuApi\Api\BlockKindInterface` — `getCode()`, `check(PartInterface $part, string $path)`,
`getOptionalReferences()` and `write(PartInterface $part, WriteContextInterface $context): ?WrittenBlockInterface`
(null leaves the block out) — and register it in the engine's pool:

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Block\BlockKinds">
    <arguments>
        <argument name="kinds" xsi:type="array">
            <item name="stores" xsi:type="object">Acme\StoreLocator\Model\MegaMenu\StoresBlock</item>
        </argument>
    </arguments>
</type>
```

Then register the renderer in the storefront package's pool. A renderer implements
`Hryvinskyi\MegaMenuFrontend\Api\BlockRendererInterface` (`getKind()`, `getTemplate()`, `variesByCustomer()`), or is
a virtual type of `ViewModel\Block\TemplateBlockRenderer`, whose constructor takes `kind` and `template`:

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenuFrontend\Model\Render\BlockRenderers">
    <arguments>
        <argument name="renderers" xsi:type="array">
            <item name="stores" xsi:type="object">AcmeStoreLocatorMegaMenuBlockRenderer</item>
        </argument>
    </arguments>
</type>
<virtualType name="AcmeStoreLocatorMegaMenuBlockRenderer"
             type="Hryvinskyi\MegaMenuFrontend\ViewModel\Block\TemplateBlockRenderer">
    <arguments>
        <argument name="kind" xsi:type="string">stores</argument>
        <argument name="template" xsi:type="string">Acme_StoreLocator::mega-menu/block/stores.phtml</argument>
    </arguments>
</virtualType>
```

The template receives three variables:

- `$view` — `Hryvinskyi\MegaMenuFrontend\Api\BlockViewInterface`: `getMenu()`, `getStoreId()`,
  `getBlockName(WrittenBlockInterface $block)`, `getLinkClasses(WrittenLinkInterface $link)`,
  `getAllText(WrittenEntryInterface $entry)`, `getPicture(WrittenPictureInterface $picture)`,
  `getPictureAttributes(string $url, string $url2x, int $width, int $height, string $alt)` and
  `renderPicture(array $attributes)`;
- `$part` — `Hryvinskyi\MegaMenuApi\Api\Data\Written\WrittenBlockInterface`, the written block;
- `$renderer` — the renderer itself, which prepares whatever its template needs beyond the written block.

The template prints its own heading, and prints nothing to leave the block out with its wrapper.
`variesByCustomer()` is true for a block whose content the customer group or the currency changes; it adds the
visitor's vary string to the cache key.

## Add a kind of submenu

A submenu kind is printed by a member of `SubmenuRenderers`, keyed by the kind. A renderer implements
`Hryvinskyi\MegaMenuFrontend\Api\SubmenuRendererInterface` (`getKind()`, `getTemplate()`,
`getPanelClasses(WrittenSubmenuInterface $submenu)`), or is a virtual type of
`Model\Render\Submenu\TemplateSubmenuRenderer`, whose constructor takes `kind`, `template` and `panelClasses`:

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenuFrontend\Model\Render\SubmenuRenderers">
    <arguments>
        <argument name="renderers" xsi:type="array">
            <item name="carousel" xsi:type="object">AcmeMegaMenuCarouselRenderer</item>
        </argument>
    </arguments>
</type>
<virtualType name="AcmeMegaMenuCarouselRenderer"
             type="Hryvinskyi\MegaMenuFrontend\Model\Render\Submenu\TemplateSubmenuRenderer">
    <arguments>
        <argument name="kind" xsi:type="string">carousel</argument>
        <argument name="template" xsi:type="string">Acme_MegaMenuCarousel::submenu/carousel.phtml</argument>
        <argument name="panelClasses" xsi:type="string">mm__panel--carousel</argument>
    </arguments>
</virtualType>
```

The panel, its control and its head are printed for every kind; the template prints what stands inside the panel,
from three variables:

- `$view` — `Api\SubmenuViewInterface`: `renderColumns(array $columns)`, `getTabId(WrittenTabInterface $tab)` and
  `getTabPanelId(WrittenTabInterface $tab)`;
- `$entry` — `Hryvinskyi\MegaMenuApi\Api\Data\Written\WrittenEntryInterface`, the entry whose submenu it prints;
- `$entries` — `Api\EntryListInterface`: `render(WrittenEntryInterface $entry)`, for a submenu that holds entries as
  a dropdown does. An entry printed with it carries the same item, control and panel as an entry of the bar, so a
  submenu inside a submenu is printed to any depth.

A submenu kind with no renderer prints its control and a panel holding only its head.

## Add a kind of reference

A reference is any `link`, `root`, `src` or `cat` field of the tree; its `k` names the kind. Implement
`Hryvinskyi\MegaMenuApi\Api\LinkKindInterface`, which adds `getCode()` to three roles — `check()` of
`Reference\ReferenceCheckInterface` (what the tree parser asks), `resolve()` of
`Reference\ReferenceResolverInterface` (what the reference is in one store view, which is what writing a menu
needs), and `export()`, `import()`, `nameOf()`, `addressOf()` of `Reference\PortableReferenceInterface` (how it
travels to another shop):

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Reference\LinkKinds">
    <arguments>
        <argument name="kinds" xsi:type="array">
            <item name="brand" xsi:type="object">Acme\Brands\Model\MegaMenu\BrandLinkKind</item>
        </argument>
    </arguments>
</type>
```

The engine's own six kinds (`cat`, `cms`, `url`, `none`, `root`, `tab`) are registered in exactly this shape.

## Add a theme family

Implement `Hryvinskyi\MegaMenuApi\Api\Storefront\ThemeFamilyInterface` — `getCode()`, `getLabel()`,
`matches(ThemeInterface $theme)`, `getBreakpoints()`, `getBarFrom()`, `getDefaultAdapter()` — or make a virtual type
of `Hryvinskyi\MegaMenuFrontend\Model\Storefront\FallbackThemeFamily`, whose constructor takes `code`, `label`,
`breakpoints`, `barFrom` and `defaultAdapter` and which matches every theme. A family of specific themes takes a
`sortOrder` below 1000, so it is asked before the family that claims the rest. This is how the `standard` family is
registered:

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Storefront\ThemeFamilies">
    <arguments>
        <argument name="families" xsi:type="array">
            <item name="standard" xsi:type="object" sortOrder="1000">HryvinskyiMegaMenuStandardFamily</item>
        </argument>
    </arguments>
</type>
<virtualType name="HryvinskyiMegaMenuStandardFamily"
             type="Hryvinskyi\MegaMenuFrontend\Model\Storefront\FallbackThemeFamily">
    <arguments>
        <argument name="code" xsi:type="string">standard</argument>
        <argument name="label" xsi:type="string" translate="true">Luma-based</argument>
        <argument name="breakpoints" xsi:type="array">
            <item name="xs" xsi:type="number">480</item>
            <item name="s" xsi:type="number">640</item>
            <item name="m" xsi:type="number">768</item>
            <item name="l" xsi:type="number">1024</item>
            <item name="xl" xsi:type="number">1440</item>
        </argument>
        <argument name="barFrom" xsi:type="string">m</argument>
        <argument name="defaultAdapter" xsi:type="string">requirejs</argument>
    </arguments>
</virtualType>
```

A family also needs a presentation, keyed by its code, or its menu prints no style.
`Hryvinskyi\MegaMenuFrontend\Api\FamilyPresentationInterface` is `ownsDrawer()`,
`getCriticalStyle(string $barFrom)` and `getStylesheet()`;
`Model\Render\ConfiguredFamilyPresentation` takes `ownsDrawer`, `criticalStyle` and `stylesheet`, with `{bar}` in the
critical-style asset id where the breakpoint's name goes. `ownsDrawer` true means the theme brings its own button
and drawer, so the menu prints no burger of its own.

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenuFrontend\Model\Render\FamilyPresentations">
    <arguments>
        <argument name="presentations" xsi:type="array">
            <item name="standard" xsi:type="object">HryvinskyiMegaMenuStandardPresentation</item>
        </argument>
    </arguments>
</type>
<virtualType name="HryvinskyiMegaMenuStandardPresentation"
             type="Hryvinskyi\MegaMenuFrontend\Model\Render\ConfiguredFamilyPresentation">
    <arguments>
        <argument name="ownsDrawer" xsi:type="boolean">true</argument>
        <argument name="criticalStyle" xsi:type="string">Hryvinskyi_MegaMenuFrontend::css/standard/critical-{bar}.css</argument>
        <argument name="stylesheet" xsi:type="string">Hryvinskyi_MegaMenuFrontend::css/standard/menu.css</argument>
    </arguments>
</virtualType>
```

Generate the family's stylesheets for its own widths with the storefront package's style tool, in the registering
module's own build. Run it from `app/code/Hryvinskyi/MegaMenuFrontend/frontend/storefront` (Node 22.15 or later):

```bash {title="Run in frontend/storefront of the storefront package"}
node tools/build-styles.mjs --breakpoints sm=640,md=768,lg=1024 --out <directory> --add-critical <file.css> --add-full <file.css>
```

`<directory>` is where `critical-<breakpoint>.css` and `menu.css` are written; `--add-critical` and `--add-full`
each take a file whose rules — what the family's header needs, for instance — are written after the menu's.

## Add a script adapter

Register the adapter in the engine's registry and its bootstrap in the storefront package's pool, under the same
code. `Hryvinskyi\MegaMenuApi\Api\Storefront\ScriptAdapterInterface` is `getCode()` and `getLabel()`;
`Hryvinskyi\MegaMenuFrontend\Model\Storefront\ConfiguredScriptAdapter` takes `code` and `label`. A bootstrap
implements `Hryvinskyi\MegaMenuFrontend\Api\AdapterBootstrapInterface` — `getTemplate()` (the template printed right
after the `nav`; an empty string starts nothing) and `getRootAttributes()` (attributes added to the `nav`; only
plain attribute names are let through, never `class`, `aria-label`, `data-mm` or `data-mm-*`) — or is a virtual type
of `Model\Render\TemplateAdapterBootstrap`, whose constructor takes `template` and `rootAttributes`:

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Storefront\ScriptAdapters">
    <arguments>
        <argument name="adapters" xsi:type="array">
            <item name="requirejs" xsi:type="object">HryvinskyiMegaMenuRequireJsAdapter</item>
        </argument>
    </arguments>
</type>
<virtualType name="HryvinskyiMegaMenuRequireJsAdapter"
             type="Hryvinskyi\MegaMenuFrontend\Model\Storefront\ConfiguredScriptAdapter">
    <arguments>
        <argument name="code" xsi:type="string">requirejs</argument>
        <argument name="label" xsi:type="string" translate="true">RequireJS (Luma)</argument>
    </arguments>
</virtualType>
<type name="Hryvinskyi\MegaMenuFrontend\Model\Render\AdapterBootstraps">
    <arguments>
        <argument name="bootstraps" xsi:type="array">
            <item name="requirejs" xsi:type="object">HryvinskyiMegaMenuRequireJsBootstrap</item>
        </argument>
    </arguments>
</type>
<virtualType name="HryvinskyiMegaMenuRequireJsBootstrap"
             type="Hryvinskyi\MegaMenuFrontend\Model\Render\TemplateAdapterBootstrap">
    <arguments>
        <argument name="template" xsi:type="string">Hryvinskyi_MegaMenuFrontend::adapter/requirejs.phtml</argument>
    </arguments>
</virtualType>
```

The bootstrap's template receives one variable, `$view` (`Hryvinskyi\MegaMenuFrontend\Api\ScriptStartInterface`):
`getMenuCode()`, the identifier the `nav` carries as `data-mm`, and `getScriptInit(string $component)`, the JSON of
an init block of the platform's script library that starts the module `$component` on this menu's `nav`. A bootstrap
whose template needs neither reads nothing.

The template starts the core on the `nav`. The core is `Hryvinskyi_MegaMenuFrontend::js/core.js`: a module with no
dependency, whose value is `{start}` where a module loader is present and `window.hryvinskyiMegaMenu` otherwise.

- `start(nav, hooks?)` returns `{stop(), setDrawer(open)}`. An adapter whose theme owns the drawer calls
  `setDrawer`. The hook `submenusInserted(panels)` is told of the panels filled by submenus that arrived after the
  page.
- Any script may dispatch the event `mm:load` on the `nav` to have the submenus asked for at once; it is ignored
  until the core has started, which the attribute `data-mm-ready` tells. The event `mm:loaded` on the `nav` carries
  the filled panels in `detail.panels`.
- `data-mm-drawer="open"` is on the `nav` while the drawer is open, and `data-mm-open` is on every item of the open
  chain.

## Add a fact a display rule can ask about

Implement `Hryvinskyi\MegaMenuApi\Api\VisitFactInterface`: `getCode()`, `getLabel()`, `isAboutPage()`,
`getOperators()` (the operator codes a rule may use on it) and `valuesFor(VisitInterface $visit): ?array` (the
values of the fact for one visit, or null when the fact is not given for it). Register it in the engine's pool:

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Visit\VisitFacts">
    <arguments>
        <argument name="facts" xsi:type="array">
            <item name="loyalty_tier" xsi:type="object">Acme\Loyalty\Model\MegaMenu\LoyaltyTierFact</item>
        </argument>
    </arguments>
</type>
```

`isAboutPage()` decides how a menu that uses the fact is cached: a fact about the page makes the menu part of each
page, while a menu whose facts are all about the visitor is one cached fragment of its own.

A new page type needs no class. It is a virtual type of `Hryvinskyi\MegaMenu\Model\Visit\PageType`, whose
constructor takes `code`, `label`, `actions` (the full action names that show it) and `prefixes` (the beginnings of
full action names that show it; this is how `account` covers every `customer_account_*` action). The first type that
covers a page's full action name wins.

```xml {title="etc/di.xml"}
<virtualType name="AcmeMegaMenuBlogPageType" type="Hryvinskyi\MegaMenu\Model\Visit\PageType">
    <arguments>
        <argument name="code" xsi:type="string">blog</argument>
        <argument name="label" xsi:type="string" translate="true">Blog</argument>
        <argument name="prefixes" xsi:type="array">
            <item name="blog" xsi:type="string">blog_</item>
        </argument>
    </arguments>
</virtualType>
<type name="Hryvinskyi\MegaMenu\Model\Visit\PageTypes">
    <arguments>
        <argument name="types" xsi:type="array">
            <item name="blog" xsi:type="object">AcmeMegaMenuBlogPageType</item>
        </argument>
    </arguments>
</type>
```

## Add a way of choosing the products of a products block

Implement `Hryvinskyi\MegaMenuApi\Api\ProductSourceInterface` — `getCode()`, `getLabel()` and
`productIds(WriteContextInterface $context, int $categoryId, int $limit)`, which answers up to `$limit` product ids
of a category, best first — and register it. The code is what a `products` block's `src` field names; the engine
registers `new` (**Newest first**), `sale` (**On sale**) and `best` (**Best sellers**) in this shape.

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Product\Source\ProductSources">
    <arguments>
        <argument name="sources" xsi:type="array">
            <item name="hand_picked" xsi:type="object">Acme\Picks\Model\MegaMenu\HandPicked</item>
        </argument>
    </arguments>
</type>
```

## Add a seed for a new menu

A seed is what a new menu's draft starts from. Implement `Hryvinskyi\MegaMenuApi\Api\MenuSeedInterface` —
`getCode()`, `getLabel()` and `seed(NewMenuInterface $newMenu): TreeInterface` — and register it with a `sortOrder`,
which is the order the Admin offers the seeds in. The engine registers `catalogue`, `copy` and `empty`.

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Menu\Seed\MenuSeeds">
    <arguments>
        <argument name="seeds" xsi:type="array">
            <item name="brands" xsi:type="object" sortOrder="40">Acme\Brands\Model\MegaMenu\BrandsSeed</item>
        </argument>
    </arguments>
</type>
```

> [!IMPORTANT]
> Add to any of these pools only in your module's **global** `etc/di.xml`. An area `di.xml` that names the argument
> replaces the whole list in that area instead of adding to it.

**What the item name has to be** differs by pool, and `setup:di:compile` stays green either way, so a wrong name
shows only as a member that is never reached.

| Pool | Found by | So the item name |
|---|---|---|
| `LinkKinds`, `BlockKinds`, `ProductSources`, `VisitFacts`, `PageTypes`, `ScriptAdapters` | the member's own `getCode()` | is free; it only lets another module replace or remove the item |
| `BlockRenderers`, `SubmenuRenderers` | the member's own `getKind()` | is free, as above |
| `FamilyPresentations` | the item name, read as the family's code | **must be the family's code** |
| `AdapterBootstraps` | the item name, read as the adapter's code | **must be the adapter's code** |
| `ChangeListenerPool` | the item name, which only names the listener | is free |
| `ThemeFamilies`, `MenuSeeds` | nothing: the whole list is walked in `sortOrder` order | is free; the `sortOrder` decides which family is asked first and in which order the seeds are offered |

Table: What a pool finds a member by

## Be told that a menu went live

Listen for the event `hryvinskyi_mega_menu_live_changed`, fired after a commit when a live menu is published,
placed, renamed or deleted, or when a campaign of a live menu is saved or deleted:

```xml {title="etc/events.xml"}
<event name="hryvinskyi_mega_menu_live_changed">
    <observer name="acme_cdn_purge" instance="Acme\Cdn\Observer\PurgeMenuPages"/>
</event>
```

The event carries `menu_id`, `reason` (`published`, `placed`, `renamed`, `deleted`, `switched`) and `store_ids`,
the store views whose header changed hands. Treat a reason your listener does not know as "something of this menu
changed": the list grows with the versions the engine learns to switch between.

## Move menus between shops

Export writes a JSON file of the menus, with their regular version and their campaigns. The Admin's **Export**
downloads `<identifier>-<host>.json` and **Export all** downloads `mega-menu-<host>.json`, where `<host>` is the
host of the default store view's address with every character outside `A-Za-z0-9-` turned into `-`, so the host
`shop.example` gives `main-menu-shop-example.json`. Import is the console command or the Admin's **Import** drawer:

```bash
bin/magento hryvinskyi:mega-menu:import var/export/main-menu-shop-example.json
bin/magento hryvinskyi:mega-menu:import var/export/main-menu-shop-example.json --keep-missing-as-address
```

Every menu of the file arrives as a draft named "‹name› (imported)", with the next free identifier, the file's place
and Design, and no store view. Nothing becomes live and no page is purged. The command prints one line per menu
(`“<name>” (<identifier>): <n> versions, <n> links`) and one line per missing link.

**The choice an import offers.** A link to a category or a CMS page this shop does not have is left out with
everything inside it, or — with `--keep-missing-as-address`, or **Keep as an address** in the drawer — kept as the
address the file gives, where a field can hold an address. One choice covers every missing link of the file.

**What an import refuses.** A file whose first member is not `mega_menu_export` is refused as not a menu export,
naming the member it starts with, and nothing is written. A file with a fault inside is refused with the place of
the fault (`menus[0].regular.kids[2].k`). The limits are in *Reference → The export file*.

# The storefront

## How a menu is printed

A store view whose header holds a live menu gets the layout handle `hryvinskyi_mega_menu_header`, added by
`Hryvinskyi\MegaMenuFrontend\Observer\PlaceHeaderMenu` on `layout_load_before`. The handle removes the block
`catalog.topnav`, so the theme's category tree is never loaded, and puts
`Hryvinskyi\MegaMenuFrontend\Block\Menu` first in the block `store.menu`. Every page of the store view also carries
the store view's header cache tag through `Block\HeaderTag`, which prints nothing itself.

`menu.phtml` prints this `nav` for a menu `main-menu` on a theme of the standard family. Right before it comes the
critical style, and right after it the stylesheet link, when the print links it itself, and what starts the script
adapter.

```html
<nav class="mm mm--align-center mm--caps mm--bar-m" aria-label="Main menu" data-mm="main-menu"
     data-mm-trigger="hover" data-mm-mobile="drill" data-mm-anim="fade">
  <script type="application/json" data-mm-config>{"hoverDelay":150,"barFrom":768,"submenus":null}</script>
  <ul class="mm__bar" id="mm-main-menu-bar">
    <li class="mm__item" data-mm-part="i_women" data-mm-key="i_women">
      <a class="mm__link" href="…" data-mm-target="c2">Women</a>
      <button type="button" class="mm__toggle" aria-expanded="false" aria-controls="mm-main-menu-p-i_women">
        <span class="mm__sr" data-mm-show="Show Women submenu" data-mm-hide="Hide Women submenu">Show Women submenu</span>
      </button>
      <div class="mm__panel mm__panel--mega" id="mm-main-menu-p-i_women" data-mm-panel>…</div>
    </li>
  </ul>
</nav>
```

A theme that overrides `menu.phtml` reads two things from the block:

- `getNav()` — `ViewModel\MenuNav`: the `nav` itself. `getName()`, `getMenuCode()`, `getClasses()`, `getTrigger()`,
  `getMobile()`, `getAnimation()`, `getConfig()`, `hasBurger()`, `getBarId()`, `getRootAttributes()`,
  `renderCriticalStyle()`, `renderStylesheet()`, `renderBootstrap()` and `getScriptInit($component)`.
- `getEntries()` — `ViewModel\MenuEntries`: one entry of the bar with everything inside it. `getEntries()`,
  `render($entry)`, `getItemClasses($entry)`, `getLinkClasses($link)`, `opensOnClick()`, `hasEmptyPanels()`,
  `getPanelId($entry)`, `getPanelClasses($entry)`, `renderPanelContent($entry)`, `getShowText($entry)`,
  `getHideText($entry)` and `getAllText($entry)`.

Each of them is null when there is nothing to print, and the template returns. The block that answers submenus asked
for apart offers `getEntries()` alone, and `submenus.phtml` prints each entry's panel content with it.

A template inside the menu receives one of the four published view contracts of
`Hryvinskyi\MegaMenuFrontend\Api`, by the kind of thing it prints: `BlockViewInterface` in a block's template,
`SubmenuViewInterface` in a submenu's template, `EntryListInterface` for a submenu that holds entries, and
`ScriptStartInterface` in an adapter's bootstrap template. Their methods are listed with the recipe that uses each.

## The markup contract

The markup and the class names are a contract a theme may rely on; the styles are not.

- The shape of the menu: `mm`, `mm__bar`, `mm__item` (`--hl` for a highlighted item), `mm__link` (`--toggle` when
  the item's title is its own control, `--ext` for a link that leads outside the shop), `mm__toggle`, `mm__sr`,
  `mm__panel` (`--drop`, `--mega`, `--full`, `--tabs`), `mm__head`, `mm__list`, `mm__cols`, `mm__col`,
  `mm__tabs`, `mm__tabitem`, `mm__tab`, `mm__tabpanel`, `mm__count`, `mm__badge`, `mm__all` (`--self`), `mm__back`,
  `mm__more`, and `mm__burger` for the menu's own button, printed only for a theme family whose presentation brings
  no drawer of its own.
- Inside a block: `mm__block` (`--cats`, `--links`, `--banner`, `--cms`, `--filter`, `--products`), `mm__heading`,
  `mm__title`, `mm__links`, `mm__tiles`, `mm__swatch`, `mm__banner`, `mm__kicker`, `mm__cta`, `mm__cms`,
  `mm__products`, `mm__product`, `mm__card`, `mm__name`, `mm__price`.
- A column carries `mm-w-<n>` and `mm-w-<breakpoint>-<n>`; a column, a block or an item carries
  `mm-hide-<breakpoint>`, named with the breakpoints of the store view's theme family. `mm--bar-<breakpoint>` on the
  `nav` names the breakpoint the bar starts at.
- Each item of the bar is a link and, when it opens a submenu, a button named **Show ‹title› submenu**
  (**Hide ‹title› submenu** while it is open) that carries `aria-expanded` and names the panel it controls. No
  element has a menu role. A link to the page being viewed carries `aria-current="page"`; a link that leads outside
  the shop carries `rel="external noopener"`.
- A link names what it leads to in `data-mm-target` (`c<category id>` or `p<CMS page identifier>`), so the link to
  the page being viewed can be marked in a copy printed once for every page.
- Every closed panel is `display: none`, so a picture marked for lazy loading is not requested until its panel
  opens, and an opening moves nothing on the page.
- A picture is `<img src srcset="… 2x" width height alt loading="lazy" decoding="async">`; `loading="lazy"` follows
  **Pictures in a Panel**.
- Everything a person typed — a title, a badge, a heading — is escaped and printed as text. The one value printed as
  it is, is a CMS block's content: it is HTML by design, the shop has already put it through the CMS filter that
  resolves its directives and widgets, and only someone allowed to edit CMS blocks can put anything in it.
- A product's price is printed by the platform's own price renderer, so it agrees with the rest of the shop. The
  product card's picture is the image id `hryvinskyi_mega_menu_product` (240 × 300 of `small_image`, declared in the
  storefront package's `etc/view.xml`), which a theme changes as it changes any product image.

## Restyle it in a theme

A theme restyles the menu by setting custom properties on `.mm`, not by overriding selectors. None of the defaults
carries weight: the first five below are declared under `:where(.mm)` in the critical style, and the rest are
`var()` fallbacks at the point of use. The critical style's properties:

| Property | Default | Sets |
|---|---|---|
| `--mm-ink` | `#333` | The text colour |
| `--mm-hl` | `#c4281c` | The colour of a highlighted item |
| `--mm-max-width` | `1280px` | The width of the bar's content |
| `--mm-gutter` | `20px` | The side padding |
| `--mm-row-height` | `52px` | The height of a row in the drawer |
| `--mm-bar-ink` | `--mm-ink` | The colour of the bar's links |
| `--mm-bar-height` | `48px` | The height of the bar |
| `--mm-bar-size` | `14px` | The type size of the bar's links |
| `--mm-bar-caps-size` | `12.5px` | The type size when the bar is in capitals |
| `--mm-bar-weight` | `600` | The type weight of the bar's links |
| `--mm-bar-gap` | `28px` | The gap between the bar's items |

Table: Custom properties of the critical style

The full stylesheet adds `--mm-soft` (`#6d6d6d`), `--mm-line` (`#d1d1d1`), `--mm-panel-bg` (`#fff`), `--mm-shadow`,
`--mm-scrim`, `--mm-z` (`100`), `--mm-focus` (`currentColor`), `--mm-heading-font` (`inherit`),
`--mm-drawer-panel-bg`, `--mm-wait` and `--mm-wait-height` (the placeholder of an empty panel opened before its
content arrived) and `--mm-drawer-top` (where the menu's own drawer starts, `0`). A single item takes
`--mm-item-ink`, which the full stylesheet declares as `var(--mm-hl)`. `--mm-shown` (`block` or `grid`) is the
menu's own: it carries how a panel is laid out when it opens, and a theme has no reason to set it.

There is one full stylesheet per theme family and one small critical style per breakpoint a bar may start at, so the
page links nothing that depends on a menu's own Design. The critical style holds what the first paint needs — the
bar's box and the type of its links — so nothing moves when the full sheet arrives. The header's menu gets its
stylesheet link at the end of the body, where it holds back no paint; a menu placed by hand prints the link right
after its `nav`.

## Where the bar starts

**On a theme of the standard family the bar starts at 768 pixels (`m`)**, which is where such themes switch between
their drawer and a bar. A menu whose Design names another breakpoint is shown as a list in the header's strip
between 768 pixels and that width: following the menu's own breakpoint would mean copying the theme's drawer styles.
Below the width at which the menu becomes a bar, the menu is a list in a drawer, which either slides to a screen of
its own for each submenu (with a way back and a first link **All ‹title›**) or unfolds in place.

The adapter of the standard family drives the theme's phone drawer only for a menu that stands inside it
(`nav.closest('.nav-sections')`); a menu placed by hand elsewhere on the page is opened by the core alone. That
adapter also takes the theme's `aria-hidden` mark off the block of sections while the menu is a bar, and puts it
back when the menu is the drawer again, so a screen reader reaches the menu on a wide screen.

With the adapter **None** nothing starts: the menu still opens on hover and on focus by CSS alone, but nothing opens
the theme's phone drawer, because the script that did so left with the theme's own menu. **None** is for a theme
whose developer starts the menu's script in another way.

## The submenus endpoint

**With the page** (the default) every link of every submenu is in the page's HTML: the first opening is instant and
every page is heavier. **When first needed** leaves the panels empty (`data-mm-panel data-mm-empty`) and the menu's
configuration names the address the submenus are asked from. They arrive in one cached answer when the pointer first
enters the bar, the focus enters it, the menu button or the theme's own drawer opens the menu, a submenu's control is
used before they arrived, the page has been idle after it loaded, or a script dispatches `mm:load` on the `nav`.

- **The address** is `mega_menu/submenus/index/` with the query `menu=<identifier>`, plus `print=<name>` for a menu
  placed by hand, `type`, `category` and `cms` for a menu whose display rules ask about the page, and `sig`.
- It answers GET only, with `X-Robots-Tag: noindex`. An unknown menu, a menu not written for the store view, and a
  store view with the module off get a bare 404 that is not cached. Asking for it writes no menu and cleans no page.
  A parameter the address does not know is not read and changes nothing in the answer.
- Any other method never reaches the action: the platform refuses it and forwards to `noroute`, so the visitor gets
  the storefront's own themed 404 page.

**The facts a page writes into the address are signed, and the signature is checked before anything is read.** The
page signs the menu identifier, the print name and the page facts with the installation's encryption key
(`Magento\Framework\Encryption\EncryptorInterface::hash()`), under their own names and in one order, so a signature
belongs to one set of values. The answer compares the signature in constant time before it looks for a menu. An
address whose values were changed afterwards, or that carries no signature, **gets the same bare 404 as an unknown
menu, and costs one hash**. Without that check, anyone could ask for an endless number of addresses that differ only
in the print name or the category id, and each would get a render of its own and a copy of its own in the block
cache. What a signed address holds is read strictly besides: a menu identifier, a print name or a page fact in a
form no page writes is never taken for one. The signature covers the five facts the address knows and nothing else,
so an address that carries an extra, unknown parameter still verifies; the answer ignores it, and only the page
cache, whose identifier holds the whole query, keeps a copy of its own for it.

> [!CAUTION]
> **After `bin/magento encryption:key:change`, flush the caches.** Addresses on pages printed before the change
> carry a signature made with the old key, which does not verify against the new one. Run `bin/magento cache:flush`
> so the pages and blocks are printed again. Until they are, a visitor who heads for the menu finds its panels
> staying empty: every item's own link still leads to its page, and nothing else on the page is affected.

The browser keeps the answer for five minutes, in the tab's session storage, so a change inside a submenu can take
that long to reach a visitor who already opened the menu. After five minutes, or for another customer group, the
submenus are asked for again.

**Which way is used.** A menu whose Design names its own way uses it whatever the setting says; otherwise the
setting decides. A menu with no submenu in its bar, and a store view whose script adapter starts no script
(**None**), always get the submenus with the page.

> [!WARNING]
> **When first needed** keeps the links of the submenus out of the page's HTML. A visitor whose browser runs no
> script, and a search engine that runs none, get the links of the bar only. That is the price of the lighter page.

## Caching

- **The printed menu** is kept in the block cache for one day, under a key made of the menu, the store view, the
  menu's revision, the visitor's variant, the theme, how submenus are delivered, the pictures setting, the script
  adapter, the hover delay, the breakpoint and the suffix of the print's element ids. The visitor's vary string
  (customer group and currency) is added when the menu holds a block whose content depends on who is looking: a
  products block, which prints prices, and a CMS block, whose content can hold any widget.
- **Tags.** The bar carries `mgm_<menu id>` and the store view's `mgm_h_<store view id>`. With submenus printed with
  the page it also carries `mgm_s_<menu id>` and the cache tags of the blocks in them: a CMS block's, and, for a
  products block, `cat_p_<product id>` for each product shown and the bare `cat_p`. With **When first needed** the
  page carries the bar's tags only, and the submenus' answer carries the submenus' and the blocks' tags.
- **A menu with a products block** prints prices, so its cached copy is kept per customer group and currency, and
  every page that prints the block carries the tags of the products shown. The bare `cat_p`, which the platform
  cleans when every product may have changed (a full price reindex, a catalogue price rule), then rebuilds every
  page of the store view that prints the menu. **Under the built-in page cache, choose When first needed for such a
  menu**: only the submenus' own request carries those tags, so a product change cleans no page.
- **Under Varnish** the header's menu, when none of its rules asks about the page, is a fragment of its own (one
  day, included by ESI): the page carries the include and none of the menu's tags, and a publish rebuilds the
  fragment and no page. A menu with a rule about the page is written into each page instead, and the page carries
  the menu's tags.

# Operations

## Cron

Four jobs, all in the cron group `default`. **The platform's cron must run every minute.**

| Job | Schedule | Does |
|---|---|---|
| `hryvinskyi_mega_menu_tick` | `* * * * *` | The engine's pass: see *Writing and caching*. |
| `hryvinskyi_mega_menu_nightly` | `40 3 * * *` | Marks every menu for a rewrite, so figures are worked out again. |
| `hryvinskyi_category_availability_refresh` | `* * * * *` | Counts the categories that are queued. A run ends at once when another refresh is running or nothing is queued, and writes nothing when no figure changed. |
| `hryvinskyi_category_availability_nightly` | `17 3 * * *` | Queues a count of every category. |

Table: Cron jobs

To check that a job runs, read its last runs from the store's own database:

```sql {title="Run on the store's database"}
SELECT status, scheduled_at, executed_at FROM cron_schedule
WHERE job_code = 'hryvinskyi_mega_menu_tick' ORDER BY scheduled_at DESC LIMIT 5;
```

A `success` row every minute is what a healthy install shows. The **Schedule** row of the settings screen reports
the same fact from `Hryvinskyi\MegaMenuApi\Api\ScheduledWorkInterface::lastRunAt()`, with what switches next.

## Deploys

- **`bin/magento setup:di:compile`** compiles the family's wiring: the virtual types of the theme families, script
  adapters, presentations, bootstraps, block renderers, submenu renderers and page types, and the generated
  factories the code injects. It is the build step that proves the wiring: a pool item that names a class which does
  not exist, or a virtual type whose argument the constructor does not take, fails here rather than on a page.
  Run it after adding anything of *Recipes*.
- **`bin/magento setup:static-content:deploy -f`** publishes the storefront files of
  `Hryvinskyi_MegaMenuFrontend` — `js/core.js`, `js/adapter/requirejs.js`, `js/breadcrumbs-mixin.js`,
  `css/standard/menu.css` and the five `css/standard/critical-*.css` — the Admin package's
  `js/admin-pages/menus.js`, `css/admin-pages.css` and `css/settings.css`, and, where the bridge is installed,
  `Hryvinskyi_MegaMenuHyva`'s `js/alpine.js` and `css/hyva/*.css`.
- Run both after every upgrade, in production mode, then `bin/magento cache:flush`.

## What the menu costs a page

Measured on a development copy in developer mode, with the built-in page cache on Redis: the median of seven runs,
first byte by `curl` from the host, and layout shift and largest contentful paint in Chrome at 1280 × 720 with a
fresh profile. The figures compare the three ways with each other; they are not absolute.

| Way | Page | First byte, cold | Cold, block cache off | Warm | HTML | Gzipped | Links in the menu | Layout shift | Largest paint |
|---|---|---|---|---|---|---|---|---|---|
| Module off | Home | 174 ms | 205 ms | 67 ms | 106.9 KB | 18.4 KB | 29 (the theme's own) | 0.0009 | 196 ms |
| Module off | Category | 312 ms | 354 ms | 68 ms | 276.5 KB | 29.2 KB | 29 | 0.0771 | 180 ms |
| Submenus with the page | Home | 169 ms | 217 ms | 67 ms | 125.4 KB | 21.8 KB | 40 | 0.0009 | 140 ms |
| Submenus with the page | Category | 304 ms | 369 ms | 73 ms | 295.0 KB | 32.7 KB | 40 | 0.0768 | 168 ms |
| Submenus when first needed | Home | 188 ms | 183 ms | 69 ms | 107.8 KB | 19.2 KB | 5 | 0.0009 | 144 ms |
| Submenus when first needed | Category | 257 ms | 307 ms | 70 ms | 277.4 KB | 30.1 KB | 5 | 0.0768 | 216 ms |

Table: What the menu costs a page

What the numbers say, for the small sample menu they were taken with:

- A page served from the page cache costs the same whichever way is chosen, about 67 ms.
- On a cold page the menu adds no first-byte time beyond that machine's noise, with or without the block cache.
- Submenus in the page cost about 18.5 KB of HTML (3.4 KB gzipped) and eleven more links. **When first needed** cuts
  that to about 0.9 KB (0.8 KB gzipped) and five bar links, and the rest arrives in one request.
- Either way the page loads the menu's own three files, about 10 KB over the wire in that run. Their sizes on disk
  and gzipped are in *Reference → Files the storefront loads*; what a shop sends depends on the encoding its web
  server negotiates.
- Layout shift is the same as with the module switched off — the shop's own 0.0009 on the home page and 0.077 on a
  category page — and no shift entry has a source inside the menu or the main content.

## Logs

The family keeps no log of requests. While **Log Publishing and Switching** is **Yes**, each publish and each
scheduled switch is written to `var/log/mega_menu.log`, with the cache tags it cleaned. A banner whose source file
the platform's image adapter cannot open is left out of the written menu and logged there. Exceptions go where the
platform puts them: `var/log/exception.log` and `var/log/system.log`.

# Reference

## Settings

All in **Stores** > **Settings** > **Configuration** > **Hryvinskyi Extensions** > **Mega Menu**, section
`hryvinskyi_mega_menu`. `bin/magento config:set` takes the stored value, not the label.

| Setting | Path | Scope | Default | Effect |
|---|---|---|---|---|
| **Enabled** | `hryvinskyi_mega_menu/general/enabled` | Global, Website | `1` (**Yes**) | `0` puts the theme's own menu back in the scope with the next page and prints nothing for a menu placed by hand. Menus, versions and schedules are kept. |
| **Open and Close With** | `hryvinskyi_mega_menu/general/adapter` | Global, Website, Store view | `auto` (**What the theme uses (detected)**) | The script that opens and closes the menu; the options are the registered script adapters. `auto` takes the default adapter of the store view's theme family. |
| **Respect “Include in Menu”** | `hryvinskyi_mega_menu/catalog/include_in_menu` | Global | `1` (**Yes**) | A category with **Include in Menu** set to **No** is left out of every category group. An item that links to it directly is still shown. |
| **A Link to Something That Is Switched Off** | `hryvinskyi_mega_menu/catalog/unavailable` | Global | `hide` (**Leave it out until it is back**) | A link to a disabled category or CMS page, or one not in the store view. `show` is **Keep showing it**. |
| **A Link to a Category Without Products** | `hryvinskyi_mega_menu/catalog/empty` | Global | `hide` (**Leave it out until it has products**) | See *Categories without products*. `show` is **Keep showing it**. |
| **Pictures in a Panel** | `hryvinskyi_mega_menu/loading/images` | Global, Website, Store view | `open` (**Load when the panel first opens**) | `page` is **Load with the page**. A menu can set its own in its Design. |
| **Submenus** | `hryvinskyi_mega_menu/loading/submenus` | Global, Website, Store view | `page` (**With the page**) | `needed` is **When first needed**. A menu can set its own in its Design. See *The submenus endpoint*. |
| **Hover Opens After** | `hryvinskyi_mega_menu/loading/hover_delay` | Global, Website, Store view | `150` | Milliseconds, 0 to 1000. A value outside the range is refused when saved, and the reader clamps a stored one into it. |
| **Keep Published Versions** | `hryvinskyi_mega_menu/versions/keep` | Global | `25` (**The last 25 of each menu**) | `10` is **The last 10 of each menu**, `0` is **All**. A version that is live or scheduled is never removed. |
| **Log Publishing and Switching** | `hryvinskyi_mega_menu/developer/log` | Global | `0` (**No**) | `1` writes each publish and each scheduled switch to `var/log/mega_menu.log`. |

Table: Settings

The section also holds four read-only rows, which save nothing and show no scope label: **Theme** and
**Breakpoints** in **General**, **Page Cache** in **Loading** and **Schedule** in **Versions**. Their frontend
models are the virtual types `HryvinskyiMegaMenuThemeStatusField`, `HryvinskyiMegaMenuBreakpointsStatusField`,
`HryvinskyiMegaMenuPageCacheStatusField` and `HryvinskyiMegaMenuScheduleStatusField`.

## Permissions

Declared by `hryvinskyi/magento2-mega-menu` and checked by the Admin package. Give a role what it needs under
**System** > **Permissions** > **User Roles** > **Role Resources**.

| Role resource | ID | Allows |
|---|---|---|
| **Content** > **Elements** > **See the module** | `Hryvinskyi_MegaMenu::view` | The menu entry and the **Menus** page with its list, read-only |
| **See the module** > **Change menus** | `Hryvinskyi_MegaMenu::menus` | New menu, Duplicate, Rename, Delete, Export, Export all and Import. A role without it sees the list with none of these, and the server refuses such a call. |
| **See the module** > **Publish and schedule** | `Hryvinskyi_MegaMenu::publish` | Nothing in 1.0.0: publishing and placing are console commands, which check no permission, and no Admin screen publishes or schedules. |
| **Stores** > **Settings** > **Configuration** > **Change the settings** | `Hryvinskyi_MegaMenu::config` | The **Mega Menu** section of the configuration, and the **Settings** tab of the page |

Table: Permissions

## Console commands

The three menu commands act as the user `console`, which is recorded as the actor of the change; the availability
command records no actor, because its tables keep none. Each returns 0 on success and 1 on a refusal, printing one
line. Run each with `--help` for its synopsis.

| Command | Arguments and options | Does |
|---|---|---|
| `hryvinskyi:mega-menu:publish` | `<identifier>` (required), `--note=<text>` | Makes the menu's draft live as its next regular version and prints `Published version <n> of “<name>”.` A header menu takes the header of every store view it serves. `--note` is kept with the version. An unknown identifier, or a draft that does not differ from what is live, exits 1. A menu never published is published even when its draft is empty. |
| `hryvinskyi:mega-menu:place` | `<identifier>` (required), `--store=<code>` (repeat for more), `--manual` | Places the menu in the header of the store views named, or by hand with `--manual`, and prints where the menu stands afterwards. A header menu needs at least one `--store`. A menu not live yet takes those headers when it is published. An unknown store view code exits 1. |
| `hryvinskyi:mega-menu:import` | `<file>` (required), `--keep-missing-as-address` | Imports every menu of an export file as a draft. Prints one line per menu and one per missing link. It reads one byte past the import's limit and no further, so a larger file is refused without being loaded whole. |
| `hryvinskyi:category-availability:refresh` | none | Counts every category of every store view at once, waiting for a refresh already running to end, and prints `Store view <code>: <n> rows changed.` for each. |

Table: Console commands

Every text that comes from an export file or from the shop's own data — a menu's name, a refusal that quotes it, a
link's label or address — reaches the terminal without control characters and with the console's style tags escaped.

## Tables

Instants are stored in UTC. No table holds a customer, a session or an address. Every row goes with its menu, its
category or its store view. The family ships no uninstall script: removing the modules leaves these tables, the
`core_config_data` rows whose `path` starts with `hryvinskyi_mega_menu/`, the `patch_list` row of `QueueFirstCount`,
the resized pictures under `pub/media/mega_menu/cache/` and `var/log/mega_menu.log` behind.

| Table | Holds |
|---|---|
| `hryvinskyi_mega_menu` | `menu_id`, `code` (unique), `name`, `place` (`header`, `manual`), `design` (JSON), `updated_at`, `updated_by` |
| `hryvinskyi_mega_menu_store` | The store views a menu serves: `menu_id`, `store_id` |
| `hryvinskyi_mega_menu_header` | The header slot: `store_id` (primary key), `menu_id`. One menu per store view. |
| `hryvinskyi_mega_menu_version` | `version_id`, `menu_id`, `kind` (`regular`, `draft`, `campaign`), `number`, `name`, `tree` (JSON), `changes` (JSON), `live_from`, `starts_at`, `ends_at`, `saved_at`, `saved_by`, `note` |
| `hryvinskyi_mega_menu_written` | The written menu: `menu_id`, `store_id` (primary key together), `revision`, `bar_hash`, `submenus_hash`, `rules`, `flags`, `document`, `rule_dates`, `next_change_at`, `written_at`, `checked_on` |
| `hryvinskyi_mega_menu_stale` | Why the written menus must be written again: `reason` (primary key: `catalogue`, `availability`, `settings`, `nightly`), `mark`, `marked_at` |
| `hryvinskyi_category_availability` | `store_id`, `category_id` (primary key together), `listed_count`, `in_stock_count`, `branch_has_stock`. A category that lists nothing and has no stock below it has no row. |
| `hryvinskyi_category_availability_pending` | What must be counted again: `kind` (`category`, `product`, `all`) and `entity_id` (primary key together), and `mark`, a counter raised by every queueing, so a run removes only the entries it read |

Table: Tables

## Cache tags

| Tag | Cleaned when |
|---|---|
| `mgm_<menu id>` | A write found that what the bar prints changed |
| `mgm_s_<menu id>` | A write found that what the submenus print changed |
| `mgm_h_<store view id>` | A menu went live, was placed, renamed or deleted and that store view's header changed hands — purged by the live change itself, before the event is dispatched. A write cleans it in three other cases: the first write of that menu and store view, a menu that started or stopped having a display rule about the page, and the removal of a written menu. |

Table: Cache tags

## Events

| Event | What the family does with it |
|---|---|
| `hryvinskyi_mega_menu_live_changed` | Dispatched by the engine after a commit, with `menu_id`, `reason` (`published`, `placed`, `renamed`, `deleted`, `switched`) and `store_ids`. `Observer\FollowLiveChange` hands the change to the reaction wired for its reason in `Model\Write\LiveChange\LiveChangeReactions`: most reasons write the menu again, `deleted` purges it. A module that announces a reason of its own adds its own reaction too. |
| `catalog_category_save_after`, `catalog_category_delete_after`, `category_move`, `cms_page_save_after`, `cms_page_delete_after`, `cms_block_save_after`, `cms_block_delete_after` | `Observer\MarkCatalogueStale` marks the written menus stale. |
| `admin_system_config_changed_section_hryvinskyi_mega_menu` | `Observer\FollowSettingsSaved`, through the virtual type `Observer\FollowOwnSettingsSaved`: marks the menus stale and cleans the cached pages of the saved scope. |
| `admin_system_config_changed_section_cataloginventory`, `..._catalog`, `..._web` | `Observer\FollowSettingsSaved` marks the written menus stale. |
| `clean_cache_by_tags`, `store_add` | The availability package queues what has to be counted again. |
| `layout_load_before` (frontend) | `Hryvinskyi\MegaMenuFrontend\Observer\PlaceHeaderMenu` adds the header handle. |

Table: Events

## The Admin's endpoints

The **Menus** page's script calls these admin addresses, which the page's document gives it with the admin's secret
key. Each checks the resource shown; a missing permission is the Admin's own access-denied page, not JSON.

| Route | Method | Resource | Body or query | Answers |
|---|---|---|---|---|
| `hryvinskyi_mega_menu/menus/index` | GET | `::view` | | The page |
| `hryvinskyi_mega_menu/menus/content` | GET | `::view` | | The page's document: the menus, the store views' headers, what is coming up, the seeds, what the admin may do, whether an editor is present, and the largest import the page accepts |
| `hryvinskyi_mega_menu/menus/create` | POST | `::menus` | `{name, place, stores, seed, copyOf}` | `{document, id}` |
| `hryvinskyi_mega_menu/menus/rename` | POST | `::menus` | `{id, name}` | `{document}` |
| `hryvinskyi_mega_menu/menus/duplicate` | POST | `::menus` | `{id}` | `{document, id}` |
| `hryvinskyi_mega_menu/menus/delete` | POST | `::menus` | `{id}` | `{document, stores}`, the store views that went back to the theme's menu |
| `hryvinskyi_mega_menu/menus/export` | GET | `::menus` | `?id=<id>` or `?all=1` | The file, as an attachment |
| `hryvinskyi_mega_menu/menus/importPreview` | POST | `::menus` | `{file}` | `{menus, missing, shop, exported}`; writes nothing |
| `hryvinskyi_mega_menu/menus/importCommit` | POST | `::menus` | `{file, choices}` | `{document, menus, links}` |

Table: The Admin's endpoints

A write fails one way: an engine's refusal is 422 `{refused: "<reason>", identifier}` with a reason of
`name_missing`, `name_too_long`, `identifier_taken`, `no_store_view`, `unknown_store_view`, `unknown_place`,
`unknown_seed` or `unknown_source`; a bad body is 400 `{error: "<member>"}`; an unknown menu is 404
`{error: "unknown_menu"}`; anything else is 500 `{error: "error"}` and is logged. An import refused as not a menu
export is 422 `{refused: "not_export", firstMember}`, and one with a fault in the file is 422
`{refused: "invalid", path}`. The file travels as text inside the JSON body; a body over three times
`MenuImportInterface::MAX_BYTES` is refused before it is decoded, with 400 `{error: "body"}` — there `body` is a
literal, not the name of a member. The actor recorded on a change is the signed-in admin's user name, never a value
from the request.

## Published contracts

Every interface, enum and exception under `Hryvinskyi\MegaMenuApi\Api` carries `@api`. A contract holds the methods
of one role, so a class asks for what it calls and nothing wider.

| Contract | Does |
|---|---|
| `MenuRepositoryInterface` | `get($menuId)`, `getByCode($code)`, `getList()`. Reads only. |
| `MenuManagementInterface` | `create(NewMenuInterface, $actor)`, `rename`, `duplicate`, `place($menuId, $place, $storeIds, $actor)`, `delete`. Every change records the actor and the time. Throws `Exception\MenuRefusedException`, whose `MenuRefusal` reason is one of the eight above. |
| `NewMenuFactoryInterface` | Builds the request for a new menu from its parts. Checks nothing. |
| `MenuSeedInterface`, `MenuSeedsInterface` | *Extension point*, and the registered seeds for whoever offers the choice. |
| `HeaderPlacementInterface` | `menuIdOf($storeId)`, `storeIdsOf($menuId)`: which menu a store view's header shows. |
| `Version\MenuVersionsInterface` | `get`, `draftOf`, `unpublishedChanges`, `listOf`. |
| `Version\VersionEditingInterface` | `saveDraft`, `saveCampaign`, `deleteCampaign`. |
| `PublishingInterface` | `publish($menuId, $actor, $note)`. Throws `Exception\NothingToPublishException` when the draft does not differ from what is live. |
| `ScheduleInterface` | `liveAt`, `liveTreeAt`, `nextSwitchAfter`, `upcoming`. Instants are UTC, `Y-m-d H:i:s`. |
| `ScheduledWorkInterface` | `lastRunAt()`: when the engine's scheduled pass last ended, or null before its first run. |
| `TreeParserInterface` | `parse`, `print`, `parseChanges`, `printChanges`. Reading is strict: a field a kind does not declare is refused with its place through `Exception\InvalidTreeException::getPath()`. |
| `TreeDiffInterface`, `TreeChangesInterface` | `between($from, $to)` and `apply($tree, $changes)`. |
| `WrittenMenuProviderInterface` | `headOfHeader`, `headOfCode`, `writtenHeadOfCode`, `menuOf`. What a page reads: the head first, which is enough to choose a cached copy, then the menu when it prints it. `headOfHeader` and `headOfCode` write a menu that should be written and is not; `writtenHeadOfCode` never writes one. |
| `MenuWriterInterface` | `write($menuId, $storeId)`, `writeAll()`. `write()` throws `Exception\MenuBeingWrittenException` when its turn did not come: nothing was stored, and the caller decides what that means. |
| `WrittenMenuLookupInterface` | `writtenMenuOf($menuId, $storeId)`: the stored written menu or null. Nothing is written and no cached page is thrown away, however often it is asked. |
| `DraftBarInterface` | `barOf($menuId, $storeId)`: the entries of a draft's bar as a store view would show it, without what opens under them. |
| `MenuCacheTagsInterface` | `ofMenu($menuId)`, `ofSubmenus($menuId)`, `ofHeader($storeId)`. |
| `Written\LinkFactoryInterface`, `PictureFactoryInterface`, `EntryFactoryInterface`, `SubmenuFactoryInterface`, `TabFactoryInterface`, `ColumnFactoryInterface`, `BlockFactoryInterface` | One factory per value of a written menu. A block kind asks for the factories of the values it builds. |
| `VisitFactoryInterface` | `forPage(...)`, `forNoPage(...)`: the visit rules are asked about. |
| `MenuForVisitInterface` | `variantOf($head, $visit)`, `prepare($menu, $variant)`: applies the display rules. |
| `VisitFactInterface`, `PageTypesInterface` | *Extension point*, and the page types a rule may ask about (`all()`, `ofAction($fullActionName)`). |
| `LinkKindInterface`, `Reference\ReferenceCheckInterface`, `ReferenceResolverInterface`, `PortableReferenceInterface` | *Extension point*, and its three roles. |
| `BlockKindInterface`, `ProductSourceInterface` | *Extension points*: a kind of block of a panel, and a way of choosing a products block's products. |
| `Storefront\ThemeFamilyInterface`, `ThemeFamiliesInterface`, `ScriptAdapterInterface`, `ScriptAdaptersInterface` | *Extension points*, and the registries, with `ofStore($storeId)` and `all()`. The setting's `auto` is the default adapter of the store view's family. |
| `MenuExportInterface` | `export($menuIds): string`, `fileName($menuIds)`. |
| `MenuImportInterface` | `preview($json)` writes nothing; `import($json, $choices, $actor)` creates the menus as drafts. `MAX_BYTES` is 2 MiB. Throws `Exception\NotAMenuExportException` (carries the first member) and `Exception\InvalidExportException` (carries the place of the fault). |
| `MissingLinkChoice` | Enum: `leave_out`, `keep_address`. |
| `Config\MenuSwitchInterface`, `MenuScriptInterface`, `MenuLoadingInterface`, `LeftOutLinksInterface`, `VersionKeepingInterface`, `MenuLoggingInterface` | One contract per group of settings, each with its own configuration paths as constants. |

Table: Contracts of `Hryvinskyi\MegaMenuApi\Api`

The data types are `Data\MenuInterface`, `NewMenuInterface`, `MenuDesignInterface`, `Data\VersionInterface`,
`SwitchInterface`, `Data\Tree\TreeInterface`, `PartInterface`, `ValuesInterface`, `ChangeInterface`,
`DifferenceInterface`, `Data\Written\*` (`WrittenHeadInterface`, `WrittenMenuInterface`, `WrittenEntryInterface`,
`WrittenSubmenuInterface` with kinds `dropdown`, `panel` and `tabs`, `WrittenTabInterface`,
`WrittenColumnInterface`, `WrittenBlockInterface`, `WrittenLinkInterface`, `WrittenPictureInterface`,
`ResolvedLinkInterface`, `WriteContextInterface`), `Data\Visit\VisitInterface`, `VariantInterface` and
`Data\Transfer\ImportPreviewInterface`, `ImportedMenuInterface`, `MissingLinkInterface`, `ArrivedMenuInterface`.

The storefront package publishes eight of its own, under `Hryvinskyi\MegaMenuFrontend\Api`:
`BlockRendererInterface`, `SubmenuRendererInterface`, `AdapterBootstrapInterface`, `FamilyPresentationInterface`,
and the four view contracts a template receives — `BlockViewInterface`, `SubmenuViewInterface`,
`EntryListInterface`, `ScriptStartInterface`. The availability package publishes
`Hryvinskyi\CategoryAvailability\Api\CategoryAvailabilityInterface` (`forCategory`, `forCategories`),
`AvailabilityRefreshInterface` (`refreshAll`, `refreshQueued`), `AvailabilityChangeListenerInterface`
(`onAvailabilityChanged`) and their data types. The expression package publishes
`Hryvinskyi\ExpressionTree\Api\ExpressionParserInterface`, `ExpressionEvaluatorInterface`, `OperatorPoolInterface`,
`OperatorInterface`, `VocabularyInterface`, `FactsInterface`, `NodeVisitorInterface`, their data types, and
`Exception\InvalidExpressionException`, whose `getPath()` is the place of the fault in a stored rule.

## Extension points

The interface a member implements is `@api`. Of the pool classes, seven carry `@api` as well — `ThemeFamilies`,
`ScriptAdapters`, `FamilyPresentations`, `AdapterBootstraps`, `BlockRenderers`, `SubmenuRenderers` and
`ChangeListenerPool` — and the rest do not, so read the package's `CHANGELOG.md` before an upgrade if you depend on
one of those. Add to a pool only in your module's **global** `etc/di.xml`, and name the item as
*What a pool finds a member by* requires.

| To add | Implement | Pool class | Argument | Members registered |
|---|---|---|---|---|
| A reference kind | `MegaMenuApi\Api\LinkKindInterface` | `Hryvinskyi\MegaMenu\Model\Reference\LinkKinds` | `kinds` | `cat`, `cms`, `url`, `none`, `root`, `tab` |
| A block kind | `MegaMenuApi\Api\BlockKindInterface` | `Hryvinskyi\MegaMenu\Model\Block\BlockKinds` | `kinds` | `cats`, `links`, `banner`, `cms`, `filter`, `products` |
| A product source | `MegaMenuApi\Api\ProductSourceInterface` | `Hryvinskyi\MegaMenu\Model\Product\Source\ProductSources` | `sources` | `new`, `sale`, `best` |
| A seed | `MegaMenuApi\Api\MenuSeedInterface` | `Hryvinskyi\MegaMenu\Model\Menu\Seed\MenuSeeds` | `seeds` | `catalogue`, `copy`, `empty` |
| A visit fact | `MegaMenuApi\Api\VisitFactInterface` | `Hryvinskyi\MegaMenu\Model\Visit\VisitFacts` | `facts` | `customer_group`, `date`, `page_type`, `category_page`, `cms_page` |
| A page type | a virtual type of `Hryvinskyi\MegaMenu\Model\Visit\PageType` | `Hryvinskyi\MegaMenu\Model\Visit\PageTypes` | `types` | `home`, `category`, `product`, `cms`, `search`, `cart`, `account` |
| A theme family | `MegaMenuApi\Api\Storefront\ThemeFamilyInterface` | `Hryvinskyi\MegaMenu\Model\Storefront\ThemeFamilies` | `families` | `standard`; `hyva` with the bridge |
| A script adapter | `MegaMenuApi\Api\Storefront\ScriptAdapterInterface` | `Hryvinskyi\MegaMenu\Model\Storefront\ScriptAdapters` | `adapters` | `requirejs`, `none`; `alpine` with the bridge |
| A family's presentation | `MegaMenuFrontend\Api\FamilyPresentationInterface` | `Hryvinskyi\MegaMenuFrontend\Model\Render\FamilyPresentations` | `presentations` | `standard`; `hyva` with the bridge |
| An adapter's bootstrap | `MegaMenuFrontend\Api\AdapterBootstrapInterface` | `Hryvinskyi\MegaMenuFrontend\Model\Render\AdapterBootstraps` | `bootstraps` | `requirejs`, `none`; `alpine` with the bridge |
| A block's rendering | `MegaMenuFrontend\Api\BlockRendererInterface` | `Hryvinskyi\MegaMenuFrontend\Model\Render\BlockRenderers` | `renderers` | `cats`, `links`, `filter`, `products`, `banner`, `cms` |
| A submenu's rendering | `MegaMenuFrontend\Api\SubmenuRendererInterface` | `Hryvinskyi\MegaMenuFrontend\Model\Render\SubmenuRenderers` | `renderers` | `dropdown`, `panel`, `tabs` |
| An availability listener | `CategoryAvailability\Api\AvailabilityChangeListenerInterface` | `Hryvinskyi\CategoryAvailability\Model\ChangeListenerPool` | `listeners` | `hryvinskyi_mega_menu` |
| A rule operator | `ExpressionTree\Api\OperatorInterface` | `Hryvinskyi\ExpressionTree\Model\OperatorPool` | `operators` | `==`, `!=`, `()`, `!()`, `>=`, `>`, `<=`, `<` |

Table: Extension points

## The stored tree

A version holds its tree as JSON: `{"v": 1, "kids": [...]}`. Every part has an `id` (1 to 40 letters, digits, `_`
or `-`, the same from version to version) and a kind `k`; children are in `kids`, last. The parser is strict — a
field a kind does not declare, and an `id` used twice, are refused with their place, such as `kids[0].colour`. A
tree holds at most 2,000 parts, nests at most 32 levels and is at most 2 MiB. The strictness stops at the part: the
expression parser drops a member a condition does not name, so a stray key inside `cond` vanishes instead of being
refused.

```json
{
  "v": 1,
  "kids": [
    {"id": "i_sale", "k": "item", "t": {"*": "Sale"}, "link": {"k": "url", "u": "/sale.html"}, "badge": "New",
     "cond": {"type": "mega_menu/combine", "aggregator": "all", "conditions": [
       {"type": "customer_group", "attribute": null, "operator": "()", "value": "2,3", "is_value_processed": false}]}},
    {"id": "i_women", "k": "item", "t": {"*": "Women", "de": "Damen"}, "link": {"k": "cat", "id": 2}, "sub": "mega",
     "kids": [
       {"id": "c_cats", "k": "col", "w": 3, "bw": {"standard": {"l": 4}}, "hide": {"standard": {"xl": true}},
        "kids": [{"id": "b_cats", "k": "cats", "root": {"k": "cat", "id": 2}, "depth": 2, "sort": "name", "count": true}]},
       {"id": "c_help", "k": "col", "w": 9, "kids": [
         {"id": "b_help", "k": "links", "t": {"*": "Help"},
          "kids": [{"id": "l_contact", "k": "link", "link": {"k": "cms", "id": "contact"}}]}]}]}
  ]
}
```

- **A title** (`t`, and `alt`, `kicker`, `cta` of a banner) maps a store view code to text, with `*` for the
  default: the store view's text if there is one, otherwise `*`, otherwise the name of the category or page the part
  links to. A category's or page's name is never copied into a menu.
- **A reference** (`link`, `root`, `cat`, and an item's `src`) is always an object whose `k` names its kind:
  `{"k": "cat", "id": 12}` (a category by its row id), `{"k": "cms", "id": "contact"}` (a CMS page by its
  identifier), `{"k": "url", "u": "/x"}` (a path, an absolute `http` or `https` address, a `#` anchor, `mailto:` or
  `tel:`), `{"k": "none"}`, and, for what a block reads, `{"k": "root"}` (the store view's root category) and
  `{"k": "tab"}` (the category of the tab the block is in). Each field takes only some of the kinds, named in the
  table below. A `products` block's `src` is not a reference: it is the plain code of a product source.
- **A screen field** (`hide`, `bw`) is keyed by breakpoint set and then by the theme's breakpoint name, because two
  sets can have a breakpoint of the same name and another width.

| Kind `k` | Stands | Fields |
|---|---|---|
| `item` | In the bar, or in a dropdown | `t`, `link` (required: `cat`, `cms`, `url` or `none`), `sub` (`none`, `drop`, `mega`, `tabs`; default `none`), `w` (`full`), `badge` (up to 40 characters), `hl`, `cond`, `hide`, `src` (`cat` or `root`; required by `tabs`) |
| `col` | In a panel | `w` (1 to 12, required), `bw`, `hide` |
| `link` | In a `links` block | `t`, `link` (required: `cat`, `cms` or `url` — a `link` part takes no `none`), `badge` |
| `cats` | Among the links, or in a column | `t`, `root` (required: `cat`, `root` or `tab`), `rest`, `depth` (1 or 2), `sort` (`pos`, `name`, `count`), `hideEmpty`, `viewAll`, `show` (`links` or `tiles`), `count`, `max` (0 to 50; 0 is no limit), `ov`, `cond`, `hide` |
| `links` | In a column | `t`, `cond`, `hide`; children of kind `link` only |
| `banner` | In a column | `img` (required: `file`, at most 255 characters, no `..`; `w` and `h`, 1 to 2000), `alt`, `kicker`, `t`, `cta`, `link`, `tone` (`dark` or `light`), `cond`, `hide` |
| `cms` | In a column | `ident` (required: a CMS block's identifier, letters, digits, `-` and `_`, at most 255 characters), `t`, `cond`, `hide` |
| `filter` | In a column | `t`, `attr` (required), `cat` (`cat`, `root` or `tab`; required), `show` (`links` or `swatches`), `count`, `cond`, `hide` |
| `products` | In a column | `t`, `src` (a product source; required), `cat` (`cat`, `root` or `tab`; required), `n` (1 to 4; required), `cond`, `hide` |

Table: Kinds of part

A submenu `drop` is a dropdown and nests up to three levels. `mega` is a panel of columns on a twelve-column grid,
and `tabs` a panel with a tab for each subcategory of `src`, each tab holding the columns of its own panel; both open
from the bar only. In a category group, `sort` is `pos` (the catalogue's order), `name` (A to Z in the store view's
language) or `count` (most products first); `rest` leaves out the categories an item of the bar links to; `ov` is a
list of overrides (`cat`, `t`, `hide`, `badge`); and `viewAll` adds a link to the category. A banner's `img.file` is
a path in the media folder that starts with `mega_menu/` and ends in `.jpg`, `.jpeg`, `.png`, `.webp` or `.gif`.

A menu's `design` is JSON, every key optional: `align` (`center` or `left`), `caps` (default true), `from` (the
breakpoint the bar starts at, per breakpoint set: `{"standard": "l"}`), `trigger` (`hover` or `click`), `anim`
(`fade`, `shift` or `none`), `mobile` (`drill` or `accordion`), `images` (`open` or `page`; empty follows the
setting) and `submenus` (`page` or `needed`; empty follows the setting). A key the reader does not know is refused
with its place.

A new menu's identifier is worked out from its name: the name is lower-cased byte by byte, every run of characters
outside `a-z0-9` becomes one `-`, dashes at the ends are dropped, the result is cut to 64 characters with no dash
left at its end, and an empty result is `menu`. "Main menu" gives `main-menu`, "Trade & B2B" gives `trade-b2b`,
`!!!` gives `menu`. A letter outside the Latin alphabet is not lower-cased and falls into a run of other
characters, so "Café Crème" gives `caf-cr-me`. A taken identifier is refused when a menu is created; a copy and an
import take the next free one (`main-menu-copy`, `main-menu-2`), shortened so that the tail still fits 64
characters.

## The export file

```json
{
  "mega_menu_export": 1,
  "shop": "shop.example",
  "exported_at": "2026-12-04 10:00:00",
  "menus": [
    {
      "code": "main-menu", "name": "Main menu", "place": "header",
      "design": {"trigger": "hover", "anim": "fade", "mobile": "drill"},
      "regular": {"v": 1, "kids": [
        {"id": "i_lookbook", "k": "item", "t": {"*": "Lookbook"},
         "link": {"k": "cat", "path": "lookbook-ss27", "address": "/lookbook-ss27.html"}}]},
      "campaigns": [{"name": "Spring sale", "starts_at": "2027-03-01 00:00:00", "ends_at": "2027-03-08 00:00:00", "changes": []}]
    }
  ]
}
```

The `design` of the sample is trimmed to three keys for the page; an export always writes all eight. The first
member names the format and holds its number, `1`. Every reference is in its portable form, so the file
holds no row id of the shop it came from: a category is
`{"k": "cat", "path": "<URL key path>", "address": "<address>"}` and a CMS page
`{"k": "cms", "id": "<identifier>", "address": "/<identifier>"}`, each read back by its path or identifier, so a
link lands on the category with the same URL key path in a shop whose row ids differ. Instants are UTC. The limits
are 2 MiB of text, 40 levels of nesting, 50 menus, 50 campaigns per menu and 5,000 references.

A live menu's unpublished draft is not exported, and a banner's picture does not travel: the file names it by its
path in the media folder, so copy the file to the other shop's media folder by hand.

## Files the storefront loads

Sizes as on disk; gzipped with `gzip -9`.

| File | Bytes | Gzipped | What |
|---|---|---|---|
| `js/core.js` | 9,279 | 3,877 | The core: opens and closes the menu, loads submenus, handles the keyboard and the drawer. No dependency. |
| `js/adapter/requirejs.js` | 2,395 | 1,254 | Starts the core through RequireJS on a theme of the standard family, drives the theme's phone drawer, and keeps the block holding the menu readable by a screen reader while the menu is a bar. |
| `js/breadcrumbs-mixin.js` | 2,423 | 1,279 | Fills a product page's category breadcrumbs from the menu, as a mixin on `Magento_Theme/js/view/breadcrumbs`. |
| `css/standard/menu.css` | 41,471 | 4,103 | The full stylesheet of the standard family. |
| `css/standard/critical-xs.css`, `-s`, `-m`, `-l`, `-xl` | 2,644 – 2,659 | 927 – 934 | The critical style for a bar that starts at that breakpoint, printed inline before the menu. |

Table: Storefront files of `Hryvinskyi_MegaMenuFrontend`

The Hyvä bridge adds `js/alpine.js` (677 bytes; 424 gzipped), `css/hyva/menu.css` (41,794; 4,486) and
`css/hyva/critical-sm.css`, `-md`, `-lg`, `-xl`, `-2xl` (2,618 – 2,633; 914 – 924).

# Testing

The family proves itself at four levels, with the static-analysis gate beside them. Every command runs from the
Magento root unless the block says otherwise.

**Unit.** One suite per package, no application:

```bash
vendor/bin/phpunit -c app/code/Hryvinskyi/MegaMenu/phpunit.xml.dist
vendor/bin/phpunit -c app/code/Hryvinskyi/MegaMenuFrontend/phpunit.xml.dist
vendor/bin/phpunit -c app/code/Hryvinskyi/MegaMenuAdminUi/phpunit.xml.dist
vendor/bin/phpunit -c app/code/Hryvinskyi/CategoryAvailability/phpunit.xml.dist
vendor/bin/phpunit -c app/code/Hryvinskyi/ExpressionTree/phpunit.xml.dist
vendor/bin/phpunit -c app/code/Hryvinskyi/MegaMenuHyva/phpunit.xml.dist
```

The contracts package ships no test of its own; the engine's tests exercise its contracts.

**Integration**, on the platform's own harness, against its own database. **One run at a time**: two runs break each
other.

```bash
cd dev/tests/integration && php -d memory_limit=4G ../../../vendor/bin/phpunit -c phpunit.xml ../../../app/code/Hryvinskyi/MegaMenu/Test/Integration
```

The same for `MegaMenuFrontend/Test/Integration`, `MegaMenuAdminUi/Test/Integration` and
`CategoryAvailability/Test/Integration`. A change to a `db_schema.xml` needs the harness's database rebuilt. The
integration sandbox enables the configuration, layout, translation and EAV caches only, so a test of the block cache
or the page cache turns the cache on with the `Cache` fixture attribute. A test of code that runs after a commit
needs `#[DbIsolation(false)]` and removes what it left.

**The browser workspaces' Node tests.** Three workspaces, Node 22.15 or later. In each, `npm ci` once, then
`npm test` (the unit tests of the sources) and `npm run check` (the type check); after a change to a source,
`npm run build` and then `npm run verify-build`, which proves the published file matches the sources.

Each path below is relative to the Magento root, so run one line per shell, from the root:

```bash
(cd app/code/Hryvinskyi/MegaMenuFrontend/frontend/storefront && npm ci && npm test && npm run check)
(cd app/code/Hryvinskyi/MegaMenuAdminUi/frontend/admin-pages && npm ci && npm test && npm run check)
(cd app/code/Hryvinskyi/MegaMenuHyva/frontend && npm ci && npm test && npm run check)
```

The Hyvä workspace's `npm run build` needs `hryvinskyi/magento2-mega-menu-frontend` in place: it finds that
package's style tool beside it in a checkout and under `vendor/` in an installed shop.

**Playwright specs.** The storefront flows live in `app/code/Hryvinskyi/MegaMenuFrontend/Test/E2e` and the Admin
flows in `app/code/Hryvinskyi/MegaMenuAdminUi/Test/E2e`. They are run by the shop's own Playwright project in
`e2e/`, which discovers a module's `Test/E2e` directory, against a running store. The projects are
`desktop-modules` and `mobile-modules` (Pixel 7, 412 pixels wide).

```bash {title="Run in e2e/"}
npm ci
npx playwright test MegaMenuFrontend/Test/E2e MegaMenuAdminUi/Test/E2e
```

A storefront spec prepares the shop itself, through the shell command it reaches the shop with: it writes its
fixtures, imports and publishes a sample menu, places one in the `default` store view's header, cleans the `config`,
`block_html` and `full_page` caches, and gives every setting it changed back afterwards. It holds an exclusive lock
while it does, so one of these files runs at a time and a run that died is undone by the next one.

**Static analysis.** Each of the seven packages ships its own `phpstan.neon.dist`, which already sets `level: 10`,
and its own `phpcs.xml.dist`:

```bash
vendor/bin/phpstan analyse -c app/code/Hryvinskyi/MegaMenu/phpstan.neon.dist
vendor/bin/phpcs --standard=app/code/Hryvinskyi/MegaMenu/phpcs.xml.dist app/code/Hryvinskyi/MegaMenu
```

PHPStan **2.x** is required: 1.x has no level 10 and answers
`Level config file … config.level10.neon was not found`. A project that pins `phpstan/phpstan: ^1.*` cannot run this
analysis until it upgrades.

# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| The theme's own menu still prints | The menu is a draft: publish it. Or the menu serves no store view (`hryvinskyi:mega-menu:place <identifier> --store=<code>`), or **Enabled** is **No** in that scope. |
| A menu placed by hand prints nothing | Its `menu_code` names no live menu, the menu is placed in the header instead of by hand, or the module is off in the store view. |
| Panels stay empty when the menu opens | **Submenus** is **When first needed** and no answer arrives. Check that the script started (`data-mm-ready` on the `nav`) and that the address answers 200; a 404 means the signature did not verify (flush the caches after an encryption-key change) or the menu is not written for the store view. |
| Nothing opens the theme's phone drawer | **Open and Close With** is **None**, which starts no script, and the script that opened that drawer left with the theme's own menu. Choose an adapter, or start the core from the theme. |
| The menu prints but its script never starts | No family claims the store view's theme, so the fallback family `standard` does, and **Open and Close With** at `auto` picks its adapter, which starts the core through RequireJS. A theme without RequireJS needs a family and an adapter of its own: a Hyvä theme needs `hryvinskyi/magento2-mega-menu-hyva`, any other needs a module of its own (*Add a theme family*, *Add a script adapter*). |
| A renamed category keeps its old name in the menu | Cron is down, or fewer than two runs have passed. Check `cron_schedule` for `hryvinskyi_mega_menu_tick`, and read the **Schedule** row of the settings screen. |
| A category that ran out of stock is still in the menu | The figures lag by up to two runs of `hryvinskyi_category_availability_refresh`, and the written menu by two more. `bin/magento hryvinskyi:category-availability:refresh` counts at once. |
| A setting changed from the command line shows no effect | `bin/magento config:set` cleans no page and writes no menu again. Run `bin/magento cache:clean config full_page`. |
| A banner is missing from the panel | Its source file is a `.webp`, which the platform's GD image adapter cannot open, or the file is not under `pub/media/mega_menu/`. `var/log/mega_menu.log` names it while logging is on. |
| Every page that prints the menu is rebuilt when any product changes | The menu holds a products block, so the pages carry `cat_p` and `cat_p_<id>`. Set **Submenus** to **When first needed** for that menu. |
| A write is slow on a shop with many orders | A products block with the **Best sellers** source reads the orders of the last 30 days once for every products block of every tab, store view and menu at each write. |
| A product page's menu breadcrumbs show only Home and the product | The visitor did not reach the category through the menu, or the referring address has a different form from the menu's links — a shop that serves both `…/index.php/men/…` and `…/men/…` serves two forms of the same path. |
| `bin/magento module:enable` stops and names a module | That module is disabled and this one requires it. Add it to the command and run it again. |
| An import is refused as "not a menu export" | The file's first member is not `mega_menu_export`; the message names the member it starts with. Nothing was written. |
| An import is refused with a place | A field of the file is in a form the parser does not accept; the place is the path inside the file. Nothing was written. |

Table: Troubleshooting

# Limits

- **There is no editor.** A menu's draft starts from the catalogue, from a copy of another menu, or empty; a menu
  richer than the catalogue seed arrives by import, which is also the only way to set a menu's Design.
- **There is no versions page and no placement screen.** Publishing, placing and importing are the console commands
  of *Reference → Console commands*, and a campaign arrives by import; the engine then switches to it and back by
  the clock.
- **The permission Publish and schedule guards nothing in 1.0.0** (*Reference → Permissions*), because publishing
  is a console command, which checks no permission, and no Admin screen publishes or schedules.
- **There is no overview, no checks, no click totals and no suggestions.**
- **A banner's picture travels by hand** between shops: an export file names it by its path in the media folder.
  Nothing removes files in `pub/media/mega_menu/cache/` made from a source since replaced, and a media folder that
  is not on the local disk has not been tried.
- **Changing a store's root category is no signal of its own**: the written menus follow it at the nightly write, or
  at once when any category is saved.
- **A link to a category is built from the store view's own configuration**, not from the platform's link base, so a
  store view whose base address is left at `{{base_url}}` takes the platform's answer.
- **These storefront behaviours were not looked at in a browser**: reduced motion, the placeholder of an empty panel
  opened before its content arrived, the click trigger, the menu's own burger and drawer on a family without a
  drawer of its own, and a menu placed by hand on a real page.
- **The translations are machine-made.** The wording ships in `en_US` and 25 more locales — the official languages
  of the European Union, Norwegian Bokmål and Ukrainian — and no native speaker has read them. Override a phrase in
  a theme or a language pack.

## The Hyvä bridge

`hryvinskyi/magento2-mega-menu-hyva` registers the theme family `hyva` (admin label **Hyvä-based**, Tailwind's
default breakpoints `sm` 640, `md` 768, `lg` 1024, `xl` 1280, `2xl` 1536, the bar from `lg`, `sortOrder` 100), the
script adapter `alpine` (**Alpine (Hyvä)**), a presentation with `ownsDrawer` false, a bootstrap that prints the core
and `js/alpine.js` as deferred external scripts, and the layout
`hyva_hryvinskyi_mega_menu_header.xml`, which puts the menu into `header-content` as `topmenu`. It constrains Hyvä
at `hyva-themes/magento2-theme-module` `^1.3`, which is an estimate, and Hyvä's own packages come from a private
Composer repository.

> [!CAUTION]
> **The bridge has been proven by unit tests only. It has not been run in a browser on a Hyvä storefront.** Every
> Hyvä-specific fact below is a belief, not an observation. A shop with Hyvä must check each of them on a
> development copy before relying on the bridge; a fact that does not hold is a defect of the bridge, to be
> reported with its number.

| # | The fact | What verifies it |
|---|---|---|
| 1 | The module compiles and its wiring resolves on a shop with Hyvä installed | `bin/magento setup:di:compile` on a Hyvä project; the **Mega Menu** settings list **Alpine (Hyvä)**, and the Hyvä store view shows **Hyvä-based** with `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 · `2xl` 1536, bar from `lg` |
| 2 | Hyvä applies the handle `hyva_hryvinskyi_mega_menu_header` when the storefront package adds `hryvinskyi_mega_menu_header` during `layout_load_before` | On a Hyvä page with a published header menu, look for `hryvinskyi.mega_menu.hyva_header` in the layout, and the menu in the header |
| 3 | The Hyvä default header prints its top menu as the child `topmenu` of `header-content`, and that block is `topmenu_generic` | Read `Magento_Theme/layout/default.xml` and `html/header.phtml` of the installed Hyvä theme; the theme's own menu and mobile button are gone and the mega menu stands in their place |
| 4 | `$viewModels` is available in the bootstrap template, which the storefront package renders through its partials block | The page source after the `nav` shows two `<script src=… defer>` tags: the core, then `alpine.js` |
| 5 | Alpine's own script runs after the menu's deferred scripts, so `alpine:init` is heard | No "megaMenu is not defined" in the console; the `nav` carries `data-mm-ready` |
| 6 | The two external scripts and the component pass Hyvä's content security policy setup, the strict build included (`x-data="megaMenu"` with no parentheses, `init()` and `destroy()` called by Alpine) | Hyvä's CSP theme in strict mode: console clean, the menu opens |
| 7 | Theme codes of Hyvä base themes start with `Hyva/` (`Hyva/default`, `Hyva/reset`, `Hyva/default-csp`) | The `theme` table on a Hyvä shop |
| 8 | The breakpoints are Tailwind's defaults, and the Hyvä header turns into its desktop layout at `lg` | The theme's `tailwind.config.js`, and resizing across 1024 px |
| 9 | The generated styles sit well in a Tailwind header: preflight, z-index, colours, the menu's own burger and drawer below `lg` | Screenshots at 390, 768, 1024 and 1440 pixels |
| 10 | The stylesheet link from `before.body.end` exists in Hyvä's page layout | `menu.css` is linked at the end of the body |
| 11 | Under Varnish, the menu's fragment is rendered with the `hyva_` handle as well | The ESI include URL's handles, and the fragment's markup |

Table: What the Hyvä bridge still waits for a Hyvä shop to confirm

The steps on a Hyvä shop, on a development copy first: install and enable the bridge, run `setup:upgrade` and
`setup:di:compile`, publish a menu, then open the home page of the Hyvä store view and check each fact in order,
open the menu by hover, by the keyboard and by the burger below `lg`, and run Lighthouse for layout shift.

```bash
composer require hryvinskyi/magento2-mega-menu-hyva
bin/magento module:enable Hryvinskyi_MegaMenuHyva Hryvinskyi_MegaMenuFrontend Hryvinskyi_MegaMenu Hryvinskyi_MegaMenuApi Hryvinskyi_ThemeAssets Hyva_Theme
bin/magento setup:upgrade
bin/magento setup:di:compile  # production mode only
bin/magento hryvinskyi:mega-menu:publish <identifier>
```

`<identifier>` is the identifier of a menu placed in the Hyvä store view's header. A theme with its own Tailwind
screens needs a family of its own: this family fixes Tailwind's defaults, and a shop that changed the screens
registers a family with its widths and generates a stylesheet for them with the storefront package's style tool
(*Add a theme family*).

# Versioning

Every package of the family follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html): a patch release
fixes, a minor release adds, a major release may break. Each package's `CHANGELOG.md` lists its releases. The
metapackage pins the four family packages and the two shared blocks at `1.0.*` each. Each `CHANGELOG.md` sits at the
root of its package, under `app/code/Hryvinskyi/<Module>/` or `vendor/hryvinskyi/<package>/`.

- What other modules may rely on is the `@api` contracts of *Published contracts*. The virtual types and view models
  named in this guide carry no such mark, and most pool classes do not either (*Extension points* says which seven
  do): read the package's `CHANGELOG.md` before an upgrade if you depend on them.
- No deprecation period is published beyond semantic versioning, and no package has deprecated anything yet. Read
  the changelog before a major upgrade.
- The markup and the class names of *The markup contract* are a contract for a theme; the styles are not, and are
  restyled through the custom properties.
- 1.0.0 is the first release of every package, so there are no migration notes.

# Appendix A — Document history {.unnumbered}

| Version | Date | Changes |
|--------|------------|----------------------------------------------------------|
| 1.0 | 2026-12-05 | First version, for Mega Menu 1.0.0. |

Table: Document history
