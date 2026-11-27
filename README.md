# Grist multitable calendar widget

A read-only calendar displaying all-day events from any number of tables in the same Grist document. It offers month, week and day views, Monday-first weeks, navigation, and per-type colors shared across tables.

![Calendar widget showing events and options](screenshot.png)

## Install

1. Host `index.html`, `style.css`, and `app.js` together on an HTTPS web server accessible from your Grist instance (for example, GitHub Pages or your own static server).
2. In Grist, add a **Custom** widget, enter the hosted `index.html` URL, and grant **Full document access**. This is needed to list and read multiple tables. The widget does not write to table data.
3. Open the gear button in the calendar and select any number of tables. Assign colors to the type values that appear.

Each source table must have these exact **column IDs** (not just labels): `Type_cal` (Choice), `Date_cal` (Date), and `Text_cal` (Text). Each row with a valid date and nonempty text becomes a single all-day event. Empty types use a default color. Missing columns and inaccessible tables are reported above the calendar. DateTime columns are not supported; use Date columns for predictable all-day dates.

Options are stored by Grist with the widget. Changes in the linked table trigger a refresh; all selected tables are also polled every 30 seconds. Use the refresh button to update immediately. All rows accessible through the document API are shown; Grist widget filters and selection links do not filter the other source tables. This calendar is read-only, and does not edit or open source records.

The Grist plugin API is loaded from `https://docs.getgrist.com/grist-plugin-api.js`; your browser and server's content security policy must allow it. The widget itself has no build step or other dependencies.
