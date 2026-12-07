# Outa for Mac

**Your outings, relived on a big screen.**

![Outa for Mac: the welcome screen](media/welcome.jpg)

Outa for Mac is the companion to Outa for iPhone. It doesn't record outings. You use it to go back to one and look at the people, the places and the photos from that afternoon. It runs on macOS 15 or later and signs in with an Outa account. There's also a demo library if you want to try it without one.

> The source code is private. This page shows the app and how it was built.

## Screens

### Outings

![Outings](media/outings.jpg)

Each outing shows up as a photo, and the one from a year ago today comes first.

### Outing detail

![An outing with its spots and photos](media/outing-detail.jpg)

Open an outing to see how long it lasted, its notes and tags, the spots on a map and every photo as a polaroid. You can also send it as a postcard to a friend who was there.

<img src="media/postcard.jpg" alt="Postcard of an outing" width="360">

### Slideshow

![Slideshow](media/slideshow.jpg)

Plays full screen at a slow pace, with a title card before each outing. The controls fade out after a moment so you only see the photo.

### Frame

![Frame](media/frame.jpg)

Frame turns the Mac into a picture frame. The first photo it shows is always a memory. If a TV is connected, Frame plays there and you can keep using the Mac.

### Atlas

![Atlas](media/atlas.jpg)

Every place you've been on one map, with a photo where you took one and a line for each outing. The chips at the bottom jump to a city, and the fly-through goes through your outings in order.

### Rewind

![Rewind](media/rewind.jpg)

A calendar of the days you spent outdoors in a year, with the longest outing and the busiest month. The year also becomes a card you can share.

<img src="media/year-card.jpg" alt="Year card" width="360">

### People

![People](media/people.jpg)

Everyone you've gone out with, each with your outings together going back to the first one. There are no scores or rankings.

## How it was built

### Stack

- Swift 6 with strict concurrency and SwiftUI. AppKit where macOS needs it (full-screen windows, external displays, keyboard).
- macOS 15+, Xcode 26.
- A Swift Package (`Package.swift`) with three modules, inside an Xcode project for distribution (App Sandbox, Hardened Runtime and a privacy manifest).
- MapKit in Atlas, Swift Testing for tests, no third-party dependencies.
- Localized in English and Portuguese (Brazil) with String Catalogs, including plural variations.
- Fonts from the Outa identity, bundled with the app: FORTA for titles and Manrope for the interface.

### Architecture

The package has three modules. The rule is that any logic that can be tested lives outside the UI.

```mermaid
flowchart TD
    Mac["OutaMac<br/>app: @main, menus, launch options"] --> UI["OutaUI<br/>SwiftUI: theme, components and screens<br/>Shell · Outings · Detail · Slideshow · Frame · Atlas · Rewind · People"]
    UI --> Core["OutaCore<br/>no UI: models, data and pure logic<br/>API · LibraryStore · DemoDataSource · Slideshow · Atlas · Rewind · Frame"]
```

- **`OutaCore`** holds the domain models, the API client, the `LibraryStore` (`@Observable`, on the main actor) and the pure logic: Rewind statistics and heat map, the slideshow engine, Atlas geometry, Frame photo selection and the legibility math for text over photos.
- **`OutaUI`** has the theme, the shared button styles and the screens. `AppModel` keeps the session (signed out, demo or real account), the current section and what is playing (slideshow or Frame).
- **`OutaMac`** is just the entry point: the main window, the menus and the launch options.

**Main flow.** On launch, `AppModel` restores the saved session (or shows sign-in). The chosen data source becomes a `LibraryStore`, which loads the list and fills in each outing's details in the background. `RootView` picks between sign-in, welcome and the main window. The main window is a `NavigationSplitView` with a sidebar (Outings, Atlas, Rewind, People, filters and profile) and a content area.

**Demo mode.** Every screen depends on a protocol, `OutingDataSource`, which has two implementations. The remote one talks to the Outa account. `DemoDataSource` is a deterministic library bundled with the app (30 fictional outings in Florianópolis, São Paulo, Rio and Lisbon, photos included). The demo never hits the network and doesn't save a session or a welcome cache. The same code is used by the tests and by the automatic screenshots of every screen.

### Technical decisions

- **Visibility flags.** Anything the owner hides on the iPhone stays hidden wherever someone else might see it. The slideshow, Frame, the Atlas tour, postcards and the year card all go through one filter (`Outing.presented`). Personal screens show everything and mark hidden items with an icon. I didn't add a global "show everything" switch because someone would end up leaving it on by mistake.
- **Loading.** The outing list only includes the cover, so the grid shows up right away. Details are fetched afterwards with a concurrency limit. Photo URLs are signed and expire, so the image cache uses the photo id as the key instead of the URL, and an expired photo refreshes by itself.
- **Launch.** The welcome screen shows one of your photos from a local cache in under a second, before the network responds.
- **Frame on a TV.** Frame plays on the external display and the Mac stays usable. Displays are remembered by identity, and the app recovers on its own after sleep, wake or an unplugged cable. Events go to the system's unified log, so I can check long runs afterwards.
- **Text over photos.** The clock and captions in Frame and the slideshow measure the photo's luminance under the text (once per photo, off the main thread). The gradient is darkened only enough to keep a 4.5:1 contrast (WCAG). The pure logic is in `OutaCore` and has tests.
- **Localization.** All strings go through String Catalogs. A test fails if any string uses punctuation that the app's voice guidelines don't allow.

### Design and UX

- **Viewing only.** The app never creates or edits outings. It's for looking back at them on a big screen, at a slow pace.
- **Outa design vs. macOS.** Where the Outa Design System defines something (colors, FORTA titles, cards, chips, the gradient over photos), the app follows it. Where it doesn't (window, toolbar, menus, navigation), the app follows macOS conventions. I didn't invent any visual states.
- **Mac conventions.** A sidebar with native sections, Frame and Play buttons in the toolbar, and a Library menu with shortcuts (⌘⏎ for the slideshow, ⇧⌘F for Frame, ⌘1 to ⌘4 for sections, ⌘R to refresh). The app can enter full screen on its own but stays out if the user leaves it. A second display is supported.
- **Interaction states.** Every button, card and chip has hover, pressed and keyboard focus states. Tab moves through the interface in visual order and the I-beam cursor covers the whole text field. Selected chips get a checkmark, so state doesn't depend on color alone.
- **Accessibility.** Controls have VoiceOver labels. With Reduce Motion on, the app keeps color changes but drops scaling and animation.
- **Haptics.** On the Rewind heat map, the trackpad taps once when the cursor reaches a day with an outing. It doesn't tap on empty days or twice on the same day, and does nothing with a mouse.
- **Left out.** I cut place pages, a menu bar item, a screen saver, and speed and transition menus in the slideshow. They pulled the app away from just looking back at an outing.

### Tests

`OutaCore` has a Swift Testing suite with 208 tests in 26 files. They cover API decoding and mapping (with a network stub), session refresh, `LibraryStore` and its concurrency limit, search and filters, the deterministic demo, the slideshow engine, Atlas geometry and spot clustering, Rewind statistics, heat map and phrasing, the year card, Frame photo selection and displays, legibility over photos, visibility curation and localization. Screens are checked by rendering every one of them from the demo, in English and Portuguese.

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
