# Netflux app bugs

## 1.2.67

- **Player ignores Back while seeking.** Seek on a segmented video and immediately click Back. The seek finishes, but you have to click Back again.
- **Movie suggestion IMDb field is mislabeled.** With only a title, submit fails even though the IMDb ID says optional. The warning remains after switching to App.
- **Suggestion card clips long text.** A roughly 100-character suggestion cuts off mid-line with no way to expand it.
- **Slow startup check blocks entry.** A cold ban-list request exceeded the six-second deadline in QA. The app showed a connection error with no Retry.
- **Catalog body read can exceed its timeout.** In an isolated test, the 12-second deadline did not cover a delayed response body.
- **Partial catalog failure can look healthy.** In an isolated test, genres alone marked the catalog available even though both title lists failed.
