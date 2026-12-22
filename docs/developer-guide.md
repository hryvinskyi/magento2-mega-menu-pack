---
title: Mega Menu
module: Hryvinskyi_MegaMenu
doc-type: Developer Guide
version: 1.0.0
lede: Install, configure, run and extend the mega menu that takes the place of a Magento theme's top menu, and the editor that changes it.
magento: 2.4.6 - 2.4.9
php: 8.1 - 8.5
published: 2026-12-22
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
a reference kind, a theme family or a display-rule fact, or styles it in a theme. The **User Guide** covers the
Admin workflows and what customers see.

The editor previews changes before they are saved. It autosaves the regular draft and saves campaigns on request.
Each kind describes the fields the editor can offer.

Every command block of this guide runs on the machine or container that serves the shop, from the Magento root (the
directory that holds `app/etc/env.php`), as the user the web server runs as — on a containerised shop, inside the
container. A block that runs somewhere else says so in its title.

| You want to | Read |
|------------------------------------------|----------------------------|
| Install the family and check it runs | *Installation* |
| Get one published menu onto the storefront | *First verified menu* |
| Understand versions, the written menu and what rewrites it | *Concepts* |
| Place a menu by hand, extend it, move menus between shops | *Recipes* |
| Make a kind of block, part or reference editable in the editor | *Describe a kind so the editor can edit it* |
| Trace an edit through preview and publication | *Editing a draft*, *The editor's endpoints*, *The preview route* |
| Integrate with version history and campaign scheduling | *Publishing and campaigns*, *The Versions endpoints* |
| Print, style or restyle the menu in a theme | *The storefront* |
| Run it in production | *Operations* |
| Look up a setting, a command, a table, a contract or an extension point | *Reference* |
| Run the family's tests | *Testing* |
| Fix a failure | *Troubleshooting* |
| Check limits on editing and deployment | *Limits* |

Table: Where to go

# Installation

## Requirements

| Requirement | Version |
|----|------------|
| Magento Open Source or Adobe Commerce | 2.4.6 – 2.4.9 (built and tested on 2.4.9) |
| PHP | 8.1 – 8.5, with the `intl` and `mbstring` extensions |
| Theme | Built on the platform's own front-end library (the admin labels such themes **Luma-based**). Another theme needs a module of its own that registers a theme family and a script adapter (*Add a theme family*). |
| Cron | The platform's cron, running every minute |
| `hryvinskyi/magento2-expression-tree` | `1.0.*`, installed by the metapackage |
| `hryvinskyi/magento2-category-availability` | `1.0.*`, installed by the metapackage |
| `hryvinskyi/magento2-admin-ui`, `hryvinskyi/magento2-icons`, `hryvinskyi/magento2-ui-form-elements` | `^1.6`, `^1.0` and `^1.4` respectively. All three are required by the Admin package. |
| `hryvinskyi/magento2-base`, `-head-tag-manager`, `-theme-assets`, `-admin-setup-wizard`, `-clock` | Pulled in by Composer through the packages above |
| Platform modules | Backend, Catalog, Catalog Inventory, Catalog Search, Checkout, CMS, Config, Cookie, Cron, Customer, Deploy, Developer, Directory, EAV, Page Cache, Rule (`Magento_Rule`), Sales, Store, Swatches, Theme, UI (`Magento_Ui`), URL Rewrite, User, Widget |

Table: Requirements

## Install with Composer

The metapackage `hryvinskyi/magento2-mega-menu-pack` installs the four Mega Menu packages and the
two shared modules they build on. Before a fresh installation, check that your Composer repository
offers releases of `hryvinskyi/magento2-admin-ui`, `hryvinskyi/magento2-icons` and
`hryvinskyi/magento2-ui-form-elements` that satisfy the constraints above.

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
bin/magento module:enable Hryvinskyi_Base Hryvinskyi_HeadTagManager Hryvinskyi_ThemeAssets Hryvinskyi_Icons Hryvinskyi_AdminUi Hryvinskyi_UiFormElements Hryvinskyi_AdminSetupWizard Hryvinskyi_Clock Hryvinskyi_ExpressionTree Hryvinskyi_CategoryAvailability Hryvinskyi_MegaMenuApi Hryvinskyi_MegaMenu Hryvinskyi_MegaMenuFrontend Hryvinskyi_MegaMenuAdminUi
```

The six packages the metapackage requires are the modules a store must have enabled: `Hryvinskyi_ExpressionTree`,
`Hryvinskyi_CategoryAvailability`, `Hryvinskyi_MegaMenuApi`, `Hryvinskyi_MegaMenu`, `Hryvinskyi_MegaMenuFrontend`
and `Hryvinskyi_MegaMenuAdminUi`. Composer also installs their dependencies, including `Hryvinskyi_Icons` for
shared glyphs and `Hryvinskyi_UiFormElements` for the display rule builder.

A package can also be required on its own — `hryvinskyi/magento2-mega-menu` without the storefront package gives a
store the menus, the versions and the commands and prints nothing — but a shop that shows a menu needs the engine,
the contracts, the storefront package and the admin package together.

A shop on a Hyvä theme installs the bridge by name; the metapackage only suggests it:

```bash
composer require hryvinskyi/magento2-mega-menu-hyva
```

See *The Hyvä bridge* for the theme checks. Install other integrations separately when the shop
uses them. Run the same upgrade, compilation and asset deployment steps after adding one.

| Optional package under `hryvinskyi/` | Magento module | Purpose |
|---|---|---|
| `magento2-mega-menu-cookie-consent` | `Hryvinskyi_MegaMenuCookieConsent` | Reads the statistics choice from Cookie Consent for eligible clicks. |
| `magento2-mega-menu-data-layer` | `Hryvinskyi_MegaMenuDataLayer` | Publishes `menu_click` with Data Layer when enabled. Requires PHP 8.3–8.4, the range of the Data Layer packages it needs. |
| `magento2-mega-menu-llm` | `Hryvinskyi_MegaMenuLlm` | Registers `mega_menu_suggestions` with AI Models `^1.0.2`. Requires PHP 8.4.1 or later in the PHP 8 series. |

Table: Optional integrations

**Use AI Models** and **Also Send to the Data Layer** are **Yes** after installation. Before you install the LLM or the
Data Layer package, set them to **No** if the merchant has not approved the data these services receive. Verify consent with the shop's actual consent banner.

## What the install creates

`setup:upgrade` creates fifteen tables, sixteen with the LLM package (*Reference → Tables*), and runs two data patches.
`Hryvinskyi\CategoryAvailability\Setup\Patch\Data\QueueFirstCount` queues the first count of the catalogue's figures.
`Hryvinskyi\MegaMenu\Setup\Patch\Data\MarkPublishedVersionsApplied` marks the versions already published as applied. It changes no setting, adds no cache type and writes no menu. See *Operations → Cron* for the eight jobs,
including the outbound address check and how to disable it.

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
   `Main menu`, choose **The header**, tick the store views, start from the catalogue and click **Create and open**.
   The drawer shows the identifier it worked out from the name: `main-menu`. The editor of the new menu opens. The
   menu is a draft, and the storefront is unchanged.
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
| **Menu** | A named navigation with an identifier (`main-menu`), a place (`header`, or `manual` for a widget or a layout block), and the store views it serves. |
| **Part** | A node of a menu's tree with an identifier that stays the same from version to version: an item, a category group, a column, a block. |
| **Version** | A numbered regular version, a working draft (at most one per menu) or a campaign. A campaign stores changes to the regular tree and can have a start and end time. |
| **The live version** | At an instant: the campaign that started latest among those running, otherwise the regular version in effect. A campaign's end instant falls outside it. |
| **The written menu** | A menu's live tree answered from the catalogue for one store view: names, addresses, the entries of category groups, figures and pictures. It is stored, and a page prints it without asking the catalogue. |
| **Visit** | What the server knows of a page view: the customer group, the store's date and what the page is. |
| **Display rule** | A condition over a visit, on a part. A part whose rule fails is not written into the page at all, with everything inside it. |
| **Variant** | The set of parts a class of visits is not shown. Visits with the same variant share one cached copy. |
| **Description** | What a kind of part, a shape of submenu or a kind of reference says about itself so a screen can edit it: its fields and their types, where it may stand, what it holds and what a new one starts with. |
| **Revision** | A version's save counter, starting at 1. Saving the draft's tree, Design or placement raises its revision. Placing the menu also saves the draft's placement. Each campaign save raises its own revision. Regular versions stay at 1. |
| **Preview** | A signed Storefront view of the saved draft or a temporary copy of the content on screen. |

Table: The model

## Writing and caching

**A menu is written when something it shows changes, not when a page asks.** A page reads two rows of the engine's
own tables and queries nothing of the catalogue, CMS, inventory or customers. A written menu that is missing is
written by the first request that needs it, by the same writer as cron uses.

What marks a written menu stale, and how long it takes to follow:

| Change | Reaches the written menu |
|---|---|
| A menu published, placed, renamed or deleted | At once, in the same request. |
| A category, CMS page or CMS block saved, moved or deleted (*Reference → Events*) | Once the Admin has answered, for a change a person makes there; within two cron runs for any other change. A product save is no signal. |
| A category that became empty or stopped being empty | Once the Admin has answered, for a change a person makes there; within two cron runs for any other change. A change of a figure alone is no signal. |
| The module's own settings saved in the Admin, and the **Inventory**, **Catalog** and **Web** sections | Once the Admin has answered. The module's own section also cleans the cached pages of the saved scope at once. |
| A scheduled publish or a campaign's start or end | Normally on the next cron run. For publication retries see *Be told that a menu went live*. |
| A day a display rule names | The menu's pages are cleaned within one cron run of the store's calendar reaching that day. |
| The nightly job (03:40) | Product counts, the products of products blocks and the values of filter links are worked out again. |

Table: What marks a written menu stale

**A person's change in the Admin is followed at once.** After the answer to a POST request of the Admin was sent,
`Hryvinskyi\MegaMenu\Plugin\FollowChangesAfterResponse` closes the session, retries failed cache purges, counts the
availability of what the request changed (up to 100 products and 100 categories) and, when there are marks, writes
every menu once for all of them. The save itself takes no longer. Under PHP-FPM and LiteSpeed the connection is ended
first; on another server it stays open until the work is done. A page opened before the write ends still shows the
menu of before. Of two saves at the same time, the second waits up to 30 seconds for the write of the first, and
writes again only when a mark is left. A failure is logged in `var/log/exception.log` and leaves the marks for the
next change or the minute job. An import, an order, an API call, a console command, a queue consumer (**Update
attributes** on the product grid runs in one) and a change of more than 100 products or 100 categories are followed
by the minute job.

Figures follow a slower rhythm than structure. Names, addresses, order and presence follow the catalogue as the table
says. Product counts, the products of a products block and the values of filter links are worked out whenever
a menu is written again: every night, at each publish, when a category or a CMS page or block is saved, and when a
category becomes empty or stops being empty. A product save, a price change or a stock change that leaves every
category as it was writes no menu again.

Each minute, `hryvinskyi_mega_menu_tick` retries failed writer purges, rewrites stale menus, applies due
placements and delivers publication notifications. It then processes campaign switches and cleans pages
when a display rule reaches a date it names.

> [!IMPORTANT]
> **Cron must run.** The schedule, and every change no person makes in the Admin, are followed from cron. While cron is
> down a campaign does not switch, and a category an import or an order took out of stock stays in the menu. The
> **Schedule** row of the settings screen shows when the engine's pass last ran.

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
compared, and the menu's cache tags are cleaned only when they differ: `mgm_<menu id>` when the bar or the
menu's own styles changed, `mgm_s_<menu id>` when the submenus changed, `mgm_st_<menu id>` when those styles changed. A write cleans the store view's `mgm_h_<store view id>` in three cases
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

A category never counted reads as 0, 0 and no stock. A change only queues what has to be counted again, and the job
`hryvinskyi_category_availability_refresh` counts the queue every minute, so a figure follows a change within two of
its runs. `RequestRecountInterface::recount()` counts what the request in progress queued without waiting for the job:
the engine calls it after a person's save in the Admin. What queues a recount:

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

## Editing a draft

The editor reads a printed tree, its **Design** and **Placement**, and the version's revision. The store view
selector controls the title being edited, linked names and the visit in the preview. Changing this selector
leaves the menu's placement alone. A display rule controls whether a visit gets a part. Screen settings control
whether the browser shows it at a particular width. Preserve explicit title overrides by store view code,
even when two views share a language.

An item that opens a submenu exposes its opening width (`w`) under **More settings** after **Display**.
For a **Banner**, the same section holds **Width** and **Height** (`img.w` and `img.h`) alongside the
tone. A tabbed submenu repeats one set of columns for every eligible child category. Edit the columns
once. A block that uses the current tab as its source resolves the category separately for each tab.

A regular draft autosaves 1.2 seconds after the last edit. **Save draft** requests a save immediately.
`Version\VersionEditingInterface::saveDraft()` takes a `Data\Version\DraftContentInterface`. It carries the tree,
Design and optional placement. Omitting placement in PHP preserves the draft's placement. A save stamps the
menu's `updated_at` and `updated_by`. Storefront placement and published content stay in effect until publication.

Pass the revision you read. The engine checks it under a lock in the write transaction. On a conflict it throws
`Exception\StaleDraftException` and stores nothing. Read the version again before reapplying your edits. Omitting
the revision in PHP skips this check. Use that option only for an intentional replacement.

The preview and checks can use a temporary copy before autosave runs. A successful preview confirms that the
tree and Design can be read. Saving also checks the placement. See *The preview route* for the cache lifetime,
the message exchange and recovery after a flush.

## Publishing and campaigns

The editor and **Versions** send the saved draft revision you reviewed. **Publish** checks it under
the menu lock before replacing any future publication. A mismatch leaves the schedule intact.

Scheduling captures the tree, Design and placement in a numbered regular version. Later edits stay in
the draft. The start must still be in the future under the lock. Only a future publication can be
canceled or replaced by another schedule. Publishing immediately supersedes outstanding placements,
preserves version numbering and follows normal history retention.

The scheduled version takes effect at `live_from` in UTC. Shoppers can still see the previous version
until cron applies the placement and refreshes the menu.

Select the regular version in effect before comparing placement. The editor, Versions,
`unpublishedChanges()` and the publication check use `$regular->getUnappliedPlacement() ?? $menu`.
They compare the place and the set of store view IDs. A due header assignment counts even while
`applied_at` is null. Once applied, the menu's current placement governs.

The editor opens a campaign over the regular version in effect, falling back to the draft before the first
publication. **Save** sends the edited tree to `versions/saveCampaign`. The engine stores changes keyed by part
ID (`set`, `move`, `add` and `remove`). Keep those IDs stable when importing trees. Changes to missing parts
are skipped. An addition needs its parent and a free ID. The campaign shares the regular menu's Design and
placement. **Schedule** sets the takeover and hand-back times. A campaign needs a regular version in
effect. The start is inclusive and the end exclusive. When campaigns overlap, the latest start wins.
For equal starts the campaign with the higher version ID wins.

**Versions** lists the draft, regular versions and campaigns. Its calendar resolves the menu for a shop day.
Compare changes against the same base the editor uses. Restoring a regular version replaces the draft's
tree and Design, keeps the draft placement and leaves publication to a separate action.

## How a kind describes itself

The editor carries no list of kinds and no list of fields. Each kind answers `describe()` with what it says about
itself, and the editor draws its forms and decides its drops from that, so a kind another module adds is edited with
no line of TypeScript.

| Contract | Describes | Answers `describe()` with |
|---|---|---|
| `Tree\StructuralKindInterface` | A kind of part that gives a menu its shape: an item, a column, a link, a category group among the links | `Data\Editing\KindDescriptionInterface` |
| `BlockKindInterface` | A kind of block that stands in a column | `Data\Editing\KindDescriptionInterface` |
| `Tree\SubmenuStructureInterface` | One shape of submenu, for one value of an item's `sub` | `Data\Editing\SubmenuDescriptionInterface` |
| `LinkKindInterface` | One kind of reference | `Data\Editing\ReferenceDescriptionInterface` |

Table: What describes itself

A description says what the kind's own `check()` demands, and no more: a field it calls required is a field `check()`
refuses a part without, and a place it names is a place the kind accepts. Where a kind of block and a structural kind
answer for one code, the structural kind is the description, as it is for the parser. A kind that answers null is left
out: the editor shows a part of it without a form and keeps every field of it.

A description lists the kind's fields and their types (*Reference → The kind description*). It also gives
the places the kind may stand in (`Tree\Place`), the place of its children and the fields and children a
new part starts with. A field can specify a limit of 40 characters. The editor chooses the input width.
Each module supplies translated labels for its kinds and fields.

The server owns every rule. The editor mirrors them for feedback — a drop that would be refused is not offered — and
the server checks again on save: the parser refuses a tree a kind will not read, and the Admin answers with the place
of the fault.

## Theme families and script adapters

A **theme family** is a set of themes that share breakpoints and a way of running scripts. A store view's family is
the first, by `sortOrder`, whose `matches()` accepts the store view's theme. `Hryvinskyi_MegaMenuFrontend` registers
the family `standard` (admin label **Luma-based**) with `sortOrder` 1000, which matches every theme no other family
claims: breakpoints `xs` 480, `s` 640, `m` 768, `l` 1024, `xl` 1440, the bar from `m`, default adapter `requirejs`.

A family also has a **bar type** (`getBarType()`, `Hryvinskyi\MegaMenuApi\Api\Data\Storefront\BarTypeInterface`): the
font and the measures its storefront draws the bar with, so that the editor can tell, in the browser, whether a bar
fits on one line. Every value is the one the family's style sheets and theme set:

| Value | `standard` | `hyva` | Where the storefront sets it |
|---|---|---|---|
| `fontFamily` | `'Open Sans', 'Helvetica Neue', Helvetica, Arial, sans-serif` | `'Segoe UI', 'Helvetica Neue', Arial, sans-serif` | the theme's base font: Luma's `@font-family__base`; the Hyvä default theme's Tailwind `fontFamily.sans` |
| `fontFile` | `fonts/opensans/semibold/opensans-600.woff2` | empty: the visitor's own fonts | Luma's `@font-face` for Open Sans 600, which the blank theme declares |
| `weight`, `size`, `capsSize` | 600, 14, 12.5 | 600, 14, 12.5 | `--mm-bar-weight`, `--mm-bar-size`, `--mm-bar-caps-size` in the menu's critical style |
| `letterSpacing`, `capsLetterSpacing` | 0, 0.09 em | 0, 0.09 em | none on the bar's links; `.09em` on a menu in capitals |
| `gap` | 28 | 28 | `--mm-bar-gap` |
| `toggleWidth` | 24 | 24 | the control beside a link whose submenu opens on hover, 22 px, and the item's gap of 2 px |
| `openMark`, `openMarkGap` | ▾, 6 | ▾, 6 | the mark after a title that opens its submenu on click (`.mm__link--toggle::after`) |
| `outsideMark`, `outsideMarkGap` | ↗, 4 | ↗, 4 | the mark after a link to another site (`.mm__link--ext::after`) |
| `badgeBase`, `badgeSize`, `badgeWeight`, `badgeLetterSpacing` | 18, 10, 600, 0.06 em | 18, 10, 600, 0.06 em | `.mm__badge`: 6 px of margin and 6 px of padding on each side, its text |
| `maxWidth` | 1280 | 1280 | `--mm-max-width` |
| `sideRoom` | 40 | 88 | the bar's own padding, `--mm-gutter` on each side; on Hyvä also the header's `container` padding, 24 px on each side |

Widths are in pixels; a mark is measured in the bar's font. The room a bar has at a width is
`min(width, maxWidth) − sideRoom`. On Hyvä the bar shares its row with the logo and the header's icons, which the
shop's own logo sizes: the room counts neither, so a Hyvä bar can wrap sooner than the editor says.

When the preview reports `barRoom` for the store view at its first bar breakpoint, the editor uses the
measured room in place of that estimate. See *Messages between the editor and the frame*.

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
`getOptionalReferences()`, `describe(): ?KindDescriptionInterface` (what the editor edits the block by, *Describe a kind
so the editor can edit it*) and `write(PartInterface $part, WriteContextInterface $context): ?WrittenBlockInterface`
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

- `$view` — `Hryvinskyi\MegaMenuFrontend\Api\BlockViewInterface`: `getMenu()`, `getStoreId()`, `getCustomerGroupId()`,
  `getBlockName(WrittenBlockInterface $block)`, `getLinkClasses(WrittenLinkInterface $link)`,
  `getAllClasses(WrittenLinkInterface $link)` (for the **All ‹title›** link a block ends with),
  `getAllText(WrittenEntryInterface $entry)`, `getPicture(WrittenPictureInterface $picture)`,
  `getPictureAttributes(string $url, string $url2x, int $width, int $height, string $alt)` and
  `renderPicture(array $attributes)`;
- `$part` — `Hryvinskyi\MegaMenuApi\Api\Data\Written\WrittenBlockInterface`, the written block;
- `$renderer` — the renderer itself, which prepares whatever its template needs beyond the written block.

The template prints its own heading, and prints nothing to leave the block out with its wrapper.
`variesByCustomer()` is true for a block whose content the customer group or the currency changes; it adds the
visitor's vary string to the cache key.

A renderer whose template prints pictures also implements `Hryvinskyi\MegaMenuFrontend\Api\PicturedBlockInterface`.
Write such a renderer as a class of your own: `TemplateBlockRenderer` does not implement the interface. Its
`getPictures(WrittenBlockInterface $part, BlockViewInterface $view)` returns, for each picture the template prints and
in their order, the attributes that `$view->getPicture()` or `$view->getPictureAttributes()` gives. They include `alt`,
and `loading` when pictures wait for the panel to open. Let the template print the same attributes, so that the two
cannot differ. The check `picture_weight` reads `src`, `srcset`, `width` and `height` of them, and counts no picture of a
renderer without the interface.

## Add a kind of submenu

A submenu takes three members: a structure, a writer and a renderer.

- **The structure** is the value of an item's `sub`, where it may open and what it needs. It is a member of the engine's
  pool `Hryvinskyi\MegaMenu\Model\Tree\Structure\SubmenuStructures`, argument `structures`, and implements
  `Hryvinskyi\MegaMenuApi\Api\Tree\SubmenuStructureInterface`: `getCode()`, `opensIn(Place $place, int $depth)`,
  `placeOfChildren()`, `getRequiredFields()` and `describe()`. The parser accepts the code in an item's `sub`, and the
  editor offers the shape under **Opens** where `opensIn()` allows it, from what `describe()` answers.
- **The writer** turns the item into a written submenu. It is a member of
  `Hryvinskyi\MegaMenu\Model\Write\Submenu\SubmenuWriters`, argument `writers`, and implements
  `SubmenuWriterInterface` of the same namespace: `getCode()`, the same value of `sub`, and
  `write(PartInterface $item, WriteContextInterface $context, LinksWriterInterface $links): ?WrittenSubmenuInterface`.
  A menu with a `sub` that has no writer cannot be written: *No submenu writer is registered as "‹code›".* Both types are
  internal, not `@api`.
- **The renderer** prints the written submenu. It is found by the submenu's `getKind()`, not by `sub`. The built-in
  shapes `drop`, `mega` and `tabs` are written as the kinds `dropdown`, `panel` and `tabs`.

`Written\SubmenuFactoryInterface` builds these three kinds only. A writer that uses it needs no renderer of its own: the
built-in one prints its submenu. A writer that returns its own `WrittenSubmenuInterface` with another kind needs a renderer
under that kind. The engine stores a submenu's kind, its full-width flag, its entries, its columns and its tabs, and
nothing else, so keep what the renderer needs in these.

A renderer is a member of `SubmenuRenderers` and implements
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

- `$view` — `Api\SubmenuViewInterface`: `renderColumns(array $columns)`, `getTabId(WrittenTabInterface $tab)`,
  `getTabPanelId(WrittenTabInterface $tab)` and `getTabAllText(WrittenTabInterface $tab)`;
- `$entry` — `Hryvinskyi\MegaMenuApi\Api\Data\Written\WrittenEntryInterface`, the entry whose submenu it prints;
- `$entries` — `Api\EntryListInterface`: `render(WrittenEntryInterface $entry)`, for a submenu that holds entries as
  a dropdown does. An entry printed with it carries the same item, control and panel as an entry of the bar, so a
  submenu inside a submenu is printed to any depth.

A submenu kind with no renderer prints its control and a panel holding only its head.

## Add a kind of reference

A reference is any `link`, `root`, `src` or `cat` field of the tree; its `k` names the kind. Implement
`Hryvinskyi\MegaMenuApi\Api\LinkKindInterface`, which adds `getCode()` and `describe()` to three roles — `check()` of
`Reference\ReferenceCheckInterface` (what the tree parser asks), `resolve()` of
`Reference\ReferenceResolverInterface` (what the reference is in one store view, which is what writing a menu
needs), and `export()`, `import()`, `nameOf()`, `addressOf()` of `Reference\PortableReferenceInterface` (how it
travels to another shop). `describe(): ?ReferenceDescriptionInterface` says what the editor writes for a reference of
the kind (*Describe a kind so the editor can edit it*):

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

## Describe a kind so the editor can edit it

A kind the editor can edit answers `describe()`. A description is built with two factories that a kind takes by
interface: `Editing\FieldDescriptionFactoryInterface`, one method for each type of field, and
`Editing\KindDescriptionFactoryInterface`, with `kind()` for a part that gives the menu its shape, `block()` for a
block, `submenu()` for a shape of submenu and `referenceKind()` for a kind of reference. This is the description of the
block of *Add a kind of block*, whose `check()` accepts the fields `t`, `limit`, `open`, `cond` and `hide`:

```php {title="Acme\StoreLocator\Model\MegaMenu\StoresBlock"}
public function __construct(
    private readonly FieldDescriptionFactoryInterface $fields,
    private readonly KindDescriptionFactoryInterface $kinds
) {
}

public function describe(): ?KindDescriptionInterface
{
    return $this->kinds->block(
        'stores',
        (string)__('Stores'),
        'storefront',
        [
            $this->fields->titles('t', (string)__('Heading'), (string)__('Content')),
            $this->fields->number('limit', (string)__('How many stores'), (string)__('Content'), 1, 10, true),
            $this->fields->flag('open', (string)__('Only stores that are open now'), (string)__('Content')),
            $this->fields->rule('cond', (string)__('Shown when'), (string)__('Visibility')),
            $this->fields->screens('hide', (string)__('Hidden on'), (string)__('Visibility')),
        ],
        null,
        ['limit' => 5]
    );
}
```

Register the kind in the pool of *Add a kind of block*, as before: the editor reads the pool, so nothing else is
registered for the editor. The arguments of `block()` are the code, the label, the icon, the fields, the place of what the block
holds (null for a block that holds no part; `Place::Block` for one that holds links) and the starting values.
`kind()` adds the places the kind may stand in, the kinds a new part starts out holding and the field whose value names
what opens under it. The types of field and the members of a description are in *Reference → The kind description*.

What a description has to keep true:

- **It agrees with `check()`.** A field the description calls required is one `check()` refuses a part without; a
  field it names is one `check()` accepts. The editor mirrors the rules and the server checks again on save, so a
  description that promises more than `check()` accepts is refused on save with the place of the fault, and one that
  promises less offers less than the kind can hold.
- **A field left out is kept.** A field the description does not name is not drawn, and the editor writes the part
  back with that field as it found it.
- **A required field with no starting value is the person's to fill.** A new part starts with `startingValues` in the
  stored form. A required field it does not carry is empty, and until the person fills it in the draft is refused on
  save and the editor says at which place. Give a field a starting value when a sensible one exists.
- **Starting values travel as plain data.** The editor receives text, whole numbers, flags and objects of those nested
  once more. A value deeper than that, or a value that holds nothing, is left out whole rather than half copied, and
  the field starts empty.
- **A kind that cannot be edited answers null.** A part of it is shown without a form and kept whole.

Use `condition()` for a field that depends on where a part stands or what a neighboring field contains.
Pass it as `shownWhen`. A kind's optional `designFields` describe the fields stored together under `ds`.
See *The kind description* for the field types.

## Offer a shared icon

The icon in `block()` identifies the kind in the editor. The icons a merchant can select for a part come from two
places: the menu's own icons, which the editor shows first, and every icon set the shop offers, which **All icons**
opens.

### One of the menu's own icons

Use a glyph in the Storefront's icon set. The default set is `material-symbols-outlined`. The following
registration illustrates the existing `storefront` choice. Use a distinct glyph name and key for your addition.

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Editing\PartIcons">
    <arguments>
        <argument name="names" xsi:type="array">
            <item name="storefront" xsi:type="string">storefront</item>
        </argument>
    </arguments>
</type>
```

`Editing\PartIconsInterface::names()` supplies these names. The engine contributes them to
`Hryvinskyi\Icons\Model\PageGlyphs` through `providers`. Declare additional Admin controls under `names`
in `etc/adminhtml/di.xml` on that class, grouped by icon set. The preview clones the server-rendered plus glyph for
**Add a block**.

### An icon set of your own

**All icons** lists what `Hryvinskyi\Icons\Api\IconCatalogueInterface::sets()` answers: `material-symbols-outlined`,
`material-symbols-filled` and `lucide`. A set you add to that catalogue appears there, in the checks of a stored menu
and on the Storefront without a change in the menu's modules. The README of `hryvinskyi/magento2-icons`,
*Adding glyphs and sets*, shows the two registrations: the set in `IconSetPool`, and its label with its search names
in `IconCatalogue`.

### How a part's icon is stored and drawn

```json
{"ic": {"k": "icon", "v": "local_offer", "pos": "before"}}
{"ic": {"k": "icon", "v": "house", "set": "lucide", "pos": "above"}}
```

- Without `set`, `v` is one of the menu's own icons. The Storefront draws it from the set the menu is drawn from.
- With `set`, `v` is the name of a glyph in that set. The Storefront draws it from that set, with the
  set's own view box and presentation attributes, so an icon of lines is not filled.
- Reading a tree refuses a set that is not offered and an icon the set does not hold. The message names both.
- Keep a set offered, and its names answered, while a menu uses its icons. A stored tree with an icon that is gone does
  not read: the Admin cannot open that version, and the menu cannot be written again. A menu that is already written
  prints without the icon and logs a warning.

`Hryvinskyi\MegaMenuFrontend\Model\Render\PartIconDrawings::of($name, $set = '')` answers the drawing. An icon that its
set does not hold is left blank, with a warning that names the icon and the set. To draw the menu's own icons from
another set, for every theme and store view, set the arguments `set` and `glyphs` of that class in a module's
`etc/di.xml`. The README of `hryvinskyi/magento2-mega-menu-frontend`, *Draw the icons from another set*, has the
example for Lucide.

## Add a phone bar link

Implement `Hryvinskyi\MegaMenuFrontend\Api\BottomBarLinkInterface`. Supply a distinct `getCode()`,
a translated `getLabel()` and a drawing name from `getIcon()`. Return the destination for the store view
from `getUrl(int $storeId)`. For a drawer button return an empty URL and have `opensDrawer()` return true.
Have `opensSearch()` return true for a link that opens the search of the theme's header, and `showsCartCount()`
for one that carries the number of items in the cart; return false from the ones that do not apply. Each link is
drawn twice, in outline and filled, so use a name that both icon sets have, `material-symbols-outlined` and
`material-symbols-filled`.
Keep visitor data out of the link because the page cache shares the markup. The browser fills in the number.

The pool prints links in registration order. Here is the built-in account link. Give your implementation
its own item key and class name.

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenuFrontend\Model\Render\BottomBarLinks">
    <arguments>
        <argument name="links" xsi:type="array">
            <item name="account" xsi:type="object">HryvinskyiMegaMenuBottomBarAccount</item>
        </argument>
    </arguments>
</type>
```

## Add a menu check

Implement `Hryvinskyi\MegaMenuApi\Api\Check\MenuCheckInterface`. Give the check a stable `getCode()`.
In `findings()` use the subject's draft and store IDs. Build each result with
`Check\FindingFactoryInterface::create($code, $tone, $partId, $storeId, $facts)`. Supply a part ID for
a finding about a specific part. When nothing is wrong, return at least one finding with
`Data\Check\FindingTone::Ok`.

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Check\MenuChecks">
    <arguments>
        <argument name="checks" xsi:type="array">
            <item name="store_hours" xsi:type="object">Acme\StoreLocator\Model\Check\StoreHours</item>
        </argument>
    </arguments>
</type>
```

A check that needs the menu as a store view shows it, with its category entries, products and pictures, implements
`Check\WrittenMenuCheckInterface` instead. Its `findingsIn(array $menus)` receives one
`Data\Written\WrittenMenuInterface` for each store view the menu is checked for, or an empty list when there is no
draft to write. Writing a menu costs as much as a page of the storefront, so it is written once for a run and every
check reads the same menus: never write one in a check. Register it in the pool of these checks:

```xml {title="etc/di.xml"}
<type name="Hryvinskyi\MegaMenu\Model\Check\WrittenMenuChecks">
    <arguments>
        <argument name="checks" xsi:type="array">
            <item name="store_pictures" xsi:type="object">Acme\StoreLocator\Model\Check\StorePictures</item>
        </argument>
    </arguments>
</type>
```

Inspect `findings` in the `editor/checks` response for both a failing draft and a passing one. The runner
collects every provider's results. The response preserves your code and facts.

The editor maps an unknown code to `other`, discards its facts and shows a generic message. A custom
message needs a reader for the code and its facts in `editor/adapters/checks.ts` and wording in
`editor/ui/check-words.ts`, with the corresponding types and translated phrases.

## Let the editor search for a kind of reference

The editor can list categories and pages through `Reference\CatalogueListInterface`. For a search,
`LinkSearchInterface::find($words, $storeId, $page, $perPage)` asks the kinds in `LinkKinds` that implement
`Reference\ReferenceSearchInterface`. Implement that role for a reference with searchable targets.

A kind takes the role on by implementing the interface beside `LinkKindInterface`, and registers nothing more. Its
`find()` answers at most `getLimit()` matches of the words in `getStoreId()`, in an order the same words always answer
in, and builds each with `Reference\ReferenceMatchFactoryInterface::found($kind, $label, $reference, $name, $path)`.
This is the search of the brand kind of *Add a kind of reference* (its methods of the three other roles are omitted):

```php {title="Acme\Brands\Model\MegaMenu\BrandLinkKind"}
public function __construct(
    private readonly ReferenceMatchFactoryInterface $matches,
    private readonly FieldDescriptionFactoryInterface $fields,
    private readonly KindDescriptionFactoryInterface $kinds,
    private readonly BrandNamesInterface $brands
) {
}

public function describe(): ?ReferenceDescriptionInterface
{
    return $this->kinds->referenceKind('brand', (string)__('A brand'), [
        $this->fields->number('id', (string)__('The brand'), '', 1, null, true),
    ]);
}

public function find(ReferenceQueryInterface $query): array
{
    $found = [];
    foreach ($this->brands->named($query->getStoreId(), $query->getWords(), $query->getLimit()) as $brand) {
        $found[] = $this->matches->found(
            'brand',
            (string)__('A brand'),
            ['k' => 'brand', 'id' => $brand->getId()],
            $brand->getName(),
            ''
        );
    }

    return $found;
}
```

`$reference` is the whole object the editor writes into the tree, the `k` field included, so the editor adds a thing
without knowing what a reference of the kind holds. `$name` is the thing's own name in the store view, and `$path` is
what tells two things of one name apart, such as the category a category stands under, or `''` where nothing does. A
kind that answers more than `getLimit()` matches is held to the limit. Words that are blank are no search: nothing is
asked of the shop.

A field accepts the kinds of reference that its own description lists, so a new kind is offered in the fields of a
block you add when they list it. The fields of the engine's own kinds list the engine's six.


## Add a theme family

Implement `Hryvinskyi\MegaMenuApi\Api\Storefront\ThemeFamilyInterface` — `getCode()`, `getLabel()`,
`matches(ThemeInterface $theme)`, `getBreakpoints()`, `getBarFrom()`,
`describeBreakpoints(string $storeViews, string $breakpoints)`, `getDefaultAdapter()`, `getColours()`, `getBarType()` — or make a virtual type of `Hryvinskyi\MegaMenuFrontend\Model\Storefront\FallbackThemeFamily`, whose
constructor takes `code`, `label`, `breakpoints`, `barFrom`, `breakpointsSentence`, `defaultAdapter`, `colours` and
`barType` and which matches every theme. `breakpointsSentence` is what the **Breakpoints** row of the settings says: `%1`
is the store views, `%2` the breakpoints and `%3` the width of the bar. The bar type is a virtual type of `Hryvinskyi\MegaMenuFrontend\Model\Storefront\BarType`, with
the values your theme and style sheets draw the bar with (*Theme families and script adapters*): the font family, the
font file, the two marks, and every other value by name in `measures`. A missing measure, a width below 0, a size of
0, a weight outside 1–1000 or an empty font family is refused when the family is made.

A family of specific themes takes a `sortOrder` below 1000, so it is asked before the family that claims the rest.
This is how the `standard` family is registered:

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
        <argument name="breakpointsSentence" xsi:type="string" translate="true">%1: %2; a bar from %3.</argument>
        <argument name="breakpoints" xsi:type="array">
            <item name="xs" xsi:type="number">480</item>
            <item name="s" xsi:type="number">640</item>
            <item name="m" xsi:type="number">768</item>
            <item name="l" xsi:type="number">1024</item>
            <item name="xl" xsi:type="number">1440</item>
        </argument>
        <argument name="barFrom" xsi:type="string">m</argument>
        <argument name="defaultAdapter" xsi:type="string">requirejs</argument>
        <argument name="colours" xsi:type="array">
            <item name="ink" xsi:type="string">#333333</item>
            <item name="bar" xsi:type="string">#ffffff</item>
            <item name="panel" xsi:type="string">#ffffff</item>
            <item name="soft" xsi:type="string">#6d6d6d</item>
            <item name="accent" xsi:type="string">#c4281c</item>
        </argument>
        <argument name="barType" xsi:type="object">HryvinskyiMegaMenuStandardBarType</argument>
    </arguments>
</virtualType>
<virtualType name="HryvinskyiMegaMenuStandardBarType" type="Hryvinskyi\MegaMenuFrontend\Model\Storefront\BarType">
    <arguments>
        <argument name="fontFamily" xsi:type="string">'Open Sans', 'Helvetica Neue', Helvetica, Arial, sans-serif</argument>
        <argument name="fontFile" xsi:type="string">fonts/opensans/semibold/opensans-600.woff2</argument>
        <argument name="openMark" xsi:type="string">▾</argument>
        <argument name="outsideMark" xsi:type="string">↗</argument>
        <argument name="measures" xsi:type="array">
            <item name="weight" xsi:type="number">600</item>
            <item name="size" xsi:type="number">14</item>
            <item name="capsSize" xsi:type="number">12.5</item>
            <item name="letterSpacing" xsi:type="number">0</item>
            <item name="capsLetterSpacing" xsi:type="number">0.09</item>
            <item name="gap" xsi:type="number">28</item>
            <item name="toggleWidth" xsi:type="number">24</item>
            <item name="openMarkGap" xsi:type="number">6</item>
            <item name="outsideMarkGap" xsi:type="number">4</item>
            <item name="badgeBase" xsi:type="number">18</item>
            <item name="badgeSize" xsi:type="number">10</item>
            <item name="badgeWeight" xsi:type="number">600</item>
            <item name="badgeLetterSpacing" xsi:type="number">0.06</item>
            <item name="maxWidth" xsi:type="number">1280</item>
            <item name="sideRoom" xsi:type="number">40</item>
        </argument>
    </arguments>
</virtualType>
```

The editor loads `fontFile` from the storefront: it is a file of the theme, addressed as the first store view of the
family serves it. Leave it empty when the theme draws the bar in the visitor's own fonts.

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
code. `Hryvinskyi\MegaMenuApi\Api\Storefront\ScriptAdapterInterface` is `getCode()`, `getLabel()` and
`getNameInSentence()`; `Hryvinskyi\MegaMenuFrontend\Model\Storefront\ConfiguredScriptAdapter` takes `code`, `label`
and `nameInSentence`. A bootstrap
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
        <argument name="nameInSentence" xsi:type="string" translate="true">a RequireJS module</argument>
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

- `start(nav, hooks?)` returns `{stop(), setDrawer(open)}`. An adapter whose theme opens the drawer by a script of
  its own calls `setDrawer`. The hooks, all optional:

  | Hook | What the adapter gives, or is told |
  |---|---|
  | `drawer` | The drawer the theme brings: `box`, its element; `openers`, the selector of the theme's buttons for it; `sections`, the selector of the sections in the box. |
  | `search` | The search of the theme's header: `exists()` and `open()`, which shows the field and puts the focus in it. |
  | `watchCart(told)` | Hands the visitor's private cart data to `told`, at once and at each change. Returns the function that stops. |
  | `submenusInserted(panels)` | Told of the panels filled by submenus that arrived after the page. |
  | `submenuOpened(id)` | Told the `id` of the panel of each submenu a person opened, once for each opening. A submenu that opened without its links is told when they arrive, if it is still open. A submenu the page shows by itself is not told. |

- Any script may dispatch the event `mm:drawer` on the `nav`, with a boolean `detail`, to open or close the drawer
  without moving the focus. The `nav` dispatches `mm:screen`, which bubbles, once the menu has become a bar (`detail`
  true) or a drawer (false).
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
| `LinkKinds`, `BlockKinds`, `PartKinds`, `SubmenuStructures`, `ProductSources`, `VisitFacts`, `PageTypes`, `ScriptAdapters` | the member's own `getCode()` | is free; it only lets another module replace or remove the item |
| `BlockRenderers`, `SubmenuRenderers` | the member's own `getKind()` | is free, as above |
| `FamilyPresentations` | the item name, read as the family's code | **must be the family's code** |
| `AdapterBootstraps` | the item name, read as the adapter's code | **must be the adapter's code** |
| `ChangeListenerPool` | the item name, which only names the listener | is free |
| `ThemeFamilies`, `MenuSeeds` | nothing: the whole list is walked in `sortOrder` order | is free; the `sortOrder` decides which family is asked first and in which order the seeds are offered |

Table: What a pool finds a member by

## Be told that a menu went live

Listen for `hryvinskyi_mega_menu_live_changed` when a menu goes live, changes placement or name, or is
deleted. Saving or deleting a campaign on a live menu also triggers the event. On a live menu, scheduling,
replacing or canceling a future publication dispatches `switched` with empty `store_ids` after commit.
This lets the writer update the next switch time. Canceling when nothing is pending sends no event.

```xml {title="etc/events.xml"}
<event name="hryvinskyi_mega_menu_live_changed">
    <observer name="acme_cdn_purge" instance="Acme\Cdn\Observer\PurgeMenuPages"/>
</event>
```

The event carries `menu_id`, `reason` (`published`, `placed`, `renamed`, `deleted`, `switched`) and
`store_ids` (sorted, unique store view IDs for changed headers). Treat unknown reasons as menu changes.

Immediate publication dispatches after commit. For scheduled publications, the minute job checks the
earliest due version under the menu lock. It commits placement, header assignments, `applied_at`,
history cleanup and one notification together. On rollback the version remains due (see *Operations → Cron*).

After commit, the job holds its cron lock while reading notifications in `flag_id` order and delivering
them (see *Reference → Tables*). It purges affected header cache tags, dispatches the event with reason
`published` and only then deletes the notification. If delivery fails, the next run retries it without
reapplying placement or reassigning headers.

**Make observers idempotent.** A crash between dispatch and deletion can cause a repeat delivery,
even after a newer version goes live. The event has no version ID. Refresh from the current menu
instead of counting events as publications.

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

**Campaign dates.** The command keeps the dates the file gives a campaign. In the Admin, a role without
`Hryvinskyi_MegaMenu::publish` imports campaigns without dates, and the preview lists them as `undated`.
A PHP caller passes `false` as the fourth argument of `import()` for the same effect.

**Missing links.** By default, import leaves out unresolved references. Use `--keep-missing-as-address`
or **Keep as an address** to retain the exported URL wherever the field accepts it. The preview offers
an address only if at least one use survives. The imported link count includes only references that
remain in the imported menu and its campaigns.

The regular tree parser checks a campaign addition under its chain of parents. If it rejects a retained
address, import retries without it, subject to the same limit as for the regular tree. Import drops an
optional link but keeps its block. A missing required link removes the part and its children. For example,
a **Filter links** block needs a category. An ordinary link in the same column can keep the category's
URL even when the filter drops out. A `set` change is tried on the part it changes, within the part's
holders. It loses a field whose block refuses the retained address, keeps its other fields, and
disappears if empty.

**Campaign order.** Import tracks omitted siblings separately for each campaign and parent. An `add`
or `move` skips only omitted siblings before its destination. A move first removes the part from its
old position. If a surviving addition reuses an omitted part's ID, import removes the old slot before
calculating the new position. Suppose import drops `X` from `[X, A]`. A campaign that adds `X` at
position 0 and `Y` at position 1 produces `[X, Y, A]`. The export format remains `1`.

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

For `main-menu` on a standard theme, `menu.phtml` prints the critical style and the menu's own styles,
then renders the navigation through `menu/nav.phtml`. The bottom bar of a menu placed by hand, the stylesheet link,
when needed, and the script adapter's bootstrap follow the navigation.

The handle puts two more blocks in the page. `hryvinskyi.mega_menu.drawer_foot` stands after the menu and prints
what is under the list in the drawer: **Sign in** or **Account**, the languages and the currencies. It is part of the
page and not of the printed menu, because who is signed in, the currency and the store view are what the platform
keeps a separate copy of a cached page for. `hryvinskyi.mega_menu.bottom_bar` stands last in `footer-container` and
prints the header menu's bottom bar, a `nav` of its own; a page layout without that container has none.

```html
<nav class="mm mm--align-center mm--caps mm--bar-m" aria-label="Main" data-mm="main-menu"
     data-mm-trigger="hover" data-mm-mobile="drill" data-mm-anim="fade">
  <script type="application/json" data-mm-config>{"hoverDelay":150,"barFrom":768,"submenus":null}</script>
  <noscript><details class="mm__open"><summary>Menu</summary></details></noscript>
  <div class="mm__top">
    <span class="mm__top-title">Menu</span>
    <button type="button" class="mm__close"><span class="mm__sr">Close the menu</span></button>
  </div>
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

A theme that overrides `menu.phtml` reads two things from `MenuPrintInterface`.

- `getNav()` — `ViewModel\MenuNav`: the `nav` itself. `getName()`, `getMenuCode()`, `getClasses()`, `getTrigger()`,
  `getMobile()`, `getAnimation()`, `getConfig()`, `hasBurger()`, `getPlainOpener()`, `renderPlainOpener()`,
  `getBarId()`, `getRootAttributes()`, `renderCriticalStyle()`, `renderOwnStyles()`, `renderNav($entries)`,
  `renderBottomBar()`, `renderBottomBarBeside()` (the bottom bar of a menu placed by hand, printed after its `nav`),
  `renderStylesheet()`, `renderBootstrap()` and `getScriptInit($component)`.
- `getEntries()` — `ViewModel\MenuEntries`: one entry of the bar with everything inside it. `getEntries()`,
  `render($entry)`, `getItemClasses($entry)`, `getLinkClasses($link)`, `opensOnClick()`, `hasEmptyPanels()`,
  `getPanelId($entry)`, `getPanelClasses($entry)`, `renderPanelContent($entry)`, `getShowText($entry)`,
  `getHideText($entry)` and `getAllText($entry)`.

Each of them is null when there is nothing to print, and the template returns. A theme that overrides
`bottom-bar.phtml` reads `getNav()` alone, from `NavPrintInterface`. The block that answers submenus asked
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
  `mm__tabs`, `mm__tabitem`, `mm__tab`, `mm__tabpanel`, `mm__count`, `mm__badge`, `mm__all` (`--self`), `mm__level`,
  `mm__level-title`, `mm__back`, `mm__close`, `mm__more` (`--same` when the head of its panel leads to the same page),
  `mm__top`, `mm__top-title`, `mm__open` for the disclosure that opens the list without a script, and `mm__burger` for
  the menu's own button, printed only for a theme family whose presentation brings no drawer of its own.
- The foot of the drawer: `mm__foot`, `mm__foot-row`, `mm__foot-choice`, `mm__foot-list`. The bottom bar:
  `mm__bottom`, `mm__bottom-link`, `mm__bottom-icon` (`--chosen`), `mm__bottom-count`. Both are `.mm` too.
- While the drawer is open, the element that holds it has `role="dialog"`, `aria-modal="true"` and `data-mm-dialog`:
  the theme's `.nav-sections` where the menu stands in it, otherwise the nearest `.mm-drawer` around the `nav`,
  otherwise the `nav` itself.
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
- Each item of the bar, each column and each block carries `data-mm-part`, the identifier of the part of the tree it was
  written from, and `data-mm-key`, the key that is unique to it in the written menu. The entries a category group
  yields share the group's `data-mm-part`. The render of a draft reads `data-mm-part` to tell the editor what was
  clicked (*Reference → The preview route*).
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
  storefront package's `etc/view.xml`), which a theme changes as it changes any product image. The card names the
  product's colour, or how many there are, from the platform's index of attribute values. The attribute `color` is in
  that index only while it is used in layered navigation or in advanced search; otherwise the card names no colour.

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
| `--mm-row-height` | `54px` | The least height of a row in the drawer |
| `--mm-bar-ink` | `--mm-ink` | The colour of the bar's links |
| `--mm-bar-height` | `48px` | The height of the bar |
| `--mm-bar-size` | `14px` | The type size of the bar's links |
| `--mm-bar-caps-size` | `12.5px` | The type size when the bar is in capitals |
| `--mm-bar-weight` | `600` | The type weight of the bar's links |
| `--mm-bar-gap` | `28px` | The gap between the bar's items |

Table: Custom properties of the critical style

The full stylesheet adds `--mm-soft` (`#6d6d6d`), `--mm-line` (`#d1d1d1`), `--mm-panel-bg` (`#fff`), `--mm-shadow`,
`--mm-scrim`, `--mm-z` (`100`), `--mm-focus` (`currentColor`), `--mm-heading-font` (`inherit`),
`--mm-wait` and `--mm-wait-height` (the placeholder of an empty panel opened before its
content arrived). A single item takes `--mm-item-ink`, which the full stylesheet declares as `var(--mm-hl)`. `--mm-shown` (`block` or `grid`) is the
menu's own: it carries how a panel is laid out when it opens, and a theme has no reason to set it.

| Property | Default | Sets |
|---|---|---|
| `--mm-drawer-bg` | `#fff` | The background of the drawer |
| `--mm-drawer-panel-bg` | `#f7f7f7` | The background of a submenu that unfolds in place |
| `--mm-drawer-head` | `56px` | The least height of the drawer's head and of a submenu's |
| `--mm-drawer-top` | `0` | Where the drawer starts, for a page that keeps something above it |
| `--mm-drawer-z` | `810`; `45` on Hyvä | The layer of the drawer: over the bottom bar, under the theme's own modal windows |
| `--mm-bottom-z` | `800`; `40` on Hyvä | The layer of the bottom bar |

Table: Custom properties of the drawer and the bottom bar

The element that holds the drawer may not be a `.mm`. Set the drawer's properties, and any other the drawer is to share,
on both: `.mm, [data-mm-dialog] { --mm-drawer-bg: #f3eee6; }`.

There is one full stylesheet per theme family and one small critical style per breakpoint a bar may start at, so the
page links nothing that depends on a menu's own Design. The critical style holds what the first paint needs — the
bar's box and the type of its links — so nothing moves when the full sheet arrives. The header's menu gets its
stylesheet link at the end of the body, where it holds back no paint; a menu placed by hand prints the link right
after its `nav`.

## Where the bar starts

**The bar starts at the breakpoint the menu's Design names.** A theme of the standard family switches its own header
at 768 pixels (`m`), the default. For a menu that becomes a bar later, the theme's menu button stays in the header up
to that width. Below the width of the bar the menu is a list in a drawer that covers the screen, which either slides
to a screen of its own for each submenu, with a way back, or unfolds one submenu at a time in place. The first link
inside leads to the item's own page: **All ‹title›** for a category, the title alone for anything else.

The adapter of the standard family uses the theme's button and its block of sections only for a menu that stands
inside that block (`nav.closest('.nav-sections')`). A menu placed by hand elsewhere on such a theme prints no button:
its list stands in the page, and the Menu button of its bottom bar opens it as a drawer. What the theme keeps in the
other sections is shown in the drawer under the list. That
adapter also takes the theme's `aria-hidden` mark off the block of sections while the menu is a bar, and puts it
back when the menu is the drawer again, so a screen reader reaches the menu on a wide screen.

With the adapter **None**, and in a browser that runs no script, the bar opens on hover and on focus by CSS alone, and
below its width the browser's own disclosure (`details.mm__open`) shows the list with every submenu open. The theme's
menu button is hidden there, because nothing answers it. The platform's template of the block of sections prints
`aria-hidden="true"` on each section and leaves it to a script to take it off, so without one a screen reader does not
reach the menu: for a store that chooses **None**, override `Magento_Theme::html/sections.phtml` without it.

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
> so the pages and blocks are printed again. Until they are, the request for the submenus fails: see *When the
> request fails* below.

The browser keeps the answer for five minutes, in the tab's session storage, so a change inside a submenu can take
that long to reach a visitor who already opened the menu. After five minutes, or for another customer group, the
submenus are asked for again. Each new answer that is stored removes the copies
that have expired.

**When the request fails.** Each empty panel is printed with its head: the way back and the link to the item's own
page. A submenu that waits opens with that head in the drawer. In a bar that opens on click and in an accordion it
opens only when the head links to the item's own page. A bar that opens on hover shows nothing. The next sign that the visitor heads for the menu asks once more. The pointer moving over
the menu counts as a sign again only after five seconds.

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
- **A menu's own stylesheet** (`mega_menu/styles/index/`, tag `mgm_st_<menu id>`) is linked by an address that names its
  content, so a browser keeps it for a year. A change of the styles also cleans the bar's tag, since the pages then
  link another address. An address of before is still answered, with the styles as they are now. Under Varnish add
  `immutable` to the condition of `vcl_deliver` that rewrites `Cache-Control`
  (`resp.http.Cache-Control !~ "private|immutable"`): the VCL that Magento exports otherwise forbids browsers to keep
  the stylesheet.
- **Under Varnish** the header's menu, when none of its rules asks about the page, is a fragment of its own (one
  day, included by ESI): the page carries the include and none of the menu's tags, and a publish rebuilds the
  fragment and no page. A menu with a rule about the page is written into each page instead, and the page carries
  the menu's tags.

# Operations

## Cron

**Run Magento cron every minute.** With a scheduler that selects groups by name, include
`hryvinskyi_category_availability` for category counts, `hryvinskyi_mega_menu` for writes, reports
and suggestions, and `hryvinskyi_mega_menu_checks` for outbound address checks. Keep Magento's
own groups running, including `index` for scheduled indexers. After an import or an API call, allow
time for the indexer, count and menu passes before comparing the written menus in two store views.

| Job | Schedule | Does |
|---|---|---|
| `hryvinskyi_mega_menu_tick` | `* * * * *` | The engine's pass: see *Writing and caching*. |
| `hryvinskyi_mega_menu_nightly` | `40 3 * * *` | Marks every menu for a rewrite, so figures are worked out again. |
| `hryvinskyi_mega_menu_check_addresses` | `* * * * *` | Once per day, on the first eligible run at or after the configured local time, checks absolute HTTP and HTTPS links. |
| `hryvinskyi_mega_menu_suggestions` | `* * * * *` | Processes queued proposal requests. |
| `hryvinskyi_mega_menu_suggestions_nightly` | `20 3 * * *` | Queues reviews when nightly reviews are enabled. |
| `hryvinskyi_mega_menu_click_cleanup` | `20 3 * * *` | Removes daily totals outside the retention window. |
| `hryvinskyi_category_availability_refresh` | `* * * * *` | Counts the categories that are queued. A run ends at once when another refresh is running or nothing is queued, and writes nothing when no figure changed. |
| `hryvinskyi_category_availability_nightly` | `17 3 * * *` | Queues a count of every category. |

Table: Cron jobs

Magento schedules jobs up to 20 minutes ahead by default. To see the last five completed runs, exclude
pending and running jobs before sorting.

```sql {title="Run on the store's database"}
SELECT status, scheduled_at, executed_at, finished_at
FROM cron_schedule
WHERE job_code = 'hryvinskyi_mega_menu_tick'
  AND executed_at IS NOT NULL
  AND status IN ('success', 'error')
ORDER BY scheduled_at DESC
LIMIT 5;
```

Look for recent `success` rows a minute apart. Check the timestamps for gaps. The **Schedule** row in
settings shows the last run from `Hryvinskyi\MegaMenuApi\Api\ScheduledWorkInterface::lastRunAt()`
and the next switch.

**Placement retries.** `DuePublishes` processes placements by `live_from` and then `version_id`, earliest
first. If one fails, later placements for the same menu or any header it requested wait for the next run.
Each deferred placement also holds its own menu and requested headers for the rest of the pass.
For example, if header A must wait, a later request for A and B also delays the next request for B.
Independent placements and pending notifications still proceed.

## Trace a click from the storefront

The storefront sends a navigation to `mega_menu/click/index`. Opening a panel and interacting with
the editor preview generate no clicks. The body identifies the menu, store, bar and panel hashes,
top entry, destination and phone layout. The controller returns HTTP 204 even when it discards a
stale navigation. To confirm a count, check the daily row for the relevant store view.

The collector checks the active consent rules and looks up the link in the written menu.
The write records the regular version, effective version and revision. A different campaign may
reuse the same content, so a matching content hash alone cannot identify the winning version.
After upgrading, allow the nightly rewrite to update older copies before diagnosing missing counts.

Openings of the bar's submenus, and whether a click followed, are counted apart from clicks, in
`hryvinskyi_mega_menu_open` and under the same consent. The page sends them to the same address when it is hidden or left.

**Clicks** uses complete store-local days through yesterday. The daily report groups counts across
versions and includes links that have since been removed. The map can only locate links that
still exist. A click inside a panel contributes to the top entry and the destination, with one
increment in the daily total. **Also Send to the Data Layer** adds external events to the
local counts; with **Count Clicks** at **No** neither happens.
With the Data Layer bridge enabled, the event is `menu_click` with `menu_title`, `menu_place` and
`menu_version`.

## Follow a suggestion through review

The worker can use today's activity and the preceding 29 store-local days. Search signals are
counts against matched category IDs. While **Look for Suggestions** is not **Never**, the page of search results sends
each search to `mega_menu/search/index` (`js/search.js`), under the same consent as clicks. The menu keeps the words in
lower case by store view, day and category for the 30 days a review reads. It does not keep a search with `@` or five
digits in a row, or one shorter than 2 or longer than 63 characters. A name or a short number can still be kept, so
restrict access to `hryvinskyi_mega_menu_search_term`. The worker
records proposals for a particular draft and base version. An answer to an outdated review
requires a fresh review. Accepting a proposal leaves the published menu untouched.

`SuggestionsInterface::storeIdsOf($menuId)` lists eligible views for the draft. An unassigned
draft uses the default view. Disabled assignments do not make a draft unassigned.
`waiting($menuId, $storeId)` counts current proposals for that view. Omitting the second
argument counts all eligible views. A published header can remain visible after its draft
moves to another view. The old view then has zero proposals.

A review proposes to move an item out of the bar only when the item stood in the bar of every version
live in the counted days. A review that fails is logged with its exception.

Accept a wording change only for the store code and locale that produced it. A failed
request to build a starter from the original catalogue requires an explicit retry. The
nightly review leaves the request available while the seed is intact.

The optional AI Models bridge reads the shared monthly budget and settled charges in USD,
starting on the first day of the month at 00:00 UTC. Pending reservations and calls without
a price are excluded. The initial feature limit is 20 attempts per UTC day. A model call can
use an attempt even when it returns no proposal. Local availability checks make no model call.
Check provider health and both limits if only catalogue proposals appear.

## Control outbound address checks

The server collects distinct absolute HTTP and HTTPS references from saved drafts, current regular versions
and campaign changes. The editor reads the results locally. To stop outbound requests, set
**Categories and Links** > **Check Addresses Outside the Shop** to **Never** at default scope.
Save the configuration. The equivalent
stored value is `0` at `hryvinskyi_mega_menu/checks/addresses`. The editor reports unchecked links. Set it
back to `1` to resume at the next run.

The job skips a run if it cannot acquire its lock. It drops results for URLs that have left the list, starts
with unchecked addresses and then checks the oldest results first. It processes at most 500 URLs and stops
starting new checks after ten minutes.

To verify the nightly run, use `hryvinskyi_mega_menu_check_addresses` in the query above. The checks
group keeps successful runs for 60 minutes from their scheduled time by default. After cleanup the row
may be gone. Check `checked_at` in `hryvinskyi_mega_menu_address_check` to see which addresses the job
actually checked. A skipped run can also have a `success` row.

- Each URL has a five-second request budget across up to three redirects. The connection timeout is at most
  three seconds. The client tries HEAD, then GET only for 405 or 501, with a 64 KiB body limit.
- Each hop requires HTTP or HTTPS, a valid host, no embedded credentials and exclusively public addresses.
  The check refuses unresolved hosts and mixed public and nonpublic answers. It excludes private, loopback,
  link-local, shared, documentation, benchmarking, multicast and reserved ranges, including nonpublic IPv4
  destinations mapped into IPv6 or carried by the well-known NAT64 prefix. The client connects to the first
  checked address and validates each redirect before following it.
- A final 2xx response gives `ok`. Other final HTTP responses give `dead`. A failed request, exhausted budget
  or too many redirects gives `unreachable`. A target that fails the address policy gives `refused`.

## Deploys

- **`bin/magento setup:di:compile`** compiles the family's wiring: the virtual types of the theme families, script
  adapters, presentations, bootstraps, block renderers, submenu renderers and page types, and the generated
  factories the code injects. It is the build step that proves the wiring: a pool item that names a class which does
  not exist, or a virtual type whose argument the constructor does not take, fails here rather than on a page.
  Run it after adding anything of *Recipes*.
- **`bin/magento setup:static-content:deploy -f`** publishes the storefront files of
  `Hryvinskyi_MegaMenuFrontend` — `js/core.js`, `js/adapter/requirejs.js`, `js/breadcrumbs-mixin.js`, `js/search.js`,
  `css/standard/menu.css` and the five `css/standard/critical-*.css` — the storefront package's `js/preview.js`, the Admin package's
  `js/admin-pages/overview.js`, `js/admin-pages/menus.js`, `js/admin-pages/editor.js`,
  `js/admin-pages/versions.js`, `js/admin-pages/suggestions.js`, `js/admin-pages/clicks.js`, `css/admin-pages.css`
  and `css/settings.css`, and, where the bridge is installed, `Hryvinskyi_MegaMenuHyva`'s `js/alpine.js`
  and `css/hyva/*.css`.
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
| **Check Addresses Outside the Shop** | `hryvinskyi_mega_menu/checks/addresses` | Global | `1` | Every night (`1`) or never (`0`). |
| **Start At** | `hryvinskyi_mega_menu/catalog/check_external_time` | Global | `03:10` | Local default store time, in 24-hour HH:mm form. |
| **Count Clicks** | `hryvinskyi_mega_menu/clicks/enabled` | Global, Website | `1` | Store daily aggregates. |
| **Count Only With Consent for Statistics** | `hryvinskyi_mega_menu/clicks/consent` | Global, Website | `1` | Consult installed consent guards for both channels. Without a guard, eligible clicks qualify. |
| **Also Send to the Data Layer** | `hryvinskyi_mega_menu/clicks/data_layer` | Global, Website | `1` | Enable the optional event publisher. It works only while **Count Clicks** is `1`. |
| **Keep Daily Totals For** | `hryvinskyi_mega_menu/clicks/keep_months` | Global | `25` | `13` or `25` months, or `0` to keep all history. |
| **Look for Suggestions** | `hryvinskyi_mega_menu/suggestions/look` | Global | `nightly` | `nightly`, `asked` for manual requests or `never`. |
| **Use AI Models** | `hryvinskyi_mega_menu/suggestions/ai` | Global | `1` | Permit requests through a configured provider. |
| **Monthly Budget** (LLM package) | `hryvinskyi_mega_menu/suggestions/monthly_budget` | Global | empty | US dollars the menu may spend on suggestions in a UTC month. Empty leaves only the AI Models budget. |
| **Translate Titles** | `hryvinskyi_mega_menu/suggestions/ai_translate` | Global | `1` | Allow model proposals for missing translations. |
| **Propose Wording and Regrouping** | `hryvinskyi_mega_menu/suggestions/ai_wording` | Global | `1` | Allow shorter wording and alternative groupings. |
| **Outline the Parts of the Menu on the Storefront** | `hryvinskyi_mega_menu/developer/outline` | Global, Website, Store view | `0` | Show part IDs and rules for explicitly allowed developer IP addresses. |

Table: Settings

Five read-only fields report the effective setup. **General** shows **Theme** and **Breakpoints**.
**Loading** shows **Page Cache**, **Versions** shows **Schedule**, and **Suggestions** shows
**AI Models** when enabled. Reading model availability makes no generation request.

## Permissions

Declared by `hryvinskyi/magento2-mega-menu` and checked by the Admin package. Give a role what it needs under
**System** > **Permissions** > **User Roles** > **Role Resources**.

| Role resource | ID | Allows |
|---|---|---|
| **Content** > **Elements** > **See the module** | `Hryvinskyi_MegaMenu::view` | Read Overview, menus, editor, versions, calendar, comparisons, suggestions, clicks and previews of saved campaigns. |
| **See the module** > **Answer suggestions** | `Hryvinskyi_MegaMenu::suggestions` | Request or answer a review. Grant **Change menus** for draft edits. |
| **See the module** > **Change menus** | `Hryvinskyi_MegaMenu::menus` | Manage menus and imports or exports, save and preview edits, ask for a draft to be published, convert category groups, copy campaigns and save or delete undated campaigns. |
| **See the module** > **Publish and schedule** | `Hryvinskyi_MegaMenu::publish` | Publish, cancel a future publication, restore a regular version as the draft, schedule, unschedule or end a campaign. Saving or deleting a dated campaign requires both change and publish permissions. |
| **Stores** > **Settings** > **Configuration** > **Change the settings** | `Hryvinskyi_MegaMenu::config` | The **Mega Menu** section of the configuration, and the **Settings** tab of the page |

Table: Permissions

## Console commands

The three menu commands act as the user `console`, which is recorded as the actor of the change; the availability
command records no actor, because its tables keep none. Each returns 0 on success and 1 on a refusal, printing one
line. Run each with `--help` for its synopsis.

| Command | Arguments and options | Does |
|---|---|---|
| `hryvinskyi:mega-menu:publish` | `<identifier>` (required), `--note=<text>` | Makes the menu's draft live as its next regular version and prints `Published version <n> of “<name>”.` A header menu takes the header of every store view it serves. `--note` is kept with the version. An unknown identifier, or a draft that does not differ from what is live, exits 1. A menu never published is published even when its draft is empty. |
| `hryvinskyi:mega-menu:place` | `<identifier>` (required), `--store=<code>` (repeat for more), `--manual` | Places the menu in the header of the store views named, or by hand with `--manual`, and prints where the menu stands afterwards. A header menu needs at least one `--store`. A menu not live yet takes those headers when it is published. The placement also goes into the draft and into a version that waits for its time, and closes a request to publish the draft. An unknown store view code exits 1. |
| `hryvinskyi:mega-menu:import` | `<file>` (required), `--keep-missing-as-address` | Imports every menu of an export file as a draft. Prints one line per menu and one per missing link. It reads one byte past the import's limit and no further, so a larger file is refused without being loaded whole. |
| `hryvinskyi:category-availability:refresh` | none | Counts every category of every store view at once, waiting for a refresh already running to end, and prints `Store view <code>: <n> rows changed.` for each. |

Table: Console commands

Every text that comes from an export file or from the shop's own data — a menu's name, a refusal that quotes it, a
link's label or address — reaches the terminal without control characters and with the console's style tags escaped.

## Tables

Instants are stored in UTC. The address check stores full URLs, including their query strings. Restrict access
to that table. The family ships no uninstall script. Removing the modules leaves these tables, pending
publication notifications and cache purges in Magento's `flag` table, the `core_config_data` rows whose
`path` starts with `hryvinskyi_mega_menu/`, the `patch_list` rows of `QueueFirstCount` and
`MarkPublishedVersionsApplied`, the resized pictures
under `pub/media/mega_menu/cache/` and `var/log/mega_menu.log` behind.

| Table | Holds |
|---|---|
| `hryvinskyi_mega_menu` | `menu_id`, `code` (unique), `name`, `place` (`header`, `manual`), `updated_at`, `updated_by` |
| `hryvinskyi_mega_menu_store` | The store views a menu serves: `menu_id`, `store_id` |
| `hryvinskyi_mega_menu_header` | The header slot: `store_id` (primary key), `menu_id`. One menu per store view. |
| `hryvinskyi_mega_menu_version` | `version_id`, `menu_id`, `kind` (`regular`, `draft`, `campaign`), `number`, `name`, `tree` (JSON), `changes`, `design`, `placement`, `applied_at`, `live_from`, `starts_at`, `ends_at`, `saved_at`, `saved_by`, `note`, `restored_from`, `revision` (the version's save counter, starting at 1) |
| `hryvinskyi_mega_menu_publish_request` | A standing request to publish the draft: `menu_id` (primary key), `asked_by`, `asked_at` |
| `hryvinskyi_mega_menu_written` | The written menu: `menu_id`, `store_id` (primary key together), `revision`, `bar_hash`, `submenus_hash`, `styles_hash`, `rules`, `flags`, `document`, `rule_dates`, `next_change_at`, `written_at`, `checked_on`. Its `revision` is a hash of what a store view is shown, not the version's revision |
| `hryvinskyi_mega_menu_address_check` | `url_hash` (primary key), `url`, `checked_at`, `status_code`, `outcome` |
| `hryvinskyi_mega_menu_click` | Daily counts by menu, store view, local date, top and link keys, phone flag and version. |
| `hryvinskyi_mega_menu_open` | Daily openings of the bar's submenus, and those a click followed, by menu, store view, top key, phone flag and version. |
| `hryvinskyi_mega_menu_search_term` | Daily search counts by store view, date, category and search term, the words as typed in lower case. |
| `hryvinskyi_mega_menu_switched_off` | Since when a linked page or category is switched off: `kind`, `reference`, `store_id`, `switched_off_at` |
| `hryvinskyi_mega_menu_ideas` | Review state by menu and store view, including the draft revision, comparison base, worker lease, proposals and answers. |
| `hryvinskyi_mega_menu_stale` | Why the written menus must be written again: `reason` (primary key: `catalogue`, `availability`, `settings`, `nightly`), `mark`, `marked_at` |
| `hryvinskyi_mega_menu_llm_month` | LLM package: what suggestions cost in a month, `month`, `spent_nano`, `unpriced` |
| `hryvinskyi_category_availability` | `store_id`, `category_id` (primary key together), `listed_count`, `in_stock_count`, `branch_has_stock`. A category that lists nothing and has no stock below it has no row. |
| `hryvinskyi_category_availability_pending` | What must be counted again: `kind` (`category`, `product`, `all`) and `entity_id` (primary key together), and `mark`, a counter raised by every queueing, so a run removes only the entries it read |

Table: Tables

`PublicationOutbox` uses Magento's existing `flag` table. Each scheduled publication that cron applies
creates one row with `flag_code` set to `hryvinskyi.megamenu.published.<versionId>`. The JSON in `flag_data`
contains an integer `menuId` and a list of integer `storeIds` for changed headers. The list is empty if
no header changed. The row survives history cleanup until the job acknowledges delivery.

If a writer purge fails, `WriterPurger` asks `PendingPurges` to store the exact batch of tags before
rethrowing the error. Each batch gets a `flag` row with `flag_code` set to `hryvinskyi.megamenu.purge.<id>`
and the tags as a JSON list in `flag_data`. The ID is 32 random hexadecimal characters. An unchanged
rewrite may generate no tags, so the minute job retries each batch once per run in `flag_id` order
before new writes. It deletes a batch only after success. Check the logs if storage or a retry fails.

## Cache tags

| Tag | Cleaned when |
|---|---|
| `mgm_<menu id>` | A write found that what the bar prints, or the menu's own styles, changed |
| `mgm_st_<menu id>` | A write found that the menu's own styles changed |
| `mgm_s_<menu id>` | A write found that what the submenus print changed |
| `mgm_h_<store view id>` | A menu went live, was placed, renamed or deleted and that store view's header changed hands — purged by the live change itself, before the event is dispatched. A write cleans it in three other cases: the first write of that menu and store view, a menu that started or stopped having a display rule about the page, and the removal of a written menu. |

Table: Cache tags

## Events

| Event | What the family does with it |
|---|---|
| `hryvinskyi_mega_menu_live_changed` | Carries `menu_id`, `reason` and `store_ids`. `Observer\FollowLiveChange` routes the event through `Model\Write\LiveChange\LiveChangeReactions`. Most reasons rewrite the menu. Deletion purges it. See *Be told that a menu went live* for transaction timing and retries. |
| `catalog_category_save_after`, `catalog_category_delete_after`, `category_move`, `cms_page_save_after`, `cms_page_delete_after`, `cms_block_save_after`, `cms_block_delete_after` | `Observer\MarkCatalogueStale` marks the written menus stale. On the two saves of a category and a page, `Observer\FollowSwitching` also keeps since when it is switched off. |
| `admin_system_config_changed_section_hryvinskyi_mega_menu` | `Observer\FollowSettingsSaved`, through the virtual type `Observer\FollowOwnSettingsSaved`: marks the menus stale and cleans the cached pages of the saved scope. `Observer\FollowKeepingSettingSaved` follows **Keep Published Versions**. |
| `admin_system_config_changed_section_cataloginventory`, `..._catalog`, `..._web` | `Observer\FollowSettingsSaved` marks the written menus stale. |
| `clean_cache_by_tags`, `store_add` | The availability package queues what has to be counted again. |
| `layout_load_before` (frontend) | `Hryvinskyi\MegaMenuFrontend\Observer\PlaceHeaderMenu` adds the header handle. |
| `view_block_abstract_to_html_after` (frontend) | Adds the outline of the menu's parts for permitted developer addresses. |

Table: Events

## The Admin's endpoints

The **Menus** page's script calls these admin addresses, which the page's document gives it with the admin's secret
key. Each checks the resource shown; a missing permission is the Admin's own access-denied page, not JSON.

| Route | Method | Resource | Body or query | Answers |
|---|---|---|---|---|
| `hryvinskyi_mega_menu/overview/index` | GET | `::view` | | Header assignments, schedules, summary and storefront previews |
| `hryvinskyi_mega_menu/clicks/index` | GET | `::view` | | Daily aggregates, comparison period and link map |
| `hryvinskyi_mega_menu/suggestions/index` | GET | `::view` | | Review page |
| `hryvinskyi_mega_menu/suggestions/review` | POST | `::view` | Menu and store view | Read current proposals and progress |
| `hryvinskyi_mega_menu/suggestions/preview` | POST | `::view` | Current proposal | Compare the existing and proposed menu |
| `hryvinskyi_mega_menu/suggestions/refresh` | POST | `::suggestions` | Menu and store view | Queue a review |
| `hryvinskyi_mega_menu/suggestions/reject` | POST | `::suggestions` | Current proposal | Save a decision |
| `hryvinskyi_mega_menu/suggestions/accept` | POST | `::suggestions` and `::menus` | Proposal or batch with edits | Apply to a draft or create an undated campaign |
| `hryvinskyi_mega_menu/menus/index` | GET | `::view` | | The page |
| `hryvinskyi_mega_menu/menus/content` | GET | `::view` | | The page's document: the menus, the store views' headers, what is coming up, the seeds, what the admin may do, the address of the editor a row opens (null for a role that may not open it), and the largest import the page accepts |
| `hryvinskyi_mega_menu/menus/bars` | GET | `::view` | | The bars of the saved drafts, for the rows of the list |
| `hryvinskyi_mega_menu/suggestions/bars` | POST | `::view` | A menu and a store view | The measured bars the review page shows |
| `hryvinskyi_mega_menu/menus/create` | POST | `::menus` | `{name, place, stores, seed, copyOf}` | `{document, id}` |
| `hryvinskyi_mega_menu/menus/rename` | POST | `::menus` | `{id, name}` | `{document}` |
| `hryvinskyi_mega_menu/menus/duplicate` | POST | `::menus` | `{id}` | `{document, id}` |
| `hryvinskyi_mega_menu/menus/delete` | POST | `::menus` | `{id}` | `{document, stores}`, the store views that went back to the theme's menu |
| `hryvinskyi_mega_menu/menus/export` | GET | `::menus` | `?id=<id>` or `?all=1` | The file, as an attachment |
| `hryvinskyi_mega_menu/menus/importPreview` | POST | `::menus` | `{file}` | `{menus, missing, shop, exported}`; writes nothing. Each menu carries `undated`, the campaigns that lose the dates the file gives them because the role may not publish |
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

## The editor's endpoints

Use the keyed URLs supplied by the Admin page and its JSON client with the signed-in user's form key for POST.
These are Admin actions. Each checks the role resource listed below. The route prefix is
`hryvinskyi_mega_menu/editor/`. The menu parameter is `id`. Both `index` and `load` default to the regular
draft when you omit `version`. Supply a version ID from this menu. Neither action accepts a published
regular version. The page supplies `may.change` and `may.publish` separately, along with store views,
theme families, part descriptions, linked names and preview addresses.

In both editor tables, `tree` is the printed JSON string, `design` is an object and `placement` contains
`place` (`header` or `manual`) and an array of numeric `storeIds`. For **View as**, use the page value
offered for that store view.

| Action | Resource | GET query | Result |
|---|---|---|---|
| `index` | `::view` | Optional `version` for the draft or an undated, future or running campaign | Editor page |
| `load` | `::view` | Optional `version` for the draft or any campaign, including one that has ended | `version`, `tree`, `linked`, `comparisonBase`, `baseKey`, `previewToken`, `design`, `placement`, `revision` and `changes` |
| `catalogue` | `::view` | `storeId` | `categories`, `pages`, `blocks` and `attributes` |
| `filterValues` | `::view` | `storeId`, `categoryId`, `attribute` | `values` with a label and count each |
| `icons` | `::view` | `set`, `words` (empty for every icon), `offset` (`0` for the first page) | `viewBox`, `attributes`, at most 120 `icons` with `name` and `paths`, and `sets` with the number `found` in each offered set. A set that is not offered gives 400 `{"error":"set"}`. |
| `icon` | `::view` | `set`, `name` | `viewBox`, `attributes` and `icons` with that one icon, or empty when the set does not hold it |
| `ruleVocabulary` | `::view` | | Rule builder `config` |
| `checks` | `::view` | `draft` | `findings` for the retained content |
| `barParts` | `::view` | `draft` | `stores` with groups and the parts left out of each bar |

Table: Editor reads

| Action | Resource | POST body | Result |
|---|---|---|---|
| `save` | `::menus` | `{tree, design, placement, revision}` | `{revision, headers}` for the next save and header warnings |
| `previewDraft` | `::menus` | `{tree, design, placement}` and optional `replacing` | `{token}` for the temporary copy |
| `previewAddress` | `::view` | `{storeId, groupId, day, page}` | `{address}` for this visit, null without a provider |
| `search` | `::view` | `{words, storeId, page}` | `{matches, more}`, 20 per page |
| `group` | `::view` | `{partId, storeId}` | `entries` with category, title, own title, badge and `leftOut` reason |
| `groupLinks` | `::menus` | `{partId, storeId}` | `part` with `k`, `values` and `kids`, ready for the editor to assign IDs |
| `picture` | `::view` | `{path}` | `picture` with width, height and bytes, or null |
| `rightNow` | `::view` | `{storeId, source, categoryId, count}` | `products` and `refusal`. Use null for all categories and a count of 1–24. |
| `whoSees` | `::view` | `{rule, storeId, page}` | Date `stretches` and customer group `rows` with visibility per interval |
| `publish` | `::publish` | `{revision}` for immediate publication or `{revision, at}` for a future time, and optional `note` (at most 200 characters) | `{version, liveFrom, pending}`: the number of the regular version, the moment it went live as the shop words it, and what is still scheduled |
| `askPublish` | `::menus` | `{}` | `{asked, already}`: the standing request, and whether it stood before |
| `askPublishCancel` | `::menus` | `{}` | `{asked}`, null once the request is taken back |
| `publishCancel` | `::publish` | `{}` | `{pending}` after canceling a future publication. A version already due stays in effect. |

Table: Editor requests with a JSON body

Both the editor and **Versions** use `editor/publish`. Send the reviewed draft's integer `revision`
from the load or latest save. A missing or noninteger value gives 400 `{"error":"revision"}`. Omit
`at` or pass null to publish now. If the stored revision differs, the server returns 409
`{"refused":"stale_draft"}`. Review the refreshed draft before submitting it again.

Use `tree`, `linked`, `comparisonBase` and `changes` from the same `load` response. Look up removed parts
in `comparisonBase.tree` and resolve their names with `comparisonBase.linked`. For additions use the
selected tree and its linked names. Before first publication a draft has a null base and a campaign uses
the draft as its base. Replace the previous base even when the new one is null. Keep the opaque
`baseKey` with the tree for campaign saves. See *The preview route* for `previewToken`.

### Choosing categories and filters

Each `catalogue` category has a displayed `products` count. `ownName` indicates a store view name
override and `inBar` marks categories in the saved draft's bar. Use the store view's selection flags
from `Data\Reference\CatalogueCategoryEligibilityInterface` to decide what will appear.

- For tabs, take the children of the resolved source with `tabEligible`. The category must be active
  in the writer's tree with stock somewhere in its branch. **Include in Menu** has no effect on tabs.
  A displayed count of zero can still accompany an eligible category.
- For automatic groups, check `active` and `included`. The latter reflects **Respect “Include in Menu”**.
  With `hideEmpty` also require `tabEligible`. Apply the group's overrides, `rest` and limit.
- `attributes` offers filterable `int/select`, `int/boolean` and `text/multiselect` combinations. Keep a
  stored attribute code or CMS block identifier missing from the choices until the user replaces it.
  Request `filterValues` with a real category ID. For a tab source resolve the selected tab first.

### How the editor checks an edit

Once the frame reports `drawn` with `shown` and the edit has been stable for a second, the editor sends
the token as `draft` to `checks` and `barParts`. A later edit supersedes earlier results. **Checks** requires
**Change menus**. Each finding has a `code`, `tone` (`error`, `warn` or `ok`), `partId`, `storeId` and `facts`.
A part ID lets the editor link to the affected part.

The server checks outside links, disabled references, categories without products, alternative text and keyboard
openers. It also checks translations and picture sizes.

- `without_products` names a link to a category that offers nothing to buy in a store view. The setting **A Link to a
  Category Without Products** decides whether visitors still see it.
- `untranslated_titles` counts shared titles missing a local override in another language. It compares
  the language before the first underscore with the default store view's language. Both `en_GB` and
  `en_US` use English.
- `picture_weight` reports the heaviest panel of all store views, by the pictures the storefront prints in it. Its
  `facts` are `pictures`, `kb` (the total rounded up to KiB), `per` and `links`. Above 250 KiB the check warns. All
  figures are taken before visit filtering, so parts for different customer groups are added together.
  - `per` says what the first two are of: `tab`, the heaviest tab of a panel with tabs whose pictures load when it
    opens; `panel`, the whole of any other such panel; `page`, the whole panel when its pictures load with the page.
    A picture printed twice in what is weighed counts once.
  - A picture counts with the heavier of `src` and the first file of `srcset`, which is taken as the one of twice the size.
    The check reads the size of a file that is on disk and never resizes one. A product picture whose resized copy
    is missing is estimated from its original, in proportion to the pixels shown. A file outside the media folder
    counts as a picture of no bytes, and the pictures inside a CMS block are not counted.
  - `links` counts written destinations across tabs and columns, in the store view where the panel is heaviest.
    Each occurrence counts, excluding the bar item. The note leaves out a count of zero.
  - A menu whose panels show no picture gives `kb` and `pictures` of 0, without `per` and `links`.

For `outside_address`, match both `partId` and the exact `facts.url` in the current results. For a failed
check the inspector shows `facts.checkedAt` in UTC with the HTTP status or the refused or unreachable
outcome. Successful URLs have no individual finding. Without a matching timestamp the inspector
explains the nightly schedule. Discard old results after an edit. Opening the inspector makes no
request to the destination.

`barParts` computes today's bar by store view and customer group without a specific page. Each `leftOut`
entry gives a `part` and a `reason`. The browser checks contrast, bar fit and rule coverage. It calls
`whoSees` to evaluate rules on the server.

## The Versions endpoints

`GET hryvinskyi_mega_menu/versions/index` takes `menu` and requires `::view`. Use the supplied action URLs
under `hryvinskyi_mega_menu/versions/`. These use `id` for the menu. The POST bodies below use `version`
for the numeric version ID, distinct from a regular version's publication number.

The page supplies `versions`, `pending`, `liveVersion`, `changes`, `designChanges`, `trees` and `linked`.
Match `trees` and `linked` by version ID. Resolve added parts against the selected version and removed
parts against `liveVersion`, the regular version in effect even during a campaign. When `liveVersion`
is null, use the draft's ID for removed campaign parts. The draft itself has no comparison base then.
Changing the calendar day leaves the comparison base intact.

In the editor and Versions, display `moved` and `changed` as separate rows in response order. If a part
moves and its title changes, count both rows even though they share a `partId`. Use the kind descriptions
for labels such as **Category group** (`cats`), **Banner** (`banner`) and **CMS block** (`cms`).

The optional boolean `data.placementChanged` compares the regular draft with the effective placement
described in *Publishing and campaigns*. When true, count **Placement** as a change and allow an
authorized user to publish even if the draft has no tree or Design changes. Before the first publication
the flag is false. If it is absent, skip the placement row. Campaigns share the regular menu's placement.

The page filters actions by permission and version state. The current regular version links to the draft
through **Edit** or, when campaigns exist, **Edit the draft**. A pending version offers **Cancel scheduled
publish** and a replaced one **Restore as the draft**.

You can open, compare or publish a draft. Open or compare an undated campaign and use **Schedule** to set
dates. For a future campaign you can open it, compare it, **Change dates** or **Unschedule**. A running
campaign offers **Compare** and **End now**, an ended one **Run again**. The page has no button for
`deleteCampaign`.

| Action | Resource | POST body | Result |
|---|---|---|---|
| `day` | `::view` | `{day}` in `YYYY-MM-DD` | `{version, bar}` with titles and badges at local midnight. Before publication the version is null and the bar is empty. |
| `compare` | `::view` | `{version}` for a draft or campaign | `{regular, selected}` with signed frame URLs. Both are null without a regular version or preview provider. |
| `read` | `::view` | `{}` | `{document}`, the page's data again |
| `review` | `::publish` | `{}` | `{module, page, draft, token}`: what the publish drawer needs to open here |
| `saveCampaign` | `::menus` | `{name, tree, baseKey}` plus the identity and schedule fields below, and optional `note` (at most 200 characters) | `{version}` with the saved revision |
| `scheduleCampaign` | `::publish` | `{version, revision, startsAt, endsAt}` and optional `note` | Sets or changes dates |
| `endNow` | `::publish` | `{version}` | Ends a running campaign |
| `unschedule` | `::publish` | `{version}` | Clears both dates and retains changes |
| `runAgain` | `::menus` | `{version}` | Creates an undated copy |
| `deleteCampaign` | `::menus` | `{version}` | Deletes the campaign and returns `{document}` |
| `restoreDraft` | `::publish` | `{version, revision}` | Restores a regular version using the draft's revision |

Table: Versions actions

Schedule, end, unschedule, copy and restore return `{version, document}` with the refreshed page data.
Saving a campaign that has or will have dates and deleting one with dates also require `::publish`.
The extra check returns 403 `publish_not_allowed` on failure.

Both reads use the menu's first store view, or the shop default if unplaced, for a guest on the home page.
The server selects that visit. **Compare** uses the campaign's start day if dated and today otherwise.
Request fresh URLs each time the comparison opens. Keep these addresses out of storage and logs.
Each side of **Compare** has its own frame. Wait for `ready` from that frame's window and exact origin
before sending `open` for an item with a submenu on that side. The frame's load event can precede menu
startup. Let the menu handle clicks inside the submenu. Keep each side's part IDs with its own tree.

### Saving a campaign tree

Send `name`, the edited `tree` as a printed JSON string and the nonempty `baseKey` from `editor/load`
on every `versions/saveCampaign` request. This opaque key identifies the regular version in effect or,
before first publication, the draft at its loaded revision.

- To create a campaign from the draft, use that draft's tree and key together. If the unpublished draft
  has since been saved, load it again before creating the campaign. Never attach a newer key to an old tree.
- To edit an existing campaign, also send its `version` ID and `revision`. For a content-only save send
  `preserveSchedule: true` and omit both date keys. This keeps the exact UTC instants, including seconds,
  or leaves an undated campaign undated.
- To set or replace dates, omit `preserveSchedule` or set it to false and send both `startsAt` and `endsAt`.
  Without preservation, omitting both dates or sending both as null saves an undated campaign. To change
  dates alone, use `scheduleCampaign`.

Keep the key and use the returned revision for the next save on the same base. The server returns 400
for a missing key, a missing replacement revision, invalid dates or a nonboolean preservation flag.
It also rejects `preserveSchedule: true` on creation or alongside either date key, even a null one.
A foreign campaign gives 404. A stale base or revision gives 409 `stale_draft`. Reload and reapply
the changes before retrying.

### Times and errors on both pages

Send `at`, `startsAt` and `endsAt` in `YYYY-MM-DDTHH:mm` at the hour or half hour in the default scope's
time zone (`zone`). A skipped local time is invalid. A repeated time selects its first occurrence. An end
must follow its start. Returned moments carry a UTC `at` in `YYYY-MM-DD HH:mm:ss`. Use `zone` for
calendar calculations.

A malformed member gives 400 with `error` naming the member. An unknown menu or foreign version gives
404 `unknown_menu`. Refusals carry `refused`. A base or revision conflict gives 409 `stale_draft`, an expired
copy gives 410 `expired_draft` and a preview body over 512 KiB gives 413 `too_large`. A 422 can identify
`invalid_tree`, `invalid_design`, `invalid_placement` or `invalid_rule` with a `path`. A trimmed campaign
name longer than 255 characters gives 422 `name_too_long` at `name`. Publication can return 422
`nothing_to_publish` or `time_not_ahead`. The lifecycle actions can return 422 `campaign_not_live` or
`not_regular`.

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
| `Version\MenuVersionsInterface` | `get`, `draftOf`, `regularInEffect`, `campaignBaseKey($base)`, `unpublishedChanges`, `listOf`. |
| `Version\VersionEditingInterface` | `saveDraft($menuId, $draft, $actor, $revision = null)` saves a draft. `saveCampaign` takes changes. `saveCampaignTree` takes the full tree. `deleteCampaign($versionId)` deletes a campaign. See *Saving a campaign tree*. |
| `Version\DraftContentFactoryInterface`, `Menu\MenuPlacementFactoryInterface` | Build content from a tree, Design and optional placement. Build placement from a place and store IDs. |
| `Menu\MenuDesignReaderInterface`, `Menu\DesignChangeListInterface` | Read stored Design, supply defaults and compare two Design arrays. |
| `PublishingInterface`, `PublishingOutlookInterface` | `publish($menuId, $actor, $note = '')` publishes the draft. `headersTakenBy($menuId)` lists the headers that would change hands. `movesMenu($live, $draft, $menu)` tells whether publishing moves the menu, which includes taking back a header another menu holds. |
| `Version\PublishingScheduleInterface` | `publishAt($menuId, $at, $actor, $note = '')` takes a future `DateTimeImmutable`. `pendingOf($menuId)` returns only a strictly future version or null. `cancel($menuId, $actor)` removes only a future publication. |
| `Version\ReviewedPublishingInterface` | `publish($menuId, $actor, $note = '', $revision = null)` publishes the reviewed draft. |
| `Version\ReviewedPublishingScheduleInterface` | `publishAt($menuId, $at, $actor, $note = '', $revision = null)` schedules the reviewed draft. |
| `Version\PublishRequestingInterface`, `Version\PublishRequestsInterface` | `ask($menuId, $actor)` and `takeBack($menuId, $actor)` leave and withdraw a request to publish. `of($menuId)` returns the standing `Data\Version\PublishRequestInterface` or null. |
| `Version\ScheduledMenuInterface` | `at($menu, $storeId, $instant)` returns the winning version and menu before visit rules, or null. |
| `Version\CampaignChangesInterface`, `Tree\TreeChangeListInterface` | `between` returns campaign operations or a comparison with added, removed, moved and changed parts, respectively. |
| `Version\VersionLifecycleInterface` | `endNow`, `unschedule` and `copyUndated` take a campaign ID and actor. `restoreAsDraft` takes the regular version ID, draft revision and actor. |
| `ScheduleInterface` | `liveAt`, `liveTreeAt`, `nextSwitchAfter`, `upcoming`. Instants are UTC, `Y-m-d H:i:s`. |
| `ScheduledWorkInterface` | `lastRunAt()`: when the engine's scheduled pass last ended, or null before its first run. |
| `TreeParserInterface` | `parse`, `print`, `parseChanges`, `printChanges`. Reading is strict: a field a kind does not declare is refused with its place through `Exception\InvalidTreeException::getPath()`. |
| `TreeDiffInterface`, `TreeChangesInterface` | `between($from, $to)` and `apply($tree, $changes)`. |
| `WrittenMenuProviderInterface` | `headOfHeader`, `headOfCode`, `writtenHeadOfCode`, `menuOf`. What a page reads: the head first, which is enough to choose a cached copy, then the menu when it prints it. `headOfHeader` and `headOfCode` write a menu that should be written and is not; `writtenHeadOfCode` never writes one. |
| `MenuWriterInterface` | `write($menuId, $storeId)`, `writeAll()`. `write()` throws `Exception\MenuBeingWrittenException` when its turn did not come: nothing was stored, and the caller decides what that means. |
| `WrittenMenuLookupInterface` | `writtenMenuOf($menuId, $storeId)`: the stored written menu or null. Nothing is written and no cached page is thrown away, however often it is asked. |
| `DraftBarInterface` | `barOf($menuId, $storeId)`: the entries of a draft's bar as a store view would show it, without what opens under them. |
| `DraftMenuInterface` | `menuOf($menuId, $storeId)`: the whole menu of a draft, as the writer makes it for a store view, handed back in memory. `editedMenuOf($menuId, $storeId)` is the same menu as the editor shows it. Nothing is stored and no cached page is thrown away. It costs what a page of the storefront costs. |
| `Preview\PreviewAddressProviderInterface`, `Preview\PreviewAddressInterface`, `Preview\PreviewVisitFactoryInterface` | `writer()` returns the address writer or null when no Storefront preview is available. See *The preview route* for the signed address and optional visit. |
| `Preview\KeptDraftsInterface`, `Preview\KeptDraftMenuInterface` | `keep`, `contentOf` and `menuOf` retain, read and render temporary content. |
| `Check\CheckSubjectFactoryInterface`, `Check\FindingFactoryInterface`, `Check\MenuCheckInterface`, `Check\MenuChecksInterface` | Build a subject and findings, implement a check and run all checks. |
| `Check\WrittenMenuCheckInterface`, `Check\WrittenMenuChecksInterface` | `findingsIn($menus)` checks a menu as its store views show it; `run($menus)` runs all such checks over menus already written. `MenuChecksInterface::run()` includes them. |
| `Rule\RuleTryingInterface`, `Rule\VisitFactsInterface` | `holds`, `changeDays` and `valuesNamed` evaluate and inspect rules. `all` and `has` describe available facts. |
| `Reference\CatalogueListInterface`, `Editing\LinkedThingsInterface`, `Editing\TreeLinksInterface` | Read the catalogue for a store view and resolve links in a saved draft or an arbitrary tree. |
| `Editing\BlockChoicesInterface`, `Editing\FilterValuesInterface`, `Editing\PictureFilesInterface`, `Editing\PartIconsInterface` | Read CMS blocks, filter attributes and values, picture metadata and the menu's own icons. |
| `Product\ProductsRightNowInterface` | `of($menuId, $storeId, $source, $categoryId, $count)` returns `Data\Product\RightNowInterface` with product glimpses or a `Product\RightNowRefusal`. |
| `MenuCacheTagsInterface` | `ofMenu($menuId)`, `ofSubmenus($menuId)`, `ofStyles($menuId)`, `ofHeader($storeId)`. |
| `Written\LinkFactoryInterface`, `PictureFactoryInterface`, `EntryFactoryInterface`, `SubmenuFactoryInterface`, `TabFactoryInterface`, `ColumnFactoryInterface`, `BlockFactoryInterface` | One factory per value of a written menu. A block kind asks for the factories of the values it builds. |
| `VisitFactoryInterface` | `forPage(...)`, `forNoPage(...)`: the visit rules are asked about. |
| `MenuForVisitInterface` | `variantOf($head, $visit)`, `prepare($menu, $variant)`: applies the display rules. |
| `VisitFactInterface`, `PageTypesInterface` | *Extension point*, and the page types a rule may ask about (`all()`, `ofAction($fullActionName)`). |
| `LinkKindInterface`, `Reference\ReferenceCheckInterface`, `ReferenceResolverInterface`, `PortableReferenceInterface` | *Extension point*, and its three roles. A kind also answers `describe()`. |
| `Reference\ReferenceSearchInterface`, `Reference\ReferenceMatchFactoryInterface` | A role a kind of reference may take on: `find(ReferenceQueryInterface)` looks for the things of the shop it names, and the factory builds a match. |
| `LinkSearchInterface` | `find($words, $storeId, $page, $perPage)`: one page of everything a menu can link to, asked of every kind that can search. |
| `BlockKindInterface`, `ProductSourceInterface` | *Extension points*: a kind of block of a panel, which also answers `describe()`, and a way of choosing a products block's products. |
| `Tree\PartKindInterface`, `Tree\StructuralKindInterface`, `Tree\SubmenuStructureInterface`, `Tree\Place` | What the tree parser asks of the kind of a part, a kind that gives a menu its shape, one shape of submenu, and the five places a part stands in. `StructuralKindInterface` and `SubmenuStructureInterface` are *extension points*; each answers `describe()`. |
| `Editing\KindDescriptionsInterface`, `Editing\KindDescriptionFactoryInterface`, `Editing\FieldDescriptionFactoryInterface` | What every kind says about itself (*The kind description*), and the two factories a kind builds its description with. |
| `Editing\CategoryGroupViewInterface`, `Editing\CategoryGroupConversionInterface` | A category group as a screen reads it for one store view, and the links it becomes (*The category group's view and its conversion*). |
| `Storefront\ThemeFamilyInterface`, `ThemeFamiliesInterface`, `ScriptAdapterInterface`, `ScriptAdaptersInterface` | *Extension points*, and the registries, with `ofStore($storeId)` and `all()`. The setting's `auto` is the default adapter of the store view's family. |
| `MenuExportInterface` | `export($menuIds): string`, `fileName($menuIds)`. |
| `MenuImportInterface` | `preview($json)` writes nothing; `import($json, $choices, $actor, $withDates = true)` creates the menus as drafts, with campaigns undated when `$withDates` is false. `MAX_BYTES` is 2 MiB. Throws `Exception\NotAMenuExportException` (carries the first member) and `Exception\InvalidExportException` (carries the place of the fault). |
| `MissingLinkChoice` | Enum: `leave_out`, `keep_address`. |
| `Click\ClickRecorderInterface`, `OpeningRecorderInterface`, `ClickLinksInterface` | Record a click and an opening, and find the link a click names. |
| `Click\ClickReportInterface`, `OpeningReportInterface`, `ClickVersionsInterface`, `ClickVersionInterface`, `ClickVersionHistoryInterface` | Read the daily totals, and which version was live on a day. |
| `Click\ClickSwitchInterface`, `ClickSettingsInterface`, `ClickConsentStatusInterface` | Whether clicks are counted, the settings behind it, and whether a consent guard is installed. |
| `Suggestion\SuggestionsInterface`, `WaitingSuggestionsInterface`, `AttemptReportingInterface`, `FirstDraftStateInterface` | The review of a menu and its answers, how many wait, how the last attempt ended, and the state of a requested first draft. |
| `Suggestion\ProviderInterface`, `ProviderPoolInterface` | *Extension point*: `status()` and `propose($context)` of a source of proposals, and the registered ones. |
| `Suggestion\SearchRecorderInterface`, `SearchSwitchInterface` | Record a search, and whether searches are recorded. |
| `Reference\SwitchedOffInterface` | `since($kind, $reference, $storeId)`: when a linked thing was switched off, or null. |
| `Storefront\ContrastInterface`, `Storefront\ThemeBreakpointsInterface` | The contrast of two colours, and the breakpoints a theme declares for its family. |
| `Config\MenuSwitchInterface`, `MenuScriptInterface`, `MenuLoadingInterface`, `LeftOutLinksInterface`, `VersionKeepingInterface`, `MenuLoggingInterface`, `AddressCheckingInterface` | One contract per group of settings, each with its own configuration paths as constants. |

Table: Contracts of `Hryvinskyi\MegaMenuApi\Api`

For a reviewed draft, use `Version\ReviewedPublishingInterface` or `Version\ReviewedPublishingScheduleInterface`.
Pass the revision after the note. Both methods check it under the menu lock. A mismatch throws
`Exception\StaleDraftException` and preserves any pending publication. Omitting the revision or
passing null in PHP uses the current draft without this check.

Implementations of `Data\VersionInterface` must return the outstanding scheduled placement from
`getUnappliedPlacement()`, even for a future version, and null for drafts, campaigns and completed
publications. `getPlacement()` retains the scheduled version's original snapshot.

In PHP, `saveCampaign` takes a menu ID, name, change list, start, end and actor, followed by an optional
campaign ID, a revision and a note. Omitting the revision skips the revision check for that method.
For `saveCampaignTree`, replace the change list with two arguments, the parsed tree and the key from
`campaignBaseKey($base)`. Supply UTC dates or two nulls. Pass null for both the ID and revision on
creation. A replacement needs the campaign ID and current revision. The engine checks the base and
revision under the menu lock.

The data types are `Data\MenuInterface`, `NewMenuInterface`, `MenuDesignInterface`, `Data\VersionInterface`,
`SwitchInterface`, `Data\Tree\TreeInterface`, `PartInterface`, `ValuesInterface`, `ChangeInterface`,
`DifferenceInterface`, `Data\Written\*` (`WrittenHeadInterface`, `WrittenMenuInterface`, `WrittenEntryInterface`,
`WrittenSubmenuInterface` with kinds `dropdown`, `panel` and `tabs`, `WrittenTabInterface`,
`WrittenColumnInterface`, `WrittenBlockInterface`, `WrittenLinkInterface`, `WrittenPictureInterface`,
`ResolvedLinkInterface`, `WriteContextInterface`), `Data\Visit\VisitInterface`, `VariantInterface` and
`Data\Transfer\ImportPreviewInterface`, `ImportedMenuInterface`, `MissingLinkInterface`, `ArrivedMenuInterface`, and, for the editor, `Data\Editing\KindDescriptionInterface`, `SubmenuDescriptionInterface`, `ReferenceDescriptionInterface`, `FieldDescriptionInterface`, `FieldChoiceInterface`, `FieldType`, `NewPartInterface`, `CategoryGroupEntryInterface` and `LeftOutReason`, and `Data\Reference\ReferenceQueryInterface`, `ReferenceMatchInterface` and `ReferenceMatchesInterface`. `Exception\StaleDraftException` joins the exceptions above.

The editor also uses the following contracts under `Hryvinskyi\MegaMenuApi\Api`.

| Namespace | Types |
|---|---|
| `Data\Version`, `Data\Menu`, `Data\Preview` | `DraftContentInterface`, `MenuPlacementInterface`, `PreviewVisitInterface` |
| `Data\Tree` | `TreeChangeInterface`, `TreeChangeKind`, `FieldChangeInterface` |
| `Data\Editing` | `FieldConditionInterface`, `FilterValueInterface`, `LinkedThingInterface`, `PictureFileInterface` |
| `Data\Reference` | `CatalogueInterface`, `CatalogueCategoryInterface`, `CatalogueCategoryEligibilityInterface`, `CataloguePageInterface` |
| `Data\Check` | `CheckSubjectInterface`, `FindingInterface`, `FindingTone` |
| `Data\Product`, `Data\Written`, `Written` | `ProductGlimpseInterface`, `WrittenDesignInterface`, `DesignFactoryInterface` |
| `Exception` | `InvalidDesignException`, `InvalidPreviewVisitException`, `InvalidRuleException`, `NothingToPublishException`, `PublishRefusedException` and `VersionRefusedException`. The last two carry `PublishRefusal` and `VersionRefusal` from the API root. |

Table: Editor data and refusals

The storefront package publishes its interfaces under `Hryvinskyi\MegaMenuFrontend\Api`.
`BlockRendererInterface`, `SubmenuRendererInterface`, `AdapterBootstrapInterface`, `FamilyPresentationInterface`
and `BottomBarLinkInterface` extend the rendering, `ClickConsentInterface` and `ClickPublisherInterface` extend the
counting of clicks, and `PicturedBlockInterface` is a second role of a block's
renderer. Templates use `NavPrintInterface`, `MenuPrintInterface`, `BlockViewInterface`,
`SubmenuViewInterface`, `EntryListInterface` and `ScriptStartInterface`. The availability package publishes
`Hryvinskyi\CategoryAvailability\Api\CategoryAvailabilityInterface` (`forCategory`, `forCategories`),
`AvailabilityRefreshInterface` (`refreshAll`, `refreshQueued`), `RequestRecountInterface` (`recount`),
`AvailabilityChangeListenerInterface`
(`onAvailabilityChanged`) and their data types. The expression package publishes
`Hryvinskyi\ExpressionTree\Api\ExpressionParserInterface`, `ExpressionEvaluatorInterface`, `OperatorPoolInterface`,
`OperatorInterface`, `VocabularyInterface`, `FactsInterface`, `NodeVisitorInterface`, their data types, and
`Exception\InvalidExpressionException`, whose `getPath()` is the place of the fault in a stored rule.

## Extension points

Register pool members in your module's global `etc/di.xml`. See *What a pool finds a member by* for the
item keys. Check the class itself for `@api` before depending on its constructor. The interface a provider
implements and the class that collects providers can have different stability guarantees.

| To add | Contract and pool class | Argument and registered members |
|---|---|---|
| A menu check | `MegaMenuApi\Api\Check\MenuCheckInterface` in `Hryvinskyi\MegaMenu\Model\Check\MenuChecks` | `checks` — See *Add a menu check* |
| A check of the written menu | `MegaMenuApi\Api\Check\WrittenMenuCheckInterface` in `Hryvinskyi\MegaMenu\Model\Check\WrittenMenuChecks` | `checks` — `picture_weight`, `keyboard_openers` |
| A source of suggestions | `MegaMenuApi\Api\Suggestion\ProviderInterface` in `Hryvinskyi\MegaMenuApi\Api\Suggestion\ProviderPoolInterface` | `providers` — `llm` with the LLM package |
| A consent guard of clicks | `MegaMenuFrontend\Api\ClickConsentInterface` in `Hryvinskyi\MegaMenuFrontend\Model\Click\ClickPolicy` | `guards` — `cookie_consent` with the Cookie Consent package |
| A publisher of clicks | `MegaMenuFrontend\Api\ClickPublisherInterface` in the same class | `publishers` — `data_layer` with the Data Layer package |
| A phone bar link | `MegaMenuFrontend\Api\BottomBarLinkInterface` in `Hryvinskyi\MegaMenuFrontend\Model\Render\BottomBarLinks` | `links` — `home`, `menu`, `search`, `account`, `bag` |
| A reference kind | `MegaMenuApi\Api\LinkKindInterface` in `Hryvinskyi\MegaMenu\Model\Reference\LinkKinds` | `kinds` — `cat`, `cms`, `url`, `none`, `root`, `tab` |
| A block kind | `MegaMenuApi\Api\BlockKindInterface` in `Hryvinskyi\MegaMenu\Model\Block\BlockKinds` | `kinds` — `cats`, `links`, `banner`, `cms`, `filter`, `products` |
| A kind of part that gives a menu its shape | `MegaMenuApi\Api\Tree\StructuralKindInterface` in `Hryvinskyi\MegaMenu\Model\Tree\Structure\PartKinds` | `structural` — `item`, `col`, `link`, `cats` |
| A shape of submenu | `MegaMenuApi\Api\Tree\SubmenuStructureInterface` in `Hryvinskyi\MegaMenu\Model\Tree\Structure\SubmenuStructures` | `structures` — `none`, `drop`, `mega`, `tabs` |
| A product source | `MegaMenuApi\Api\ProductSourceInterface` in `Hryvinskyi\MegaMenu\Model\Product\Source\ProductSources` | `sources` — `new`, `sale`, `best` |
| A seed | `MegaMenuApi\Api\MenuSeedInterface` in `Hryvinskyi\MegaMenu\Model\Menu\Seed\MenuSeeds` | `seeds` — `catalogue`, `copy`, `empty` |
| A visit fact | `MegaMenuApi\Api\VisitFactInterface` in `Hryvinskyi\MegaMenu\Model\Visit\VisitFacts` | `facts` — `customer_group`, `date`, `page_type`, `category_page`, `cms_page` |
| A page type | a virtual type of `Hryvinskyi\MegaMenu\Model\Visit\PageType` in `Hryvinskyi\MegaMenu\Model\Visit\PageTypes` | `types` — `home`, `category`, `product`, `cms`, `search`, `cart`, `account` |
| A theme family | `MegaMenuApi\Api\Storefront\ThemeFamilyInterface` in `Hryvinskyi\MegaMenu\Model\Storefront\ThemeFamilies` | `families` — `standard`, `hyva` with the bridge |
| A script adapter | `MegaMenuApi\Api\Storefront\ScriptAdapterInterface` in `Hryvinskyi\MegaMenu\Model\Storefront\ScriptAdapters` | `adapters` — `requirejs`, `none`, `alpine` with the bridge |
| A family's presentation | `MegaMenuFrontend\Api\FamilyPresentationInterface` in `Hryvinskyi\MegaMenuFrontend\Model\Render\FamilyPresentations` | `presentations` — `standard`, `hyva` with the bridge |
| An adapter's bootstrap | `MegaMenuFrontend\Api\AdapterBootstrapInterface` in `Hryvinskyi\MegaMenuFrontend\Model\Render\AdapterBootstraps` | `bootstraps` — `requirejs`, `none`, `alpine` with the bridge |
| A block's rendering | `MegaMenuFrontend\Api\BlockRendererInterface` in `Hryvinskyi\MegaMenuFrontend\Model\Render\BlockRenderers` | `renderers` — `cats`, `links`, `filter`, `products`, `banner`, `cms` |
| A submenu's writing | `Hryvinskyi\MegaMenu\Model\Write\Submenu\SubmenuWriterInterface` in `SubmenuWriters` of the same namespace | `writers` — `none`, `drop`, `mega`, `tabs` |
| A submenu's rendering | `MegaMenuFrontend\Api\SubmenuRendererInterface` in `Hryvinskyi\MegaMenuFrontend\Model\Render\SubmenuRenderers` | `renderers` — `dropdown`, `panel`, `tabs` |
| An availability listener | `CategoryAvailability\Api\AvailabilityChangeListenerInterface` in `Hryvinskyi\CategoryAvailability\Model\ChangeListenerPool` | `listeners` — `hryvinskyi_mega_menu` |
| A rule operator | `ExpressionTree\Api\OperatorInterface` in `Hryvinskyi\ExpressionTree\Model\OperatorPool` | `operators` — `==`, `!=`, `()`, `!()`, `>=`, `>`, `<=`, `<` |

Table: Extension points

## The kind description

The members of a description, as `Data\Editing` publishes them. The editor reads them from the shop's
`Editing\KindDescriptionsInterface`: `parts()`, `submenus()` and `references()`.

| Description | Members |
|---|---|
| `KindDescriptionInterface` | `getCode()`, `getLabel()`, `getIcon()`, `getFields()`, `getDesignFields()`, `getPlaces()` (`Tree\Place`), `getPlaceOfChildren()`, `getSubmenuField()` (the field whose value names what opens under the part, where there is one), `getStartingValues()`, `getStartingChildren()` (the codes of the kinds a new part holds) |
| `SubmenuDescriptionInterface` | `getCode()`, `getLabel()`, `getPlaces()` (where an item may open it), `getMaxDepth()` (it opens while fewer parts than this stand above the item; null for any depth), `getRequiredFields()` (what the item needs besides its own required fields), `getPlaceOfChildren()`, `getStartingParts()` (the parts an item given the submenu starts with) |
| `StartingPartInterface` | `getKind()`, `getValues()` (every field the part starts with, in the stored form; the kind's own starting values are not added), `getParts()` (the parts inside it), `isOfItemCategory()` (the part is about the subcategories of the category the item leads to: it takes that category for the reference its kind requires, and is not created where there are none) |
| `ReferenceDescriptionInterface` | `getCode()`, `getLabel()`, `getFields()` (beside the field `k` that names the kind) |
| `FieldDescriptionInterface` | `getName()`, `getLabel()`, `getType()` (`FieldType`), `isRequired()`, `getMaxLength()`, `getMinimum()`, `getMaximum()`, `getChoices()`, `getReferenceKinds()`, `getFields()`, `getKeyField()`, `getGroup()`, `getShownWhen()`, `getFallbackField()`, `getHelp()` |

Table: Descriptions

`Tree\Place` is `top` (the bar), `dropdown`, `panel`, `column` and `block`. A kind says where it stands, and the kind of
the part above decides the place of its children.

Each field builder on `FieldDescriptionFactoryInterface` takes `$name`, `$label` and `$group` first.
The group is the translated section heading. Use an empty string for a field inside a record. The table
shows the method names. Optional arguments such as `$shownWhen` are defined on the factory.

| `FieldType` | Method | Holds | Limits |
|---|---|---|---|
| `text` | `text()` | A text | At most `$maxLength` characters; null for any |
| `flag` | `flag()` | Yes or no | |
| `number` | `number()` | A whole number | Within the range; null for no bound |
| `choice` | `choice()`, with `option($value, $label)` | One of a list | The values the field offers |
| `titles` | `titles()` | A text for each store view code, `*` for every other store view | |
| `reference` | `reference()` | An object whose `k` names one of `$kinds` | The kinds of reference it accepts |
| `record` | `record()` | One object with fields of its own | |
| `records` | `records()` | A list of objects, each found by `$keyField` rather than by where it stands | |
| `rule` | `rule()` | A display rule | |
| `screens` | `screens()` | True for each screen the part is not shown on | |
| `widths` | `widths()` | A width of twelve for each screen | |
| `colour` | `colour()` | A color | |
| `icon` | `icon()` | An icon's name | One of the menu's own icons, or a glyph of the set the field `set` beside it names. See *Offer a shared icon* |
| `picture` | `picture()` | A picture in the media folder | |
| `shownPicture` | `shownPicture()` | A picture with its display dimensions | |

Table: Field types

The editor receives a flattened list of fields. `in` identifies the parent record. Choices and display
conditions refer to the field's position in this list. The corresponding Design lists are `designFields`,
`designChoices` and `designShownWhen`. Translate labels and cast them to strings before passing them to
the factory.

## The category group's view and its conversion

A category group follows the catalogue: what it prints is decided by rules and not by a list someone keeps, and the
rules read one store view's catalogue. Two contracts of `Editing` let a screen show a group and cut it loose.

| Contract | Does |
|---|---|
| `CategoryGroupViewInterface::of($menuId, $partId, $storeId)` | Answers every subcategory the group considers in that store view, in the catalogue's order, as `Data\Editing\CategoryGroupEntryInterface`: `getCategoryId()`, `getTitle()` (the title the menu prints: the one typed for the category in the group, else the store view's name), `getOwnTitle()` (the title typed in the group; `''` for none), `getBadge()` and `getLeftOutBy()`. Throws `NoSuchEntityException` when the menu has no draft or the draft holds no group of that identifier. It reads the draft as saved. |
| `CategoryGroupConversionInterface::linksOf($menuId, $partId, $storeId)` | Answers the block of links the group becomes when it is cut loose from the catalogue, as `Data\Editing\NewPartInterface` (a kind, its fields and what stands inside it, with no identifier): one link for each subcategory the group prints at that moment. Each link holds a reference to its category and the title map and badge typed for it, never a name or address read in the store view, so a menu that serves two store views keeps each one's names. Throws `InvalidTreeException` when the group does not stand in a column, because a link stands only inside a block. Nothing is stored. |

Table: The category group's contracts

In a column, **Turn into links of my own** replaces the group with a links block. Keep the block ID,
heading, display rule (`cond`) and screen visibility (`hide`). Assign fresh IDs to its child links.
The list stops following catalogue additions.

In the bar or a dropdown, **Turn into items of my own** creates individual category items. Carry the
group's display rule, screen visibility and compatible settings to each item along with its category
reference, title overrides and badge. In the bar the original group stays with `rest` enabled for later
additions. In a dropdown the new items replace the group. These are editor changes to the tree.
The `groupLinks` endpoint handles the column case only.

`getLeftOutBy()` is null for a subcategory the menu prints, and otherwise a `Data\Editing\LeftOutReason`:

| Value | The subcategory is left out because |
|---|---|
| `notInMenus` | The catalogue keeps it out of menus, and **Respect “Include in Menu”** is **Yes** |
| `nothingToBuy` | Nothing can be bought in it or below it, and the group leaves such categories out |
| `leftOutByHand` | The group's own list of overrides marks it as left out |
| `hasItemOfItsOwn` | An item of the bar links to it, and the group leaves those out |
| `beyondTheLimit` | The group shows fewer subcategories than it has (`max`), and this one falls beyond that |

Table: Why a group leaves a subcategory out

The writer and the group view share the same exclusion rules. The caller inserting a `NewPartInterface`
assigns IDs that are unique within the tree. Preserve existing IDs when replacing a block so display rules
and campaign changes continue to refer to it.

## The preview route

### From an edit to a frame

With **Change menus**, the editor posts to `editor/previewDraft` after a 300 ms pause. The save reader
parses the tree and Design. `Preview\KeptDraftsInterface::keep()` caches JSON under `MEGA_MENU_PREVIEW`
for 900 seconds and returns a random token of 64 lowercase hex characters.

Pass the old token as `replacing`. `keep()` saves the new copy first and removes the old one only
for a valid token from the same menu. If removal returns false, `keep()` checks again. If the copy
is gone, replacement succeeds. Otherwise `keep()` tries to delete the new copy. A failed save or
replacement throws `\RuntimeException` without returning a token. The previous copy retains its
original expiry.

`contentOf()` checks the menu and rereads the tree and Design. `Preview\KeptDraftMenuInterface::menuOf()`
builds the store view's menu in memory. A cache flush discards only temporary copies.

For editable previews, retry `expired` once by posting the content again. On `refused` reload once
with a fresh signed address. A rejected edit leaves the last successful render visible. Autosave
runs independently.

For a saved campaign opened without **Change menus**, `editor/load` returns a nonempty `previewToken`
for that menu and the exact content loaded. Pass it as `draft` on the signed preview URL for every
store view and visit. Skip `previewDraft`. Draft loads and loads with change permission return null
for `previewToken`. If the server cannot retain a required copy, the load fails.

On expiry, reload the same menu and campaign once. Accept a replacement token only if the version ID,
revision and `baseKey` still match. If the copy is missing, mismatched or expires again, report the
failure. A tokenless address would show the regular draft.

> [!WARNING]
> The token travels in the `draft` query parameter. Web server and proxy access logs that include the query
> record it alongside the signed URL. Anyone with both can read that copy for up to 15 minutes. Logs can
> retain the URL long after expiry. Redact preview queries and restrict access to existing logs.

### Page and fragment

Use `Hryvinskyi\MegaMenuApi\Api\Preview\PreviewAddressInterface::urlOf($menuId, $storeId, $editorOrigin, $as)`.
The editor starts and resets **View as** to **Guest** on **Home** for today's date in the selected store
view. These addresses include a signed visit. A PHP caller that omits `$as` gets the store view's default
group and no page facts. For a new store view or visit, load the address signed for that exact selection.
If signing fails, keep the previous frame visible and offer retry or reset.

| Query members | Meaning |
|---|---|
| `menu`, `store` | Menu and store view IDs |
| `origin`, `until` | Editor origin and expiry in Unix seconds. The configured lifetime is 43,200 seconds. |
| `group`, `day`, `page`, `cat`, `cms` | Visit facts, including the category ID or CMS identifier where applicable |
| `sig` | Signature covering the preceding facts. Both routes use the same signature. |
| `draft` | Separate token for the retained copy belonging to this menu |

Table: Storefront preview addresses

Both GET routes check the signature, expiry, origin format and store view without an Admin session.
A failed check returns 404. Responses include `Cache-Control: no-store, no-cache, must-revalidate`,
`Pragma: no-cache`, `X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer` and `X-Content-Type-Options: nosniff`.

- `mega_menu/preview/index` keeps the theme header and places the menu inside it. Without a token it reads
  the saved draft. A valid token supplies the current edit on the first paint. If the copy is gone the
  page falls back to the saved draft and reports `expired` after `ready`.
- `mega_menu/preview/fragment` requires the token. A missing, expired or wrong-menu token gives an empty
  410 response. Success returns JSON `{nav, bottom, styles, hidden}` containing the menu markup, the markup of
  its bottom bar (empty without one), CSS text and hidden part IDs. A disabled store view returns empty strings and an empty list for a valid copy.

The preview page includes the theme family's critical styles for every bar breakpoint so that a change
of breakpoint can take effect in a fragment. The frame fetches the fragment from its own origin and
parses the response before replacing the menu.
In one animation frame it applies a constructed stylesheet, swaps the navigation, dispatches `mm:replace`
on the document with `detail.previous` and `detail.nav` for the adapters, and restores the open state and
selection. Reporting follows the replacement menu and sends the updated hidden IDs.

### Messages between the editor and the frame

Both bundles import `Hryvinskyi_MegaMenuApi/preview-protocol` from
`MegaMenuApi/frontend/preview-protocol/src/protocol.ts`. Each object has `channel` and `type` with its
payload fields at the same level. For example, a click in **Edit** can send

```json
{"channel":"hryvinskyi:mega-menu-preview","type":"partClicked","partId":"i_women"}
```

Post only to the other window's exact origin. The frame checks the signed origin and `window.parent`.
The editor checks the frame URL's origin and the sending frame window. Then `readToThePreview` in the
frame and `readFromThePreview` in the editor validate the direction and fields. Ignore null results.

| Editor to frame | Fields and effect |
|---|---|
| `mode` | `mode` is `edit` or `try`. **Try it** suppresses selection, outlines and add buttons. Both modes block navigation. |
| `open` | `partId` opens the submenu. Use null to close it. Optional `tabCategoryId` selects a category tab. |
| `outline` | `partId` or null and a text `label`. Null clears the outline. |
| `phone` | `view` is `closed`, `drawer` or `part`. Send `partId` for `part` to reveal that part in the phone menu. |
| `show` | `token` identifies the copy to fetch and draw. |
| `cancel` | No payload or acknowledgement. Abort a pending fragment and discard any queued redraw. Keep the visible menu. |

Table: Preview controls

| Frame to editor | Fields and effect |
|---|---|
| `ready` | No payload. Send the current controls and the latest available `show` for this frame. |
| `partClicked` | `partId` identifies the picked part. |
| `submenuShown` | `partId` or null, with optional `tabCategoryId` for the selected tab. |
| `partsHidden` | `partIds` lists parts hidden by visit rules, possibly empty. |
| `addBlockAsked` | `columnId` identifies the empty column where the user requested a block. |
| `drawn` | `token` and `outcome` (`shown`, `expired` or `refused`). Only `shown` may include `barRoom`. Ignore obsolete tokens. |

Table: Preview reports

As soon as an edit supersedes a render, send `cancel()` to every affected frame before the 300 ms wait
or the next request to retain content. Ignore late reports from the superseded render.

In **Edit**, a click selects the nearest marked part. Clicking **Add a block** requests a block instead.
A category tab changes the active category without selecting a part. On a phone, reveal the chosen part
in the drawer. Keep the category with its submenu when switching widths. In **Try it**, send the mode
to both the visible and incoming frames and ignore selection and add requests. Both modes allow menu
controls to respond to clicks while preventing link navigation and form submission, including header search.

Part and column IDs are nonempty strings. In either direction `tabCategoryId` requires a non-null
`partId` and a positive safe integer category ID. The optional `barRoom` object contains positive safe
integers `viewport` and `width` in CSS pixels. They measure the layout viewport and usable space for bar
items after gutters. The editor uses the measured width only for the matching store view at its first
bar breakpoint. Otherwise it estimates the space from the family's bar type.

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
  sets can have a breakpoint of the same name and another width. The reserved screen `phone` in `hide`
  applies below the family's bar breakpoint. Screen names are checked for shape, so a valid name can
  survive an import into a shop without that family.
- **Part design** lives under `ds`. The kind's Design fields determine which overrides it accepts.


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
a path in the media folder that starts with `mega_menu/` or `wysiwyg/` and ends in `.jpg`, `.jpeg`, `.png`, `.webp` or `.gif`.

A menu's `design` is JSON, every key optional: `align` (`center` or `left`), `caps` (default true), `from` (the
breakpoint the bar starts at, per breakpoint set: `{"standard": "l"}`), `trigger` (`hover` or `click`), `anim`
(`fade`, `shift` or `none`), `mobile` (`drill` or `accordion`), `images` (`open` or `page`), `submenus`
(`page` or `needed`), `hl` (empty or `#` followed by six hex digits) and `bottom` (phone bottom bar,
default false). Empty loading options inherit the configured settings. The reader rejects unknown keys.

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

The first member identifies format `1`. The sample shows three `design` keys. An export writes all ten,
including `hl` and `bottom`. Imports match categories by URL key path and CMS pages by identifier, as in
`{"k": "cms", "id": "<identifier>", "address": "/<identifier>"}`. Times are UTC. Limits are 2 MiB,
40 levels of nesting, 50 menus, 50 campaigns per menu and 5,000 references.

Exports omit a live menu's unpublished draft. Copy banner files to the same paths under the other shop's
media folder.

## Files the storefront loads

Sizes in bytes on disk and with `gzip -9`.

| File | Bytes | Gzipped | What |
|---|---|---|---|
| `js/core.js` | 20,240 | 7,888 | Handles opening, closing, submenu loading, keyboard and drawer without dependencies. |
| `js/adapter/requirejs.js` | 3,036 | 1,471 | Starts the core on standard themes, drives the phone drawer and keeps the bar accessible to screen readers. |
| `js/breadcrumbs-mixin.js` | 2,596 | 1,333 | Adds category breadcrumbs on product pages via `Magento_Theme/js/view/breadcrumbs`. |
| `js/search.js` | 2,034 | 1,130 | Tells the shop of a search from its page of results while suggestions are looked for. |
| `js/preview.js` | 21,196 | 7,783 | Exchanges editor messages and swaps fragments in the preview frame only. |
| `css/standard/menu.css` | 79,992 | 8,426 | The full stylesheet of the standard family. |
| `css/standard/critical-xs.css`, `-s`, `-m`, `-l`, `-xl` | 5,237 – 5,268 | 1,514 – 1,520 | The critical style for a bar that starts at that breakpoint, printed inline before the menu. |

Table: Storefront files of `Hryvinskyi_MegaMenuFrontend`

The Hyvä bridge adds `js/alpine.js` (1,805 bytes, 881 gzipped), `css/hyva/menu.css` (75,298 bytes,
8,777 gzipped) and `css/hyva/critical-sm.css`, `-md`, `-lg`, `-xl`, `-2xl` (4,453 – 4,480 bytes,
1,360 – 1,369 gzipped).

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
vendor/bin/phpunit -c app/code/Hryvinskyi/MegaMenuCookieConsent/phpunit.xml.dist
vendor/bin/phpunit -c app/code/Hryvinskyi/MegaMenuDataLayer/phpunit.xml.dist
vendor/bin/phpunit -c app/code/Hryvinskyi/MegaMenuLlm/phpunit.xml.dist
```

The engine's PHP tests exercise the published contracts. The preview protocol has its own TypeScript tests.

**Integration**, on the platform's own harness, against its own database. **One run at a time**: two runs break each
other.

```bash
cd dev/tests/integration && php -d memory_limit=4G ../../../vendor/bin/phpunit -c phpunit.xml ../../../app/code/Hryvinskyi/MegaMenu/Test/Integration
```

The same for `MegaMenuFrontend/Test/Integration`, `MegaMenuAdminUi/Test/Integration`, `MegaMenuLlm/Test/Integration`
and `CategoryAvailability/Test/Integration`. A change to a `db_schema.xml` needs the harness's database rebuilt. The
integration sandbox enables the configuration, layout, translation and EAV caches only, so a test of the block cache
or the page cache turns the cache on with the `Cache` fixture attribute. A test of code that runs after a commit
needs `#[DbIsolation(false)]` and removes what it left.

**Browser workspaces.** Use Node 22.15 or later. Each workspace has `npm test` and `npm run check`.
The preview protocol ships as TypeScript source. After changing it, rebuild both the Storefront and Admin
bundles. Use `npm run build` and `npm run verify-build` in each workspace that produces a bundle.

Each path below is relative to the Magento root, so run one line per shell, from the root:

```bash
(cd app/code/Hryvinskyi/MegaMenuApi/frontend/preview-protocol && npm ci && npm test && npm run check)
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

**Static analysis.** Each of the eight Mega Menu packages, CategoryAvailability and ExpressionTree ships its own `phpstan.neon.dist`, which already sets `level: 10`,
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
| On a phone the menu opens as one long list with every submenu open | **Open and Close With** is **None**, or the browser runs no script. Choose an adapter, or start the core from the theme. |
| On a phone the menu button does nothing | The menu's script did not start. Check `data-mm-ready` on the `nav`, that `js/core.js` and the adapter's script answer 200, and the browser's console. |
| The menu prints but its script never starts | No family claims the store view's theme, so the fallback family `standard` does, and **Open and Close With** at `auto` picks its adapter, which starts the core through RequireJS. A theme without RequireJS needs a family and an adapter of its own: a Hyvä theme needs `hryvinskyi/magento2-mega-menu-hyva`, any other needs a module of its own (*Add a theme family*, *Add a script adapter*). |
| A renamed category keeps its old name in the menu | Renamed in the Admin: the write failed (read `var/log/exception.log`), or another write ran for more than 30 seconds, which logs nothing. The next change or the minute job writes the menu. Renamed by an import, an API call or a command: cron is down, or fewer than two runs have passed. Check `cron_schedule` for `hryvinskyi_mega_menu_tick`, and read the **Schedule** row of the settings screen. |
| A scheduled version is live but the header is stale | If `applied_at` is null, check cron and earlier conflicting placements. Otherwise check `flag` for pending announcements and cache purges (see *Reference → Tables*). A failed write can also leave a `catalogue` mark. Check the logs for the menu, version or affected tags. |
| A category that ran out of stock is still in the menu | After an order, an import or an API call the menu follows within two cron runs, and with the indexers on **Update by Schedule** after the index cron too. `bin/magento hryvinskyi:category-availability:refresh` counts at once; the next run of `hryvinskyi_mega_menu_tick` then writes the menu. |
| A setting changed from the command line shows no effect | `bin/magento config:set` cleans no page and writes no menu again. Run `bin/magento cache:clean config full_page`. |
| A banner is missing from the panel | Its source file is a `.webp`, which the platform's GD image adapter cannot open, or the file is neither under `pub/media/mega_menu/` nor under `pub/media/wysiwyg/`. `var/log/mega_menu.log` names it while logging is on. |
| Every page that prints the menu is rebuilt when any product changes | The menu holds a products block, so the pages carry `cat_p` and `cat_p_<id>`. Set **Submenus** to **When first needed** for that menu. |
| A write is slow on a shop with many orders | A products block with the **Best sellers** source reads the orders of the last 30 days once for every products block of every tab, store view and menu at each write. |
| A product page's menu breadcrumbs show only Home and the product | The visitor did not reach the category through the menu, or the referring address has a different form from the menu's links — a shop that serves both `…/index.php/men/…` and `…/men/…` serves two forms of the same path. |
| `bin/magento module:enable` stops and names a module | That module is disabled and this one requires it. Add it to the command and run it again. |
| An import is refused as "not a menu export" | The file's first member is not `mega_menu_export`; the message names the member it starts with. Nothing was written. |
| An import is refused with a place | A field of the file is in a form the parser does not accept; the place is the path inside the file. Nothing was written. |
| A save returns 409 `stale_draft` | The revision or campaign base changed. Preserve your edits, reload the version and reapply them to the new tree. Use the refreshed revision and matching `baseKey` for a campaign. |
| The editor says the menu is not complete at a place (a save answers 422 `invalid_tree`) | The parser refused the tree and `path` is the place of the fault, such as `kids[0].kids[1].root`. A required field is empty, often a field that a new part of a kind you added starts without: give it a starting value in `describe()`, or the person fills it in. |
| A kind you added has no form in the editor, and its parts say *This screen has nothing to edit for this part* | `describe()` answers null, or the kind is not in the pool the editor reads (`BlockKinds`, `PartKinds`, `SubmenuStructures` or `LinkKinds`, under its own `getCode()`). The editor keeps such a part whole. |
| A field you described is refused when saved | The description promises something `check()` does not accept. Make the two agree: a field the description calls required is one `check()` refuses a part without. |
| A preview copy expires after a cache flush | Check for a fresh `previewDraft` POST on an editable preview or a new `load` for a view-only campaign. Repeated 410 responses warrant checking that Admin and Storefront share the application cache. |
| The preview frame answers 404 | Reload the editor for fresh signed URLs. Check the store view and the expiry in *The preview route*. Rotating the installation key invalidates earlier signatures. |
| The editor says the storefront did not show the preview | The browser would not frame the render: the Admin and the storefront do not share an origin, and the platform sends `X-Frame-Options: SAMEORIGIN`. The rest of the editor works. |

Table: Troubleshooting

# Limits

- **Concurrent edits need reconciliation.** A stale save stops autosave. Preserve your changes before reloading
  the draft. Wait for a successful save before leaving the editor. A campaign requires an explicit save.
- **A signed preview still needs permission to frame the Storefront.** A browser enforcing
  `X-Frame-Options: SAMEORIGIN` requires the Admin and the Storefront to share an origin.
- **A banner's picture travels by hand** between shops: an export file names it by its path in the media folder.
  Nothing removes files in `pub/media/mega_menu/cache/` made from a source since replaced, and a media folder that
  is not on the local disk has not been tried.
- **Group prices in the preview.** A products block of the preview is priced for the customer group chosen in
  **View as**. A price that a widget inside a CMS block prints follows the group of the browser's own storefront
  session.
- **A CMS block that shows the menu it stands in** is printed once. Its second printing, inside the first, is empty.
- **Changing a store's root category is no signal of its own**: the written menus follow it at the nightly write, or
  at once when any category is saved.
- **A link to a category is built from the store view's own configuration**, not from the platform's link base, so a
  store view whose base address is left at `{{base_url}}` takes the platform's answer.
- **Theme checks.** Check reduced motion, delayed panels and manual placements with the theme and
  cache configuration used by the shop.
- **Languages.** The packages include dictionaries for 26 locales, and each covers every phrase. Apart from English they
  are machine-made. Have a native speaker check the wording before launch. A theme or language pack can override it.

## The Hyvä bridge

`hryvinskyi/magento2-mega-menu-hyva` registers the theme family `hyva` (admin label **Hyvä-based**, Tailwind's
default breakpoints `sm` 640, `md` 768, `lg` 1024, `xl` 1280, `2xl` 1536, the bar from `lg`, `sortOrder` 100), the
script adapter `alpine` (**Alpine (Hyvä)**), a presentation with `ownsDrawer` false, a bootstrap that prints the core
and `js/alpine.js` as deferred external scripts, and the layout
`hyva_hryvinskyi_mega_menu_header.xml`, which puts the menu into `header-content` as `topmenu`, in a container
`mm-drawer` with the foot of its drawer.
The layout moves the old child to a different alias before removing it. Keep this order in custom
layouts. Magento processes moves before removals.

Browser checks on Magento 2.4.9 with the Hyvä default theme 1.5.7 covered a published header and
an editor preview at 390, 768, 1024 and 1440 pixels. They exercised keyboard and touch controls.
The package accepts `hyva-themes/magento2-theme-module` `^1.3`. Run the following checks on
a development copy with the exact theme, script policy and assets used in production.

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

Table: Hyvä theme integration checks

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
  named here can be internal implementation details. Check the package's `CHANGELOG.md` before an upgrade.
- No deprecation period is published beyond semantic versioning, and 1.0.0 deprecates nothing. Read
  the changelog before a major upgrade.
- The markup and the class names of *The markup contract* are a contract for a theme; the styles are not, and are
  restyled through the custom properties.
- This guide describes release 1.0.0 together with the changes each package's `CHANGELOG.md` lists under *Unreleased*.
  Two of them change a published contract: `BottomBarLinkInterface` gained two methods, and the search counts of an
  earlier build are not carried over.

# Appendix A — Document history {.unnumbered}

| Version | Date | Changes |
|--------|------------|----------------------------------------------------------|
| 1.0 | 2026-12-05 | First version, for Mega Menu 1.0.0. |
| 1.1 | 2026-12-08 | The editor: a kind describes itself (`describe()` on kinds of block, structural kinds, shapes of submenu and kinds of reference), the search over what a menu can link to, the draft's revision and `StaleDraftException`, the draft written in memory, the preview route with its signed address and message, the category group's view and conversion, and the editor's endpoints. |
| 1.2 | 2026-12-13 | Documented live previews, checks, shared icons, draft settings, scheduled publishing and retries, campaign editing and import, and the Versions page for Mega Menu 1.0.0. |
| 1.3 | 2026-12-13 | Added click attribution, review eligibility, optional integrations, cron groups and the Hyvä header. |
| 1.4 | 2026-12-21 | A person's change in the Admin is followed once the Admin has answered; `RequestRecountInterface`; the address and lifetime of a menu's own stylesheet; the label of the header's navigation. |
| 1.5 | 2026-12-21 | The drawer up to the width of the bar, its head and foot, the bottom bar as a navigation of its own, the list without a script, the core's hooks and the drawer's custom properties. |
| 1.6 | 2026-12-22 | Checks of the written menu, `PicturedBlockInterface`, and what `picture_weight` weighs and answers. |
| 1.7 | 2026-12-22 | A part's icon from any offered icon set: how it is stored, checked and drawn, and the editor's `icons` and `icon` reads. |
| 1.8 | 2026-12-22 | The check `without_products`, `liveFrom` in the answer of `publish`, the sizes of the storefront files, and the index the colours of a product's card need. |
| 1.9 | 2026-12-22 | Campaign dates of an import, a failed request for submenus, what a placement by command changes, and two limits of the preview and of CMS blocks. |
| 1.10 | 2026-12-22 | The writer of a submenu, what a theme family and a script adapter answer, the stored search words, the openings of submenus, the request to publish, and the tables, routes, settings, contracts and pools the reference lacked. |
| 1.11 | 2026-12-22 | What the dictionaries of the 26 locales cover, the PHP range of the data layer integration, and the constraint of `ui-form-elements`. |

Table: Document history
