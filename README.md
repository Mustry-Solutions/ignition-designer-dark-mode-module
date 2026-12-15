<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
  <img src="docs/assets/logo.svg" alt="Designer Dark Mode" width="420">
</picture>

<p>A dark theme for the Ignition Designer, packaged as a free Ignition module and built on FlatLaf.</p>

<p>
  <a href="https://github.com/Mustry-Solutions/ignition-designer-dark-mode-module/actions/workflows/ci.yml"><img src="https://github.com/Mustry-Solutions/ignition-designer-dark-mode-module/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Mustry-Solutions/ignition-designer-dark-mode-module/releases/latest"><img src="https://img.shields.io/github/v/release/Mustry-Solutions/ignition-designer-dark-mode-module" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License: Apache-2.0"></a>
  <a href="#install"><img src="https://img.shields.io/badge/Ignition-8.1.33%2B%20%7C%208.3%2B-informational" alt="Ignition 8.1.33+ and 8.3+"></a>
</p>

<p>
  <a href="https://github.com/Mustry-Solutions/ignition-designer-dark-mode-module/releases/latest">Download</a> ·
  <a href="#install">Install</a> ·
  <a href="https://mustrysolutions.com/ignition-modules/designer-dark-mode">Website</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<img src="docs/images/designer-dark.png" alt="The Ignition Designer with dark mode enabled">

</div>

A dark mode is the most-requested Designer idea on Inductive Automation's ideas
portal.

**[Download the latest release](https://github.com/Mustry-Solutions/ignition-designer-dark-mode-module/releases/latest)**,
install the `.modl` on your gateway, relaunch the Designer, and turn it on with
**Tools → Dark Mode → Dark**, or **Match System** to follow your operating
system's setting. Full steps in [Install](#install).

Made by [Mustry Solutions](https://mustrysolutions.com), a Belgian IT/OT
consultancy that builds Ignition systems and modules. See
[Built by Mustry Solutions](#built-by-mustry-solutions).

> Status: young but usable. Everything it does happens in the Designer (see
> [Install](#install) for its one gateway-side hook); runs on Ignition **8.3**
> and on **8.1.33 or newer**, from a separate file for each.
> See [Known limitations](#known-limitations) before installing.

## What it does

Ignition ships the Designer with a light, Synthetica-based look and feel and no
dark option. Designer Dark Mode adds a **Tools → Dark Mode** menu that restyles the
whole Designer (dock panels, trees, tables, menus, the Perspective component
palette and property editor, the tag browser and tag editor, the script editors
and output console, dialogs, and icons) to a dark theme built on
[FlatLaf](https://www.formdev.com/flatlaf/). The menu has three choices:

| Choice | What the Designer does |
|---|---|
| **Light** (the default) | The stock Designer theme. |
| **Dark** | The dark theme. |
| **Match System** | Dark when your operating system is set to dark, light when it is set to light. |

The choice is remembered between sessions: a Designer you left dark comes back
dark, and one you left light comes back light.

**Match System** reads the operating system's setting when the Designer
launches and when you choose it, not while the Designer is open: a switch
takes a few seconds, during which the Designer does not respond, and it should
not happen while you are in the middle of something because the clock reached
sunset. If you change the system's setting with the Designer open, relaunch
the Designer or choose Match System again. It reads:

| OS | The setting it follows |
|---|---|
| Windows 10 and 11 | Settings → Personalization → Colors → **Choose your app mode** |
| macOS | System Settings → Appearance (Auto included: it follows what is showing at launch) |
| Linux | The desktop's color scheme, as GNOME and KDE publish it through the XDG desktop portal; on a GNOME without the portal, its color scheme or a theme with "dark" in its name |

When the setting cannot be read, Match System uses light.

Switching back to Light restores the stock Designer. Because a relaunch always starts
from the stock theme and applies dark on top of it only if the setting asks for
it, a relaunch is also the sure way to clear any residue a toggle-off left
behind. See [Where the setting is stored](#where-the-setting-is-stored) for
what "remembered" means when you work against more than one gateway.

**Tools → About Designer Dark Mode…** shows the installed version, with links
to report a problem and to Mustry Solutions' other Ignition modules.

Because Ignition's own UI hard-codes many light colors in ways a normal look and
feel swap cannot reach, the module does substantial work under the hood to make
the theme comprehensive. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) if you
want to understand how, or extend it.

The same Designer, toggled off and on:

| Dark mode off | Dark mode on |
|---|---|
| ![Designer with dark mode off](docs/images/designer-light.png) | ![Designer with dark mode on](docs/images/designer-dark.png) |

## Known limitations

**Vision windows look dark in the Designer, and light in the client.** The
look-and-feel swap is global, so a Vision window open under dark mode shows
its components in FlatLaf's dark colours wherever they use the look-and-feel
defaults. A Vision client is always light, so the canvas is not what the
operator will see. Nothing is written into the window by this: what a save
carries is what you set by hand, in every theme. If you design mostly for
Vision and want the canvas to match the client, the Exchange script under
[Prior art](#prior-art) never swaps the look and feel and remains the better
choice; see the next limitation before installing both.

Until 0.4.0 the module refused dark mode while Vision was open, because a
window saved from a FlatLaf Designer picked up FlatLaf's fonts, colours and
border classes and a Vision client could not open it. That is fixed at the
serializer, proven against the real Vision classes and in a live Designer;
the details are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#vision). One
case escaped 0.4.0: a Comments Panel dropped under dark mode and saved
carried a FlatLaf border by name. Fixed in 0.4.1; a window saved that way is repaired by
any save from a Designer running 0.4.1, or on 0.4.0 by a light save.
`ops/vision-check.sh` reads every saved window and template of a project back
out of the gateway and reports anything a client could not load.

**The Exchange dark-mode script's own toggle is disabled while this module
is installed.** [Dark Mode for the Designer](https://inductiveautomation.com/exchange/2719/overview)
(see [Prior art](#prior-art)) is a project-library script plus a Vision client
tag, so a project that imported it keeps running it in every Designer that
opens the project. The tag adds a **View → Dark Mode** checkbox shortly after
launch, and that checkbox is the trap: ticked on top of this module's theme
it paints black fields and grey cells that a toggle off and on does not
clear, and unticked again it paints the toolbar and dock titles white. So
the module greys the checkbox out with a tooltip saying why, and says so
once in the status bar and the log. Use Tools → Dark Mode; the script's
paints are never undone, so a box that was ticked before the module saw it
means a relaunch. To silence the notice, remove the project's
`designerPatch` Vision client tag; the `darkModePatch` project library
script does nothing on its own and can stay. To use the script instead,
uninstall the module.

Some surfaces are left light **on purpose**, because they render *your* content
rather than the Designer's chrome, and theming them would misrepresent what your
users will actually see:

- the **Perspective view canvas**, which renders the view as a session would:
  it follows the session's own theme, not the Designer's;
- **Symbol Factory thumbnails**, which are the symbol artwork itself.

Genuinely open, rather than deliberate: the Perspective view editor's **rulers
and surround** stay light. They are chrome rather than content, so they arguably
should follow the theme; it has not been decided.

On **Windows and Linux** the native **title bar and window frame** stay light.
The Designer's macOS title bar follows the theme through a property Java only
honours there; doing the same elsewhere would mean replacing the window
decorations, which is a larger change than the gap justifies.

The module has been developed and checked by eye on macOS. Its automated
checks run on Windows and Linux too, but nobody has yet sat in front of a
Designer there. If you do and something is off, the debug log at
`~/.ignition/designer-dark-mode.log` opens with an `env:` block describing your
JVM. Please include it in the report. One thing it will tell you directly: if
the status bar says the JVM has not opened `java.awt`, add
`--add-opens java.desktop/java.awt=ALL-UNNAMED` under *Additional JVM
Arguments* for the gateway in the Designer Launcher and relaunch.

Everything else in the Designer is themed. If you find a surface that is not,
that is a bug worth reporting. The
[QA checklist](docs/QA-CHECKLIST.md) tracks what has been swept and what has
not.

## Install

You do not need to build anything.

1. Download the file for your gateway from the
   **[latest release](https://github.com/Mustry-Solutions/ignition-designer-dark-mode-module/releases/latest)**:

   | Gateway | File |
   |---|---|
   | Ignition **8.3** | `designer-dark-mode-8.3.modl` (`designer-dark-mode.modl` in 0.5.x and earlier) |
   | Ignition **8.1.33** or newer | `designer-dark-mode-8.1.modl` |

   A gateway refuses the other line's file at install, with a message that
   names the version it requires.
2. In the Gateway web UI, go to **Config → Modules**, choose **Install or
   Upgrade a Module**, and pick that file.
3. The gateway will ask you to accept the module's certificate. It is signed by
   Mustry Solutions with our own certificate rather than one Ignition ships, so
   you are asked to trust it once, on first install.
4. **Relaunch the Designer**, then turn it on with **Tools → Dark Mode → Dark**
   (or **Match System**).

Requires Ignition **8.3.0** or newer, or **8.1.33** or newer on 8.1. Older 8.1
releases run the Designer on Java 11, and this module needs Java 17. Both files
are built from the same code. Upgrading is the same flow: install the newer
`.modl` over the old one and relaunch the Designer. When you move a gateway
from 8.1 to 8.3, install the 8.3 file after the upgrade.

Both files declare themselves compatible with Ignition **Maker Edition**. A
Maker Edition gateway refuses to start any module that does not.

Everything this module does happens inside the Designer. It adds no gateway
service, no tags, and no scripting functions, and it changes nothing for
Perspective sessions, Vision clients, or anyone else using your gateway. (It
does carry a tiny gateway-scope hook whose only jobs are to tell the gateway
the module is free, so **Config → Modules** lists it as *Free* rather than
*Trial*, and that it may run on Maker Edition.) To remove it:
**Config → Modules → Uninstall**, and relaunch the Designer.

## Where the setting is stored

The Dark Mode choice is saved **on the computer running the Designer, per
operating-system user**, through Java's `java.util.prefs` API. It is not stored
on the gateway, not in the project, and not in a tag. Nothing on the gateway
changes when you toggle it, and a colleague launching the Designer against the
same gateway from their own machine or account gets their own setting.

It is the preference node `com/mustrysolutions/designerdarkmode/designer`,
keys `darkMode` (the theme last applied) and `followSystem` (true when
**Match System** is chosen):

| OS | Where |
|---|---|
| Windows | `HKEY_CURRENT_USER\Software\JavaSoft\Prefs\com\mustrysolutions\designerdarkmode\designer` |
| macOS | `~/Library/Preferences/com.mustrysolutions.designerdarkmode.plist` |
| Linux | `~/.java/.userPrefs/com/mustrysolutions/designerdarkmode/designer/prefs.xml` |

It is **one setting for every gateway you connect to**, not one per gateway.
The saved value does not record which gateway it was set from, so turning dark
mode on while connected to one gateway turns it on for the Designer of every
other gateway you open, as long as that gateway has the module installed. A
gateway *without* the module never loads this code, so its Designer stays
stock; the saved value is left untouched and applies again the next time you
open a gateway that has the module.

One consequence of the shared value: after every switch and every launch the
module rewrites the setting to match the theme that is actually installed. If
applying dark mode fails on one gateway (for example after an Ignition upgrade
the module does not yet support), the setting flips back to Light, and that
flip also applies to the Designers of your other gateways until you choose
Dark again. The same goes for Match System: a switch to the system's theme
that fails sets the choice to the theme the Designer was left in, so a broken
switch is not retried at every launch.

If you need to reset it by hand, see
[Recovering from a bricked launch](docs/DEVELOPMENT.md#recovering-from-a-bricked-launch).

## Build

You only need this to develop the module. To *use* it, see
[Install](#install) above.

Requirements: **JDK 17** (the Gradle toolchain will use it) and internet access
to Inductive Automation's Maven repository. Everything else (Gradle, the module
plugin, FlatLaf) is resolved automatically.

```bash
./gradlew build                       # Ignition 8.3
./gradlew build -Pignition.line=8.1   # Ignition 8.1.33 and later
```

The module lands at `build/designer-dark-mode-8.3.unsigned.modl`, or
`build/designer-dark-mode-8.1.unsigned.modl` for 8.1. Builds from source
are unsigned unless you pass signing credentials (see
[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#signing)), and an 8.3 gateway will
refuse to load an unsigned module unless you accept it during install.

## Try it in a throwaway gateway

The `ops/` scripts spin up a disposable Ignition gateway in Docker with the
module staged, so you can iterate without touching a real gateway:

```bash
ops/setup.sh      # build, start the gateway with the module staged
ops/deploy.sh     # rebuild + reload after code changes
ops/teardown.sh   # stop it (--purge also wipes gateway data)
```

Requires Docker. Full details in [ops/README.md](ops/README.md).

## Project layout

```
build.gradle.kts            Module definition (id, scopes, hook, signing)
settings.gradle             Gradle project + IA Maven repositories
gateway/                    One class: the hook that declares the module free (#114)
designer/                   Everything else: Designer-side code
  build.gradle.kts          Designer deps (FlatLaf bundled via modlImplementation)
  src/main/java/.../designer/
    DesignerDarkModeHook       Module entry point; the Tools menu items, serializer hooks
    ThemeManager               Orchestrates the whole theme switch
    IaColorTokens              Reflectively restyles Ignition's hard-coded colors
    TreeIconRecolorer          Dark-adapts tree icons and cell renderers
    CellRendererSanitizer      Dark-adapts table/list cells and renderer delegates
    ScriptEditorTheme          Dark-themes the Python editors (RSyntaxTextArea)
    CodeEditorTheme            Dark-themes the SQL/expression editors (JIDE CodeEditor)
    ConsoleTextTheme           Recolours the console output styles
    DiagnosticsChartTheme      Dark-adapts the Diagnostics chart axes and background
    BlockWorkspaceTheme        Dark-adapts alarm pipeline blocks
    DeveloperDefaults          Keeps Ignition's own UIManager defaults across the swap
    SerializerCleanCopies      Vision saves: rebuilds the serializer's clean-copy cache
    TokenColorDelegate         Vision saves: writes restyled tokens as their stock colour
    LookAndFeelBorders         Vision saves: never writes a FlatLaf border
    LookAndFeelColors          Vision saves: stock values for inherited Panel colours
    VisionConstructionColors   Vision: stock colours in a Tree View's sample data
    VisionConstructionBorders  Vision: aligns borders with a fresh instance's
    VisionWindows              Recognises a Vision window or template by name
    ExchangeScript             Disables the Exchange dark-mode script's checkbox
    ClassNames                 Type tests by class name, for types it must not import
    DesignerStatus             Reports switch progress and failures in the status bar
    EnvironmentProbe           Logs host facts (OS, JRE, scaling) once per session
    ComponentInspector         Debug tool: dumps the component under the cursor
    TreeUpdateDiagnostic       Explains a failed tree update
    DebugLog                   Append-only debug log
    MoonIcon                   The Dark Mode menu item's icon
    AboutDialog                Tools -> About Designer Dark Mode
  src/main/resources/.../    Bundle strings (menu/action labels) and the build's
                            version stamp, read by the About dialog
  src/test/java/.../         Unit tests: colour predicates, snapshot/restore
  src/lafHarness/java/.../   Harness against the real Synthetica/JIDE/FlatLaf
                            (headless, or windowed with -Pharness.windowed=true)
  src/visionProbe/java/.../  Vision probe: saves and sweeps against the real Vision
                            jars (-Pvision.jars, see ops/vision-jars.sh)
ops/                        Disposable Docker gateway for local testing
docs/                       Architecture and development guides
```

## Documentation

- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**: how the dark theme is
  applied, why it takes so much machinery, and the Ignition implementation
  details it depends on. Read this before changing theming code.
- **[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)**: build, run, deploy, debug, and
  sign; the diagnostic tools; how to fix a "still light" component.
- **[docs/QA-CHECKLIST.md](docs/QA-CHECKLIST.md)**: the dark-mode sweep of
  Designer surfaces, run before a release.
- **[ops/README.md](ops/README.md)**: the local dev gateway.

## Prior art

Inductive Automation's Exchange already has a
[Dark Mode for the Designer](https://inductiveautomation.com/exchange/2719/overview)
by Justin Edwards: a well-polished Jython script, MIT licensed, that has been
serving this need on Ignition 8.1 since 2024. Since version 1.3.0
(3 September 2026) it runs on **8.3** as well. On both lines you have a
choice (this module needs 8.1.33 or newer on 8.1).

Designer Dark Mode differs in how it is delivered and how it themes. It is a
module rather than a project-library script, so it installs once on the
gateway instead of being imported into each project, is toggled from the Tools
menu, and needs no Vision client tag to persist. Under the hood it swaps the
Designer's look and feel for [FlatLaf](https://www.formdev.com/flatlaf/) and
restyles Ignition's own design tokens, rather than painting enumerated
components one class at a time, which means surfaces nobody has explicitly
catalogued come out dark by default.

One difference cuts the other way. Because the script never swaps the look and
feel, a Vision window in the Designer keeps looking the way it will in the
client (see [Known limitations](#known-limitations)), so on a project that is
mostly Vision it remains the better choice today. The two are
not meant to run in the same project; that section says why and what to
remove.

That script's careful catalogue of where the Designer leaks light informed this
project's testing, and is gratefully acknowledged.

## Built by Mustry Solutions

Designer Dark Mode is made and maintained by
[Mustry Solutions](https://mustrysolutions.com), an IT/OT consultancy in
Belgium. We design and build Ignition systems for manufacturers, and we write
Ignition modules, both as products and to order.

Our commercial modules for Ignition 8.3. Each one runs in full under
Ignition's standard module trial, so you can try it before you buy:

- **[TimescaleDB](https://mustrysolutions.com/ignition-modules/timescaledb)**:
  a tag historian that stores and queries history in TimescaleDB.
- **[AMQP](https://mustrysolutions.com/ignition-modules/amqp)**: RabbitMQ
  connectivity, with broker connections, an Event Stream source and handler,
  and `system.amqp` scripting.
- **[Observability](https://mustrysolutions.com/ignition-modules/observability)**:
  gateway metrics and logs exported over OpenTelemetry and Prometheus, with a
  Grafana dashboard pack.
- **[Secrets](https://mustrysolutions.com/ignition-modules/secrets)**: gateway
  secrets resolved from HashiCorp Vault, Azure Key Vault, AWS Secrets Manager
  and Google Secret Manager.

Also free and open source:
**[Perspective Components](https://mustrysolutions.com/ignition-modules/perspective-components)**,
fourteen components that fill gaps in Perspective, including a scheduler, an
editable data grid and user and roster management.

If you need a module that does not exist yet, help with an Ignition project, or
a review of an existing architecture,
[get in touch](https://mustrysolutions.com/contact-us) or write to
[hello@mustrysolutions.com](mailto:hello@mustrysolutions.com).

## Contributing

Bug reports and pull requests are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md). Security issues should go through the
private channels in [SECURITY.md](SECURITY.md) rather than a public issue.

## Licensing & support

Licensed under the **Apache License, Version 2.0**. See [LICENSE](LICENSE).

The module is **free**: no trial period, no activation, no per-seat or
per-gateway fee, and it may be installed on any number of gateways. Bundled
third-party components are listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Designer Dark Mode is an independent third-party module. It is not produced,
endorsed, supported, or certified by Inductive Automation, LLC. "Ignition",
"Perspective" and "Vision" are trademarks of Inductive Automation, LLC, used
here only to identify the software this module interoperates with.

Please raise questions and bugs about this module as
[GitHub issues](https://github.com/Mustry-Solutions/ignition-designer-dark-mode-module/issues).
For paid work beyond it, see
[Built by Mustry Solutions](#built-by-mustry-solutions).
