---
title: Mega Menu
module: Hryvinskyi_MegaMenu
doc-type: User Guide
version: 1.0.0
lede: Replace your theme's top menu with a wide menu that you build and edit in the admin and that follows your catalogue.
magento: 2.4.6 - 2.4.9
php: 8.1 - 8.5
published: 2026-12-08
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
Installing the module and publishing a menu are developers' tasks, described in the Developer Guide that comes with
the module.

**You build a menu in the editor.** You start a menu from your catalogue — the top level, two levels deep, without the
categories that have nothing to buy — or you bring a finished menu in from a file that Export wrote in another shop.
You then open it in the editor: add categories, pages and links of your own to the bar, choose what opens under each
item, fill a panel with columns and blocks, and watch the result in a preview of your storefront. The editor saves
your work by itself, and a saved draft changes nothing a visitor sees until your developer publishes the menu.

Beside the editor, the admin lets you copy, rename and delete menus, move them between shops, choose how the menu
loads and behaves, and decide which colleagues may do all of this. Publishing a menu is the one step that belongs to
your developer. *What the editor does not do* lists what you cannot do on the editor's screen.

Before you start, you need:

- **The module, installed.** If **Content** > **Elements** has no **Mega Menu** entry, ask your administrator for
  access to it, or your developer to install the module. *Let a colleague work on the menus* lists the permissions
  one by one.
- **An admin account whose role holds the Mega Menu permissions.** The Administrators role has all of them. With **See
  the module** alone you can open a menu in the editor and read it, but you can change nothing in it. **Change menus**
  lets you change it.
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
| Change what is inside a menu | *How-to guides*, from *Open a menu in the editor* |
| Do one particular thing, such as moving a menu to another shop | *How-to guides* |
| Understand why the menu shows what it shows | *How it works* |
| Look up a screen or a setting | *Screens and settings* |
| Fix something that does not work | *Troubleshooting and FAQ* |
| Look a word up | *Glossary* |

Table: Where to go

# Getting started

In this chapter you create a menu from your catalogue, look at it in the editor and get it onto the storefront of one
store view. It takes about ten minutes of your time, plus one short request to your developer.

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
5. Click **Create and open**.
:::

The editor of the new menu opens. The menu is a draft, so the storefront is unchanged.

## Look at the menu in the editor

The editor has three parts: **The menu** lists what the menu holds, **The selected part** is where you change what you
chose, and **Preview** is your storefront drawing the menu. On a wide window they stand side by side, on a narrow one
under each other.

::: steps
1. In **The menu**, click the one row it holds. It reads **Subcategories of a category**: the group of the
   catalogue's top-level categories that the catalogue seed made.
2. Read **The selected part**. It names the kind of part and shows its fields, and under them **The subcategories of
   this group**: the categories the group shows, and any it leaves out.
3. In **Preview**, rest the pointer on an item that has a submenu.
:::

The submenu opens in the preview, and a small eye appears beside the row in **The menu**. The preview shows the draft
as it is saved, so nothing there is on your storefront yet. *How-to guides*, from *Open a menu in the editor*, shows what
you can do next.

## Ask your developer to publish it

::: steps
1. Send your developer the menu's name and the identifier you wrote down, and ask them to publish the menu.
2. When they tell you it is done, go to **Content** > **Elements** > **Mega Menu**.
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

*Screens and settings* explains every part of a row. *Open a menu in the editor* says how to open a menu from its row.

## Create a menu

::: admin-path
Content > Elements > Mega Menu
:::

You need **Change menus**.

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
6. Click **Create and open**.
:::

The editor of the new menu opens. A new menu is a draft, and the storefront is unchanged. Ask your developer to
publish it when you want it on the storefront.

> [!NOTE]
> A menu started from your catalogue follows the top level of the catalogue, two levels deep, in the catalogue's
> order, and leaves out the categories with nothing to buy. On the storefront it looks like the menu your theme
> shows.

## Open a menu in the editor

::: admin-path
Content > Elements > Mega Menu
:::

You need **See the module** to open a menu and read it, and **Change menus** to change it.

::: steps
1. Go to **Content** > **Elements** > **Mega Menu**.
2. Click the menu's name, or any empty place in its row. A button in the row does its own job instead.
:::

The editor of that menu opens. The title of your browser tab names the menu. With **See the module** alone, the
editor says *You may see this menu but not change it. Nothing on this screen is saved.* and offers nothing to change.
To go back to the list, go to **Content** > **Elements** > **Mega Menu** again.

*Screens and settings* describes each part of the editor, and *The editor and the draft* explains how it saves.

## Add a category or a page to the menu

You need **Change menus**.

::: steps
1. Open the menu in the editor.
2. To add inside a part, click that part in **The menu**. A part takes the new part inside it when it can hold one
   of that kind. Otherwise the new part goes to the end of the bar: to send it there, click an item that opens
   nothing first.
3. Click **Add to the menu**.
4. In **Search**, type part of the name of a category or of the title of a page of your shop. The drawer searches in
   the store view chosen above the preview.
5. Beside the result, click the button for the way you want it added, for example **Add as Item**. A way that
   cannot stand where the part would land is not offered.
6. To add more, search again. To finish, click **Close**.
:::

The line above the search box says where the new part will land: *It is added inside ‹kind›, or at the end of the bar
when nothing of its kind stands there.* or *It is added at the end of the bar.* The message *‹name› was added to the
menu.* appears in the drawer, and the new part stands in **The menu**. A result that the menu leads to already says
**Already in this menu**; you can still add it again. **Show more** brings the next results. *Nothing of this shop is
named like that.* means no category or page matches.

**Add as Item** puts an item that links to the category or page. **Add as Subcategories of a category** puts a group
that shows the subcategories of that category. **Add as Link** is offered when you chose a list of links first: it adds
a link to that list. When you chose a column, a category can also be added as **Filter links** or as **Products**. Those
blocks, like every new block but a list of links, need fields filled in before the menu can be saved: see *Not saved:
the menu is not complete* in *Troubleshooting and FAQ*.

## Add a link of your own, or a title that only opens a submenu

You need **Change menus**. Use this for an address that is not a category or a page of your shop, or for a title that
leads nowhere and only opens what is under it.

::: steps
1. To add to the bar, click an item that opens nothing, or choose no part. Then click **Add to the menu**.
2. Under **Anything else**, in **Title**, type the title. **All store views** is the title that every store view
   without a title of its own shows.
3. Under **Leads to**, choose **An address** and enter it in **The address**, or choose **Nothing: a title that leads
   nowhere**.
4. Click **Add**.
:::

The part stands in **The menu**, where the line above the search box said it would. **Add** stays dimmed until the
title is filled in and **Leads to** is whole. What the form adds depends on the part you chose. With a column chosen it
adds a group of subcategories, and the form asks for a **Heading** and a **Category** instead. With a list of links
chosen it adds a link to that list, and **Nothing: a title that leads nowhere** is not offered. An address starts with `http://` or `https://` and a host, with `/`,
with `#`, with `mailto:` or with `tel:`.

## Change the title, the badge or where a part leads

You need **Change menus**.

::: steps
1. In **The menu**, click the part.
2. In **The selected part**, find the field. Each field is listed in *Screens and settings*, for each kind of part.
3. For a title, choose the store view in **Store view** (**All store views** is the title every other store view
   shows), then type the title.
4. For **Leads to**, choose what it leads to, then fill in what that needs: for **A category**, **The category** is
   the category's ID, the number the admin gives it; for **A page of the shop**, **Identifier of the page**.
5. Stop typing.
:::

About a second later the line above the editor reads *Saved at ‹time›.* A title left empty shows the name of the
category or page the part leads to. A value that cannot be written, such as a text that is too long or a number
outside its range, stays in the field with its reason beside it, and the part keeps the value it had.

To link to a category without typing its ID, add the category with **Add to the menu** instead.

## Choose what opens under an item

You need **Change menus**.

::: steps
1. In **The menu**, click the item.
2. In **The selected part**, next to **Opens**, choose **Nothing**, **A dropdown**, **A panel of columns** or **A tab
   per subcategory**.
3. For **A tab per subcategory**, the screen first asks for **Categories the tabs come from**: choose **A category**
   and enter its ID, or choose **The top of the catalogue**. Until then it says *To open A tab per subcategory, fill in
   what it needs first. Nothing changes until then.*
:::

The list offers only the shapes that can open where the item stands: an item in the bar can open any of the four, an
item inside a dropdown only **Nothing** or a further **A dropdown**, down to three levels of dropdowns. A panel and tabs start with one empty column.

## Fill a panel with columns and blocks

You need **Change menus**. An item that opens **A panel of columns** or **A tab per subcategory** holds columns, and a
column holds blocks.

::: steps
1. In **The menu**, click the item that opens the panel.
2. In **The selected part**, under **Columns**, next to **Add a column**, choose **Column**.
3. Click the new column's name in the list.
4. In **Width in twelfths**, enter a number from 1 to 12. A new column is 12, the whole panel.
5. Under **Blocks**, next to **Add a block**, choose the kind of block: **Subcategories of a category**, **Links**,
   **A banner**, **A CMS block**, **Filter links** or **Products**.
6. Click the new block's name and fill in its fields. Each field marked **Required** must be filled in before the menu
   can be saved.
:::

The new column and block stand in **The menu** and in the panel's list. Under tabs, every tab shows the same columns,
repeated for each subcategory the tabs come from.

Where the panel has more than one column, **Move to the end of**, on a block, moves the block into another column.

## Choose which subcategories a group shows

You need **Change menus**. This is about a part of the kind **Subcategories of a category**, which follows the
catalogue by itself.

::: steps
1. In **The menu**, click the group.
2. In **The selected part**, find **The subcategories of this group**. The line under it names the store view the list
   is read for, *As ‹store view› shows them. A group follows the catalogue by itself.*
3. To leave a subcategory out, click **Leave out** beside it. To bring it back, click **Put back**.
4. To give a subcategory a title of its own, in **Categories given a title of their own**, under **Add an entry**,
   choose **A category** and enter its ID. The entry joins the list; type its **Title** there.
:::

A subcategory the group leaves out says why: *Left out: the catalogue keeps it out of menus.*, *Left out: nothing can
be bought in it.*, *Left out: you left it out of this group.*, *Left out: it has an item of its own in the bar.* or
*Left out: the group shows fewer subcategories than this.* The line *The menu leaves ‹n› of them out.* counts them.
**Put back** is offered only for a subcategory you left out yourself. A category added to the catalogue later still
appears in the group by itself.

The list is read from the saved draft, so a change shows in it once it has saved itself.

## Turn a group of categories into links of your own

You need **Change menus**. Do this when the group should stop following the catalogue and hold links that you manage.
The group must stand in a column.

::: steps
1. In **The menu**, click the group.
2. In the store view picker above the preview, choose the store view whose subcategories you want as links, if the
   menu serves more than one.
3. Click **Turn into links of my own**.
4. Read the question: *The subcategories this group shows in ‹store view› — ‹n› of them — become links of their own,
   with the titles and badges typed here. The group then stops following the catalogue: a category added to it later
   will not appear by itself. Nothing is lost until the menu is saved.*
5. Click **Turn into links**, or **Keep the group** to leave it alone.
:::

The group becomes a **Links** block with one link for each subcategory the group showed. Each link leads to its
category and shows the name that each store view gives it. The editor saves the change by itself within a moment, so
treat the answer as final. A group that stands in the bar or in a dropdown says *A group becomes links of its own only
inside a column, because a link stands in a block.* and has no such button.

## Move a part

You need **Change menus**.

::: steps
1. In **The menu**, drag the part by its grip. While you drag, the places between the rows show where the part could
   land.
2. Drop it in the place you want.
:::

The part keeps everything it holds. To move a block or a column with the keyboard instead, press Tab until the tree
has the focus, move between parts with the arrow keys and press Space to pick one up. The arrow keys then choose a
place, Space puts the part down and Escape puts it back. To move a block to another column in one step, choose the
block and use **Move to the end of** under its fields.

A place that does not take the part is marked, and dropping there leaves the part where it was. The screen says why
in a line above the editor, for example *A banner does not stand in the bar.*

## Take a column or a block out

You need **Change menus**.

::: steps
1. In **The menu**, click the column or the block.
2. In **The selected part**, click **Remove ‹kind›**, for example **Remove Column**.
:::

The part leaves the menu. A column that still holds blocks shows *Take out what it holds first, then it can be taken
out.* instead of the button: take its blocks out first. Only columns and blocks can be taken out. *What the editor
does not do* says what that leaves.

## Check your changes in the preview

::: steps
1. Make a change and stop. The preview says *The preview is a moment behind your changes.*
2. Wait. The editor saves the draft, and the preview draws it again.
3. If the menu serves more than one store view, choose the one to look at in **Store view**, above the preview.
4. Rest the pointer on an item to open its submenu, as a visitor would.
5. Click a part of the menu in the preview.
:::

The preview shows the draft as it was last saved, drawn by your storefront, for the store view you chose. It has no
button to redraw: it redraws by itself a moment after each save. When a submenu is open in the preview, a small eye
appears beside the part that owns it in **The menu**. Clicking a part in the preview chooses that part in **The menu**
and never follows a link.

The store view you choose above the preview is also the one whose categories and pages **Add to the menu** searches,
and whose subcategories **The subcategories of this group** lists. A menu that serves one store view has no picker and
uses that one. A menu that serves none uses the shop's default store view.

The preview shows the menu to a visitor of the store view's default customer group, on no page in particular. A part
that is shown only to another customer group is therefore missing from it, and a part that is shown only on certain
pages is shown in it whichever page it is meant for.

## Get a menu onto the storefront

A draft changes nothing a visitor sees, and nothing you do in the editor changes more than the draft. Publishing is a
step your developer takes.

::: steps
1. On the **Menus** tab, read the menu's identifier from its row.
2. Ask your developer to publish that menu, and tell them its name and identifier.
3. Reload the page when they are done. The row reads **Live**.
:::

When you change a live menu, its row says `N changes not published` until your developer publishes it again. Ask in
the same way.

A menu placed in the header takes the header of every store view it serves. Where that store view's header showed
another menu, the new one takes its place there.

To move a live menu to other store views, ask your developer the same way and name the store views.

## Copy a menu

You need **Change menus**.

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

You need **Change menus**.

::: steps
1. On the **Menus** tab, in the menu's row, click **More for ‹name›** and choose **Rename**.
2. In **Name**, enter the new name.
3. Click **Rename**.
:::

The message *Renamed to “‹name›”. The identifier, ‹identifier›, stays as it is, so nothing that refers to it
breaks.* appears. A widget that prints the menu keeps printing it.

## Delete a menu

You need **Change menus**.

::: steps
1. On the **Menus** tab, in the menu's row, click **More for ‹name›** and choose **Delete**.
2. Read what the question says about this menu. A live menu names the store views that go back to the theme's own
   menu; it also says that the menu's versions and its schedule go with it.
3. Click **Delete**, or **Keep it** to leave the menu alone.
:::

The message names the menu and, for a live one, the store views that show the theme's own menu again. Export the
menu first if you may want it back.

## Move a menu to another shop

You need **Change menus**.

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

You need **Change menus**.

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

You need **Change the settings**.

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

You need **Change the settings**.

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

You need **Change the settings**.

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

You need **Change the settings**.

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

You need **Change the settings**.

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

You need **Change the settings**.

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

You need **Change the settings**.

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

You need **Change the settings**.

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
3. Under **Content** > **Elements**, select **See the module** so your colleague can open the page, read the list and
   read a menu in the editor.
4. Select **Change menus** below it if your colleague should create, copy, rename, delete, export and import menus
   and change what is inside a menu in the editor.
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

- The **draft** is the working copy, the one you change in the editor. Nothing a visitor sees depends on it. Its row
  says `N changes not published` while it differs from what is live.
- A **published version** is numbered and never changes afterwards. Publishing makes the draft live as the next
  version.
- A **campaign** is a named set of changes laid over the live menu between a start and an end. Campaigns arrive with
  an imported file.

A store view's header shows one menu. Publishing a second menu for the same header takes the first one's place
there.

## The editor and the draft

The editor changes the draft of one menu, and nothing else. A visitor never sees the draft: it reaches the storefront
only when your developer publishes the menu.

**The editor has no Save button.** It saves the draft by itself, about a second after you stop making changes, and
one burst of changes is one save. The line above the editor says where the saving stands: *Saving…*, then *Saved at
‹time›.* A change you make in the last second before you close the page is not saved: wait for **Saved at** first. There is no undo. To try
something bold, copy the menu first and work on the copy: *Copy a menu* says what a copy holds.

**The editor keeps what it does not edit.** A part can carry things this screen has no control for: a rule that shows
it only to some visitors, the screens it is hidden on, the width of a column on each screen, and anything an imported
menu brings. They are shown as **Shown when**, **Hidden on** and **Width per screen** with *This screen does not edit
this yet. It stays as it is.*, and they stay as they are. A part of a kind the shop does not describe, such as
one from another module, shows *This screen has nothing to edit for this part. It stays as it is.* and is kept whole
too.

**The editor refuses what the menu cannot hold.** Where a part may stand is the menu's own rule, so a banner cannot
stand in the bar and a panel cannot open from inside a dropdown. A drop that would break a rule changes nothing, and
the screen says why.

**Two people on one menu.** If someone else saves the menu while you have it open, the editor stops saving your
changes and says so. What you changed stays on your screen until you read the menu again, and reading it again
replaces your screen with their saved draft. *Someone else has saved this menu* in *Troubleshooting and FAQ* says what
to do.

**A part that is not complete.** A new block of any kind but **Links** starts without something it needs, such as the
category it reads from. The editor marks those fields **Required**. While one is empty the draft cannot be saved: the line above
the editor says *Not saved: the menu is not complete at …* and you keep working. The next change saves it, once the
field is filled in.

**The preview follows the saved draft.** It is your own storefront, drawing the draft that was last saved for the store
view you chose. A moment after a change it redraws. While a change waits to be saved it says it is *a moment behind*,
and while saving is stopped it says it is *frozen at the last saved draft* and why.

## What the editor does not do

| You may want to | What the editor offers | What to do |
|---|---|---|
| Publish a menu, or take it live at a time | No screen for publishing or scheduling | Ask your developer to publish (*Get a menu onto the storefront*). A campaign arrives with an imported file. |
| Put a menu in other store views | No placement screen | Ask your developer, naming the store views. |
| Change a menu's design: alignment, capitals, what opens a submenu, the animation, the phone behaviour, when pictures and submenus load, where the bar starts | No design tab | The design comes with the menu's file. Ask your developer to prepare a file, then import it (*Bring a menu in from a file*). |
| See the menu at the width of a phone or a tablet | No preview at a chosen width | Open your storefront in a narrow window (*See the menu as a visitor does*). |
| Show a part to some visitors only, or on some screens, or change a column's width for a screen | **Shown when**, **Hidden on** and **Width per screen** are shown and cannot be changed | Ask your developer to prepare a file and import it. The editor keeps what is set. |
| Look at earlier versions, or set up a campaign | No versions or campaigns screen | Ask your developer to prepare a file and import it. |
| See checks of the menu, suggestions, or how often each item is clicked | None | — |
| Take an item of the bar, an entry of a dropdown or a link of a list out of the menu | You can add them and move them, and take out only a column or a block | Ask your developer to take it out of a file of the menu and import the file. |

Table: What the editor does not do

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
| Name and identifier | The name you gave the menu, and the identifier worked out from it. Clicking the name, or an empty place in the row, opens the menu in the editor. |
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
| **Create and open**, **Cancel** | Create the menu as a draft and open it in the editor, or leave the drawer. |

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

## The editor

::: admin-path
Content > Elements > Mega Menu
:::

The editor of a menu opens from the **Menus** tab: click a menu's name or an empty place in its row, or create a menu
with **Create and open**. It has three parts: **The menu**, **The selected part** and **Preview**. Above them stand
a button and a line about the saving.

**Above the three parts**

| Part | What it shows |
|---|---|
| *You may see this menu but not change it. Nothing on this screen is saved.* | A role with **See the module** and without **Change menus**. The editor then offers nothing to change. |
| **Add to the menu** | Opens the drawer that adds categories, pages, addresses and titles. Needs **Change menus**. |
| The line about the saving | *Saving…*, *Saved at ‹time›.*, or one of the refusals of *Someone else has saved this menu*, *Not saved: the menu is not complete at …* and *The menu could not be saved.* Nothing shows until the first change. |
| A line about a refused change | Says why a drop or a change was not made, for example *A banner does not stand in the bar.* It can be dismissed. |
| *Loading the menu…* | The editor is reading the menu. |
| **The menu could not be loaded** | The menu could not be read. The line under it reads *The storefront is not affected: it keeps showing the menu as it was last published.* The page offers a button to try again. |

Table: Above the three parts of the editor

**The menu**

The tree of the menu. Its heading line counts the bar, *‹n› items in the bar*, and an empty bar says *The bar has no
items yet.* Every part of the menu has a row, indented under the part that holds it. A row shows the part's title, or
the name of its kind when it has none, and the kind in a badge. A part that you may move shows a grip before its
name. A small eye marks the part whose submenu the preview is showing (*Shown in the preview*). Clicking a row
chooses the part. The line under the heading explains the keys: *The arrow keys move between parts and Enter chooses
one. Space picks a part up; the arrow keys then choose a place, Space puts it down and Escape puts it back.*

**The selected part**

Empty, it says *Choose a part of the menu to edit it.* Once you choose a part, it shows the kind of the part and a form
with a control for each field of the kind, in the order of the table of each kind below. A field the kind needs carries
the tag **Required**. The controls are:

| Control | What it holds |
|---|---|
| A text box | A text, up to a length. A text that is too long says *At most ‹n› characters.* and the part keeps its old value. |
| A number box | A whole number in a range. It says *Enter a whole number.*, *The number must be at least ‹n›.* or *The number must be at most ‹n›.* |
| A switch | Yes or no. |
| A list | One of several values. **Not set** shows where the part holds none. |
| **Title** (a text for each store view) | **Store view** picks whose title you type: **All store views** is the one every store view without its own shows. **Code of another store view** and **Add store view** start a title for a store view the part has none for. An empty title shows *Left empty, the name of whatever this leads to is shown, where it leads anywhere.* |
| **Leads to** (a reference) | A list of what it leads to (**A category**, **A page of the shop**, **An address**, **Nothing: a title that leads nowhere**), then the fields that choice needs: **The category** (the category's ID), **Identifier of the page**, **The address**. A reference that is not whole says *Fill in the rest to apply it. Until then the part keeps what it had.* |
| A list of entries | Entries with their own fields, each with **Remove**, and **Add an entry** for a new one. *Nothing here yet.* when it is empty. |
| **Shown when**, **Hidden on**, **Width per screen** | Shown and not changeable: *This screen does not edit this yet. It stays as it is.* |

Table: The controls of **The selected part**

A kind the shop does not describe shows *This screen has nothing to edit for this part. It stays as it is.*

**The fields of each kind of part**

| Kind | Field | What it does |
|---|---|---|
| **Item** | **Title** | The name of the item. Empty shows the name of the category or page it leads to. |
| | **Leads to** | Required. A category, a page of the shop, an address, or nothing. |
| | **Opens** | **Nothing**, **A dropdown**, **A panel of columns** or **A tab per subcategory**. Only the shapes that can open where the item stands are offered. |
| | **Width of what opens** | **The whole page** makes what opens as wide as the page. |
| | **Badge** | A short text beside the title, up to 40 characters. |
| | **Stands out** | Highlights the item. |
| | **Categories the tabs come from** | Appears with **A tab per subcategory**. Required there: **A category** or **The top of the catalogue**. |
| | **Shown when**, **Hidden on** | Not changeable. |
| **Column** | **Width in twelfths** | Required, 1 to 12. |
| | **Width per screen**, **Hidden on** | Not changeable. |
| **Link** | **Title**, **Leads to**, **Badge** | As for an item. **Leads to** is required and is a category, a page or an address. |
| **Subcategories of a category** | **Heading** | A title over the group. |
| | **Category** | Required: **A category**, **The top of the catalogue** or **The category of the tab it stands in**. |
| | **Leave out the categories the bar links to** | Leaves out each category an item of the bar already links to. |
| | **Levels** | 1 or 2: the subcategories only, or their subcategories too. |
| | **Order** | **The order of the catalogue**, **By name** or **Most products first**. |
| | **Leave out categories with nothing to buy** | Leaves out those the shop cannot sell. |
| | **Show a link to the category itself** | Adds a link to the group's own category. |
| | **Shown as** | **Links** or **Tiles with pictures**. |
| | **Show the number of products** | Prints the count beside each. |
| | **At most this many** | 0 to 50. 0 is no limit. |
| | **Categories given a title of their own** | Entries of **Category**, **Title**, **Left out** and **Badge**. |
| | **Shown when**, **Hidden on** | Not changeable. |
| **Links** | **Heading** | A title over the list. The links in it are added with **Add to the menu**. |
| **A banner** | **Picture** | Required: **File below the menu folder of the media folder**, **Width it is shown at** and **Height it is shown at**. |
| | **What the picture shows**, **Kicker**, **Heading**, **Call to action** | The texts of the banner, each with a title for each store view. |
| | **Leads to** | Where the banner leads: a category, a page, an address, or nothing. |
| | **Tone** | **Light text on a dark picture** or **Dark text on a light picture**. |
| **A CMS block** | **Identifier of the block** | Required. The identifier of a CMS block. |
| | **Heading** | A title over the block. |
| **Filter links** | **Heading** | A title over the links. |
| | **Code of the attribute** | Required. The code of the attribute the links filter by. |
| | **Category the links lead into** | Required: a category, the top of the catalogue, or the category of the tab. |
| | **Shown as**, **Show the number of products** | **Links** or **Swatches**, and the count beside each. |
| **Products** | **Heading** | A title over the products. |
| | **Products shown** | Required: **Newest first**, **On sale** or **Best sellers**. |
| | **Category they come from** | Required: a category, the top of the catalogue, or the category of the tab. |
| | **How many** | Required, 1 to 4. |

Table: The fields of each kind of part

A block of any kind also has **Shown when** and **Hidden on**, which cannot be changed.

**Columns and blocks**

Under the form, a part that holds columns or blocks lists them. A panel and tabs list **Columns**, with the line *These
columns are what this item opens. When it opens as tabs, every tab shows the same columns, repeated for each
subcategory the tabs come from.* A column lists **Blocks**. Each entry is a button with the part's heading, or its kind
and number, for example *Column 1*, beside a badge with the kind. **Add a column** and **Add a block** hold a list that
starts at **Choose one**. A list with nothing in it says *Nothing here yet.* A block also offers **Move to the end of**, which lists the other columns of its panel. A column or a block offers
**Remove ‹kind›**; a column that holds blocks says *Take out what it holds first, then it can be taken out.*

**The subcategories of this group**

Shown under the form of a part of the kind **Subcategories of a category**. It reads the saved draft for the store view
that the picker above the preview names, and says so: *As ‹store view› shows them. A group follows the catalogue by
itself.*

| Part | What it says |
|---|---|
| *Reading the subcategories…* | The list is being read. |
| *The subcategories could not be read. Choose the part again to try again.* | The list could not be read. |
| *This store view does not have the category this group is over.* | The store view has no such category. |
| A row | The title the menu prints, a badge if there is one, **Has a title of its own** when the group gives one, and for a subcategory the group leaves out, the reason. |
| **Leave out**, **Put back** | Leave a subcategory out of this group, or bring back one you left out. |
| *The menu leaves ‹n› of them out.* | The count of those left out. |
| **Turn into links of my own** | Asks the question of *Turn a group of categories into links of your own*, with **Turn into links** and **Keep the group**. Offered only for a group standing in a column. |
| *The links could not be worked out. Try again.* | The group was not turned into links. |

Table: The subcategories of a group

The reasons a subcategory is left out are *Left out: the catalogue keeps it out of menus.*, *Left out: nothing can be
bought in it.*, *Left out: you left it out of this group.*, *Left out: it has an item of its own in the bar.* and
*Left out: the group shows fewer subcategories than this.*

**Add to the menu**

A drawer. Its text reads *Search the categories and the pages of this shop, or add an address of your own, a title that
only opens its submenu, or the subcategories of a category.*

| Part | What it does |
|---|---|
| The line above the search | Says where the new part will land. |
| **Search** | Searches the categories and the pages of the store view you are looking at. It reads *Type a name to see what this shop has.* until you type, *Searching…* meanwhile, and *Nothing of this shop is named like that.* or *The search could not be run. Try again.* where there is nothing to show. |
| A result | Its name, what it is, what tells it from another of that name, **Already in this menu** where it is, and a button **Add as ‹kind›** for each way the menu takes it. *There is nowhere in this menu for that.* where none does. |
| **Show more** | The next results. |
| **Anything else** | A title, **Leads to** and **Add**, for an address of your own or a title that only opens its submenu. |
| **Close** | Closes the drawer. |

Table: The Add to the menu drawer

**Preview**

Your storefront drawing the saved draft in a frame. Above the frame, **Store view** picks which store view it draws,
for a menu that serves more than one. Above the frame, a line says how the preview stands:

| Line | Means |
|---|---|
| *The preview is a moment behind your changes.* | A change is not saved yet, or is saved and not drawn yet. |
| *The preview is frozen at the last saved draft: someone else has saved this menu, so your changes are not saved any more.* | Saving stopped because of another person's save. |
| *The preview is frozen at the last saved draft: the menu is not complete at ‹place›, so your latest changes are not saved yet.* | Saving stopped because a part is not complete. |
| *The preview is frozen at the last saved draft: your latest changes could not be saved.* | The last save failed. |
| *The mega menu is switched off in this store view, so the preview has nothing to show.* | **Enabled** is **No** for the store view's website. |
| *The preview is not available in this shop.* | The shop has no part that draws a draft. |
| *The storefront did not show the preview here. This usually means the admin and the storefront are not on the same address, and the storefront only lets a page of its own address frame it. The rest of the editor works as before.* | The browser kept the storefront out of the frame. Ask your developer. |

Table: What the preview says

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
| **Content** > **Elements** > **See the module** | Open the **Mega Menu** entry, read the list of menus, and open a menu in the editor to read it. |
| **Change menus** (below **See the module**) | Create, copy, rename and delete a menu, export and import, and change a menu in the editor. Without it, the list opens with none of those buttons, and the editor changes nothing. |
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
the menu's content. Find the item in **The menu** of the editor and change what it leads to (*Change the title, the
badge or where a part leads*), or ask your developer to take it out of a file of the menu and import the file.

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
| **This is not a menu export.** | The file is not one Export wrote. A menu from another module or another shop system has to be built here: starting from the catalogue gets most of the way, and you build the rest in the editor. |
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
| **Add to the menu**, and every control that changes a menu in the editor | **Change menus** |
| The **Settings** tab, and **Mega Menu** in the configuration | **Stores** > **Settings** > **Configuration** > **Change the settings** |

Table: Permissions behind the page

Ask an administrator to add the permission to your role, as in *Let a colleague work on the menus*.

## Someone else has saved this menu

The line above the editor reads *Someone else has saved this menu, so nothing you change here is saved any more. Read
the menu again to see their version; everything you changed on this screen is lost.* with the button **Read the menu
again**. Under the preview, *The preview is frozen at the last saved draft: someone else has saved this menu, so your
changes are not saved any more.*

Another admin, or you in another window, saved the menu while you had it open. The editor stopped saving yours so as
not to overwrite theirs.

::: steps
1. If you need what you changed, write it down from the screen. The screen still holds it.
2. Click **Read the menu again**.
3. Make your changes again in the menu the screen then shows.
:::

Ask your colleague before you both work on one menu. The editor does not say who else has it open.

## Not saved: the menu is not complete

The line above the editor reads *Not saved: the menu is not complete at ‹place›. It saves again as soon as you mend
that part.* The preview says *The preview is frozen at the last saved draft: the menu is not complete at ‹place›, so
your latest changes are not saved yet.* You can keep working.

A part lacks something it needs, usually a field marked **Required**, such as the category of a group or the picture
of a banner. A new block of any kind but **Links** starts that way, and so does an address the menu cannot read.

The place is written in the menu's own notation, for example `kids[0].kids[1].root`. It is not written for a reader,
and this entry says how to read it. Read it from the left: `kids[0]`
is the first item of the bar, and `kids[1]` after it is the second part inside that item, counting the rows of **The
menu** under it. The last word names the field that is wrong:

| The place ends in | The field on the screen |
|---|---|
| `link` | **Leads to** |
| `root` | **Category**, of a group of subcategories |
| `src` | **Products shown**, of products; **Categories the tabs come from**, of an item |
| `cat` | **Category they come from**, of products; **Category the links lead into**, of filter links |
| `n` | **How many** |
| `attr` | **Code of the attribute** |
| `ident` | **Identifier of the block** |
| `img` | **Picture** |
| `w` | **Width in twelfths** of a column, **Width of what opens** of an item, or **Width it is shown at** of a banner's picture |
| `h`, `file` | **Height it is shown at**, **File below the menu folder of the media folder**, of a banner's picture |
| `badge` | **Badge** (up to 40 characters) |
| `u` | **The address** |
| `id` | **The category** or **Identifier of the page** |

Table: Fields named in a place

::: steps
1. Find the part in **The menu** and click it.
2. In **The selected part**, fill in the field that carries **Required**, or correct the field the place names.
:::

The next change saves the draft, and the line reads *Saved at ‹time›.*

## The menu could not be saved

The line above the editor reads *The menu could not be saved.* or says in other words that the request failed. The
preview says *The preview is frozen at the last saved draft: your latest changes could not be saved.*

The browser could not reach the shop, or the shop failed. Your changes are still on the screen. Make another change,
or check your connection and make one again: each change tries to save again. If it keeps happening, ask your
developer.

## The preview does not show my change

Check, in this order:

1. The line above the editor reads *Saved at ‹time›.* If it reads *Not saved: …* or *Someone else has saved this menu…*,
   follow those entries first: the preview shows only what is saved.
2. The preview says *The preview is a moment behind your changes.* Wait a few seconds: it draws again after the save.
3. The preview says *The mega menu is switched off in this store view, so the preview has nothing to show.* Set
   **Enabled** to **Yes** as in *Switch the mega menu off*, for the store view's website.
4. The preview is empty, or shows a page that is not found, after the editor has been open for many hours. The
   preview's address stops working after about twelve hours. Reload the editor's page.
5. The preview says *The storefront did not show the preview here.* Ask your developer: the admin and the storefront
   must share one address for the preview to work.
6. The preview says *The preview is not available in this shop.* The shop has no part that draws a draft. Ask your
   developer.
7. The part you changed is shown only to a customer group other than the store view's default. The preview shows the
   plainest visit, a visitor of that default group on no page in particular, so the part is missing from it.

## A part will not go where I dropped it

The screen says why in a line above the editor, and the part stays where it was.

| Message | Means |
|---|---|
| *‹kind› does not stand in ‹place›.* | A part of that kind cannot stand there. A place is **the bar**, **a dropdown**, **a panel**, **a column** or **a block**. A banner, for example, stands in a column and not in the bar. |
| *‹shape› does not open in ‹place›.* | An item there cannot open that shape. A panel and tabs open from the bar only. |
| *What ‹kind› holds would have nowhere to stand.* | The change would leave what the part holds with no place, for example when an item that holds items is made to open nothing. |
| *Nothing stands inside ‹kind›.* | That part holds nothing, so nothing can be dropped in it. |
| *A part cannot be put inside itself.* | You dropped a part into what it holds. |
| *That part is no longer in the menu.* | The part left the menu while you held it. |

Table: Messages about a drop

## This screen has nothing to edit for this part

The part is of a kind the shop does not describe to the editor, for example one that another module brought. The
screen says *This screen has nothing to edit for this part. It stays as it is.* The part is kept whole when the menu is
saved, and you can move it where the kinds allow. A move the editor cannot judge says *This shop says nothing about
‹kind›, so the editor leaves such a part as it is.*

## A subcategory is missing from a group

Choose the group and read **The subcategories of this group**. A subcategory the group leaves out is listed with the
reason (*Left out: …*). Fix the cause where it is:

- *the catalogue keeps it out of menus*: **Include in Menu** is **No** in the catalogue, and **Respect “Include in Menu”**
  is **Yes** (*Keep the categories you hide from the theme's menu out of the mega menu*);
- *nothing can be bought in it*: the category has nothing a visitor can order (*Categories with nothing to buy*);
- *you left it out of this group*: click **Put back**;
- *it has an item of its own in the bar*: the group leaves out the categories the bar links to. Clear **Leave out the
  categories the bar links to** to show it twice;
- *the group shows fewer subcategories than this*: raise **At most this many**.

The list is for the store view you chose above the preview. *This store view does not have the category this group is
over.* means the group's **Category** is not in that store view's catalogue.

## The editor shows the menu and changes nothing

The editor says *You may see this menu but not change it. Nothing on this screen is saved.* Your role holds **See the
module** and not **Change menus**. Ask an administrator to add **Change menus** to your role, as in *Let a colleague
work on the menus*.

## The editor could not load the menu

The editor says **The menu could not be loaded**, with *The storefront is not affected: it keeps showing the menu as
it was last published.* Reload the page. If it keeps happening, ask your developer.

## The search finds nothing

*Nothing of this shop is named like that.* means no category or page of the store view you are looking at has a name
with those words. Try fewer words. The search finds categories that are enabled and in the store view's catalogue, and
pages that are enabled and assigned to the store view; a disabled category or page is not found. *The search could not be run. Try again.* is a failed request: try again, and ask your developer if it keeps
happening.

## Questions

**Can I change what is inside a menu?**
Yes, in the editor: *Open a menu in the editor*. Some things are not on its screen, such as a menu's design and who a
part is shown to: *What the editor does not do* lists them.

**Is there a Save button in the editor?**
No. The editor saves the draft by itself, about a second after you stop making changes. The line above the editor
reads *Saved at ‹time›.* when it is done.

**Does a change in the editor change my storefront?**
No. The editor changes the draft only. A change reaches the storefront when your developer publishes the menu.

**Who publishes a menu?**
Your developer. Give them the menu's name and the identifier its row shows.

**Does creating or importing a menu change the storefront?**
No. Both arrive as a draft. A created menu takes the store views you ticked only when your developer publishes it, and
an imported menu is in no store view until your developer places and publishes it.

**Can I undo a change in the editor?**
No. Each change is saved. To try something bold, copy the menu first and work on the copy: *Copy a menu* says what a copy holds.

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
| Part | One thing a menu holds: an item, a column, a block or a link. The editor lists every part in **The menu**. |
| Category group | A block, or an entry of the bar, that shows the subcategories of one category and follows the catalogue by itself. Its kind is **Subcategories of a category**. |
| Editor | The screen where you change one menu: **The menu**, **The selected part** and **Preview**. |
| Preview | Your storefront drawing the menu's draft as it was last saved, inside the editor. |
| Banner | A block with a picture, a heading and a link. |
| Identifier | The short name the module works out from a menu's name, such as `main-menu`. A widget and your developer refer to a menu by it. |
| Draft | A menu's working copy, the one you change in the editor. Nothing a visitor sees depends on it. |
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
| 1.1 | 2026-12-08 | The editor: opening a menu from its row, adding to the bar, choosing what opens under an item, filling a panel, category groups, the preview, the saving and its refusals. **Create** of the New menu drawer is **Create and open**. |

Table: Document history

