# Outa for Mac

**Your outings, relived on a big screen.**

![Outa for Mac: the welcome screen](media/welcome.jpg)

Outa for Mac is the companion to Outa for iPhone. It never records an outing: it is made for going back to one, with the people, the places and the light of that afternoon. It runs on macOS 15 or later, signs in with an Outa account and ships with a demo library to try it without one.

> The source code is private. This page shows the app and how it was built.

## Screens

### Outings

![Outings](media/outings.jpg)

Every outing shows up as a photo, with the one from a year ago today first. Open one to see its story (photos, spots on the map, tags) and send it as a postcard to the friend who was there.

### Slideshow

![Slideshow](media/slideshow.jpg)

Full screen, slow, with a title card before each outing. The controls fade away until only the photo is left.

### Frame

![Frame](media/frame.jpg)

The Mac becomes a living picture frame, and the first photo is always a memory. Connect a TV and Frame plays there while the Mac stays free to use.

### Also in the app

- **People**: brings together your outings with each person, since the first one, with no scoreboard and no ranking.
- **Atlas**: every place you have been on a single map, with a tour that flies through your outings in order.
- **Rewind**: turns a year into a calendar of days outdoors and a card to share.

<!-- TODO: missing screenshots of Atlas, Rewind, People and the outing detail. -->

## How it was built

### Stack

- **Swift 6** with strict concurrency and **SwiftUI**, with AppKit where macOS calls for it (full-screen windows, external displays, keyboard).
- **macOS 15+**, Xcode 26.
- A **Swift Package** (`Package.swift`) with three modules, wrapped in an **Xcode project** for distribution (App Sandbox, Hardened Runtime and a privacy manifest).
- **MapKit** in Atlas, **Swift Testing** for tests, **no third-party dependencies**.
- **Localized** in English and Portuguese (Brazil) with String Catalogs, plural variations included.
- **Typography** from the Outa identity: FORTA for titles and Manrope for the interface, bundled with the app.

### Architecture

The package is split into three modules, with one rule: every piece of testable logic lives outside the UI.

```
OutaMac  (app: @main, menus, launch options)
   │
   ▼
OutaUI   (SwiftUI: theme, components and screens)
   │      Shell · Outings · Detail · Slideshow · Frame · Atlas · Rewind · People
   ▼
OutaCore (no UI: models, data and pure logic)
          API · LibraryStore · DemoDataSource · Slideshow · Atlas · Rewind · Frame
```

- **`OutaCore`** holds the domain models, the API client, the `LibraryStore` (`@Observable`, on the main actor) and the pure logic: Rewind statistics and heat map, the slideshow engine, Atlas geometry, Frame photo selection and the legibility math for text over photos.
- **`OutaUI`** has the theme, the shared button styles and the screens. `AppModel` keeps the session (signed out, demo or real account), the current section and what is playing (slideshow or Frame).
- **`OutaMac`** is only the entry point: the main window, the menus and the launch options.

**Main flow.** On launch, `AppModel` restores the saved session (or shows sign-in). The chosen data source becomes a `LibraryStore`, which loads the list and fills in each outing's details in the background. `RootView` decides between sign-in, welcome and the main window, a `NavigationSplitView` with a sidebar (Outings, Atlas, Rewind, People, filters and profile) and content.

**Demo mode.** Every screen depends on a protocol, `OutingDataSource`, with two implementations: the remote one, which talks to the Outa account, and `DemoDataSource`, a bundled, deterministic library (30 fictional outings in Florianópolis, São Paulo, Rio and Lisbon, with photos bundled in the app). The demo never touches the network, saves no session and no welcome cache, and the same code drives the tests and the automatic screenshots of every screen.

### Technical decisions

- **Visibility flags are audience curation.** What the owner hides on the iPhone stays hidden wherever someone else might be looking: slideshow, Frame, the Atlas tour, postcards and the year card all go through a single filter (`Outing.presented`). Personal screens show everything, with an icon marking what is hidden. There is no global "show everything" switch, because it would be left on by mistake.
- **Fast list, details in the background.** The outing list only carries the cover, so the grid appears right away and the details are fetched afterwards with bounded concurrency. Since photo URLs are signed and expire, the image cache is keyed by photo id, not by URL, and an expired photo refreshes on its own.
- **The first ten seconds are the product.** A welcome screen shows one of your photos from a local cache in under a second, before the network answers.
- **Frame on the TV without holding the Mac hostage.** Frame plays on the external display while the Mac stays usable. Displays are remembered by identity, and sleep, wake or an unplugged cable recover quietly. Events go to the system's unified log, so long runs can be checked with nobody watching.
- **Readable text over any photo.** The clock and captions in Frame and the slideshow measure the photo's luminance under the text (once per photo, off the main thread) and darken the gradient only as much as needed to keep a 4.5:1 contrast (WCAG). The pure part lives in `OutaCore`, with tests.
- **Localization guarded by tests.** Every string goes through String Catalogs, and a test fails if any string uses punctuation outside the app's voice guidelines.

### Design and UX

- **Made for looking, not editing.** The app never creates or changes outings. It specializes in revisiting them, slowly and on a big screen.
- **Outa identity for content, native Mac frame around it.** Where the Outa Design System speaks (colors, FORTA titles, cards, chips, gradient over photos), it rules. Where it is silent (window, toolbar, menus, navigation), macOS conventions apply. No visual state is invented.
- **From iPhone to Mac.** Sidebar with native sections, Frame and Play buttons in the toolbar, a Library menu with shortcuts (⌘⏎ for the slideshow, ⇧⌘F for Frame, ⌘1 to ⌘4 for sections, ⌘R to refresh), app-driven full screen that respects the user leaving it, and support for a second display.
- **Interaction states for every control.** Hover, pressed and keyboard focus on every button, card and chip. Tab moves through the interface in visual order, the I-beam covers the whole text field and selected chips get a checkmark, so state never depends on color alone.
- **Accessibility.** VoiceOver labels on controls, and with Reduce Motion the app keeps color changes but drops scaling and animation.
- **Haptics as a whisper.** A single trackpad tap when the cursor reaches a day with an outing on the Rewind heat map. Never on empty days, never twice on the same day, and silent with a mouse.
- **What was left out.** Place pages, a menu bar item, a screen saver, and speed and transition menus in the slideshow were cut to keep the app focused on reliving an afternoon, not auditing it.

### Tests

`OutaCore` has a Swift Testing suite with 208 tests in 26 files: API decoding and mapping (with a network stub), session refresh, `LibraryStore` and its concurrency limit, search and filters, the deterministic demo, the slideshow engine, Atlas geometry and spot clustering, Rewind statistics, heat map and phrasing, the year card, Frame photo selection and displays, legibility over photos, visibility curation and localization. Screens are checked by rendering all of them from the demo, in English and in Portuguese.

## Numbers

| | |
| --- | --- |
| Commits | 112 |
| Period | October 29 and 30, 2026 |
| Code | 91 Swift files, about 9,600 lines |
| Tests | 208 |
| Sections | 4 (Outings, Atlas, Rewind, People), plus Slideshow and Frame |
| Languages | English and Portuguese (Brazil) |
| Third-party dependencies | 0 |
