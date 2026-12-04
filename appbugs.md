# Netflux app bugs

## 1.2.67

- **Player ignores Back while seeking.** Seek on a segmented video and immediately click Back. The seek finishes, but you have to click Back again.
- **Movie suggestion IMDb field is mislabeled.** With only a title, submit fails even though the IMDb ID says optional. The warning remains after switching to App.
- **Suggestion card clips long text.** A roughly 100-character suggestion cuts off mid-line with no way to expand it.
- **Slow startup check blocks entry.** A cold ban-list request exceeded the six-second deadline in QA. The app showed a connection error with no Retry.
- **Catalog body read can exceed its timeout.** In an isolated test, the 12-second deadline did not cover a delayed response body.
- **Partial catalog failure can look healthy.** In an isolated test, genres alone marked the catalog available even though both title lists failed.

## 1.2.68

- **Collection count uses the plural for one title.** A collection containing one item shows `1 titles` instead of `1 title`.
- Still reproduced: Back ignored during a seek, mislabeled IMDb field with stale warning, and clipped suggestion text.

## 1.2.69

- **Update log can undercount available updates.** When 1.2.70 became available, the Update tab showed `0 updates behind` until Refresh.
- **The update count uses the plural for one update.** With one available update, it shows `1 updates behind`.

## 1.2.70

- **HEX field rewrites the color while you type.** In the theme color picker, type `#123ABC` from scratch. It expands after three digits and leaves `ABC#112233` with an invalid-color warning.

## 1.2.71

- **Low-battery alert covers toolbar controls.** At 1024×768, the alert obscures Home’s Filter and Sort controls and the top-right Collection buttons until dismissed.
