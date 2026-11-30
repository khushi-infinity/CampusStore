# CampusStore

A native Android (Kotlin + Jetpack Compose) campus-essentials browsing app where students can explore stationery, midnight snacks, study gear, bottles, and dorm essentials.

## Navigation Flow

- **Home (`home`)**: Displays the CampusStore header (brand name, tagline, campus location), controlled search input with clear button and `"Searching for: ..."` preview, and a responsive 2-column (3-column on wide screens) category grid.
- **Explore (`explore`)**: Quick aisle filter chips, featured campus items, and edge-state links to inspect an empty restocking aisle or an invalid category route.
- **Category Detail (`category/{categoryId}`)**: Root stack route with TopAppBar back navigation:
  - **Valid populated category**: Header banner + item count + 2-column `LazyVerticalGrid` of `ProductCard`s.
  - **Valid empty category (`semester-drops`)**: Distinct `"Nothing stocked here yet"` empty-state view.
  - **Invalid category ID (e.g., `999`)**: Distinct `"Category not found"` view without crashing.
  - **ADD button**: Opens a product-specific `"Cart coming soon"` dialog (browsing-only interface).

## Folder Tree

```text
app/src/main/java/com/example/
├── MainActivity.kt
├── data/
│   ├── CampusCatalog.kt
│   ├── Category.kt
│   └── Product.kt
└── ui/
    ├── CampusStoreViewModel.kt
    ├── components/
    │   ├── CartComingSoonDialog.kt
    │   ├── CategoryCard.kt
    │   └── ProductCard.kt
    ├── navigation/
    │   └── CampusNavHost.kt
    ├── screens/
    │   ├── CategoryDetailScreen.kt
    │   ├── ExploreScreen.kt
    │   └── HomeScreen.kt
    └── theme/
        ├── Color.kt
        ├── Theme.kt
        └── Type.kt
```

## Data Models

- `Category(id: String, name: String, subtitle: String, imageRes: Int?, tone: CategoryTone)`
- `Product(id: String, categoryId: String, name: String, price: Int, quantity: String, tag: String, visualType: ProductVisualType)`

## Verification Scenarios

1. Controlled search input on Home displays `"Searching for: ..."` when trimmed text is non-empty and reveals the clear button.
2. Tapping any category opens `category/{categoryId}` with matching title and filtered items only.
3. Tapping `ADD` on any product displays a product-specific `"Cart coming soon"` dialog.
4. Navigating to `semester-drops` shows the valid empty-state view; navigating to `999` shows `"Category not found"`.

## Screenshots

| Home | Explore |
| :---: | :---: |
| ![CampusStore Home Screen](public/assets/aistudio/Screenshot_2026-11-30_at_6.22.07_PM_8d88170e.png) | ![CampusStore Explore Screen](public/assets/aistudio/Screenshot_2026-11-30_at_6.22.23_PM_c5bdb1d6.png) |
| *Home header, search bar, and 2-column category grid* | *Explore tab with quick aisle chips and popular picks* |

| Category Detail (`Midnight Snacks`) | Home Search Focused |
| :---: | :---: |
| ![CampusStore Category Detail Screen](public/assets/aistudio/Screenshot_2026-11-30_at_6.22.37_PM_e01f2968.png) | ![CampusStore Home Search Input](public/assets/aistudio/Screenshot_2026-11-30_at_6.23.00_PM_facd39b9.png) |
| *Dynamic category header and 2-column product grid* | *Controlled search input active with keyboard* |


