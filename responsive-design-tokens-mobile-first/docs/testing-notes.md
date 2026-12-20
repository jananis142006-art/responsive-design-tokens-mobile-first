# Responsive testing notes

Use browser Developer Tools or resize the browser window to check these viewport widths:

| Viewport | Expected layout |
| --- | --- |
| 320px | Compact two-column summary cards; navigation opens from the menu button |
| 768px | Tablet layout; sidebar is hidden until opened |
| 1024px | Two-column summary cards and single-column content panels |
| 1440px | Full desktop sidebar and four-column summary cards |

## Manual checks
- [ ] Open `index.html` in a browser.
- [ ] Test 320px, 768px, 1024px and 1440px.
- [ ] Confirm there is no page-level horizontal scrollbar.
- [ ] Open and close the mobile navigation.
- [ ] Switch between light and dark themes.
- [ ] Check that text and controls remain readable.

Record actual results after testing. Do not mark a test as passed until you have checked it in a browser.
