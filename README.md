# Android Versions App

Assignment 2 for **Mobile App Development 1 (MOB1)**, built with Java using **AndroidIDE** and package `com.mycompany.myapp`.

## Features
- **Vertical List:** Displays 12 Android releases (from **Donut 1.6** to **Oreo 8.0-8.1**) using `RecyclerView` and `LinearLayoutManager`.
- **Custom Item Layout:** Uses `CardView` with `ConstraintLayout` to show each version's logo, code name, and version number, with `LTR` direction locked across the layout and ActionBar.
- **Click Feedback:** Shows a `Toast` message displaying the selected code name and version.
- **Alternate Row Colors:** Applies alternating background colors for even and odd items for readability.
- **Sorting Control:** Toggles between alphabetical sorting by code name (`A-Z`) and descending sorting by version number.

## Project Structure
- `app/src/main/java/com/mycompany/myapp/AndroidVersion.java` — Data model class.
- `app/src/main/java/com/mycompany/myapp/AndroidVersionAdapter.java` — RecyclerView adapter, row coloring, and click handling.
- `app/src/main/java/com/mycompany/myapp/MainActivity.java` — Setup, `LTR` enforcement, list creation, and sorting logic.
- `app/src/main/res/layout/activity_main.xml` — Main screen layout.
- `app/src/main/res/layout/item_android_version.xml` — Individual card layout.
- `app/src/main/res/drawable/` — Version image resources.


