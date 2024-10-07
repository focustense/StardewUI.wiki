![Logo](images/logo-text.png)

Retained-mode UI framework widget library for [Stardew Valley](https://www.stardewvalley.net/) mods.

## What is StardewUI?

The project has two major parts:

* The [Core](Core-Library), an includable code library in the form of a .NET Shared Project, containing the layout and rendering services, fundamental widgets, and integrations with the Stardew Valley base game, in particular its Menu system.

* The [Framework](UI-Framework), a standalone mod that hosts its own version of the Core library and provides a [Model-View-Whatever](https://www.beyondjava.net/model-view-whatever) (MVW) binding system using [StarML](StarML) as well as many other quality-of-life features not found in the Core.

New users are highly recommended to try the Framework before going directly to the Core library; in most cases it will require considerably less code and less effort in general to build a new UI using the Framework than it will with the Core, similar to building a web app with Angular/React/Vue vs. vanilla JavaScript.

## What problem does it solve?

Anyone can create a UI—in theory—in a Stardew mod by inheriting `IClickableMenu`; yet many modders are afraid to attempt it, and with good reason, since those who do tend not to enjoy it.

The challenges of "vanilla" UI in Stardew are manifold, but a brief overview may suffice:

* Community documentation is extremely scant, mostly limited to a [few short paragraphs](https://stardewvalleywiki.com/Modding:Common_tasks#Active_clickable_menu) in a long guide.
* There is no layout system of any kind. UI developers must write their own routines to position and draw every individual sprite and text block. In most cases, this leads to one of the two UI "pits of despair": either a completely static layout that cannot adapt to changing content, or a dynamic layout that starts over from scratch on every frame, leading to poor performance.
* Reusability is limited. Although in-game menus are—in theory—composable using child menus or simply forwarding method calls, every implementation of this is a snowflake, and there is never any guarantee that two `IClickableMenu` types can be combined into a single menu in any useful or meaningful way.
* Controller (gamepad) support relies on an elaborate and fragile graph of `ClickableComponent`s and neighbors. One must first build the UI itself, and then build an entirely separate data set in addition to that UI which stays up to date if any part of the UI changes. Because of this, it's a step that many modders simply don't bother to take, and when they do, it is easily broken by either routine updates to the mod or by downstream mods trying to patch the UI. When a mod decides to patch one of the vanilla menus, it is almost guaranteed to break controller support.
* Scrolling UIs are notoriously difficult due to the aforementioned (a) lack of any layout system and (b) lack of any way to create reusable components. Moving from static to scrolling UI is a huge jump in complexity that often requires a major rewrite.

The above also applies only to menus; building a custom HUD or any other UI independent of the menu system lacks even the `IClickableMenu` infrastructure and comes with its own set of problems.

StardewUI makes all of the above problems go away by providing:

* A composable, reusable widget similar to those in frameworks like Windows Forms or Qt.
* Predefined [layouts](Layouts) to handle most basic scenarios: lanes (flow/linear layout), uniform grids, panels (docked/absolute position), and the ability to add more.
* Many useful [widgets](Standard-Widgets) found in traditional UI frameworks: buttons, drop-down lists, checkboxes, scrollbars and scrollable views, expanders, and even a text input widget that supports cursor movement, which the vanilla game does not.
* A convenient way to build [custom widgets](Custom-Widgets) that can be reused anywhere.
* Automatic controller support: simply mark one or more views as `Focusable` and StardewUI's menu system will figure out on its own where to move the cursor when a directional button is pressed.

Beyond providing a (much) more convenient way to build vanilla style UI, StardewUI also provides an assortment of specialized UI features:

- [Floating elements](Floating-Elements), for widgets that need to display outside the normal layout; the most obvious of these in Stardew is the scrollbar, which is outside the scrollable area rather than the more typical inside position found in desktop and web apps.
- An [Overlay](Overlays) system for creating either transparent overlays, such as a drop-down list (in its pulled-down state) or full-screen overlays (e.g. editing a key binding), with automatic handling of cursor focus transitions, and the ability to click outside an overlay to dismiss it, which is how most modern UI behaves.
- Basic [animation](Animation) support that can be used to zoom/scale an image on mouseover, gradually fade or highlight elements, or even implement a scrolling [Marquee](https://github.com/focustense/StardewUI/blob/dev/Core/Widgets/Marquee.cs).

The StardewUI [Framework](UI-Framework) makes this process even easier by providing an HTML-like markup with data bindings and optional hot reload.

## Example: Scrolling Item Grid

This example assumes use of the Framework. The actual, fully working example can be found in the [source of the test mod](https://github.com/focustense/StardewUI/blob/dev/TestMod/ModEntry.cs).

First, we'll create the markup:

**File: `assets/views/Example-ScrollingItemGrid.sml`**

```html
<lane orientation="vertical"
      horizontal-content-alignment="middle">
    <banner background={@Mods/StardewUI/Sprites/BannerBackground}
            background-border-thickness="48,0"
            padding="12"
            text={HeaderText} />
    <frame layout="880px 640px"
           background={@Mods/StardewUI/Sprites/ControlBorder}
           margin="0,16,0,0"
           padding="32,24">
        <scrollableview>
            <grid layout="stretch content"
                  item-layout="length: 64"
                  item-spacing="16,16"
                  horizontal-item-alignment="middle">
                <image layout="stretch content"
                       *repeat={Items}
                       sprite={this}
                       focusable="true" />
            </grid>
        </scrollableview>
    </frame>
</lane>
```

[StarML](StarML) is an HTML-like language; more details about the syntax can be found on the linked wiki page. Note that this example has been formatted for readability; all whitespace is optional and tags can be written on a single line if preferred.

Next, acquire a `ViewEngine` and register our view:

**File: `ModEntry.cs`**

```cs
internal sealed class ModEntry : Mod
{
    private IViewEngine viewEngine;

    public override void Entry(IModHelper helper)
    {
        helper.Events.GameLoop.GameLaunched += GameLoop_GameLaunched;
        helper.Events.Input.ButtonPressed += Input_ButtonPressed;
    }

    private void GameLoop_GameLaunched(object? sender, GameLaunchedEventArgs e)
    {
        viewEngine = Helper.ModRegistry.GetApi<IViewEngine>("focustense.StardewUI");
        viewEngine.RegisterViews("Mods/TestMod/Views", "assets/views");
        viewEngine.EnableHotReloading();
    }
}
```

While you can provide your own asset handlers if you wish, StardewUI allows registering views and other assets by convention; in this case, simply call `RegisterViews` with the asset prefix (`Mods/TestMod/Views`) and the physical mod directory (`assets/views`) and it will be able to "serve" any view from that directory, not unlike a [static web server](https://gist.github.com/willurd/5720255).

`EnableHotReloading()` is optional, and allows you to immediately see changes if you edit the `Example-ScrollingItemGrid.sml` file above (the copy in your mod directory; _not_ the original source file). You should omit this line for released mods, or put it behind a debug setting.

Finally, it's time to show our view, by implementing the `Input_ButtonPressed` handler above:

**Add to `ModEntry`:**

```cs
private void Input_ButtonPressed(object? sender, ButtonPressedEventArgs e)
{
    if (Context.IsPlayerFree && e.Button == SButton.F8)
    {
        int[] edibleCategories = [
            StardewValley.Object.CookingCategory,
            StardewValley.Object.EggCategory,
            StardewValley.Object.FishCategory,
            StardewValley.Object.FruitsCategory,
            StardewValley.Object.meatCategory,
            StardewValley.Object.MilkCategory,
            StardewValley.Object.VegetableCategory,
        ];
        var items = ItemRegistry.ItemTypes
            .Single(type => type.Identifier == ItemRegistry.type_object)
            .GetAllIds()
            .Select(id => ItemRegistry.GetDataOrErrorItem(id))
            .Where(data => edibleCategories.Contains(data.Category))
            .ToList();
        var context = new
        {
            HeaderText = "All Edibles",
            Items = items,
        };
        Game1.activeClickableMenu = viewEngine.CreateMenuFromAsset(
            "Mods/TestMod/Views/Example-ScrollingItemGrid", context);
    }
}
```

The first two statements have nothing to do with StardewUI, they're just gathering the list of all edible items in game; we want *lots* of items in this list in order to trigger the scrolling, just showing all fruits or all vegetables won't do.

The entire StardewUI code is the part starting with `var context`. To create the menu:

1. Create the [Context](Binding-Context). Because this is a contrived example, we can use an anonymous object and don't need to implement `INotifyPropertyChanged`.
2. Create the menu using `IViewEngine.CreateMenuFromAsset`. The asset name is the asset prefix plus the file name _without_ the physical path or `.sml` extension; since we registered views as `Mods/TestMod/Views`, and the name of our view _without_ the `assets/views` prefix or file extension is just `Example-ScrollingItemGrid`, then the complete asset name is `Mods/TestMod/Views/Example-ScrollingItemGrid`.
3. Assign it to `Game1.activeClickableMenu`, or use it like any other `IClickableMenu` such as making it a child of another menu.

And we're done. Congratulations! You just created your own menu with a scrollable grid and full controller support, using just 6 markup tags and maybe a dozen lines of code. Here's what it looks like:

![Video of scrolling item grid](images/example1.webp)

## Next Steps

To get started on your own UI, you can either browse the [Examples](Examples) or follow through the recommended reading order below:

1. [StarML](StarML): Features, rules, and a handy cheat sheet for syntax.
2. [Binding Context](Binding-Context): How to design a good data model for powering StarML views and menus, and make your UI responsive to changes in game/user state.
3. [Events](Binding-Events): Eventually you'll probably want to make your UI _do something_, like interact with the game world or update some of your mod's state or setting. Event bindings are powerful enough to deserve their own page.
4. [Includes](Included-Views): As UIs grow in complexity, you'll often find yourself wanting to create reusable components to be used in many different menus, HUDs, etc. This tutorial goes over the process and potential pitfalls.
5. [The Core Library](Core-Library): How and when to use it; both the "safe" and "unsafe" ways.
6. [Custom Widgets](Custom-Widgets): If the Framework doesn't have what you need, you can create your own, whether it's something simple like the `Banner` to an entirely new kind of layout.
7. [Framework Extensibility](Framework-Extensibility): Adding custom tags, conversions, attributes and more; most useful to those who have created one or more custom widgets and want to make them available in StarML.
8. [How the Framework Works](Framework-Design): Technical information for Framework users who are either interested in contributing or looking for a shovel to dig themselves out of various holes; includes information on performance, data conversion, and other behind-the-scenes features that you generally don't need to worry about... until you do.
9. [How the Core Library Works](Core-Design): Technical deep-dive into the Core Library, mainly intended for potential contributors but perhaps also useful for anyone trying to fix a troublesome bug, worried about performance or compatibility, or just curious about how it came together.

## Happy Modding!

End transmission.