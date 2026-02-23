# Анализ: Локальные кубиты вместо глобальных

## Карта зависимостей

### [SearchFilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/search_filter_cubit.dart#8-115)

```mermaid
graph TD
    SFC["SearchFilterCubit (global)"]
    
    HS["HomeScreen"] -->|"startSearch(q, cat)"| SFC
    SS["SearchSuggestionsScreen"] -->|"startSearch(q, cat, sub)"| SFC
    SS -->|"reads state"| SFC
    SRS["SearchResultsScreen"] -->|"BlocListener → ProductBloc"| SFC
    SRS -->|"BlocBuilder (filter chips)"| SFC
    SRS -->|"reset()"| SFC
    CS["CategoriesScreen"] -->|"startSearch / updateCategory"| SFC
    SubCS["SubcategoryScreen"] -->|"startSearch / updateCategory"| SFC
    FS["FilterScreen"] -->|"updateCategory, updateFilters"| SFC
```

**Кто пишет:** HomeScreen, SearchSuggestionsScreen, CategoriesScreen, SubcategoryScreen, FilterScreen
**Кто читает:** SearchResultsScreen (BlocListener + BlocBuilder), SearchSuggestionsScreen, FilterScreen (косвенно)

### [CategoryNavigationCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/categories/category_navigation_cubit.dart#8-171)

```mermaid
graph TD
    CNC["CategoryNavigationCubit (global)"]
    
    HS["HomeScreen"] -->|"startBrowsing()"| CNC
    SRS["SearchResultsScreen"] -->|"startSearchRefinement()"| CNC
    FS["FilterScreen"] -->|"startFilterSelection()"| CNC
    APS["AddProductScreen"] -->|"startAddProductSelection()"| CNC
    APS -->|"BlocListener"| CNC
    CS["CategoriesScreen"] -->|"BlocBuilder + selectCategory()"| CNC
    SubCS["SubcategoryScreen"] -->|"BlocBuilder + selectSubcategory()"| CNC
```

**Кто пишет:** 4 экрана-инициатора (Home, SearchResults, Filter, AddProduct) + Categories/Subcategories
**Кто читает:** CategoriesScreen, SubcategoryScreen (BlocBuilder), AddProductScreen (BlocListener)

### [FilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/filter_cubit.dart#8-89)

```mermaid
graph TD
    FC["FilterCubit (global)"]
    
    SRS["SearchResultsScreen"] -->|"initialize()"| FC
    FS["FilterScreen"] -->|"BlocBuilder, update*, reset()"| FC
    FS -->|"Apply → SearchFilterCubit"| SFC["SearchFilterCubit"]
    SubCS["SubcategoryScreen"] -->|"updateCategory (filterSelection)"| FC
    CS["CategoriesScreen"] -->|"updateCategory(null) (filterSelection)"| FC
```

---

## Анализ: можно ли сделать локальными?

### [SearchFilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/search_filter_cubit.dart#8-115) → ✅ Можно сделать локальным для route subtree

Структура маршрутов:
```
/home
 ├── /search-suggestions     ← читает SearchFilterCubit
 ├── /categories              ← пишет SearchFilterCubit
 │    └── /subcategories      ← пишет SearchFilterCubit
 └── /search-results          ← ГЛАВНЫЙ потребитель
      ├── /search-suggestions  ← пишет SearchFilterCubit
      ├── /filters             ← пишет SearchFilterCubit
      │    └── /categories     ← пишет SearchFilterCubit
      │         └── /subcategories
      └── /categories          ← пишет SearchFilterCubit
           └── /subcategories
```

Все экраны, которые **читают** [SearchFilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/search_filter_cubit.dart#8-115), находятся **внутри** дерева `/search-results` или на том же уровне. Если создать `BlocProvider<SearchFilterCubit>` **в builder `/search-results` маршрута** — все child routes унаследуют его через GoRouter:

```dart
GoRoute(
  path: AppRoutes.searchResults,
  builder: (context, state) {
    final q = state.uri.queryParameters['q'] ?? '';
    final cat = state.uri.queryParameters['cat'];
    final sub = state.uri.queryParameters['sub'];

    return MultiBlocProvider(
      providers: [
        BlocProvider(create: (_) => getIt<ProductBloc>()),
        BlocProvider(create: (_) => getIt<SearchFilterCubit>()
          ..startSearch(query: q, categoryId: cat, subcategoryId: sub)),
      ],
      child: const SearchResultsScreen(),
    );
  },
  routes: [/* children inherit both blocs */],
)
```

> [!IMPORTANT]
> **Проблема:** [HomeScreen](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/pages/home/home_screen.dart#17-439) и `/home/categories` (browsing mode) тоже пишут в [SearchFilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/search_filter_cubit.dart#8-115), но они **не** являются child routes `/search-results`. Они на одном уровне с ним.
> 
> **Решение:** Они не **пишут** в SearchFilterCubit — они передают данные **через навигацию**:
> ```dart
> // HomeScreen: вместо cubit update → query params
> context.go('/home/search-results?q=&cat=$categoryId');
> ```
> Cubit создаётся при навигации на `/search-results`. Никакой `addPostFrameCallback` не нужен!

**Результат:** [SearchFilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/search_filter_cubit.dart#8-115) удаляется из [main.dart](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/main.dart) → создаётся локально в [SearchResultsScreen](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/pages/search/search_results_screen.dart#14-44) route builder. Все оставшиеся writers (filters, categories внутри search-results) получают доступ через context.

---

### [FilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/filter_cubit.dart#8-89) → ✅ Можно сделать полностью локальным

[FilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/filter_cubit.dart#8-89) — это **временное** состояние: создаётся при открытии [FilterScreen](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/pages/search/filter_screen.dart#9-32), живёт пока пользователь настраивает фильтры, применяется при нажатии "Apply", после чего не нужен.

```dart
GoRoute(
  path: AppRoutes.filters,
  builder: (context, state) => BlocProvider(
    create: (_) {
      // Инициализируем из текущего SearchFilterCubit
      final searchState = context.read<SearchFilterCubit>().state;
      return getIt<FilterCubit>()..initialize(
        categoryId: searchState.categoryId,
        subcategoryId: searchState.subcategoryId,
        // ... etc
      );
    },
    child: const FilterScreen(),
  ),
  routes: [
    // Categories/Subcategories inherit FilterCubit through context
    ..._buildCategoryRoutes(),
  ],
)
```

Child routes (categories/subcategories в режиме filterSelection) унаследуют [FilterCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/search/filter_cubit.dart#8-89) через context — `context.read<FilterCubit>().updateCategory()` работает.

> [!TIP]
> `FilterCubit.initialize()` вызывается **при создании** в `create:`, что надёжнее, чем отдельный cubit update после. И `BlocBuilder<FilterCubit>` в [FilterScreen](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/pages/search/filter_screen.dart#9-32) получит уже `editing` state при первом build.

---

### [CategoryNavigationCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/categories/category_navigation_cubit.dart#8-171) → ❌ Нельзя сделать полностью локальным

[CategoryNavigationCubit](file:///Users/adil/rps/local_marketplace/mobile_flutter/lib/presentation/bloc/categories/category_navigation_cubit.dart#8-171) **мостит** 4 разные точки входа:

| Инициатор | Route tree | Mode |
|---|---|---|
| HomeScreen | `/home` | `browsing` |
| SearchResultsScreen | `/home/search-results` | `searchRefinement` |
| FilterScreen | `/home/search-results/filters` | `filterSelection` |
| AddProductScreen | `/add-product` (отдельный route tree!) | `addProductSelection` |

`CategoriesScreen` и `SubcategoryScreen` **одни и те же виджеты**, используемые в **4 разных местах** route tree. Они используют `BlocBuilder<CategoryNavigationCubit>` для определения mode и поведения.

**Почему нельзя локальный:**
1. `AddProductScreen` — в **отдельном** route tree (`/add-product`), не child route `/home`
2. Cubit должен быть доступен из Categories/Subcategories (child) **и** из инициатора (parent)

### Варианты для `CategoryNavigationCubit`:

#### Вариант 1: Оставить глобальным
Оставить как есть. Проблем с timing нет, т.к. Categories/Subcategories используют `BlocBuilder` (не `BlocListener`), и cubit обновляется **до** навигации на Categories/Subcategories.

```dart
// SearchResultsScreen._openCategoryPicker — уже сейчас работает:
context.read<CategoryNavigationCubit>().startSearchRefinement(...);  // ← update cubit
context.go('/home/search-results/categories');  // ← navigate, BlocBuilder получит state
```

**Timing OK**, потому что `CategoryNavigationCubit` обновляется **до** навигации, и `BlocBuilder` (не `BlocListener`) в `CategoriesScreen` получает state при первом build.

#### Вариант 2: Передавать mode через query params + локальный cubit

```dart
// Из SearchResultsScreen:
context.go('/home/search-results/categories?mode=searchRefinement&q=$query&cat=$catId&sub=$subId');

// В router builder:
GoRoute(
  path: AppRoutes.categories,
  builder: (context, state) {
    final mode = state.uri.queryParameters['mode'] ?? 'browsing';
    final q = state.uri.queryParameters['q'] ?? '';
    // ...
    return BlocProvider(
      create: (_) => getIt<CategoryNavigationCubit>()
        ..startFromMode(mode, query: q, catId: cat, subId: sub),
      child: const CategorySelectionScreen(),
    );
  },
)
```

> [!WARNING]
> **Проблема:** `SubcategoryScreen` — child route `/categories/subcategories`. При `context.go` из Categories → Subcategories, `CategoryNavigationCubit` с route `/categories` **остаётся живым** (parent route не уничтожается). Subcategory унаследует cubit из context.
> 
> Но при возврате из Subcategories — cubit обновляется (`selectSubcategory()`), и экран-инициатор (`SearchResultsScreen` или `AddProductScreen`) должен получить результат. **Если cubit локальный**, инициатор его **не видит**.

#### Вариант 3: Callback через `context.pop(result)`

Вместо cubit для передачи результата — использовать `context.pop(result)`:

```dart
// SubcategoryScreen:
final result = CategorySelection(categoryId: catId, subcategoryId: subId);
context.pop(result);  // pop subcategories
// Или два pop-а до инициатора

// SearchResultsScreen:
final result = await context.push<CategorySelection>('/home/search-results/categories');
if (result != null) {
  context.read<SearchFilterCubit>().updateCategory(result.categoryId, result.subcategoryId);
}
```

> [!WARNING]
> **Не работает с `context.go`!** Сейчас все навигации в categories/subcategories используют `context.go`, а не `context.push`. С `context.go` нет `await`, и нет `pop(result)`. Потребуется полностью переписать навигационную логику на `push/pop`.

---

## Итоговая таблица

| Cubit | Локальный? | Где создавать | Как передавать данные |
|---|---|---|---|
| `SearchFilterCubit` | ✅ Да | Router builder `/search-results` | Query params при навигации |
| `FilterCubit` | ✅ Да | Router builder `/filters` | `initialize()` из `SearchFilterCubit` state в `create:` |
| `CategoryNavigationCubit` | ⚠️ Частично | Оставить глобальным | Обновлять до навигации (timing OK для BlocBuilder) |

## Как это работает вместе

```mermaid
sequenceDiagram
    participant H as HomeScreen
    participant R as Router
    participant SR as SearchResults<br/>(+ local SearchFilterCubit<br/>+ local ProductBloc)
    participant F as FilterScreen<br/>(+ local FilterCubit)
    participant C as CategoriesScreen<br/>(reads global CatNavCubit)
    
    H->>R: go('/search-results?q=phone&cat=electronics')
    R->>SR: create SearchFilterCubit(q, cat)<br/>create ProductBloc()..searchProducts(q, cat)
    Note over SR: BlocBuilder shows results<br/>No addPostFrameCallback needed!
    
    SR->>R: CatNavCubit.startSearchRefinement()<br/>go('/search-results/categories')
    R->>C: BlocBuilder<CatNavCubit> reads state
    
    C->>C: selectSubcategory → go('/search-results?q=phone&cat=X&sub=Y')
    R->>SR: RE-CREATE SearchFilterCubit(q, X, Y)<br/>RE-CREATE ProductBloc()..searchProducts(q, X, Y)
    Note over SR: Fresh state, fresh search<br/>No timing issues!
    
    SR->>R: go('/search-results/filters')
    R->>F: create FilterCubit initialized from<br/>SearchFilterCubit.state
    F->>F: User edits filters
    F->>SR: Apply: go('/search-results?q=phone&cat=X&sub=Y&pmin=100&...')
    R->>SR: RE-CREATE with all params
```

> [!IMPORTANT]
> **Ключевое преимущество:** при навигации из Categories/Filters **обратно** на SearchResults через `context.go`, SearchResults **пересоздаётся** — а значит и `SearchFilterCubit`, и `ProductBloc` создаются заново с актуальными query params. Это полностью **устраняет** проблему timing и `addPostFrameCallback`.
> 
> **Компромисс:** SearchResults теряет scroll position и любое локальное состояние при каждом пересоздании. Но это уже текущее поведение с `context.go`.
