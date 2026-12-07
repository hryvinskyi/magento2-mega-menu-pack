---
title: Mega Menu
module: Hryvinskyi_MegaMenu
doc-type: User Guide
version: 1.0.0
lede: Replace your theme's top menu with a wide menu built from your catalogue, and keep it in step with what you sell.
magento: 2.4.6 - 2.4.9
php: 8.1 - 8.5
published: 2026-12-05
publisher: Hryvinskyi
docs-url: github.com/hryvinskyi/magento2-mega-menu
edition: Magento Open Source and Adobe Commerce
---

# Start here

Mega Menu puts a wide menu in the header of your Magento Open Source or Adobe Commerce store, in place of the
theme's own category menu. An item of the menu bar can open a plain dropdown, a panel of columns, or a panel with a
tab for each subcategory. A panel holds groups of categories, lists of links, filter links, products, a banner and a
CMS block. A category with nothing a visitor can buy is left out on its own, and put back when it has something
again.

This guide is for store owners and the people who run the store in the Magento admin. It needs no programming.
Installing the module, publishing a menu and building a menu by hand are developers' tasks, described in the
Developer Guide that comes with the module.

**A menu's content is not edited in the admin.** You start a menu from your catalogue — the top level, two levels
deep, without the categories that have nothing to buy — or you bring a finished menu in from a file that Export
wrote in another shop.

So in the admin you create menus, see where each one stands, copy, rename and delete them, move them between shops,
choose how the menu loads and behaves, and decide which colleagues may do all of this. Two steps belong to your
developer: publishing a menu, and building a menu richer than your catalogue.

Before you start, you need:

- **The module, installed.** If **Content** > **Elements** has no **Mega Menu** entry, ask your administrator for
  access to it, or your developer to install the module. *Let a colleague work on the menus* lists the permissions
  one by one.
- **An admin account whose role holds the Mega Menu permissions.** The Administrators role has all of them.
- **A theme the module recognises.** The module comes with the settings for themes built on the platform's own
  front-end library, which the admin calls **Luma-based**.
  - For a Hyvä theme, ask your developer to install the Hyvä part of the module as well, and to try the menu on a
    copy of the shop first.
  - For any other kind of theme, your developer adds the theme's own settings.
- **The platform's scheduled tasks, running every minute.** Without them the menu stays as it was last written: see
  *Find out whether the menu is keeping up with the catalogue*.

| You want to | Read |
|---|---|
| Put your first menu on the storefront | *Getting started* |
| Do one particular thing, such as moving a menu to another shop | *How-to guides* |
| Understand why the menu shows what it shows | *How it works* |
| Look up a screen or a setting | *Screens and settings* |
| Fix something that does not work | *Troubleshooting and FAQ* |
| Look a word up | *Glossary* |

Table: Where to go

# Getting started

In this chapter you create a menu from your catalogue and get it onto the storefront of one store view. It takes
about ten minutes of your time, plus one short request to your developer.

## Open the Menus page

::: admin-path
Content > Elements > Mega Menu
:::

::: steps
1. Go to **Content** > **Elements** > **Mega Menu**.
:::

The page **Menus** opens on its **Menus** tab.

A shop with no menu shows **No menu yet**, with the line *The storefront shows the theme’s own category menu. The
module changes nothing until a menu is published. The quickest start is the menu the theme shows today, written by
the module: nothing looks different.*

## Create a menu from your catalogue

::: steps
1. Click **Start from the catalogue**.
2. In **Name**, enter `Main menu`. The help text under the field shows the identifier the module works out from the
   name, here `main-menu`. Write it down: your developer needs it.
3. Under **Where**, leave **The header** selected.
4. In **Store views**, tick the store views whose header should show this menu.
5. Click **Create**.
:::

The message *“Main menu” was created as a draft. The storefront is unchanged.* appears, and the menu's row shows
**Draft**.

## Ask your developer to publish it

::: steps
1. Send your developer the menu's name and the identifier you wrote down, and ask them to publish the menu.
2. When they tell you it is done, reload the Menus page.
:::

The menu's row reads **Live**, and the side column, under **In the header of each store view**, names the menu
beside each store view you ticked.

## Look at the storefront

::: steps
1. Open any page of that store view in your browser.
2. Rest the pointer on an item that has a submenu.
:::

The theme's own top menu is gone, the mega menu stands in its place, and the submenu opens.

Your menu is live. *How it works* explains what it follows by itself from here on, and *How-to guides* covers
everything else you can change.

# How-to guides

## See where every menu stands

::: admin-path
Content > Elements > Mega Menu
:::

The **Menus** tab answers this without opening anything.

::: steps
1. Go to **Content** > **Elements** > **Mega Menu**.
2. Read each row: the menu's name and identifier, **Live** or **Draft**, where it is placed, the titles of its bar,
   and one line saying what is live, what comes next, and who changed it last and when.
3. Read the side column: **In the header of each store view** says which menu each store view's header shows, or
   **The theme’s own menu**. **Coming up** lists what is scheduled.
:::

*Screens and settings* explains every part of a row.

## Create a menu

::: admin-path
Content > Elements > Mega Menu
:::

::: steps
1. Go to **Content** > **Elements** > **Mega Menu** and click **New menu**.
2. In **Name**, enter a name for your own use. The help text under the field shows the identifier worked out from
   the name.
3. Under **Where**, choose **The header** to take the place of the theme's own category menu, or **Where I put it**
   to place the menu yourself with a widget.
4. With **The header**, tick the store views in **Store views**. A store view whose header shows another menu says
   *Shows “‹menu›” now. Publishing this menu takes its place here.*
5. Under **Start from**, choose **The catalogue, as the theme shows it**, **A copy of a menu** (then pick the menu
   in **Menu to copy**), or **Nothing**.
6. Click **Create**.
:::

The message *“‹name›” was created as a draft. The storefront is unchanged.* appears. Ask your developer to publish
it when you want it on the storefront.

> [!NOTE]
> A menu started from your catalogue follows the top level of the catalogue, two levels deep, in the catalogue's
> order, and leaves out the categories with nothing to buy. On the storefront it looks like the menu your theme
> shows.

## Get a menu onto the storefront

A draft changes nothing a visitor sees. Publishing is a step your developer takes.

::: steps
1. On the **Menus** tab, read the menu's identifier from its row.
2. Ask your developer to publish that menu, and tell them its name and identifier.
3. Reload the page when they are done. The row reads **Live**.
:::

A menu placed in the header takes the header of every store view it serves. Where that store view's header showed
another menu, the new one takes its place there.

To move a live menu to other store views, ask your developer the same way and name the store views.

## Copy a menu

Copy a menu to try something without touching the live one.

::: steps
1. On the **Menus** tab, in the menu's row, click **More for ‹name›** and choose **Duplicate**.
:::

The copy is named *“‹name› (copy)”*, is a draft, and is in no store view. Copying a live menu copies its live
version: *“‹name›” was copied with its live version. The copy is a draft and is not placed in any store view.*
Copying a menu that was never published says *“‹name›” was copied. The copy is a draft and is not placed in any
store view.* A copy takes the bar and the design of the menu it came from, and neither its campaigns nor its
schedule.

## Rename a menu

::: steps
1. On the **Menus** tab, in the menu's row, click **More for ‹name›** and choose **Rename**.
2. In **Name**, enter the new name.
3. Click **Rename**.
:::

The message *Renamed to “‹name›”. The identifier, ‹identifier›, stays as it is, so nothing that refers to it
breaks.* appears. A widget that prints the menu keeps printing it.

## Delete a menu

::: steps
1. On the **Menus** tab, in the menu's row, click **More for ‹name›** and choose **Delete**.
2. Read what the question says about this menu. A live menu names the store views that go back to the theme's own
   menu; it also says that the menu's versions and its schedule go with it.
3. Click **Delete**, or **Keep it** to leave the menu alone.
:::

The message names the menu and, for a live one, the store views that show the theme's own menu again. Export the
menu first if you may want it back.

## Move a menu to another shop

Export writes a menu with its versions into one file, which you import in the other shop. A link is written as the
URL key of its category or the identifier of its page, so the file fits a staging copy and the live shop alike.

::: steps
1. On the **Menus** tab, in the menu's row, click **More for ‹name›** and choose **Export**.
2. Your browser downloads the file. Its name holds the menu's identifier and your shop's address.
3. To write every menu into one file instead, click **Export all** under **Move a menu between shops** in the side
   column. That file is named after your shop's address rather than after a menu.
:::

One menu ends with *“‹name›” was exported with its versions as ‹file name›.*, and **Export all** with
*‹n› menus were exported with their versions as ‹file name›.*

> [!IMPORTANT]
> Two things do not travel in the file. A live menu's unpublished draft is not exported, so publish the draft first
> if you want it in the file. A banner's picture is named by its place in your media folder: ask your developer to
> copy that picture to the other shop's media folder, or the banner arrives without its picture.

## Bring a menu in from a file

Use this for a file that Export wrote, in this shop or another, and for a menu your developer built for you.

::: steps
1. On the **Menus** tab, click **Import**.
2. Click **Choose a file** and pick the file. **In the file** then lists what it holds: the menu's name and
   identifier, how many **Versions** it has, how many items are **In the bar** and how many have a submenu, and how
   many **Links** were found in this shop.
3. For each link that leads to a category or a CMS page this shop does not have, choose **Leave the link out** or
   **Keep as an address**. The line under each choice says what it does.
4. Click **Import as a draft**.
:::

The message *“‹name›” arrived with ‹n› versions and ‹n› links. It is a draft and is not placed in any store view.*
appears. A file written by **Export all** brings every menu in it at once, and the message names them: *‹menus›
arrived as drafts. They are not placed in any store view.* Ask your developer to publish what you want on the
storefront.

A file that is not a menu export says *This is not a menu export.* and cannot be imported; see *Troubleshooting and
FAQ*.

## Show a menu somewhere other than the header

A menu created as **Where I put it** replaces nothing. You place it yourself with a widget — in the footer, on one
CMS page, wherever a widget can go.

::: admin-path
Content > Elements > Widgets
:::

::: steps
1. Create the menu as in *Create a menu*, with **Where I put it** under **Where**.
2. Ask your developer to publish it.
3. Go to **Content** > **Elements** > **Widgets** and add a widget.
4. Choose **Mega Menu** as the widget's type.
5. In **Menu**, pick your menu.
6. Choose where the widget appears, as you would for any widget, and save.
:::

The widget prints the menu while the menu is live and **Enabled** is **Yes** in that store view. Otherwise it
prints nothing, and the rest of the page is unaffected.

## See the menu as a visitor does

::: steps
1. Open any page of the store view in your browser.
2. Rest the pointer on an item of the bar to open its submenu, or press Enter or Space on the button beside the
   item's link.
3. Press Escape to close it. The focus returns to the button.
4. Make the browser window narrow, below the width at which your theme switches to its phone layout. The menu
   becomes a list in the theme's drawer.
:::

*How it works* describes what a visitor meets on each kind of submenu.

## Choose when submenus load

This is the one setting that changes what a page weighs. Read *How much of the menu a page carries* before you
change it.

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Loading
:::

::: steps
1. Go to **Content** > **Elements** > **Mega Menu** and click the **Settings** tab. (The same page opens from
   **Stores** > **Settings** > **Configuration** > **Hryvinskyi Extensions** > **Mega Menu**.)
2. To set this for one store view only, choose that store view in the **Scope** switcher at the top of the page.
3. Expand **Loading**.
4. Next to **Submenus**, clear **Use system value** (or **Use Website**, in a store view), then select **With the
   page** or **When first needed**.
5. Click **Save Config**.
:::

The message *You saved the configuration.* appears, and the storefront of the store views you saved for follows at
once.

> [!NOTE]
> If the top of the page then says *One or more of the Cache Types are invalidated*, refresh the cache as described
> in *Refresh the cache after a change*.

## Choose when a panel's pictures load

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Loading
:::

::: steps
1. Open the **Settings** tab and expand **Loading**.
2. Next to **Pictures in a Panel**, clear **Use system value**, then select **Load when the panel first opens** or
   **Load with the page**.
3. Click **Save Config**.
:::

**Load when the panel first opens** asks for no picture of a panel until a visitor opens that panel, so pages stay
light. **Load with the page** makes the first opening instant and every page heavier.

## Change how long the pointer must rest before a submenu opens

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Loading
:::

::: steps
1. Open the **Settings** tab and expand **Loading**.
2. In **Hover Opens After**, enter a whole number of milliseconds from 0 to 1000. The wait keeps a pointer on its
   way across the bar from opening anything.
3. Click **Save Config**.
:::

A value outside that range is not saved, and the field says *Enter a whole number of milliseconds from 0 to 1000.*

## Keep the categories you hide from the theme's menu out of the mega menu

A category with **Include in Menu** set to **No** in the catalogue stays out of the mega menu's groups of
categories, just as it stays out of the theme's own menu.

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Categories and Links
:::

::: steps
1. Open the **Settings** tab and expand **Categories and Links**.
2. Next to **Respect “Include in Menu”**, clear **Use system value**, then select **Yes** to keep such categories
   out, or **No** to let the groups show them.
3. Click **Save Config**.
:::

An item of the bar, or a link in a list of links, that leads to such a category is still shown: that item is part
of the menu's content.

## Decide what happens to a link whose category or page is switched off

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Categories and Links
:::

::: steps
1. Open the **Settings** tab and expand **Categories and Links**.
2. Next to **A Link to Something That Is Switched Off**, clear **Use system value**, then select **Leave it out
   until it is back** or **Keep showing it**.
3. Click **Save Config**.
:::

**Leave it out until it is back** means no visitor lands on a "not found" page. The setting covers a category or CMS
page that is disabled, or that is not in the store view. These settings apply to the whole shop.

## Decide what happens to a link to a category with nothing to buy

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Categories and Links
:::

::: steps
1. Open the **Settings** tab and expand **Categories and Links**.
2. Next to **A Link to a Category Without Products**, clear **Use system value**, then select **Leave it out until
   it has products** or **Keep showing it**.
3. Click **Save Config**.
:::

This setting is about an item of the bar, or a link in a list of links, that leads to such a category. A group of
categories has a switch of its own, and a tabbed submenu always leaves such categories out. *Categories with
nothing to buy* explains what "nothing to buy" counts as.

## Switch the mega menu off

Switch it off to put the theme's own menu back without deleting anything.

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > General
:::

::: steps
1. Open the **Settings** tab. To switch it off for one website only, choose that website in the **Scope** switcher
   at the top of the page.
2. Expand **General**.
3. Next to **Enabled**, clear **Use system value** (**Use Default Value**, in a website), then select **No**.
4. Click **Save Config**.
:::

Every store view in that scope shows its theme's own menu with the next page, and a menu placed by a widget prints
nothing. Your menus, their versions and their schedules are kept. While the module is off, the **Settings** tab
reminds you: *Mega Menu is switched off. Every store view shows its theme’s own menu; the menus, their versions and
their schedules are kept.*

To switch it back on, select **Yes**, or select **Use system value**, and click **Save Config**.

## Find out whether the menu is keeping up with the catalogue

The menu follows your catalogue through the platform's scheduled tasks. The **Settings** tab says when they last
ran.

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Versions
:::

::: steps
1. Open the **Settings** tab and expand **Versions**.
2. Read the **Schedule** row. It says how long ago the tasks last ran, for example *Cron ran 24 seconds ago.*, and
   what switches next.
:::

A reading of minutes or hours, or *Cron has not run yet. A campaign takes over when it does.*, means the menus are
not following the catalogue. Send that sentence to your developer and ask them to check the platform's scheduled
tasks.

## Keep more or fewer published versions

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Versions
:::

::: steps
1. Open the **Settings** tab and expand **Versions**.
2. Next to **Keep Published Versions**, clear **Use system value**, then select **The last 10 of each menu**, **The
   last 25 of each menu** or **All**.
3. Click **Save Config**.
:::

A version that is live or scheduled is never removed, whatever you set here.

## Refresh the cache after a change

Magento sometimes asks you to refresh its cache after you save a setting: the top of the page says *One or more of
the Cache Types are invalidated*.

::: admin-path
System > Tools > Cache Management
:::

::: steps
1. Go to **System** > **Tools** > **Cache Management**.
2. Select the row of every cache type whose **Status** reads **INVALIDATED**.
3. In **Actions**, select **Refresh**.
4. Click **Submit**.
:::

Magento confirms how many cache types it refreshed, for example *2 cache type(s) refreshed.*

## Let a colleague work on the menus

::: admin-path
System > Permissions > User Roles
:::

What a colleague may do in the admin depends on the role of their admin account.

::: steps
1. Go to **System** > **Permissions** > **User Roles** and click your colleague's role.
2. Click **Role Resources**. If **Resource Access** reads **All**, the role already has every permission, and you
   are done.
3. Under **Content** > **Elements**, select **See the module** so your colleague can open the page and read the list.
4. Select **Change menus** below it if your colleague should create, copy, rename, delete, export and import menus.
5. Under **Stores** > **Settings** > **Configuration**, select **Change the settings** if your colleague should
   change the settings.
6. Click **Role Info**, and in **Your Password**, enter your admin password.
7. Click **Save Role**.
:::

Every admin account with this role gets the permissions. An account has one role only: moving your colleague to
another role takes away the permissions of their current one.

**Publish and schedule** is a permission the tree also offers. Selecting it changes nothing a person can do in the
admin: publishing a menu is a step your developer takes.

# How it works

## What a menu is made of

A menu is a bar of items. An item is a link, and it can open one of three kinds of submenu:

- a **dropdown**, a plain list of links that can hold lists inside it;
- a **panel**, a wide box of columns, each column holding blocks;
- **tabs**, a panel with one tab for each subcategory, each tab holding its own columns.

A panel's blocks are: a group of categories (with the number of products beside each, if the menu asks for it), a
list of links, filter links such as colours or sizes, a few products with their prices, a banner with a picture, and
a CMS block. A part of a menu can be set to show only to some visitors — a customer group, a stretch of dates,
certain kinds of page — and a visitor it does not apply to never receives it.

Your catalogue decides the names: an item that links to a category shows the category's name unless the menu gives
it a title of its own, so a renamed category arrives in the menu by itself.

## Draft and live

Each menu has a draft and, once it has been published, a live version.

- The **draft** is the working copy. Nothing a visitor sees depends on it. Its row says `N changes not published`
  while it differs from what is live.
- A **published version** is numbered and never changes afterwards. Publishing makes the draft live as the next
  version.
- A **campaign** is a named set of changes laid over the live menu between a start and an end. Campaigns arrive with
  an imported file.

A store view's header shows one menu. Publishing a second menu for the same header takes the first one's place
there.

## The schedule

A campaign starts and ends by the clock, within one run of the platform's scheduled tasks. The **Coming up** panel
on the **Menus** tab lists what is scheduled, and the **Schedule** row on the **Settings** tab says what switches
next. Neither needs you to do anything at the time.

## What the menu follows by itself

Once a menu is live, these reach the storefront without a publish, within two runs of the platform's scheduled
tasks:

- a renamed category, a category moved, added or removed;
- a category that ran out of stock, or that has something to buy again;
- a CMS page or a CMS block that changed.

The numbers beside categories, the products of a products block and the values of filter links are worked out again
every night, at each publish, and whenever a category, a CMS page or a CMS block is saved. A price change or a
stock change that leaves every category as it was changes nothing in the menu.

Anything else — the items of the bar, the columns of a panel, a banner, the menu's design — comes from the menu's
published version and changes only when a new version is published.

## Categories with nothing to buy

A category counts as having nothing to buy when neither it nor anything below it lists a product a visitor can
order: a product that is enabled, that belongs to the store view's website, that is visible in the catalogue, and
that your stock calls available. A landing category that lists no products of its own stays in the menu while one of
its subcategories has something to buy.

Which part of the menu leaves such a category out:

| Part of the menu | What happens |
|---|---|
| A group of categories | Leaves them out when that group was built to leave them out |
| A tabbed submenu | Always leaves them out |
| An item of the bar, or a link in a list of links, that leads to one | Follows **A Link to a Category Without Products** |

Table: Categories with nothing to buy

The figures behind this are counted for each store view by the platform's scheduled tasks, and follow a change
within two runs.

## Where a setting applies

Under each setting's label the admin shows where it can be set: *[global]* means one value for the whole shop,
*[website]* means it can differ for each website, and *[store view]* means it can differ for each store view. To set
a value for one store view or one website, choose it in the **Scope** switcher at the top of the page, clear **Use
Website** or **Use Default Value** beside the setting, change it, and click **Save Config**. At **Default Config**
the checkbox reads **Use system value**.

*Screens and settings* says where each setting of Mega Menu can be set.

## How much of the menu a page carries

**Submenus** decides how much of the menu is in the page a visitor downloads.

**With the page.** Every link of every submenu is in the page. The first opening is instant, and every page is
heavier.

**When first needed.** The page carries the bar. The submenus arrive together, in one request, as soon as a visitor
heads for the menu — the pointer enters the bar, the focus enters it, the menu button is pressed, or the page has
been idle for a moment after loading.

What the choice costs and gives, measured on a sample shop with a small menu and the built-in page cache. Your own
menu, with more items and more blocks, weighs more in both ways; the shape of the difference is what matters here:

| | With the page | When first needed |
|---|---|---|
| Extra weight of a page | about 18.5 KB | about 0.9 KB |
| Links in the page | the whole menu | the bar's links only |
| A page served from the cache | the same in both | the same in both |
| The menu's own script and styles | about 10 KB | about 10 KB |

Table: What each way of loading submenus costs

Two things follow from **When first needed**, and they are the price of the lighter page:

- **The submenus' links are not in the page.** A visitor whose browser runs no script, and a search engine that runs
  none, get the links of the bar only. **With the page** keeps every link in the page.
- **A browser keeps the submenus it was answered with for five minutes.** A change inside a submenu can take that
  long to reach a visitor who already opened the menu.

Where no script opens the menu, the submenus always come with the page, whatever this setting says.

## A menu with products, and the built-in page cache

A products block prints prices, so the menu is kept for each customer group and each currency, and every page that
prints the block is tied to the products shown: a change to one of those products makes those pages be built again,
and a change that may touch every product makes every page of the store view be built again.

**If your menu holds a products block and your shop uses the built-in page cache, set Submenus to When first
needed.** Then only the submenus' own request is tied to those products, and a product change costs no page. The
**Page Cache** row on the **Settings** tab says which page cache your shop uses.

## What a visitor meets

- **On a wide screen** the menu is a bar. A submenu opens when the pointer rests on its item for the wait set in
  **Hover Opens After**, and closes shortly after the pointer leaves the menu.
- **From the keyboard**, each item that has a submenu carries a button named **Show ‹title› submenu** (**Hide
  ‹title› submenu** while the submenu is open). Enter or Space on it opens the submenu, and Escape closes it and
  returns the focus to the button. A click outside the menu closes it too.
- **On a narrow screen** the menu is a list in a drawer. A submenu either slides to a screen of its own, with
  **Back** and a first link **All ‹title›**, or unfolds in place. A tabbed submenu becomes a plain list of links to
  the subcategories, each with its number of products.
- **A visitor who asks their device for less motion** gets no animation.
- **On a product page**, on a Luma-based theme, the breadcrumbs show Home, the categories of the menu that lead to
  that product's category, and the product. Where the menu does not link to that category they show Home and the
  product.

# Screens and settings

## The Menus page

::: admin-path
Content > Elements > Mega Menu
:::

The page is called **Menus** and has two tabs: **Menus**, the list of menus, and **Settings**, which opens the
settings described below.

The list is headed **Menus**, with a line counting them: *‹n› menus. ‹n› live.*, or *The storefront shows the
theme’s own menu.* where no menu is live.

**A menu's row**

| Part of the row | What it shows |
|---|---|
| Name and identifier | The name you gave the menu, and the identifier worked out from it. |
| **Live** or **Draft** | Whether a version of this menu is on the storefront. |
| `N changes not published` | How far the draft is ahead of what is live. |
| Where it is placed | **Header** or **Placed by a widget**, then the store views it serves and their theme, or **no store view yet** where it serves none. |
| The bar | The titles of the bar, joined by " · ", or **Empty**. |
| The line of facts | What is live: **Never published**, **Live since ‹date›** or **Live: ‹campaign›, since ‹date›**. |
| | What comes next: **Next: …**, **Nothing scheduled**, **Will take over the header in ‹store views› when published**, **Not placed yet** or **Not placed in any store view**. |
| | Who changed the menu last, and when: *changed ‹date› by ‹person›*. |
| **More for ‹name›** | The row's own actions: **Duplicate**, **Rename**, **Export** and **Delete**. |

Table: A row of the Menus list

The bar a row shows is read from the live menu of the first store view the menu serves, and from the draft when
there is no live one. A shop with no menu shows **No menu yet**, with **Start from the catalogue** and **Other ways
to start**. A list that could not be loaded says **The menus could not be loaded**.

**The header of the page** holds **New menu** and **Import**.

**The side column**

| Panel | What it holds |
|---|---|
| **In the header of each store view** | Each store view and the menu its header shows, or **The theme’s own menu**. Its note: *One menu per place in a store view. Publishing a second one for the same header takes the first one's place there.* |
| **Coming up** | What is scheduled, or **Nothing is scheduled.** |
| **Move a menu between shops** | What Export writes, and the button **Export all**. |

Table: The side column of the Menus tab

**The New menu drawer**

| Field | What it is |
|---|---|
| **Name** | For your own use; it is not printed on the storefront. The help text shows the identifier worked out from the name. |
| **Where** | **The header** — in place of the theme's own category menu, on wide screens and in the phone drawer. **Where I put it** — nothing is replaced; a widget places the menu. |
| **Store views** | Which store views' headers this menu serves. Each one says which menu its header shows. |
| **Start from** | **The catalogue, as the theme shows it** (marked **Recommended**), **A copy of a menu** (with **Menu to copy**), or **Nothing**. |
| **Create**, **Cancel** | Create the menu as a draft, or leave the drawer. |

Table: The New menu drawer

**The Import drawer**

| Part | What it is |
|---|---|
| **Choose a file**, **Another file** | Pick the file Export wrote. Once it is read, the drawer shows its size and, where the file says so, when it was exported and from which shop. |
| **In the file** | **Menu** (its name and identifier), **Versions**, **In the bar** (how many items, how many with a submenu) and **Links** (how many were found in this shop). |
| Each missing link | The category or CMS page this shop does not have, where it is linked from, and the choice **Leave the link out** or **Keep as an address**. |
| **Import as a draft**, **Cancel** | Run the import, or leave the drawer. |

Table: The Import drawer

The drawer refuses a file it cannot use and says why: **This is not a menu export.**, **This export cannot be
imported.** or **This file is too large.** Nothing is changed in any of those cases.

## The Settings tab

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu
:::

Five groups: **General**, **Categories and Links**, **Loading**, **Versions** and **Developer**.

**General**

The group's own line reads *Menus are built in Content › Elements › Mega Menu. This page holds what applies to all
of them.*

| Setting | What it does | Options | After installation | Where it applies |
|---|---|---|---|---|
| **Enabled** | **No** puts the theme’s own menu back in this scope with the next page. Menus, versions and schedules are kept as they are. | **Yes**, **No** | **Yes** | Whole shop, or one website |
| **Theme** | Read-only. For each group of store views, which kind of theme the module sees there and which small script opens the menu. | — | — | Shown in every scope |
| **Breakpoints** | Read-only. The screen widths the theme uses, each with its name, and the name of the one from which the menu is a bar. | — | — | Shown in every scope |
| **Open and Close With** | Which small script opens and closes the menu. Change it only for a theme the module does not recognise. With **None** the menu still opens on hover and on focus, without any script. | **What the theme uses (detected)**, **RequireJS (Luma)**, **None**, and one entry for each other theme kind installed | **What the theme uses (detected)** | Whole shop, one website, or one store view |

Table: General

> [!CAUTION]
> **None** starts no script at all. On a Luma-based theme nothing then opens the theme's phone drawer, because the
> script that opened it belonged to the theme's own menu. Choose **None** only when your developer starts the menu's
> script another way.

**Categories and Links**

Every setting in this group applies to the whole shop.

| Setting | What it does | Options | After installation |
|---|---|---|---|
| **Respect “Include in Menu”** | A category with **Include in Menu** set to **No** is left out of every group of categories, as it is left out of the theme's own menu. An item that links to it directly is still shown. | **Yes**, **No** | **Yes** |
| **A Link to Something That Is Switched Off** | A category or CMS page that is disabled, or not in the store view. Leaving the link out means no visitor lands on "not found". | **Leave it out until it is back**, **Keep showing it** | **Leave it out until it is back** |
| **A Link to a Category Without Products** | An item or a link that leads straight to a category in which, and below which, nothing can be bought. A group of categories has its own switch, and tabs always leave such categories out. | **Leave it out until it has products**, **Keep showing it** | **Leave it out until it has products** |

Table: Categories and Links

**Loading**

The group's own line reads *How much of a menu a page carries, and when the rest arrives.*

| Setting | What it does | Options | After installation | Where it applies |
|---|---|---|---|---|
| **Pictures in a Panel** | When a panel's pictures are asked for. Loading with the page makes the first opening instant and every page heavier. | **Load when the panel first opens**, **Load with the page** | **Load when the panel first opens** | Whole shop, one website, or one store view |
| **Submenus** | How much of the menu a page carries. See *How much of the menu a page carries*. | **With the page**, **When first needed** | **With the page** | Whole shop, one website, or one store view |
| **Hover Opens After** | Milliseconds, from 0 to 1000. The wait keeps a pointer on its way across the bar from opening anything. | A whole number | 150 | Whole shop, one website, or one store view |
| **Page Cache** | Read-only. Which page cache your shop uses, and what a publish has to build again. | — | — | Whole shop |

Table: Loading

A menu can carry its own choice for **Pictures in a Panel** and **Submenus**, set when the menu was built; that
choice wins over the setting for that menu.

**Versions**

Both apply to the whole shop.

| Setting | What it does | Options | After installation |
|---|---|---|---|
| **Keep Published Versions** | How many published versions of each menu are kept. A version that is live or scheduled is never removed, whatever is set here. | **The last 10 of each menu**, **The last 25 of each menu**, **All** | **The last 25 of each menu** |
| **Schedule** | Read-only. How long ago the platform's scheduled tasks ran, and what switches next. | — | — |

Table: Versions

**Developer**

| Setting | What it does | Options | After installation |
|---|---|---|---|
| **Log Publishing and Switching** | **Yes** keeps a record of each publish and each scheduled switch for your developer. | **Yes**, **No** | **No** |

Table: Developer

Applies to the whole shop.

## Permissions

The module adds these entries to the **Role Resources** tree of user roles.

| Entry | Lets a colleague |
|---|---|
| **Content** > **Elements** > **See the module** | Open the **Mega Menu** entry and read the list of menus. |
| **Change menus** (below **See the module**) | Create, copy, rename and delete a menu, and export and import. Without it, the list opens with none of those buttons. |
| **Publish and schedule** (below **See the module**) | Nothing in the admin: publishing a menu is a step your developer takes. |
| **Stores** > **Settings** > **Configuration** > **Change the settings** | Open the section **Mega Menu** of the configuration, and the **Settings** tab of the page. |

Table: Permissions of Mega Menu

# Troubleshooting and FAQ

## The storefront still shows the theme's own menu

Check, in this order:

1. The menu's row on the **Menus** tab reads **Live**. A **Draft** changes nothing a visitor sees: ask your
   developer to publish it (*Get a menu onto the storefront*).
2. The side column, under **In the header of each store view**, names your menu beside that store view. If it says
   **The theme’s own menu**, the menu is not placed there: ask your developer to place it in that store view.
3. On the **Settings** tab, with that store view's website chosen in the **Scope** switcher, **Enabled** is
   **Yes**. (**Enabled** is set for the whole shop or for one website, so it is not shown at a store view.)
4. If you had that page open before the publish, reload it.

## Mega Menu is switched off

The **Settings** tab says *Mega Menu is switched off. Every store view shows its theme’s own menu; the menus,
their versions and their schedules are kept.* (or "of this website", at a website). Set **Enabled** to **Yes** as in
*Switch the mega menu off*.

## A category that has nothing to buy is still in the menu

The menu follows the catalogue through the platform's scheduled tasks, within two runs. Read the **Schedule** row on
the **Settings** tab: if the tasks have not run for a long time, send that sentence to your developer. If they are
running, check that **A Link to a Category Without Products** is **Leave it out until it has products**, and that
the group of categories holding it is set to leave such categories out.

## A category is in the menu but should not be there at all

A category with **Include in Menu** set to **No** is left out of every group of categories while **Respect
“Include in Menu”** is **Yes**. An item that links to that category directly is still shown: that item is part of
the menu's content, which your developer changes.

## A change inside a submenu does not show

With **Submenus** set to **When first needed**, a visitor's browser keeps the submenus it was answered with for five
minutes. Wait five minutes and open the page again.

## The menus could not be loaded

The page says **The menus could not be loaded**, with *The storefront is not affected: it keeps showing each menu as
it was last published.* Reload the page. If it keeps happening, ask your developer.

## An action did not go through

The page says *The change could not be completed. Reload the page to see where the menus stand, then try again.*
Reload the page, check whether the change is there, and try again.

## A new menu is refused

| Message | What to do |
|---|---|
| *A menu needs a name.* | Enter a name. |
| *The name is too long. Make it shorter.* | Shorten the name. |
| *There is a menu with the identifier ‹identifier› already. Pick another name.* | Pick another name. The identifier comes from the name. |
| *Pick at least one store view, or choose “Where I put it”.* | Tick a store view under **Store views**, or choose **Where I put it** under **Where**. |

Table: Messages of the New menu drawer

## A file cannot be imported

| Message | What to do |
|---|---|
| **This is not a menu export.** | The file is not one Export wrote. A menu from another module or another shop system has to be built here: starting from the catalogue gets most of the way, and your developer can build the rest. |
| **This export cannot be imported.** | The file has a fault, and the message names where. Export it again from the other shop, or send the file and the message to your developer. |
| **This file is too large.** | The message says the largest size a menu export may have. Ask the other shop to export one menu at a time instead of all of them. |

Table: Messages of the Import drawer

Nothing is changed in any of these cases.

## An imported banner has no picture

A banner's picture is named by its place in the media folder and does not travel in the export file. Ask your
developer to copy that picture from the other shop's media folder.

## A menu I exported is missing my latest changes

A live menu's unpublished draft is not exported. Ask your developer to publish the draft, then export the menu
again.

## Hover Opens After is not saved

The field says *Enter a whole number of milliseconds from 0 to 1000.* Enter a whole number in that range.

## The theme's phone drawer does not open

On a Luma-based theme this happens when **Open and Close With** is **None**: no script runs, and the script that
opened the theme's drawer belonged to the theme's own menu. Set **Open and Close With** to **What the theme uses
(detected)**. If your shop needs **None**, ask your developer how the menu's script is started instead.

## The menu does not open on a Hyvä theme

The menu needs the Hyvä part of the module installed. Without it the module treats the store view as any other
theme and its script never starts. Ask your developer to install that part and to try the menu on a copy of the shop
first.

## The menu is a list, not a bar, between two widths

On a Luma-based theme the bar starts at 768 pixels, where the theme's own header switches between its drawer and a
bar. A menu whose own design asks for a wider start is shown as a list in the header's strip in between. Ask your
developer if you want the bar to start elsewhere.

## The Mega Menu entry or a button is missing

Each part of the page needs a permission in the role of your admin account.

| Missing | Permission the role needs |
|---|---|
| **Mega Menu** in **Content** > **Elements** | **Content** > **Elements** > **See the module** |
| **New menu**, **Import**, **Export all**, and the actions of **More for ‹name›** | **Change menus** |
| The **Settings** tab, and **Mega Menu** in the configuration | **Stores** > **Settings** > **Configuration** > **Change the settings** |

Table: Permissions behind the page

Ask an administrator to add the permission to your role, as in *Let a colleague work on the menus*.

## Questions

**Can I change what is inside a menu?**
Not in the admin. You start a menu from your catalogue, copy a menu, or import a file; a menu richer than your
catalogue is built by your developer and arrives as a file you import.

**Who publishes a menu?**
Your developer. Give them the menu's name and the identifier its row shows.

**Does creating or importing a menu change the storefront?**
No. Both arrive as a draft, in no store view until a developer places and publishes them.

**Can two menus share one store view's header?**
No. One menu per header: publishing a second one takes the first one's place there.

**Does deleting a menu take the theme's menu away as well?**
No. The store views that showed the deleted menu show the theme's own menu again with the next page.

**Will my visitors see prices in the menu?**
Only if the menu holds a products block. Then read *A menu with products, and the built-in page cache*.

**Does the menu work for a visitor whose browser runs no script?**
Yes. The menu opens on hover and on focus without any script. With **Submenus** set to **When first needed**, such a
visitor gets the links of the bar only.

**Where do I get more help?**
Ask your developer, or open an issue at <https://github.com/hryvinskyi/magento2-mega-menu/issues>.

# Glossary

| Term | Meaning |
|---|---|
| Bar | The row of items the menu shows across the header. |
| Item | One entry of the bar: a link that can open a submenu. |
| Dropdown | A submenu that is a plain list of links. |
| Panel | A wide submenu of columns, each column holding blocks. |
| Tabs | A panel with one tab for each subcategory. |
| Block | One thing inside a column: a group of categories, a list of links, filter links, products, a banner or a CMS block. |
| Banner | A block with a picture, a heading and a link. |
| Identifier | The short name the module works out from a menu's name, such as `main-menu`. A widget and your developer refer to a menu by it. |
| Draft | A menu's working copy. Nothing a visitor sees depends on it. |
| Live | On the storefront. |
| Published version | A numbered copy of a menu that was made live. It never changes afterwards. |
| Campaign | A named set of changes laid over a live menu between a start and an end. |
| Store view | One shop front in Magento, with its own language and theme. |
| Scope | Where a setting applies: the whole shop, one website or one store view. |
| Breakpoint | A screen width at which the layout changes, such as the width from which the menu is a bar. |
| Luma-based | Magento's name for a theme built on the platform's own front-end library. |
| Hyvä | Another family of Magento themes, which needs its own part of this module. |
| Widget | A piece of content you place yourself on pages of the storefront. |
| Cache | Stored copies Magento keeps to be fast. After some changes, Magento asks you to refresh them. |
| CMS block | A piece of content edited in **Content** > **Elements** > **Blocks**. |

Table: Glossary

# Appendix A — Document history {.unnumbered}

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-12-05 | First version, for Mega Menu 1.0.0. |

Table: Document history

# Open questions {.unnumbered}

Not yet checked against a running admin. Remove each item once it is checked.

- No screenshots. Every screen in this guide is described from the module's own texts; the pictures have to be taken
  in an admin with a published menu, signed in as a store admin whose role holds the Mega Menu permissions.
- *Show a menu somewhere other than the header*, steps 3 and 6: the wording of Magento's own widget form, which this
  guide leaves to the reader's usual way of adding a widget.
- *Let a colleague work on the menus*: the exact place of **See the module** in the **Role Resources** tree as the admin
  draws it.
- *How much of the menu a page carries*: the figures come from one measurement on a sample shop with a small menu
  and were not measured again for this guide. Replace them with figures from a shop like the reader's, or drop the
  numbers and keep the rows that compare the two ways.
- The menu on a Hyvä theme has not been seen in a browser.
