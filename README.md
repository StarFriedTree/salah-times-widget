# Islamic Prayer Times Widget

Minimal prayer times widget for the Vivaldi Start Page. Calculates times offline (University of Islamic Sciences, Karachi, 18°/18°), with a Hanafi/Shafi Asr toggle and a custom location.

## Use

1. Open the Vivaldi Start Page and click **+ Widget** > **Webpage**.
2. Enter the URL:
   ```
   https://starfriedtree.github.io/salah-times-widget/
   ```
3. Resize the widget to roughly 460 × 165 px.

Click the city name to change city, latitude, longitude and UTC offset. Settings are saved in the browser.

## Use locally

Download `index.html`, then use its path as the widget URL:

```
file:///path/to/index.html
```

## Optional: hide the widget header

Enable `vivaldi://experiments` > **Allow for using CSS modifications**, then load this via Settings > Appearance > Custom UI Modifications:

```css
.Dashboard-Webpage .dashboard-widget-header {
  max-height: 18px !important;
  padding-bottom: 0 !important;
}
.Dashboard-Webpage .dashboard-widget-header .title,
.Dashboard-Webpage .url-wrapper {
  display: none !important;
}
```

## License

MIT
