# BR-003 — Weather charts visibly stutter during scrolling

**Application:** Weather app (name not recorded)  
**Environment:** Pixel 8, Android 16 CP1A.260305.018 (QPR3), app v6.1.3  
**Severity:** Low (proposed)  
**Reproducibility:** 3/3 during original testing

## Preconditions

The app is open on the current-location weather screen, weather data is loaded, and the Air Quality widget is visible.

## Steps to reproduce

1. Scroll to Widgets.
2. Tap **Air Quality**.
3. Scroll up and down on the Air Quality screen.

## Expected result

Chart animations and scrolling remain visually smooth.

## Actual result

Chart animation visibly stutters and scrolling appears jerky.

## Attachments

Original screen recording with FPS overlay was referenced but is not currently available in the repository.

## Notes

Historical practice finding (March–April 2026); current behavior has not been reverified. No FPS drop was observed in the original overlay; this is an observed visual issue, not a measured frame-rate regression. Similar chart screens were also tested: Pollen & Mold, Humidity, UV index, Visibility and Pressure. App name needs confirmation.
