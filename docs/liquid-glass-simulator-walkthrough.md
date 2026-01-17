# Liquid Glass Simulator Walkthrough (Checklist + Captures)

This checklist is intended to be run on a booted iOS Simulator with the
Wikipedia app installed and foregrounded. Screenshots/logs are stored under:
- docs/liquid-glass-screenshots/

## Captured
- App launch / initial screen
  - Screenshot: docs/liquid-glass-screenshots/launch.png
  - Preview: ![Launch](liquid-glass-screenshots/launch.png)
  - Logs: docs/liquid-glass-screenshots/launch.log
  - Likely components: Wikipedia/Code/WelcomeContainerViewController.swift, Wikipedia/Code/WelcomePanelViewController.swift, Wikipedia/Code/WMFWelcomeAnimationView.swift
  - Liquid Glass risks: custom animations, rounded/gradient surfaces, bespoke welcome panels
- Explore screen
  - Screenshot: docs/liquid-glass-screenshots/explore.png
  - Preview: ![Explore](liquid-glass-screenshots/explore.png)
  - Logs: docs/liquid-glass-screenshots/explore.log
  - Likely components: Wikipedia/Code/ExploreCardViewController.swift, WMF Framework/ExploreCardCollectionViewCell.swift
  - Liquid Glass risks: custom card background view, corner radius/shadow tuning, custom background view layer
- Search screen
  - Screenshot: docs/liquid-glass-screenshots/search.png
  - Preview: ![Search](liquid-glass-screenshots/search.png)
  - Logs: docs/liquid-glass-screenshots/search.log
  - Likely components: Wikipedia/Code/SearchBarExtendedViewController.swift
  - Liquid Glass risks: custom search bar styling, rounded backgrounds, blur/overlay presentation
- Places screen
  - Screenshot: docs/liquid-glass-screenshots/places.png
  - Preview: ![Places](liquid-glass-screenshots/places.png)
  - Logs: docs/liquid-glass-screenshots/places.log
  - Likely components: Wikipedia/Code/PlacesViewController.swift
  - Liquid Glass risks: custom empty/search overlays, map/list visual hierarchy, rounded UI elements
- Saved screen
  - Screenshot: docs/liquid-glass-screenshots/saved.png
  - Preview: ![Saved](liquid-glass-screenshots/saved.png)
  - Logs: docs/liquid-glass-screenshots/saved.log
  - Likely components: Wikipedia/Code/ReadingListsCollectionViewCell.swift, Wikipedia/Code/SavedArticlesCollectionViewCell.swift
  - Liquid Glass risks: custom collection cells, rounded imagery, background badges/labels
- History screen
  - Screenshot: docs/liquid-glass-screenshots/history.png
  - Preview: ![History](liquid-glass-screenshots/history.png)
  - Logs: docs/liquid-glass-screenshots/history.log
  - Likely components: Wikipedia/Code/PageHistoryCountsView.swift, Wikipedia/Code/PageHistoryCountsViewController.swift, Wikipedia/Code/PageHistoryFilterCountCollectionViewCell.swift
  - Liquid Glass risks: custom headers/counters, rounded badges, non-standard layout metrics

## Checklist (pending)
- Main feed home (scroll, cards, top search)
- Explore card tap-through (detail view)
- Search flow (search bar, suggestions, results)
- Article view (lead image, tables, links)
- Article overlays (table of contents, reference panel)
- Media viewer (image gallery, caption, share)
- Reading list (create/open/list states)
- Settings / theme controls
- Login / account flows
- Notifications center

## Notes
- Current capture only includes the initial launch screen. Further captures
  require manual navigation or UI automation for specific screens.
