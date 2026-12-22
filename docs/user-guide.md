---
title: Mega Menu
module: Hryvinskyi_MegaMenu
doc-type: User Guide
version: 1.0.0
lede: Build a menu from your catalogue, preview it for different visitors and schedule changes for your store.
magento: 2.4.6 - 2.4.9
php: 8.1 - 8.5
published: 2026-12-22
publisher: Hryvinskyi
docs-url: github.com/hryvinskyi/magento2-mega-menu
edition: Magento Open Source and Adobe Commerce
---

# Start here

Use Mega Menu to build a menu from your catalogue, preview a change in the Admin and publish it
for a store view. A campaign lets you run a temporary menu for a weekend sale.

This guide is for store owners and staff. For installation, ask your developer to follow the
Developer Guide for Magento Open Source or Adobe Commerce.

- **Access.** Open **Content** > **Elements** > **Mega Menu**. Use **See the module** to read menus
  and versions, **Change menus** to edit and see **Checks**, and **Publish and schedule** to go live.
  See *Let a colleague work on the menus*.
- **Theme.** Mega Menu includes settings for **Luma-based** themes. For Hyvä, ask your developer
  to install the Hyvä part and try the menu on a copy of the shop first. For other themes, ask your
  developer to add the theme settings.
- **Scheduled tasks.** These must run every minute to switch campaigns and to follow orders and imports. See *Find out
  whether the menu is keeping up with the catalogue*.

| You want to | Read |
|---|---|
| Put your first menu on the storefront | *Getting started* |
| Check what a store view shows today | *Check the header of a store view* |
| Find links visitors use | *Compare clicks on menu links* |
| Try a new link or title before publishing | *Review suggestions* |
| Change what is inside a menu | *How-to guides*, from *Open a menu in the editor* |
| Try a menu as a customer | *Check your changes in the preview* |
| Fix a warning | *Follow a check to the part that needs attention* |
| Plan a sale | *Schedule a campaign* |
| Compare or bring back a menu | *The Versions page* |
| Move a menu to another shop | *Move a menu to another shop* |
| Understand why the menu shows what it shows | *How it works* |
| Look up a screen or a setting | *Screens and settings* |
| Fix something that does not work | *Troubleshooting and FAQ* |
| Look a word up | *Glossary* |

Table: Where to go

# Getting started

Start with a store view that shows the theme's own menu and has at least one visible top-level category
with products. Use a wide browser window. You need **See the module**, **Change menus** and **Publish and
schedule**. Publishing replaces that header for visitors.

## Open the Menus page

::: admin-path
Content > Elements > Mega Menu
:::

::: steps
1. Go to **Content** > **Elements** > **Mega Menu**.
2. In **Overview**, select **Menus**.
:::

The list shows each menu, its store views and what visitors can see.

## Create a menu from your catalogue

::: steps
1. Click **New menu**. The drawer opens.
2. In **Name**, enter `Main menu`. The identifier appears below the name.
3. Under **Where**, select **The header**.
4. In **Store views**, select only the store view you prepared.
5. Under **Start from**, select **The catalogue, as the theme shows it**.
6. Click **Create and open**.
:::

The editor opens on **First draft**. Visitors still see the theme's menu.

## Look at the menu in the editor

::: steps
1. Open **Items**. A group supplies the bar with categories from the top of your catalogue.
2. Select the group. **In it now** lists the categories and gives a reason beside any it leaves out.
3. Check the titles in **Preview** against the categories you expect.
:::

The preview shows the menu in the store's header. You can review it without publishing.

## Publish the first menu

::: steps
1. Click **Publish**. The drawer lists what goes live.
2. If **Headers that change hands** is shown, check the store view there.
3. Under **When**, select **Now**.
4. Click **Publish now**.
:::

The editor reports *Published. The regular menu is live in ‹store views›.*

## Look at the storefront

::: steps
1. Open the home page of the store view you selected.
2. Find a category from **Preview** in the header.
3. Click the category title.
:::

The category page opens. The menu in the header follows the catalogue.

# How-to guides

## Check the header of a store view

::: steps
1. Open **Content** > **Elements** > **Mega Menu** and select **Overview**.
2. Select the store view you want to check. Look at **What visitors get now**. Open a submenu
   in the preview to check its links.
3. Check what is due next. A scheduled change can be due while the shop is still displaying
   the last menu it built. Check the update time before publishing again.
4. Choose **Open the editor** to work on the menu for this store view.
:::

If the header uses the theme's navigation, the catalogue example shows where you can start.
Creating a menu saves a draft. The header changes when you publish a menu for that store view.

## See where every menu stands

::: admin-path
Content > Elements > Mega Menu
:::

Use **Menus** to compare store views and upcoming changes across the shop.

::: steps
1. Go to **Content** > **Elements** > **Mega Menu** > **Menus**.
2. Check the name, identifier, status, placement and bar titles on each row.
   The line below shows what is live, what comes next and who last changed the menu.
3. In the side column, **In the header of each store view** shows which menu each store view's header shows, or
   **The theme’s own menu**. **Coming up** lists what is scheduled for the menus visitors are or will be shown.
:::

*Screens and settings* explains every part of a row. *Open a menu in the editor* says how to open a menu from its row.

## Create a menu

::: admin-path
Content > Elements > Mega Menu
:::

You need **Change menus**.

::: steps
1. Go to **Content** > **Elements** > **Mega Menu** > **Menus** and click **New menu**.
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

The editor opens the draft. See *Publish a menu now* when you are ready for visitors to see it.

If **A draft by AI Models** is available, choose it and select **Ask for a draft** to request a
proposed structure. The shop creates a catalogue draft first. **Open Suggestions** to review
the proposal. If the request fails, **Retry generation** uses the draft you already created.
The request uses your model budget. Check that the category names you supply can be shared
with your configured provider.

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
1. Go to **Content** > **Elements** > **Mega Menu** > **Menus**.
2. Click the menu's name, or any empty place in its row. A button in the row does its own job instead.
:::

The editor opens under the menu's name. **Menus** returns to the list. The editing tasks below need
**Change menus**. Start in **Items** on the regular draft unless a task says otherwise. When you select a
part, its settings take the place of the list. The arrow **Back to the items** returns to the list.

## Add a category or a page to the menu

::: steps
1. In **Store view**, select the shop front whose catalogue you want to search.
2. In **Items**, click **Add**. The heading reads **Add to the bar**.
3. In **Find a category or a page**, enter part of its name.
4. Click the result that has the right path.
:::

The item appears in the menu. Its title follows the category or page in each store view.
With an empty search, you can browse **Categories** and **CMS pages**. The marks **in the bar** and
**switched off** help you spot a repeated destination or an unavailable page.

## Add a link of your own

::: steps
1. Click **Add**.
2. Under **Of your own**, select **An address**.
3. In **Title**, enter the text visitors should see.
4. In **Address**, complete `https://` to a web address (`https://example.com/offers`), or replace it with a shop path (`/sale`),
   a page anchor (`#delivery`), an email link (`mailto:help@example.com`) or a phone link
   (`tel:+12025550123`).
:::

The bar shows your title. Until the address is complete, the title leads nowhere and **Checks** says so.
To make an item that only opens a submenu, select **A title without a link**
in step 2. Replace **New item** with your title and fill its dropdown as described below.

## Change a destination or call attention to an item

::: steps
1. In **Items**, select the item.
2. In **Leads to**, select **A category**, **A CMS page** or **An address**. An item in the bar also offers
   **Nowhere: it only opens its submenu**.
3. For a link, select the category or page, or enter the **Address**.
4. To use the accent color, turn on **Highlight**.
5. For a short label beside the title, enter up to 12 characters in **Badge**, for example `Sale`.
:::

For an item under another item, **Highlight** and **Badge** are under **More settings**.

The preview shows the highlight and badge. Verify the destination under **Leads to**. To test a web
address, open it in a separate browser tab. Neither **Edit** nor **Try it** opens the destination.

## Give a title in another language

You need a **Store view** for each language. The editor lists the views assigned when you open it,
or just the default view if none are assigned. If a language is missing, identify its store view
and check that it is selected under **Placement** > **Store views** on the regular draft.

After adding a view to **First draft**, wait for **Unsaved changes** to clear and reopen the editor.
For a published menu, review the entire saved draft before publishing the new placement.
All saved changes go live together. Reopen the editor once the placement takes effect.
Visitors may see the default title until you publish the translation.

::: steps
1. In **Store view**, select a view in the shop's default language.
2. In **Items**, select the item.
3. If selected, turn off **The title follows the category** or **The title follows the page**.
4. In **Title**, enter the wording to use wherever a translation is missing.
5. Select a **Store view** in a different language. The same part stays open.
6. Enter the translation in **Title**.
:::

Store views in the default language normally share a title. For example, UK English can use the
US English title. If a view already has its own title, selecting that view lets you edit it separately.
A view in another language shows the default wording until you enter a translation. The same applies
to headings and banner text.
Turning the follow switch back on clears your own titles for that item in **all** store views.

## Choose what opens under an item

::: steps
1. Select the item in **Items**.
2. Under **Submenu**, select a **Kind** from the table.
3. Complete the matching row below.
:::

| Kind | How to finish |
|---|---|
| **None** | Check **Leads to**. If the item led nowhere, the editor has picked a category for it. |
| **Dropdown** | It starts with a group of the category's subcategories. If there are none, or the item leads elsewhere, click **Add an item under it** and select a category, page or link. |
| **Panel** | It starts with a narrow column and a wide one. The narrow column holds a group of the category's subcategories, if there are any. Fill the empty columns, or click **Add a column**. |
| **Tabs** | Check **One tab for each subcategory of**. It starts with the item's own category if that makes tabs. The column inside shows the newest products of the open tab. Select it to change it. |

Table: What opens under an item

The preview shows what the item opens. An empty dropdown appears as a plain link. Only a bar item
can open a panel or tabs. You can nest up to three dropdowns, counting the one that opens from the bar.
When the new kind cannot hold what stands inside, the editor takes those parts out and names them at the top.
A change between **Panel** and **Tabs** always takes the columns out.
Click **Undo** there before your next edit to bring them back.

For an item under another item, **Kind** is under **More settings**.

## Fill a panel with columns and blocks

Start with a bar item that opens a **Panel** or **Tabs**. Both start with columns.

::: steps
1. In **Items**, select the column you want to fill. A column with nothing in it reads **Empty column**.
2. Click **Add a block**. In **Edit**, you can also click it in an empty column in the preview.
3. Select a block from the list.
4. Fill in the block as described below.
:::

For another column in a **Panel**, open **Actions for ‹item›** at the end of the item's row and click
**Add a column**. For another column in **Tabs**, open **Actions for ‹name›** at the end of a
column's row, click **Duplicate** and change the copy. Then set the widths as in *Fit columns on different screens*.

With **Tabs**, changing a column affects every tab. To show different products or
subcategories on each tab, use **The open tab’s category**, which a new block there starts with.
When several tabs are available, use **Open tab** under the block's **More settings** to check another one. You can
also click a category tab in the preview without changing the part you are editing.

## Fit columns on different screens

::: steps
1. Above **Preview**, select a bar width under **Screen**.
2. In **Items**, select a column.
3. Under **Width and visibility, by screen**, select a **Width** in the matching row.
4. Repeat for the other columns. For three equal columns, give each **4 of 12**.
5. Check **This panel on ‹screen›**. Aim for **12 of 12 used.**
6. Select a wider screen and check the layout again.
:::

A wider screen inherits the previous width until you set its own. Above 12 the last column wraps.
Below 12 there is space at the end. On phones the blocks stack at full width.

## Hide a part on a screen

::: steps
1. In **Items**, select the item or block.
2. Under **Shown on**, turn off the screens where you want it hidden. For a column, use **Shown** in its width table.
3. Above **Preview**, select the matching **Screen**.
:::

The part disappears from that layout. For a phone-only item, keep **Phones** on and turn off each bar
screen. Use a display rule for an audience or a date.

## Choose which subcategories a group shows

Start with **Add** > **A category group** in the bar or **Add a block** > **Category group** in a column.

::: steps
1. In **Subcategories of**, select a category. Outside a column, you can also select **The catalogue’s top level**.
2. Select an **Order**.
3. In the bar or a dropdown, select **One** or **Two** under **Levels**. In a column, select a layout under **Shown as**.
4. Keep **Leave out categories without products** on to skip empty categories, or turn it off to list them.
5. Review **In it now**. Click **Leave out ‹name›** beside an unwanted category.
6. To change a name only in this menu, click **Rename ‹name› in this menu**.
7. Enter the name for this store view and click **Keep this name**. Click **Add a badge** first to put a badge beside it.
:::

The group follows later catalogue changes. **Show ‹name›** reverses a manual omission. Changing the
source category clears the group's individual names, badges and omissions.

## Turn a group into individual items or links

Check **Store view**, **Order** and **In it now** first. Only the included categories become separate entries.

::: steps
1. Open the group in **Items**.
2. In the bar or a dropdown, click **Turn into items of my own**. In a column, click **Turn into links of my own**.
:::

Each entry keeps its category destination, individual title and badge. The group's display rule and
screen choices carry over to each new item or to the **Links** block in a column. Check **Shown**
and **Shown on** before publishing.

For example, if the original group was for guests, select **NOT LOGGED IN** in **View as**.
Check that the entries appear, then switch to a signed-in group and check that they disappear.

In the bar, a group remains for categories added later. In a dropdown or column, add future entries
yourself. To restore the original group, click **Undo** before making another edit.

## Build a list of links

::: steps
1. Add **Links** to a column.
2. Enter a **Heading**.
3. In **Add a link to**, select a category or page.
4. Click the link's name to edit its details. For a web address, change **Leads to** to **An address**.
:::

The list shows each destination. **Move up** changes the order and **Remove ‹name›** removes a link.

## Show products or filter links

::: steps
1. Add **Products** or **Filter links** to a column.
2. Enter a **Heading**.
3. For **Products**, select **Which**, **From the category** and **How many**. In a tabbed panel, **From the
   category** follows the open tab. To use another category, open **More settings**.
4. For **Filter links**, select **Attribute** and **Shown as**. Under **In the category**, choose a
   category with a page visitors can open, or **The open tab’s category** in a tabbed panel.
5. Review **Right now** for products or **Values now** for filters.
:::

Visitors see the matching products or a link to each filtered selection in the category.

## Add a banner

You also need **Media Gallery** access and a picture in the gallery.

::: steps
1. In a column, click **Add a block** and select **Banner**.
2. Select the picture in the gallery that opens. The editor adds the banner to the column.
3. In **Alternative text**, describe what the picture shows for someone using a screen reader.
4. Fill in **Small heading**, **Heading** and **Button** for the selected store view.
5. Under **Leads to**, select the destination.
6. Below **Display**, open **More settings** and check **Width**, **Height** and **Tone**.
:::

Check the text against the picture in **Preview**. Change **Tone** if it is hard to read.
**Choose another** replaces the picture and recalculates the height from its proportions.

## Reuse a CMS block

::: steps
1. In a column, click **Add a block** and select **CMS block**.
2. In **Block**, select the block by title and identifier.
3. If the menu needs a title above it, open **More settings** and enter a **Heading**.
:::

The panel shows the block's content. Check links inside it yourself. The menu's link checks skip them.

## Move, copy or delete a part

::: steps
1. In **Items**, open **Actions for ‹name›**.
2. Select **Move up**, **Move down**, **Duplicate** or **Delete**.
:::

Moving or copying includes everything inside the part. **Delete** removes the whole branch. To bring it back, click **Undo** before your next edit.
A row supplied by the catalogue belongs to its group. Edit the group or convert it first.

To move a part to another column or item, drag the row to a space between rows. With the keyboard, use the arrows to
reach a row, Space to pick it up, the arrows to select a place and Space to drop it. Escape cancels the move.

## Show a part only to certain visitors

Start with an item or block that has **Display**. For example, show an offer only to signed-out visitors.

::: steps
1. Beside **Shown**, click **Add a rule**.
2. Under **Show only when**, click **Add condition**.
3. In **Field**, select **Customer group**.
4. Set **Operator** to **is** and **Value** to **NOT LOGGED IN**.
5. Check **Who sees it**. Only the guest row should match.
6. Click **Apply** once the condition is complete.
7. In **View as**, switch between the guest group and a signed-in group.
:::

The offer appears for guests. **Change the rule** reopens the conditions. To return to **Always, to
everyone**, use **Remove the rule**. See *Display rules* for dates, pages and combinations.

## Change the look of the menu

Use the regular draft. The campaign uses the regular menu's design and placement.

::: steps
1. Open **Design**. If a part is selected, click **Back to the design of the menu**.
2. Under **The bar**, set where the bar starts, the alignment and the lettering.
3. Under **Accent**, select a color or enter a value such as `#7a4b1f`.
4. Review the contrast shown below the color.
5. Under **Opening**, select how a submenu opens and appears.
6. Under **Phones**, select how visitors move through submenus. Turn on **Bottom bar** to keep shortcuts at the foot of
   the screen: Home, Menu, Search, Account and Bag.
7. Under **Weight**, select when panel pictures load.
:::

The preview shows the menu's defaults. Switch **Screen** to **Phone** to check the drawer.

## Give one part its own design

::: steps
1. In **Items**, select the part.
2. Beside **Its own design**, click **Design**.
3. Change the settings for that part, such as **Background** and **Corners**.
4. Check the outlined part in **Preview**.
:::

The row in **Items** marks the part's own design. **Remove its own design** returns it to the menu and
theme defaults. You can also select parts directly in the preview while **Design** is open.

## Put an icon beside a title

An item of the bar or of a dropdown can have an icon or a picture beside its title.

::: steps
1. In **Items**, select the item. Beside **Its own design**, click **Design**.
2. Under **Beside the title**, select **An icon**.
3. Click one of the sixteen icons shown. If none of them fits, click **All icons**.
4. In **Choose an icon**, enter a word in **Find an icon**, such as `gift`. The number beside each set says how many
   of its icons fit.
5. Click the name of a set to see its icons, and **Show more** for the next ones. Rest the pointer on an icon to read
   its name.
6. Click the icon you want. The drawer closes.
7. Under **Where**, select **Before the title** or **Above it**.
:::

The icon appears in **Preview**. An icon from **All icons** also stands before the sixteen, with its name and the name
of its set. To leave **Choose an icon** without a change, press Escape.

The names of the icons are in English. If nothing fits a word, try another one or another set.

## Place a menu in a header

Use the regular draft. Check the store views before publishing, especially for a copy or import.

::: steps
1. Open **Placement**.
2. Under **Where**, select **The header**.
3. Under **Store views**, turn on the store views that should show the menu.
4. Review the theme and the menu named beside each view.
:::

The draft records the placement. An occupied header can have a disabled switch. The **New menu**
drawer can offer a takeover. Even if you changed only **Placement**, click **Publish** in the editor
and review **Headers that change hands** to see which menu loses its place.

## Check your changes in the preview

With **See the module**, you can preview the regular draft or a saved campaign. To change the
content, you need **Change menus**. Editing a campaign with dates also needs **Publish and schedule**.

You can check the menu without editing it. The regular draft saves automatically. **Save** keeps
a campaign's dates and can change a running campaign for visitors immediately.

::: steps
1. Select the **Version** and **Store view** to check.
2. In **View as**, select a **Customer group**, **Page** and **Day**.
3. Under **Screen**, select **Phone** or one of the theme's bar widths.
4. Select **Items** and **Edit**. Click a menu item in the preview to open its settings.
5. Select **Try it**. Open a submenu with the pointer or keyboard and close it with Escape.
6. Select **Edit** to resume selecting parts.
:::

**Edit** keeps the submenu open and outlines the selected part. On **Phone**, look for it in the
drawer. **Try it** lets you open and close menus without selecting parts. Neither mode follows links
or runs a storefront search. **Reset** returns to a guest on **Home page** on the store's current day.

To try a title without saving it, use a campaign marked **No dates yet** with no unsaved work.
Change **Title** on an item with its own title. The preview keeps the previous menu visible until
your latest edit is ready. Switch back to the regular draft in **Version**. At **Leave this campaign?**,
choose **Discard changes** to drop the trial edit. This discards all unsaved edits to that campaign.

## Follow a check to the part that needs attention

You need **Change menus** to see **Checks**. Start with a banner that has no alternative text.

::: steps
1. Below **Preview**, wait for **Checks** to finish after an edit.
2. For *The banner “‹name›” has no alternative text*, click **Write it**.
3. Enter the description in **Alternative text**. The editor has already selected the banner and focused the field.
4. Let the preview update and check the list again.
:::

The finding clears when the banner has a description. Other actions open the affected part, design or
visit. See *Checks under the preview* for the full list. Warnings and failed checks allow publishing.
An incomplete draft still needs to save first.

## Publish a menu now

You need **Publish and schedule**. Start on **First draft** or **Regular menu: draft**.
You can publish without **Change menus**. To see the check summary and the full results below
**Preview**, you also need **Change menus**.

Publishing now replaces any future regular publish. If another editor saves the draft after
your review, the editor refuses to publish it. Reopen the draft and review the changes again.

::: steps
1. Wait for **Unsaved changes** to clear. To save immediately with **Change menus**, click **Save draft**.
2. Click **Publish**.
3. Review **What goes live** or **Changes since the live version**, any affected campaigns and the check summary if shown.
4. For **The header**, check each store view and replacement under **Headers that change hands**. The list
   is not shown when no header changes hands. For **Where I put it**, a widget notice appears instead. This placement releases all headers the menu holds.
5. Under **When**, select **Now**.
6. Click **Publish now**.
:::

The confirmation names the store views where the menu is live. Open one to check the result.

## Ask a colleague to publish

You need **Change menus**. The button is shown when your role does not hold **Publish and schedule**.

::: steps
1. Open the regular draft and wait for **Unsaved changes** to clear.
2. Click **Ask for publishing**.
:::

The editor reports *Asked. Whoever may publish sees it here and on the Versions page. Your draft stays as it is.*
To withdraw, click **Take the request back**.

## Publish at a set time

You need **Publish and schedule** and a saved regular draft.

::: steps
1. Click **Publish**.
2. Review the changes, store views and any check summary. With **Where I put it**, the menu
   gives up all its headers when the new placement takes effect.
3. Under **When**, select **At a set time**.
4. In **Goes live on**, choose the date.
5. In **Time**, choose a whole or half hour in the shop's time zone. The date and time together must be in the future.
6. Check the date and time on **Publish on ‹date› at ‹time›**, then click it.
:::

The editor shows **Scheduled** and the switch time. The saved version includes its placement.
Later draft edits stay separate. Before the start time, you can publish again to replace that
version. To cancel the switch and keep your draft, click **Cancel scheduled publish**, then **Cancel publish**.

Once the version goes live, you can no longer cancel it. To make a correction, edit the draft
and publish it again. See *The schedule* if the storefront still shows the previous header.

## Create and edit a campaign

You need **Change menus**. To edit a campaign that has dates, you also need **Publish and schedule**.
Saving changes to a running campaign can change what visitors see immediately.

::: steps
1. Open the regular draft and let all changes save.
2. In **Version**, select **New campaign…**.
3. Enter a **Name** such as `Weekend sale`. Use 1 to 255 characters after trimming spaces.
4. Click **Create campaign**.
5. In **Items**, make the temporary changes.
6. Click **Save** before leaving the campaign.
:::

The campaign starts from the saved draft with no dates. To edit it later, select its name in
**Version**. **Save** keeps the exact start and end times, or leaves the campaign without dates.
Use **Schedule** to set dates. If **Leave this campaign?** appears, click **Cancel** to stay and
save or **Discard changes** to leave.

## Schedule a campaign

You need **Publish and schedule**. A campaign is laid over the published regular menu. Before the first publication of
that menu, the campaign shows nowhere, and the editor and **Versions** say so.

::: steps
1. In **Version**, select your saved campaign.
2. Click **Schedule**.
3. Review **Its own changes, laid over the regular menu**.
4. In **Takes over on**, select the start date and time.
5. In **Hands back on**, select a later date and time. Use whole or half hours in the shop's time zone.
6. Check any overlap or handover message.
7. Click **Schedule**.
:::

The confirmation shows both times. Check the result in **Versions**. See *The schedule* for overlapping
campaigns and what returns when a campaign ends.

## See what was live or what comes next

You need **See the module**.

::: steps
1. Click **Versions** in the editor.
2. Check **Menu** at the top of the page.
3. In **What is live when**, follow the **Live** row across the dates.
4. Under **On a day of your choice**, enter a **Day**.
:::

The day view shows the version and bar titles with badges for a guest on the home page at the start
of that day in the shop's time zone. A change at noon appears in the timeline but can be absent from
that day's bar. Check the times in the list for changes within a day.

For a past day, the shop rebuilds that version using the current catalogue. Category names and the
contents of automatic groups can differ from what visitors saw then.

## Compare a draft or campaign with the regular menu

You need **See the module**. The preview pair needs a published regular menu.

::: steps
1. Open **Versions** for the menu.
2. Select **Drafts** for a draft or undated campaign, or **Live and coming** for a running or upcoming campaign.
3. Click **Compare** on the row.
4. Review the differences. Wait for each preview to load, then open the same submenu on each side.
:::

The comparison uses the current regular menu even during a campaign. Changing **Day** on the
Versions page leaves the comparison unchanged. Links in the two previews keep you on the page.
Click **Close** to return or **Open in the editor** to inspect the selection.

## Change campaign dates

You need **Publish and schedule**.

::: steps
1. In **Versions**, select **Live and coming**.
2. On the **Scheduled** campaign, click **Change dates**.
3. Adjust **Takes over on** and **Hands back on**, including both times.
4. Review the handover and click **Schedule**.
:::

Check the new dates in **What is live when**.

## Take a campaign off the schedule

You need **Publish and schedule**.

::: steps
1. In **Versions**, select **Live and coming**.
2. On the **Scheduled** campaign, click **Unschedule**.
3. Review what visitors will see in its place.
4. Confirm with **Unschedule** or click **Cancel**.
:::

A campaign without dates appears under **Drafts** as **Not scheduled**. Its changes are kept.

## Delete a campaign

You need **Change menus**. Only a campaign without dates can be deleted. If it has dates, first follow
*Take a campaign off the schedule*.

::: steps
1. In **Versions**, select **Drafts**.
2. On the campaign, click **Delete**.
3. Click **Delete it**.
:::

The campaign and its changes are deleted for good. The regular menu stays as it is.

## End a running campaign early

You need **Publish and schedule**.

::: steps
1. In **Versions**, select **Live and coming**.
2. On the campaign, click **End now**.
3. Review which version will appear in its place.
4. Click **End it now**.
:::

The campaign moves to **Past**. The next eligible menu takes over.

## Run a past campaign again

You need **Change menus** to copy a campaign and **Publish and schedule** to set dates.

::: steps
1. In **Versions**, select **Past**.
2. On the **Ended** campaign, click **Run again**.
3. Under **Drafts**, click **Open** on the undated copy.
4. Review its changes against the regular menu and save any edits.
5. Follow *Schedule a campaign*.
:::

The copy has its own dates. The original campaign stays in **Past**.

## Restore an earlier regular version

You need **Publish and schedule**. Restoring replaces the current draft, including unpublished edits.
Compare the draft first if you need to keep any of its changes.

::: steps
1. In **Versions**, select **Past**.
2. Find the **Replaced** regular version by number and dates.
3. Click **Restore as the draft**.
4. Check the version number and click **Restore**.
5. Open the draft and check **Placement** before publishing.
:::

The earlier contents and design become the draft. The live menu stays in place until you publish.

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
   menu. Deleting the menu also removes its versions and schedule.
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
   column. The file name comes from your shop's address.
:::

One menu ends with *“‹name›” was exported with its versions as ‹file name›.*, and **Export all** with
*‹n› menus were exported with their versions as ‹file name›.*

> [!IMPORTANT]
> Two things do not travel in the file. A live menu's unpublished draft is not exported, so publish the draft first
> if you want it in the file. The file refers to each picture by its location. Ask your developer to
> copy that picture to the other shop's media folder, or the banner arrives without its picture.

## Bring a menu in from a file

You need **Change menus**.

Use this for a file that Export wrote, in this shop or another, and for a menu your developer built for you.

::: steps
1. On the **Menus** tab, click **Import**.
2. Click **Choose a file** and pick the file. **In the file** shows the menu's name and
   identifier, how many **Versions** it has, how many items are **In the bar** and how many have a submenu, and how
   many **Links** were found in this shop.
3. For each link that leads to a category or a CMS page this shop does not have, choose **Leave the link out** or
   **Keep as an address**. The line under each choice says what it does.
4. Click **Import as a draft**.
:::

The message *“‹name›” arrived with ‹n› versions and ‹n› links. It is a draft and is not placed in any store view.*
appears. A file written by **Export all** brings every menu in it at once, with the message *‹menus›
arrived as drafts. They are not placed in any store view.* Open each imported menu and check **Placement**
and **Versions** before publishing.

If your role lacks **Publish and schedule**, campaigns arrive without their dates. The drawer names them before
you import. Ask a colleague who has that permission to set the dates in **Versions**.

A file that is not a menu export says *This is not a menu export.* and cannot be imported. See *Troubleshooting and
FAQ*.

## Show a menu somewhere other than the header

You need **Change menus**, **Publish and schedule** and access to **Widgets**. A widget shows the menu
on pages you select. A new widget menu leaves existing headers alone.

Before you start, check **In the header of each store view** on the **Menus** tab. Publishing
**Where I put it** removes this menu from every header it holds, even before you create the
widget. To keep it in those headers, use a separate menu for the widget.

::: admin-path
Content > Elements > Widgets
:::

::: steps
1. In the regular draft, open **Placement**.
2. Select **Where I put it**. Note the menu name at the top of the editor. **Widget** shows its identifier.
3. Turn on the intended **Store views**.
4. Wait for the draft to save, then click **Publish**. Review all changes and store views.
5. Read the widget notice in place of **Headers that change hands**. It means the menu takes no new headers.
6. If the placement is correct, select **Now** under **When**. This replaces any future regular publish.
7. Click **Publish now**.
:::

Once the menu is live, create the widget in the Admin.

::: steps
1. Go to **Content** > **Elements** > **Widgets** and click **Add Widget**.
2. Set **Type** to **Mega Menu** and **Design Theme** to the theme used by the target store views.
3. Click **Continue**.
4. Under **Storefront Properties**, enter a **Widget Title** to identify the widget in the Admin.
5. If **Assign to Store Views** appears, select the store views you chose in **Placement**.
6. Under **Layout Updates**, click **Add Layout Update**.
7. In **Display on**, choose the pages, for example **All Pages**. Select a **Container** for the menu.
8. Open **Widget Options**. In **Menu**, select the menu by name.
9. Click **Save**.
:::

The widget prints the menu while the menu is live and **Enabled** is **Yes** in that store view. Otherwise it
prints nothing, and the rest of the page is unaffected.

## See the menu as a visitor does

::: steps
1. Open any page of the store view in your browser.
2. Open a submenu with the button beside its title. Use Enter or Space on the keyboard.
3. Press Escape to close it. The focus returns to the button.
4. Make the browser window narrow, below the width set in **The menu is a bar from**. The bar gives way to a menu
   button.
5. Click the menu button. The menu opens as a list over the whole page. Close it with the button in its corner.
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

This setting applies to automatic groups. A direct link can still lead to the category. A tab can
also appear for it if the category is active and has something to buy in it or below it.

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
page that is disabled, or that is not in the store view.

**Keep showing it** leaves a disabled category or page in the menu under its name. A visitor who follows the link lands on
a "not found" page. A category or page that is not in the store view has no address there: an item with a title of its own
stays without a link, and one without a title is left out.

These settings apply to the whole shop.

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
3. Next to **Enabled**, clear **Use system value** (**Use Default**, in a website), then select **No**.
4. Click **Save Config**.
:::

Every store view in that scope shows its theme's own menu with the next page, and a menu placed by a widget prints
nothing. Your menus, their versions and their schedules are kept. While the module is off, the **Settings** tab
shows *Mega Menu is switched off. Every store view shows its theme’s own menu; the menus, their versions and
their schedules are kept.*

To switch it back on, select **Yes**, or select **Use system value**, and click **Save Config**.

## Find out whether the menu is keeping up with the catalogue

The menu follows what you save in the Admin by itself. Campaigns, orders, imports and changes made by other systems
need the platform's scheduled tasks. The **Settings** tab says when they last ran. You need **Change the settings**.

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Versions
:::

::: steps
1. Open the **Settings** tab and expand **Versions**.
2. Read the **Schedule** row. It says how long ago the tasks last ran, for example *Cron ran 24 seconds ago.*, and
   what switches next.
:::

A reading of more than a few minutes, or *Cron has not run yet. A campaign takes over when it does.*, means campaigns do not
switch, and the menus follow only what is changed in the Admin. Send that sentence to your developer and ask them to
check the platform's scheduled tasks.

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

## Compare clicks on menu links

You need **See the module**.

1. Open **Content** > **Elements** > **Mega Menu** > **Clicks**.
2. Choose a **Menu**, **Store view** and **Screen**. Start with **All screens**, then compare
   **Phones** with wide screens. The theme decides where the phone layout starts.
3. Choose the last 7, 30 or 90 days. The report ends yesterday in each store view's time zone.
   Until there is a whole day to report, it shows today so far.
   The comparison uses the preceding period where earlier daily totals are available.
4. In **Clicks per day**, choose **Table** to read exact figures. In **By item of the bar**,
   select a row to see the links under that item. An item's total includes clicks inside its submenu.
5. Under **Every link**, select a heading to sort. Choose **Export as CSV** to download the
   results for these filters.

Opening a submenu alone adds nothing to the count. If someone follows a link under **Bags**,
both the link and the **Bags** row reflect that visit. The total counts it once. Two visits by
the same person count twice. The report keeps no visitor history.

A link removed from today's menu can still appear in the report as a historical link.
The map uses the current menu, so its figures can be lower than the total. The first
clicks show on the day the menu goes live. If none show, see *The Clicks page shows nothing*.

## Review suggestions

You need **See the module** and **Answer suggestions**. To add a suggestion to a draft, you also need **Change menus**.

1. Open **Suggestions** and choose the menu and store view. The badge in the navigation
   counts proposals waiting across menus. The page lists active store views assigned to the
   draft. If you move a draft to another view, **Overview** still shows the published header
   in its original view until you publish the change.
2. Choose **Look again** to request a review. You can leave while it runs. Use **Check now**
   to read its progress. A review can use searches and clicks from the last 30 days, including
   today. The **Clicks** report ends yesterday, so its totals can differ.
3. Choose **Structure**, **Wording** or **Translations** to narrow the list. Each proposal
   identifies its source. Use **Preview** to compare **Now** and **As proposed**.
4. Choose **Add to the draft** or **Reject**. For a title, choose **Edit**, revise the text and
   select **Add as edited**. Use **Add all** for a group of translations only after reading them.
5. Open the draft and check the result in the editor. Publish when the menu is ready.

**Open as a draft version** puts a proposed regrouping in a separate version. The regular draft
stays as it was. If another person has changed the menu, review the new draft before applying
a suggestion. If the language or store code has changed, choose **Look again** before applying
a proposed title or translation.

The shop proposes to move a rarely used item out of the bar. It judges only an item that stood in
the bar for the whole period it counted, so an item you added last week is left alone.

The shop can suggest links without a model. Model suggestions need an installed integration,
an available model and **Use AI Models** set to **Yes**, as it is after installation. Check what
information your shop allows a model to process, and select **No** if it may not.

## Control nightly address checks

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu > Categories and Links
:::

You need **Change the settings**. The choice applies to the whole shop.

::: steps
1. Open **Settings** at **Default Config**.
2. Expand **Categories and Links**.
3. Beside **Check Addresses Outside the Shop**, clear **Use system value**.
4. Select **Every night** or **Never**. For nightly checks, set **Start At** in the default
   store's time zone. For example, enter **03:10**.
5. Click **Save Config**.
:::

With **Never**, **Checks** in the editor reports that outside addresses are not checked. You can still
review the destinations yourself.

## Refresh the cache after a change

Magento sometimes asks you to refresh its cache after you save a setting. At the top of the page, look for *One or more of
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

You need access to **User Roles**. Changes apply to everyone who has the role.

::: steps
1. Go to **System** > **Permissions** > **User Roles** and click your colleague's role.
2. Click **Role Resources**. If **Resource Access** reads **All**, the role already has every permission, and you
   are done.
3. Under **Content** > **Elements**, select **See the module** so your colleague can open the page, read the list and
   read a menu in the editor.
4. Select **Change menus** to let your colleague create, copy, rename, delete, export, import and edit
   menus. This permission also gives access to **Checks** in the editor.
5. Select **Publish and schedule** to let your colleague publish a menu or schedule a campaign.
   Select **Answer suggestions** to let them respond to proposals. Grant **Change menus** as well
   when they need to apply changes to a draft.
6. For picture selection, include **Media Gallery** under **Content** > **Elements**.
7. Under **Stores** > **Settings** > **Configuration**, select **Change the settings** for access to **Settings**.
8. Open **Role Info**.
9. In **Your Password**, enter your Admin password.
10. Click **Save Role**.
:::

Your colleague can use the actions granted to the role. Editing a campaign with dates needs both
**Change menus** and **Publish and schedule**.

# How it works

## What a menu is made of

A **part** is one entry in **Items**. An item in the bar can open a **Dropdown** of more items, a
**Panel** of columns or **Tabs**. Each tab uses the same columns for a different subcategory.
A column holds blocks such as products, a picture or a list of links.

A **category group** follows the catalogue. It supplies several entries from one row in the editor.
A category or page supplies its name in each store view unless you give the link a title of its own.

## Draft and live

The regular **draft** is your working copy. After a short pause the editor saves it automatically.
**Save draft** saves it immediately. **Preview** can show a valid edit before the save finishes.
If you leave while **Unsaved changes** is visible, you can lose work.

Publishing makes a numbered version from the saved draft. A scheduled publish keeps that version until
its time comes. Changes to the draft after scheduling need another publish to reach visitors.
One menu can hold each store view's header at a time.

## The schedule

All store views use the time zone shown in the scheduling drawer. A skipped hour when clocks
move forward is unavailable. A repeated time means its first occurrence.

A scheduled regular version takes effect at its start time. Only a future publish can be cancelled.
The shop applies the new placement and refreshes the storefront on the next run of its scheduled
tasks, normally within a minute. During that interval, **Versions** can show the new version as
live while the previous menu still occupies the header.

A **campaign** adds temporary changes to the regular menu. For example, a weekend campaign can add a
badge to **Sale**. If you publish a corrected delivery link during the weekend, the campaign picks it
up. A field the campaign changes itself keeps the campaign's value. The campaign shares the regular
menu's design and placement.

The campaign starts at its takeover time and stops at hand-back. If two campaigns overlap, the one
that started later wins. The earlier one resumes if it still has time left. When one ends at the exact
time the next begins, visitors go straight to the next campaign. Otherwise the published regular menu
returns when the last campaign ends.

## What the menu follows by itself

After publication, the menu follows these catalogue and page changes without a new publish.

- A category is renamed, moved, added or removed.
- A category runs out of stock or has something to buy again.
- A CMS page or CMS block changes.

A change you save in the Admin normally reaches the storefront within seconds. These changes wait for the shop's
scheduled tasks, usually about two minutes:

- An import, an order, or a change made by another system.
- A change of more than 100 products at once, and products changed with **Update attributes**.
- Products you assign on a category's own page.

With **Submenus** set to **When first needed**, a visitor who already opened the menu can see the old submenu for five
more minutes.

The numbers beside categories, the products of a products block and the values of filter links are worked out again
every night, at each publish, and whenever a category, a CMS page or a CMS block is saved. A price change or a
stock change that leaves every category as it was changes nothing in the menu.

Changes you make in the editor follow the publishing and campaign times described in *The schedule*.

## Categories with nothing to buy

A category counts as having nothing to buy when neither it nor anything below it lists a product a visitor can
order: a product that is enabled, that belongs to the store view's website, that is visible in the catalogue, and
that your stock calls available. A landing category that lists no products of its own stays in the menu while one of
its subcategories has something to buy.

Where the category appears depends on how you added it.

| Part of the menu | What happens |
|---|---|
| A group of categories | Skips empty categories when **Leave out categories without products** is on. |
| A tabbed submenu | Shows only active subcategories with something to buy in the category or below it. An empty set of tabs leaves the item without a submenu. |
| An item of the bar, or a link in a list of links, that leads to one | Follows **A Link to a Category Without Products** |

Table: Categories with nothing to buy

The figures behind this are counted for each store view. They follow a change as *What the menu follows by itself*
says.

## Where a setting applies

Under each setting's label the admin shows where it can be set. The label *[global]* means one value for the whole shop,
*[website]* means it can differ for each website, and *[store view]* means it can differ for each store view. To set
a value for one store view or one website, choose it in the **Scope** switcher at the top of the page, clear **Use
Website** or **Use Default** beside the setting, change it, and click **Save Config**. At **Default Config**
the checkbox reads **Use system value**.

*Screens and settings* says where each setting of Mega Menu can be set.

## How much of the menu a page carries

**Submenus** decides how much of the menu is in the page a visitor downloads.

**With the page.** Every link of every submenu is in the page. The first opening is instant, and every page is
heavier.

**When first needed.** The page carries the bar. The submenus arrive together, in one request, as soon as a visitor
heads for the menu — the pointer enters the bar, the focus enters it, the menu button is pressed, or the page has
been idle for a moment after loading.

These measurements come from a sample shop with a small menu and the built-in page cache.
More items and blocks increase the page weight with either setting.

| | With the page | When first needed |
|---|---|---|
| Extra weight of a page | about 18.5 KB | about 0.9 KB |
| Links in the page | the whole menu | the bar's links only |
| A page served from the cache | the same in both | the same in both |
| The menu's own script and styles | about 10 KB | about 10 KB |

Table: What each way of loading submenus costs

**When first needed** reduces page weight and affects both links and updates.

- **The submenus' links are not in the page.** A visitor whose browser runs no script, and a search engine that runs
  none, get the links of the bar, and in each submenu the link to its own page. **With the page** keeps every link in
  the page.
- **A request can fail,** for example on a poor connection. A submenu a visitor asked for in the phone drawer, or in a
  bar that opens on click, then opens with its title, the way back and the link to its own page. The menu asks again
  the next time the visitor heads for it.
- **A browser keeps the submenus it was answered with for five minutes.** A change inside a submenu can take that
  long to reach a visitor who already opened the menu.

Where no script opens the menu, the submenus always come with the page, whatever this setting says.

One menu can differ from the setting: open **Design** in the editor and choose under **Submenus are loaded**.

## A menu with products, and the built-in page cache

A products block prints prices, so the menu is kept for each customer group and each currency, and every page that
prints the block is tied to the products shown. A change to one of those products makes those pages be built again,
and a change that may touch every product makes every page of the store view be built again.

**If your menu holds a products block and your shop uses the built-in page cache, set Submenus to When first
needed.** Then only the submenus' own request is tied to those products, and a product change costs no page. The
**Page Cache** row on the **Settings** tab says which page cache your shop uses.

## What a visitor meets

- **On a wide screen** the menu is a bar. With **Hover**, the submenu opens after the wait set in
  **Hover Opens After**. With **Click**, the title opens the submenu and its destination moves to
  **All ‹title›** inside it.
- **From the keyboard**, each item that has a submenu carries a button named **Show ‹title› submenu** (**Hide
  ‹title› submenu** while the submenu is open). Enter or Space on it opens the submenu, and Escape closes it and
  returns the focus to the button. A click outside the menu closes it too.
- **On a narrow screen** the menu is a list in a drawer that covers the page. A tap on an item with a submenu opens
  the submenu, and the first link inside leads to the item's own page: **All ‹title›** for a category, the title alone
  for anything else. A submenu either slides to a screen of its own, with a way back, or unfolds in place, one at a
  time. A tabbed submenu becomes a plain list of links to the
  subcategories, each with its number of products.
- **Under the list in the drawer** stand **Sign in**, or **Account** for a customer who is signed in, then the languages
  and the currencies of the store, and then whatever else your theme keeps in its own drawer.
- **With the bottom bar on**, a phone shows Home, Menu, Search, Account and Bag at the foot of the screen. The bag
  carries the number of items in the visitor's cart. The checkout has no bottom bar.
- **In a browser that runs no scripts**, the menu button opens the whole list with every submenu open.
- **A visitor who asks their device for less motion** gets no animation.
- **On a product page**, on a Luma-based theme, the breadcrumbs show Home, the categories of the menu that lead to
  that product's category, and the product. Where the menu does not link to that category they show Home and the
  product.

# Screens and settings

## The Menus page

::: admin-path
Content > Elements > Mega Menu
:::

**Overview** shows the header for a store view. **Menus** lists the menus. **Versions** opens a
menu's schedule. **Suggestions** lists proposals to review. **Clicks** shows visits through links.
**Settings** opens the shop's Mega Menu configuration.

Under **Menus**, look for *‹n› menus. ‹n› live.*, or *The storefront shows the
theme’s own menu.* where no menu is live.

**A menu's row**

| Part of the row | What it shows |
|---|---|
| Name and identifier | The name you gave the menu, and the identifier worked out from it. Clicking the name, or an empty place in the row, opens the menu in the editor. |
| **Live** or **Draft** | Whether the shop is showing a published menu or the menu is still a draft. |
| **Scheduled** | The scheduled version is waiting for the storefront update. The top-level titles can stay the same when only the submenu changes. |
| **Mega Menu off** | The theme supplies the header. The store keeps the menu assignment and its publishing schedule. |
| **Not shown** | The menu is published, and no store view shows it. The line below says why, such as *It is placed in no store view.* |
| `N changes not published` | How far the draft is ahead of what is live. A menu whose header another menu took counts that as one change. Publishing it takes the header back. |
| `N checks to look at` | What the checks found in the draft: open the menu to see each. **‹n› links fail the check** counts links alone, and **Could not be checked** means the draft could not be read. |
| **Being drafted…** | AI Models is asked for a first draft. Then the row says *The draft by AI Models waits in Suggestions.*, or *AI Models could not draft it.* with **Ask again**. |
| Where it is placed | **Header** or **Placed by a widget**, then the store views it serves and their theme, or **no store view yet** where it serves none. |
| The bar | The titles of the bar, joined by " · ", or **Empty**. |
| What is live | **Never published**, **Live since ‹date›** or **Live: ‹campaign›, since ‹date›**. |
| What comes next | **Next: …**, **Nothing scheduled**, **Will take over the header in ‹store views› when published**, **Not placed yet** or **Not placed in any store view**. |
| Last change | *changed ‹date› by ‹person›*. |
| **More for ‹name›** | **Duplicate**, **Rename**, **Export** and **Delete**. |

Table: A row of the Menus list

For a published menu, the bar shows the copy written for the store view. A pending update can
appear alongside that copy. For an unpublished menu, the bar previews the draft.

A shop with no menu shows **No menu yet**, with **Start from the catalogue** and **Other ways
to start**. A list that could not be loaded says **The menus could not be loaded**.

**The header of the page** holds **New menu** and **Import**.

**The side column**

| Panel | What it holds |
|---|---|
| **In the header of each store view** | Each store view and the menu its header shows, or **The theme’s own menu**. It also says when Mega Menu is switched off there, or the store view is disabled. The note reads *One menu per place in a store view. Publishing a second one for the same header takes the first one's place there.* |
| **Coming up** | What is scheduled for the menus visitors are or will be shown, or **Nothing is scheduled.** |
| **Move a menu between shops** | What Export writes, and the button **Export all**. |

Table: The side column of the Menus tab

**The New menu drawer**

| Field | What it is |
|---|---|
| **Name** | Only visible in the Admin. The help text shows the identifier worked out from the name. |
| **Where** | **The header** — in place of the theme's own category menu, on wide screens and in the phone drawer. **Where I put it** uses a widget and leaves the header in place. |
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
| A yellow note | The campaigns that arrive without their dates, because your role may not publish. |
| **Import as a draft**, **Cancel** | Run the import, or leave the drawer. |

Table: The Import drawer

If the drawer refuses the file, it shows **This is not a menu export.**, **This export cannot be
imported.** or **This file is too large.** Nothing is changed in any of those cases.

## Overview

| Part of the page | What it shows |
|---|---|
| **Store view** | The store view the page tells of. With many store views it is a list. |
| **What visitors get now** | The menu of the store view, as it is. Point at it to open a submenu. The line above says which version it is and since when, and the line below counts its items and links. |
| **Needs a look** or **On your desk** | What waits for you, from the checks, the schedule, the draft and the suggestions. Each row leads to its place. |
| **Clicks in the menu, last 30 days** | All clicks, the most used item and the share of phones, against the 30 days before. |
| **Next** | What takes over next, and when the regular menu is back. **All versions** opens the schedule. |
| **Store views** | What the header of each store view shows. |
| **As it is set up** | The main settings. **Settings** opens them. |

Table: The Overview page

## Suggestions

| Control | What it does |
|---|---|
| **Kind** | Narrows the list to **Structure**, **Wording** or **Translations**. |
| **Look again** | Asks for a review. **Check now** reads how far it is. |
| **Add to the draft**, **Reject** | Answer a suggestion. A rejected one comes back only when what it rests on changes. |
| **Edit**, **Add as edited** | Change a proposed title before it goes into the draft. |
| **Open as a draft version** | Put a regrouping in a version of its own beside the draft. |
| **Add all ‹n›** | Add a whole group of translations. |
| **Preview** | **Now** and **As proposed**, side by side. |
| **Open the draft** | Open the editor where the suggestion went. |

Table: The Suggestions page

## Clicks

| Control or figure | What it shows |
|---|---|
| **Days**, **Screen**, **Menu**, **Store view** | Which clicks the page counts. Everything below follows them. |
| **Clicks in the menu** | All clicks of the period, against as many days before. |
| **Submenus opened** | How often a submenu was opened, and how many openings ended in a click inside. |
| **Share of clicks on phones** | Clicks on a screen narrower than the theme's breakpoint. |
| **Least used in the bar** | The item with the fewest clicks on it and under it. |
| **Clicks per day** | A **Chart** or a **Table**, with the version live on each day. |
| **By item of the bar** | Clicks on each item and everything under it. A row opens the item on the menu below. |
| **On the menu itself** | The menu with the clicks on each link. |
| **Every link** | Each link with its place, clicks and share. A heading sorts. |
| **Export as CSV** | The links and days for the filters set above. |

Table: The Clicks page

## The editor

The menu name heads the page. **Versions** opens the history and schedule for this menu.

| Control | What it shows or changes |
|---|---|
| **Unsaved changes** | Work still to be saved. **Publish** and **Schedule** wait for a saved version. |
| **Save draft**, **Publish** | Save the regular draft immediately or review it for publication. The regular draft also saves automatically. |
| **Ask for publishing** | In place of **Publish** for a role that may change menus and not publish them. **Take the request back** withdraws the request. |
| **Save**, **Schedule** | Save a campaign explicitly or set its dates. |
| **Version** | **First draft** before publication, then **Regular menu: draft**. Campaigns show their name and start date or **no dates yet**. **New campaign…** starts from a saved regular draft. |
| Status | **Not published yet**, a count of unpublished changes or **Same as live** for the regular draft. **No dates yet** or **Scheduled** with dates for a campaign. The accompanying line gives the timing. |
| **Store view** | Choose among the menu's assigned views. With no assignment, only the default view is available. The choice controls titles, catalogue names, search, preview and screens. |
| **Items**, **Design**, **Placement** | The parts of the menu, their appearance and where the menu appears. Changing tabs keeps the selection. |

Table: Editor header and tabs

The editor counts a move and a title change separately. If you move an item and rename it,
the list of changes in **Publish** shows two entries.

### Items and the selected part

The **Items** list shows how many entries are in the bar and how many take their names from the
catalogue. The first bar item with a submenu starts expanded. If there are no submenus, the
first category group in the bar starts expanded. Use the arrow beside a row to show or hide its contents.

A column's row lists its block titles in the selected store view. A block without a title shows
its kind. An empty column reads **Empty column**. The width beside the name follows the selected
screen. When you select the column, the heading reads **Column, ‹n› of 12**.

The marks beside a row identify its submenu, own design, display rule, missing translation,
hidden screen or check result. The preview mark identifies the part shown. The path above a
selected part gives its parents.

| Control | Choices and effect |
|---|---|
| **Add** | Opens **Add to the bar**. **Of your own** includes **An address**, **A title without a link** and **A category group**. Catalogue rows show names and paths. **Show more** extends the search results. |
| **Actions for ‹name›** | **Move up**, **Move down**, **Duplicate**, an action to add inside the part where possible, and **Delete**. |
| **Title** | A link can follow its category or page. A title of your own can vary by store view. An address starts as **New link**. |
| **Leads to** | **A category**, **A CMS page**, **An address** or, for an item in the bar, **Nowhere: it only opens its submenu**. Every other item or link needs a destination. |
| **Address** | Up to 2,000 characters. Use `http://` or `https://` with a host, a shop path starting with one `/`, a page anchor starting with `#`, an email link starting with `mailto:` or a phone link starting with `tel:`. |
| **Kind** | **None**, **Dropdown**, **Panel** or **Tabs**. Dropdowns go three levels deep, including the first one from the bar. Only a bar item can open a panel or tabs. For an item under another one, it is under **More settings**. |
| **One tab for each subcategory of** | Each active child category with something to buy in it or below it gets a tab. **Include in Menu** does not control tabs. Open a column in **Items** to edit the shared layout. |
| **Width of what opens** | Under **More settings**, **The whole page** widens **Panel** and **Tabs**. It has no effect on a **Dropdown**. **Not set** appears only before you choose a width. You cannot select it again to reset the width. |
| **Highlight**, **Badge** | Highlight starts off. The item badge starts empty and holds up to 12 characters. For an item under another one, both are under **More settings**. |
| **Shown**, **Shown on** | A rule limits the visits that qualify. Screen choices control visibility at each width, initially on. |
| **Its own design** | Lists the part's exceptions to the menu defaults and opens **Design**. |

Table: Items and links

### Category groups

| Field | Choices and effect |
|---|---|
| **Subcategories of** | A category that has subcategories, **The catalogue’s top level** outside a column or, in a tabbed panel, **The open tab’s category**. A new bar group starts at the top level. |
| **Order** | **As in the catalogue** by default, **A to Z** or **Most products**. |
| **Levels** | **One** lists children. **Two** includes their subcategories. A group added to the bar starts at one level. A menu started from the catalogue uses two. |
| **Shown as** in a column | **Links** by default, **With counts** or **Picture tiles** using each category's picture. |
| **Leave out categories without products** | Skips categories with nothing to buy below them or in them. On in a new group. |
| **End with a link to the whole category** | Adds a final link to the parent category in a column. |
| **In it now** | Titles, badges, product counts and reasons for omissions. A name edited here affects only this group. |
| **More settings** | **Leave out the categories the bar links to** avoids duplicates. **At most this many** limits the list to 1 through 50. Blank or 0 leaves it unlimited. |

Table: Group settings

A column group has a **Heading** and offers **Levels** under **More settings**. A group with an empty
**Heading** shows none in the menu. In **Items** it reads **Subcategories of ‹category›**. Outside a column,
**More settings** also lists **Heading**, **Show a link to the category itself**, **Shown as** and
**Show the number of products**. Use a column for a heading, picture tiles or a final link to the parent.

### Columns and blocks

**Width and visibility, by screen** lists **Phones** first, then the theme's bar screens.
A new column takes the space left in its row, at least **2 of 12**. Each bar width can use 1 to 12 spaces or inherit the previous
width. **Shown** controls each row independently. The grid counts visible columns for the selected bar
screen. With **Phone** selected, the grid describes the first bar screen. The phone preview shows the stack.

| Block | Fields and effect |
|---|---|
| **Category group** | A group that follows the catalogue. See *Category groups*. |
| **Links** | **Heading** and a list of destinations. **Add a link to** lists categories and pages. Selecting a link opens its title, destination and badge. |
| **Filter links** | **Heading**, **Attribute**, **In the category** and **Shown as**. **Links**, **With counts** and **Swatches** change the display. **Values now** lists values found on products in that category. |
| **Products** | **Heading**, **Which**, **From the category** and **How many**. Choose 1 to 4 products. The default is two **Best sellers**. **Right now** lists matches. |
| **Banner** | **Picture, from the media gallery**, **Alternative text**, **Small heading**, **Heading**, **Button** and **Leads to**. Open **More settings** for **Width**, **Height** and **Tone**. |
| **CMS block** | **Block** lists titles with identifiers. Under **More settings**, **Heading** provides a title above the content. |

Table: Add a block

In a tabbed panel, a new **Products** block follows the open tab. To choose another category, open **More settings**.
A category group, products or filter links that follow the open tab also have **Open tab** there when there are several
tabs. It chooses the tab you are checking and does not change the menu.

**Filter links** needs a category page and a filterable attribute with a single choice, multiple
choices or a yes/no value. If an earlier choice is missing, select an available attribute and check
**Values now**. A new filter or CMS block can start with the first available choice.

Check **From the category** on a new products block. It uses the parent item's category or the open
tab's category when available. Otherwise it starts with the first category that has subcategories. For a landing category that lists no products of
its own, the block takes the products of the categories below it.

**Newest first** gives priority to products marked as new. **On sale** uses a special price in effect.
**Best sellers** uses the quantity ordered over the last 30 days.

A banner starts at 280 pixels wide. **Choose another** keeps the display width and recalculates
the height. Each side can be 1 to 2000 pixels. **Tone** defaults to **Light text on a dark picture**.
The other choice is **Dark text on a light picture**.

### Display rules

**Shown** starts at **Always, to everyone**. **Add a rule** and **Change the rule** open the drawer
**When “‹name›” is shown**. Under **Show only when**, each condition has a **Field**, **Operator** and
**Value**.

| Field | Comparisons |
|---|---|
| **Customer group**, **Page type**, **CMS page** | **is**, **is not**, **is one of**, **is not one of**. A page type covers a class of pages. A CMS page identifies a particular page. |
| **Category page** | **is one of**, **is not one of**. Select one category or several. |
| **Date** | **is**, **is on or after**, **is on or before**, **is after**, **is before**. The two comparisons with “on or” include the selected day. |

Table: Display conditions

Use **Add condition** to add a row and **Add group** to nest conditions. **ALL** requires every
condition to match. **ANY** needs one match. For example, use **ALL** for a customer group and
the start and end dates of a sale. Nest **ANY** inside it to show the offer on either of two pages.

**Expression preview** shows the rule in words. **Who sees it** shows the result by customer group
and date. **On which page** changes the page used to evaluate a page condition.

Check **Who sees it** before you click **Apply**. If no complete condition remains, the message reads
*No rule: everyone sees it.* Clicking **Apply** then removes the existing restriction.
Click **Cancel** to keep the previous rule or **Remove the rule** to clear it.

### Design of the menu

The regular menu provides the defaults. **Design** and **Placement** are read-only in a campaign.

| Section | Fields and choices |
|---|---|
| **The bar** | **The menu is a bar from** starts at the theme's own breakpoint. The choices depend on the theme. Below the chosen width the menu uses its phone layout. |
| **Alignment**, **Letters** | **Centred** or **Left**, **Capitals** or **As typed**. The defaults are **Centred** and **Capitals**. |
| **Accent** | **Colour of highlighted titles and badges** uses the theme's accent until you select a color or enter a six-digit color after `#`. A blank value uses the theme again. |
| **Opening** | **A submenu opens on** defaults to **Hover**. **Click** moves the item's link inside its submenu. **It appears with** offers **A fade** by default, **A short rise** or **No animation**. |
| **Phones** | Under **A submenu**, **Slides to its own screen** is the default. **Opens in place** expands entries in the drawer. **Bottom bar** starts off and adds phone shortcuts when on. |
| **Weight** | **Submenus are loaded** and **Pictures in a panel are loaded** follow the shop settings until set for this menu. The choices are **With the page** and **When first needed** for submenus, **When it first opens** and **With the page** for pictures. |

Table: Menu design

### Design of a part

Each part starts with the menu and theme defaults. **Remove its own design** clears its own settings.

| Part | Settings |
|---|---|
| Bar or dropdown entry | **Title** uses **The menu’s**, **Accent** or **Its own**. The color fields include **On hover**, **Background** and **Background on hover**. **Typography** controls **Size**, **Weight** and **Letters**. **Spacing and shape** includes **Padding at the sides** and **Corners**. |
| Item decoration | **Beside the title** offers **Nothing**, **An icon** or **A picture**. **Where** puts it **Before the title** or **Above it**. **Its panel** controls **Background**, **Padding at the sides** and **Between the columns** for a panel. |
| Icon | Sixteen icons, and **All icons** with the sets **Material Symbols**, **Material Symbols, filled** and **Lucide**. |
| Column | **Background**, **Padding**, **Between its blocks**, **Corners** and **A line before it**. |
| Block | Depending on the block, **Heading** and **Links** have their own text settings. **Box** changes **Background**, **Padding**, **Corners** and **A line above it**. A banner offers only **Corners**. |

Table: Design choices by part

**Size** offers 12, 13, 14, 15, 16, 18 and 20 pixels. **Weight** offers **Regular**, **Semibold**
and **Bold**. Padding and gaps offer 0, 4, 8, 12, 16, 24 and 32 pixels. **Corners** offers **Square**,
**Soft** and **Round**.

### Placement

**Where** offers **The header** or **Where I put it**. The latter shows **Widget** with the menu's
identifier. **Store views** lists the theme and placement for each view. A header needs at least one
store view. **Store view** at the top changes the view you work in. Publishing a switch to
**Where I put it** releases every header the menu holds.

### Preview

| Control | Effect |
|---|---|
| **View as** | A dated campaign defaults to its start date. If you change **Customer group**, **Page** or **Day**, switching versions keeps your choices. **Reset** restores the guest (**NOT LOGGED IN**), **Home page** and the store's current date. |
| **Page** | The home page, products, search results, cart or customer account, plus available category and CMS pages from the menu and its rules. The choice tests display rules in the header. |
| **Edit** | The starting mode. Selecting a part opens its settings, or its own design in **Design**. Selecting a part from **Placement** returns to **Items**. |
| **Try it** | Open and close menus with the pointer, keyboard or touch. Neither preview mode follows links. |
| **Screen** | **Phone** shows the open drawer below the first bar width. Each named screen applies from the width shown up to the next one. The preview shows its width and scale. |

Table: Preview controls

### Checks under the preview

You need **Change menus** to see **Checks**. The count below **Preview** includes errors and warnings.
Marks in **Items** help locate affected parts. When checks fail, expand the error count in the
publishing drawer for details. Warnings stay below **Preview**. Neither prevents publication.

| Finding | What to check |
|---|---|
| A category or CMS page is switched off | **Open it** shows the link. The shop setting for unavailable links decides whether visitors still see it. |
| **“‹name›” leads to a category without products** | The link is left out until something can be bought there, unless **A Link to a Category Without Products** keeps it. **Open it** shows the link. |
| **The address of “‹name›” is not typed yet** | Visitors see the title, and it leads nowhere. **Open it** leads to **Address**. |
| *“‹name›” has not been checked yet* | There is no result or check time yet. Open the address in a separate tab and verify the destination before publishing. |
| *“‹name›” is not checked* | Nightly checks are off. Verify the destination yourself before publishing. |
| An outside address returned an error, did not answer or could not be checked | **Open it** shows the part. Under **Address**, look for the last check time in UTC and the response for that exact address. After editing the address, test it in a separate tab. |
| **The bar wraps to a second line in ‹store view›** | **View as ‹group› in ‹store view›** shows the narrowest bar screen for that visit. Shorter titles or fewer bar items free up space. A missing font or an estimate of available space makes the measurement approximate. |
| A banner has no alternative text | **Write it** takes you to **Alternative text** for the banner. |
| Untranslated titles | **Show them** switches to the affected store view. Marked titles use the default wording. Regional variants of the default language need no translation. Category and page names come from the catalogue. |
| The heaviest panel | The check gives the number of pictures, about how much a visitor downloads for them, and the number of links. When the title ends with *for each tab*, the figures are for the tab that downloads the most. Above 250 KB, use smaller pictures or take some out. **Open Design** leads to the loading choice under **Weight**: with **When it first opens**, a panel with tabs loads one tab at a time. |
| **No visitor can ever see “‹name›”** | **Open it** leads to the part with conflicting conditions. The rule summary also counts how many different menus the groups and pages need. |
| Low contrast | The target is 4.5 to 1. **Open Design** leads to the menu accent. **Open its design** leads to a part's colors. |
| A submenu has no button | **Open it** identifies the item. Check that the submenu opens by keyboard and touch in **Try it**. |

Table: Findings and their actions

The heaviest panel is found among all store views, and the figures are those of the store view where it is
heaviest. Banners, category tiles with a picture, products, picture swatches of filter links and pictures beside
the titles of a dropdown count. Pictures inside CMS content do not. A picture shown twice in a tab counts once.
When pictures load with the page, the figures are for the whole panel with all its tabs.

The number of links is for the whole panel with all its tabs. Each link counts where it appears. The total
excludes the bar item, plain labels and links inside products or CMS content. A panel without links has no
sentence about them.

Pictures and links count before display rules apply. A panel with parts for different customer groups can
therefore show more than any one visitor downloads.

## The Versions page

**Menu** selects the history to show. The line beside it names what is live and when it changes.
**Open the editor** returns to this menu. The **Versions** tab without a menu opens the first menu by
name. With no menus it returns to **Menus**.

In **What is live when**, follow **Live** above the regular menu and campaign dates.
The list shows dates, changes and how many versions the shop keeps. **All** shows every row.

| Filter and row | Available actions with the required permissions |
|---|---|
| **Live and coming** — regular menu | **Edit** or **Edit the draft** opens the working copy. A future regular version offers **Cancel scheduled publish**. |
| **Live and coming** — scheduled campaign | **Open**, **Compare**, **Change dates**, **Unschedule**. |
| **Live and coming** — running campaign | **Compare**, **End now**. **Waiting** means the campaign's dates include this time but another version is showing. |
| **Drafts** — regular draft | **Open**, **Compare** once the menu is published, **Publish**. To review a change to **Placement** alone, click **Compare**, then **Open in the editor** and **Publish**. |
| **Drafts** — campaign without dates | **Open**, **Compare**, **Schedule**, **Delete**. |
| **Past** — regular version | **Restore as the draft** replaces the working copy. |
| **Past** — campaign | **Run again** makes an undated copy. |

Table: Versions by status

**On a day of your choice** uses the menu's first store view, or the shop default for an unplaced menu.
The selected version uses the current catalogue, even for past dates. Before the first publication
the result is **Not published yet**.

**Compare** shows the current regular menu beside a draft or campaign for a guest on the home page.
Both previews use the campaign's takeover day or, for a draft or undated campaign, the current day.
**How versions work** explains the schedule.

## The Settings tab

::: admin-path
Stores > Settings > Configuration > Hryvinskyi Extensions > Mega Menu
:::

The groups are **General**, **Categories and Links**, **Loading**, **Clicks**, **Versions**,
**Suggestions** and **Developer**.

**General**

The group's own line reads *Menus are built in Content › Elements › Mega Menu. This page holds what applies to all
of them.*

| Setting | What it does | Options | After installation | Where it applies |
|---|---|---|---|---|
| **Enabled** | **No** puts the theme’s own menu back in this scope with the next page. Menus, versions and schedules are kept as they are. | **Yes**, **No** | **Yes** | Whole shop, or one website |
| **Theme** | Read-only. The theme and menu script for each group of store views. | — | — | Shown in every scope |
| **Breakpoints** | Read-only. Named screen widths and the width where the bar starts. | — | — | Shown in every scope |
| **Open and Close With** | Which small script opens and closes the menu. Change it only for a theme the module does not recognise. With **None** the menu still opens on hover and on focus, without any script. | **What the theme uses (detected)**, **RequireJS (Luma)**, **None**, and one entry for each other theme kind installed | **What the theme uses (detected)** | Whole shop, one website, or one store view |

Table: General

> [!CAUTION]
> **None** starts no script at all. On a phone the menu then opens as one long list with every submenu open, the bag in
> the bottom bar carries no number, and a visitor who uses a screen reader may not reach the menu. Choose **None** only
> when your developer starts the menu's script another way.

**Categories and Links**

Every setting in this group applies to the whole shop.

| Setting | What it does | Options | After installation |
|---|---|---|---|
| **Respect “Include in Menu”** | A category with **Include in Menu** set to **No** is left out of every group of categories, as it is left out of the theme's own menu. An item that links to it directly is still shown. | **Yes**, **No** | **Yes** |
| **A Link to Something That Is Switched Off** | A category or CMS page that is disabled, or not in the store view. Leaving the link out means no visitor lands on "not found". | **Leave it out until it is back**, **Keep showing it** | **Leave it out until it is back** |
| **A Link to a Category Without Products** | An item or a link that leads straight to a category in which, and below which, nothing can be bought. A group of categories has its own switch, and tabs always leave such categories out. | **Leave it out until it has products**, **Keep showing it** | **Leave it out until it has products** |
| **Check Addresses Outside the Shop** | Checks links and reports failures in the editor. A failure leaves the link in place. | **Every night**, **Never** | **Every night** |
| **Start At** | Checks begin on the first scheduled run at or after this local time. | **00:00** through **23:59** | **03:10** |

Table: Categories and Links

**Loading**

The group's own line reads *How much of a menu a page carries, and when the rest arrives.*

| Setting | What it does | Options | After installation | Where it applies |
|---|---|---|---|---|
| **Pictures in a Panel** | When a panel's pictures are asked for. Loading with the page makes the first opening instant and every page heavier. | **Load when the panel first opens**, **Load with the page** | **Load when the panel first opens** | Whole shop, one website, or one store view |
| **Submenus** | How much of the menu a page carries. See *How much of the menu a page carries*. | **With the page**, **When first needed** | **With the page** | Whole shop, one website, or one store view |
| **Hover Opens After** | Delay of 0 to 1000 milliseconds to avoid opening a menu as the pointer crosses the bar. | A whole number | 150 | Whole shop, one website, or one store view |
| **Page Cache** | Read-only. Which page cache your shop uses, and what a publish has to build again. | — | — | Whole shop |

Table: Loading

To override picture loading for one menu, open **Design** and look under **Weight**.

**Versions**

Both settings apply to the whole shop.

If a scheduled version is live but the previous menu still holds the header, check **Schedule**
to see when the shop last ran its scheduled tasks. Allow one run after the start time for the
new placement to take effect.

Reopen the editor to see the added views in **Store view**. Avoid publishing again just to
refresh the list. A second publish can include draft changes made since you set the schedule.

| Setting | What it does | Options | After installation |
|---|---|---|---|
| **Keep Published Versions** | How many published versions of each menu are kept. A version that is live or scheduled is never removed, whatever is set here. | **The last 10 of each menu**, **The last 25 of each menu**, **All** | **The last 25 of each menu** |
| **Schedule** | Read-only. How long ago the platform's scheduled tasks ran, and what switches next. | — | — |

Table: Versions

**Developer**

| Setting | What it does | Options | After installation |
|---|---|---|---|
| **Log Publishing and Switching** | **Yes** records each publish and scheduled switch across the whole shop for your developer. | **Yes**, **No** | **No** |

Table: Developer

**Outline the Parts of the Menu on the Storefront** is off by default. It shows part identifiers
and matched rules to developers at addresses allowed under **Advanced** > **Developer**.

**Clicks**

Set these options for the whole shop or a website. Retention applies to the whole shop.

| Setting | What it does | Default |
|---|---|---|
| **Count Clicks** | Keeps daily totals by link and screen size. Switching it off leaves earlier totals subject to retention. | **Yes** |
| **Count Only With Consent for Statistics** | With an active consent integration, both local counting and event delivery wait for consent. Without one, all eligible clicks qualify. Shown only while **Count Clicks** is **Yes**. | **Yes** |
| **Also Send to the Data Layer** | Sends a menu event through the optional integration. It works, and is shown, only while **Count Clicks** is **Yes**. | **Yes** |
| **Keep Daily Totals For** | Choose **13 months**, **25 months** or **For good**. The nightly cleanup removes older days. | **25 months** |

Table: Click settings

**Suggestions**

These choices apply to the whole shop.

| Setting | What it does | Default |
|---|---|---|
| **Look for Suggestions** | Choose **Every night**, **Only when asked** or **Never**. Choosing **Never** also stops new model requests. | **Every night** |
| **Use AI Models** | Allows proposals from a configured model. **AI Models** shows available provider and budget details. | **Yes** |
| **Monthly Budget** | What Mega Menu may spend on suggestions in a calendar month (UTC), in US dollars, such as 2 or 12.50. Empty leaves only the budget set in AI Models. Shown when the AI integration is installed and **Use AI Models** is **Yes**. | Empty |
| **Translate Titles** | Proposes missing titles in other store views when model suggestions are enabled. | **Yes** |
| **Propose Wording and Regrouping** | Allows shorter titles and alternative ways to group a panel when model suggestions are enabled. | **Yes** |

Table: Suggestion settings

## Permissions

The module adds these entries to the **Role Resources** tree of user roles.

| Entry | Lets a colleague |
|---|---|
| **Content** > **Elements** > **See the module** | Open **Overview**, **Menus**, the editor, **Versions**, **Suggestions** and **Clicks**. Preview drafts and compare versions. |
| **Answer suggestions** (below **See the module**) | Request a review and respond to proposals. Grant **Change menus** for draft edits. |
| **Change menus** (below **See the module**) | Manage menus and files, edit drafts, ask for publishing, see **Checks**, create, save and delete campaigns without dates, and run a campaign again. |
| **Publish and schedule** (below **See the module**) | Publish, cancel a future publish, restore an earlier version as the draft, schedule or unschedule a campaign, change dates and end a campaign. Saving a dated campaign's content also needs **Change menus**. |
| **Stores** > **Settings** > **Configuration** > **Change the settings** | Open the section **Mega Menu** of the configuration, and the **Settings** tab of the page. |

Table: Permissions of Mega Menu

# Troubleshooting and FAQ

## The storefront still shows the theme's own menu

Check these settings in order.

1. Check the menu's row in **Menus**. For a draft, check **Versions** for a pending publish or see *Publish a menu now*.
2. Check **In the header of each store view**. If your menu is missing, see *Place a menu in a header*.
3. On the **Settings** tab, with that store view's website chosen in the **Scope** switcher, **Enabled** is
   **Yes**. (**Enabled** is set for the whole shop or for one website, so it is not shown at a store view.)
4. If you had that page open before the publish, reload it.

## Mega Menu is switched off

The **Settings** tab says *Mega Menu is switched off. Every store view shows its theme’s own menu; the menus,
their versions and their schedules are kept.* (or "of this website", at a website). Set **Enabled** to **Yes** as in
*Switch the mega menu off*.

## A category that has nothing to buy is still in the menu

When the last product was sold or changed by an import, the menu follows within two runs of the platform's scheduled
tasks. Read the **Schedule** row on the **Settings** tab. If the tasks have not run for a long time, send that
sentence to your developer. If they are running, check that **A Link to a Category Without Products** is **Leave it out until it has products**. For a
category shown by a group, open the menu in the editor, select the group and turn on
**Leave out categories without products**. Then publish the menu.

## A category is in the menu but should not be there at all

A category with **Include in Menu** set to **No** is left out of every group of categories while **Respect
“Include in Menu”** is **Yes**. A direct link to that category stays visible. In **Items**, change **Leads to** or use **Delete** on the item's row.
Publish the corrected draft.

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
| **This is not a menu export.** | The file is not one Export wrote. A menu from another module or another shop system has to be built here. Start from the catalogue and finish in the editor. |
| **This export cannot be imported.** | The file has a fault, and the message names where. Export it again from the other shop, or send the file and the message to your developer. For an icon or an icon set your shop does not have, first select another icon in the other shop, in the menu and its campaigns. Publish the menu if it is live there. |
| **This file is too large.** | The message says the largest size a menu export may have. Ask the other shop to export one menu at a time instead of all of them. |

Table: Messages of the Import drawer

Nothing is changed in any of these cases.

## An imported banner has no picture

A banner's picture is named by its place in the media folder and does not travel in the export file. Ask your
developer to copy that picture from the other shop's media folder.

## A menu I exported is missing my latest changes

A live menu's unpublished draft stays out of the export. If the draft is ready for visitors, publish it
and export again.

## Hover Opens After is not saved

The field says *Enter a whole number of milliseconds from 0 to 1000.* Enter a whole number in that range.

## On a phone the menu is one long list

The menu opens with every submenu open and no way back. This is how **Open and Close With** set to **None** works, and
how the menu works in a browser that runs no scripts. Set it to **What the theme uses (detected)**. If your shop needs
**None**, ask your developer how the menu's script is started instead.

## On a phone the menu button does nothing

The menu's script did not start. Tell your developer, and name the page and the browser you saw it in.

## The menu does not open on a Hyvä theme

The menu needs the Hyvä part of the module installed. Without it the module treats the store view as any other
theme and its script never starts. Ask your developer to install that part and to try the menu on a copy of the shop
first.

## The header is wide, but the menu is behind a button

The menu becomes a bar at the width set in **The menu is a bar from**. A Luma-based header changes to its wide
layout at 768 pixels. If the menu's width is larger, the header shows the menu button up to that width. To
have the bar as soon as the header is wide, select the theme's starting width in **Design**. Preview both
screens before publishing.

## The Mega Menu entry or a button is missing

Each part of the page needs a permission in the role of your admin account.

| Missing | Permission the role needs |
|---|---|
| **Mega Menu** in **Content** > **Elements** | **Content** > **Elements** > **See the module** |
| **New menu**, **Import**, **Export all**, and the actions of **More for ‹name›** | **Change menus** |
| **Add**, **Save draft**, **New campaign…** on a saved regular draft | **Change menus** |
| **Checks** under **Preview** and the check summary in the editor's publishing drawer | **Change menus** |
| **Publish**, **Schedule**, **Change dates**, **Unschedule**, **End now** | **Publish and schedule** |
| **Save** for a campaign with dates | **Change menus** and **Publish and schedule** |
| **Choose a picture** | **Media Gallery** and permission to edit the part |
| The **Settings** tab, and **Mega Menu** in the configuration | **Stores** > **Settings** > **Configuration** > **Change the settings** |

Table: Permissions behind the page

Ask an administrator to add the permission to your role, as in *Let a colleague work on the menus*.

## Someone else has saved this menu

The editor stops saving when the menu has changed since you opened it. A campaign save can also
stop if another regular version went live while you worked. Before the first publication, another
save of the regular draft can have the same effect.

1. Make a note of your unsaved edits before you reload. Reloading discards them.
2. Click **Read the menu again**.
3. Check **Version** and review the latest menu. For a campaign, check its dates and compare it
   with the regular menu before reapplying your edits.

In **Versions**, *Someone else saved this version. Reload the page before trying again.* means you
need to refresh and review the dates or draft before confirming the action again.

## The draft is incomplete

*Not saved: the menu is not complete at ‹place›.* means a part needs attention. In a location like
`kids[0].kids[1]`, count from zero at each level. This example means the second part inside the first
bar entry.

1. In **Items**, expand the parent rows and select the affected part.
2. Complete any field marked **Required**. The last word of the message helps identify the field.
3. Let the regular draft save. For a campaign, check its dates before you click **Save**.

| Last word | Where to look |
|---|---|
| `link`, `u`, `id` | Check **Leads to** and its category, page or **Address**. Use up to 2,000 characters starting with `http://`, `https://`, a single `/`, `#`, `mailto:` or `tel:`. |
| `root`, `src` | **Subcategories of**, **One tab for each subcategory of** or **Which** for products. |
| `cat`, `n` | **From the category**, **In the category** or **How many**. |
| `attr`, `ident` | **Attribute** for filter links or **Block** for a CMS block. |
| `img`, `file`, `h` | The banner picture or its **Height** under **More settings**. |
| `w` | The column's **Width**, the banner's **Width** under **More settings**, or **Width of what opens** for a panel or tabs. |
| `badge` | **Badge**. Use up to 12 characters on a bar item. |

Table: Finding a field from the save message

*Fill in the rest to apply it.* means the previous destination still applies. Complete the selection
and verify **Leads to**.

## The draft could not be saved

1. Keep the editor open. Check the connection to your shop.
2. Click **Try again** if offered. **Dismiss** hides the message and leaves the changes unsaved.
3. If *The design is not saved* appears, correct the marked value. Color values need six digits or
   letters from A to F after `#`.
4. For *The placement is not saved*, check **Placement**. A menu in **The header** needs a store view.
5. Check that **Unsaved changes** disappears. If the problem persists, send the menu name and message
   to your developer.

## The preview does not show my change

1. Wait for **Updating the preview…** to finish. If *The preview could not be updated* appears, correct
   the named field. A failed update can leave the earlier preview visible until the next valid edit.
2. Check **Version**, **Store view** and **Screen**. In **Items**, look for **Not shown on this screen**
   and check **Shown on** or the column's **Shown** switch.
3. Check **View as**. For *Not in the preview*, use the suggested **View as ‹group›** when available,
   or change the page and day. If the visit fails to load, the previous preview can remain visible.
   Click **Reset** to return to a guest on the home page, then choose the visit again.
4. For *Left out: nothing can be bought in it.*, check the category and its products. For *Not in the
   preview: its rule is not met for ‹group› today.*, review **Who sees it**.
5. If the preview is frozen, resolve the save message before reloading. A reload loses unsaved work.
6. If a read-only campaign preview is unavailable, reopen the campaign in **Version**. If a regular
   menu is live, you can also use **Compare** in **Versions**.

If the menu is switched off, check **Enabled** for the website. For *The storefront did not show the
preview here* or *The preview is not available in this shop*, ask your developer to check the Admin
and storefront addresses and preview setup. Include the store view and the exact message.

## A check or rule does not update

1. For *The checks could not be completed*, wait for the next preview update after an edit.
2. For *The rule editor could not be loaded*, close and reopen the rule drawer.
3. For *Who sees it could not be worked out*, change the rule or **On which page** to retry.
4. For *Nobody matches*, check dates and conflicting **ALL** conditions. Try another page before
   removing a page condition.

## The picture does not appear

1. For *The media gallery did not open*, check your **Media Gallery** access.
2. For *This file is no picture the shop can show. Choose another.*, select another image.
3. Open **More settings** on the banner and check **Width** and **Height**.
4. Check **Shown on** for the selected screen.

## Publish or Schedule is unavailable

1. Check the permission in *The Mega Menu entry or a button is missing*.
2. Check **Version**. The regular draft offers **Publish** and a campaign offers **Schedule**.
3. Check for **Unsaved changes**. **New campaign…** also needs a saved regular draft.
4. A **Placement** change alone can be published too. Check **Headers that change hands** for **The header**.
   **Where I put it** shows a widget notice and releases the menu's old headers when published.
5. For *Nothing to publish: this draft is already what visitors see.*, compare the items, design
   and placement with the live menu. If all three match, there is nothing to publish.

If *The menu could not be published.* appears, check **Versions** before trying again.
For *The change could not be saved. Check the version and try again.*, reopen the version and check
its dates. Send persistent errors to your developer with the menu name and intended time.

## A date is refused or a switch is late

1. For *Both dates are needed.*, complete both campaign dates and times.
2. For *It has to hand back after it takes over.*, move the end past the start. For *That is already over*,
   select a future end.
3. For *Pick a time after now* or *Pick an available half hour in the shop’s time zone*, check the zone
   shown and select a future time ending in `:00` or `:30`. Avoid the hour skipped when clocks change.
4. If **Versions** shows the new version as live but the header has not changed, allow one run of
   the scheduled tasks. Check for an overlapping campaign and read **Schedule** under
   **Settings** > **Versions**. See *Find out whether the menu is keeping up with the catalogue*.

## Versions shows a different menu or no preview

1. Check **Menu** and select **All**. **Nothing here.** can mean that the selected filter has no matches.
2. Compare the times on the rows with the start of the selected **Day**. A campaign needs a published
   regular menu underneath it.
3. For *No storefront preview is available.*, check whether a regular version is live. Before the
   first publish, use the editor's **Preview**.
4. For *The preview could not be loaded. Try again.*, click **Try again**.
5. For *This campaign is no longer live*, reload **Versions** before taking another action.
   Only a published regular version can be restored. For a past campaign, use **Run again**.

## A part will not go where I dropped it

The screen says why in a line above the editor, and the part stays where it was.

| Message | Means |
|---|---|
| *‹kind› does not stand in ‹place›.* | A part of that kind cannot stand there. A place is **the bar**, **a dropdown**, **a panel**, **a column** or **a block**. A banner, for example, stands in a column and not in the bar. |
| *‹shape› does not open in ‹place›.* | An item there cannot open that shape. A panel and tabs open from the bar only. |
| *What ‹kind› holds would have nowhere to stand.* | The part holds others but opens nothing to show them in. Select a **Kind** for it first. |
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

1. Select the group in **Items** and check **Store view** and **Subcategories of**.
2. Read the reason beside the category in **In it now**.
3. For a manual omission, click **Show ‹name›**. For a limit, increase **At most this many**.
4. For an item already in the bar, check **Leave out the categories the bar links to**.
5. For a catalogue exclusion, check **Respect “Include in Menu”**. For an empty category, see
   *Categories with nothing to buy*.

If *The subcategories could not be read* appears, select the group again. For *The list could not be
read. Try again.* in a products or filter block, reselect the category and review the results.

## A subcategory is missing from the tabs

1. Check **Store view** and the parent in **One tab for each subcategory of**.
2. Check that the subcategory is active and has something to buy in it or below it. The product
   count beside the category alone cannot tell you whether it qualifies.
3. If a block should follow the selected tab, check **The open tab’s category**. With several tabs,
   use **Open tab** to check the content for each one.

**Respect “Include in Menu”** affects automatic groups. Changing it will not add or remove a tab.

## Suggestions do not arrive

1. For *Looking for suggestions is turned off.*, set **Look for Suggestions** to **Every night** or **Only when asked**.
2. For *The review could not finish. You can still answer any suggestions shown here.*, click **Try again**.
3. For *Suggestions from AI Models are turned off.*, set **Use AI Models** to **Yes**. What comes from the shop's
   own numbers works without it.
4. For *The menu’s budget for this month is spent.*, raise **Monthly Budget** or wait for the next month.
5. For *There is nothing to suggest*, wait until visitors have used the menu and the search for some days.

If the review fails again, send the message to your developer.

## The Clicks page shows nothing

1. For *Clicks are not being counted*, set **Count Clicks** to **Yes**.
2. For *Nothing counted yet*, publish the menu, then follow one of its links in the shop.
3. If your shop asks for consent, accept statistics before you try. Without that consent a click is not counted while
   **Count Only With Consent for Statistics** is **Yes**.
4. For *No clicks for these filters.*, choose **All screens**, **All store views** and a longer period.
5. For *The CSV could not be downloaded. Try again.*, reload the page and export again.

## The editor shows the menu and changes nothing

With **See the module**, you can open a saved campaign in **Version** and inspect it in **Preview**.
If the editor says *You may see this menu but not change it. Nothing on this screen is saved.*, ask
an administrator for **Change menus** to edit. A campaign with dates also needs **Publish and schedule**.
See *Let a colleague work on the menus*.

## The editor could not load the menu

The editor says **The menu could not be loaded**, with *The storefront is not affected: it keeps showing the menu as
it was last published.* Reload the page. If it keeps happening, ask your developer.

## The search finds nothing

*Nothing is called “‹words›”. Categories and CMS pages are searched by name.*

1. Check **Store view**.
2. Enter fewer words in **Find a category or a page**.
3. Clear the search to browse the catalogue. If the lists cannot load, search by name.
4. For *The search could not be run. Try again.*, repeat the search. If it keeps failing, ask your
   developer to check that store view.

## Questions

**Does editing change my storefront?**
The regular draft reaches visitors when you publish it. Saving a running campaign can change the
storefront immediately. A campaign without dates waits for you to schedule it.

**Does creating or importing a menu change the storefront?**
Both create drafts. Check **Placement** before publishing an imported menu.

**Can I undo a change in the editor?**
**Undo** reverses a deletion, a group conversion, or a change of **Kind** that took parts out, until your next edit. To try larger changes, see
*Copy a menu*. For a previous publication, see *Restore an earlier regular version*.

**Can two menus share one store view's header?**
No. Publishing a second menu for the same header replaces the first one there.

**Does deleting a menu take the theme's menu away as well?**
No. The store views that showed the deleted menu show the theme's own menu again with the next page.

**Will my visitors see prices in the menu?**
Only if the menu holds a products block. Then read *A menu with products, and the built-in page cache*.

**Does the menu work for a visitor whose browser runs no script?**
Yes. The bar opens on hover and on focus without any script, and on a phone the menu button opens the whole list. With
**Submenus** set to **When first needed**, such a visitor gets the links of the bar, and in each submenu the link to
its own page.

**Where do I get more help?**
Ask your developer, or open an issue at <https://github.com/hryvinskyi/magento2-mega-menu/issues>.

# Glossary

| Term | Meaning |
|---|---|
| Bar | The row of items the menu shows across the header. |
| Item | An entry in the bar or a dropdown. It can lead to a destination or open a submenu. |
| Dropdown | A submenu that is a plain list of links. |
| Panel | A wide submenu of columns, each column holding blocks. |
| Tabs | A panel with shared columns and a tab for each active subcategory with something to buy in it or below it. |
| Block | A group of categories, a list of links, filter links, products, a banner or a CMS block inside a column. |
| Part | An entry in **Items**, such as an item, column, block or link. |
| Category group | A set of subcategories that follows the catalogue. |
| Editor | The screen with **Items**, **Design**, **Placement**, **Preview** and **Checks**. |
| Preview | A view of the menu for the selected visit, including edits that can still be unsaved. |
| Display rule | Conditions that decide whether a visitor sees a part. |
| Customer group | A set of customers treated alike by the store. Guests belong to **NOT LOGGED IN**. |
| Grid | The 12 spaces across a panel that columns share. |
| Badge | A short label beside a title or a status beside a version. |
| Accent | The color used to highlight titles and badges. |
| Alternative text | A description for visitors who cannot see the picture. |
| Banner | A block with a picture, a heading and a link. |
| Identifier | The short code based on a menu's name, such as `main-menu`. **Placement** shows this code under **Widget**. In **Widget Options**, select the menu by name. |
| Draft | A menu's working copy, the one you change in the editor. Nothing a visitor sees depends on it. |
| Live | On the storefront. |
| Regular menu | The published menu that campaigns build on. |
| Published version | A numbered copy of the saved draft that takes effect immediately or at a scheduled time. |
| Campaign | Temporary changes to the regular menu. Takeover starts the campaign and hand-back ends it. |
| Store view | One shop front in Magento, with its own language and theme. |
| Scope | The whole shop, website or store view a setting applies to. |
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
| 1.2 | 2026-12-13 | Updated the editor, preview, checks, permissions and troubleshooting. Added steps for publishing, scheduling campaigns and comparing or restoring versions in the Admin. |
| 1.3 | 2026-12-13 | Added the store overview, menu statuses, activity reports, suggestions and the new settings. |
| 1.4 | 2026-12-21 | A change saved in the Admin reaches the menu within seconds. |
| 1.5 | 2026-12-21 | What a dropdown, a panel and tabs start with, **Undo** after a change of **Kind**, turning a group into links, and the fields under **More settings**. |
| 1.6 | 2026-12-21 | What a visitor meets on a phone: the drawer, what stands under its list, the bottom bar and the list in a browser without scripts. |
| 1.7 | 2026-12-22 | What the check of the heaviest panel counts, and when its figures are for one tab. |
| 1.8 | 2026-12-22 | How to put an icon beside a title, and **All icons**. |
| 1.9 | 2026-12-22 | Deleting a campaign, how one menu loads its submenus, campaigns of an unpublished menu, two more checks, and products of a landing category. |
| 1.10 | 2026-12-22 | An import by a role that may not publish, disabled store views, which items count as rarely used, and what a visitor gets when submenus could not be loaded. |
| 1.11 | 2026-12-22 | Asking a colleague to publish, **Undo** after a deletion, reference tables for **Overview**, **Suggestions** and **Clicks**, two troubleshooting entries, and the defaults of the click and suggestion settings. |

Table: Document history

