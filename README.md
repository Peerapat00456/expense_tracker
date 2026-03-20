# expense_tracker
Flutter AI Expense Tracker with offline support
# 💸 SpendWise — Flutter Expense Tracker

A university lab-grade Flutter expense tracker with Clean Architecture, Riverpod, auto_route, and platform-aware features (Web + Android).

---

## 🚀 Quick Start

```bash
# 1. Install dependencies
flutter pub get

# 2. Run on Chrome (Web)
flutter run -d chrome

# 3. Run on Android
flutter run -d android

# 4. Run all tests
flutter test
```

---

## 📁 Project Structure

```
lib/
├── core/
│   ├── di/              # get_it dependency injection
│   ├── network/         # Dio client + interceptors
│   ├── router/          # auto_route setup
│   ├── theme/           # Material dark theme
│   └── utils/
│
├── data/
│   ├── datasources/
│   │   ├── local/       # InMemoryDatasource (Web) | Isar stub (Mobile)
│   │   └── remote/      # GeminiAiDatasource (works both platforms)
│   ├── models/          # ExpenseModel (JSON serializable)
│   └── repositories/    # ExpenseRepositoryImpl
│
├── domain/
│   ├── entities/        # Expense entity (pure Dart, no flutter deps)
│   ├── repositories/    # Abstract ExpenseRepository
│   └── usecases/        # Get/Add/Delete/Update/Total/ByCategory
│
└── presentation/
    ├── providers/        # Riverpod StateNotifier + FutureProvider
    ├── screens/
    │   ├── splash/       # SplashScreen with Hero + scale animation
    │   ├── expense_list/ # Main list + filter chips + AI insight sheet
    │   └── add_expense/  # Form with GlobalKey validation
    └── widgets/
        ├── expense_card.dart     # Swipe-to-delete card
        ├── category_chip.dart    # Filter chip
        └── stats_header.dart     # Animated total counter (implicit anim)

test/
├── unit/
│   └── expense_usecases_test.dart   # 8 unit tests
└── widget/
    └── add_expense_form_test.dart   # 6 widget tests for form validation
```

---

## 🏛️ Architecture

### Clean Architecture Layers

```
Presentation → Domain ← Data
     ↓             ↑
 Riverpod      Use Cases
 Providers     Repository     ← abstract interface
                   ↑
             RepositoryImpl   ← concrete data
                   ↑
             LocalDatasource  ← Web: InMemory | Mobile: Isar
             RemoteDatasource ← Gemini AI (both platforms)
```

### Dependency Injection (get_it)

```dart
// core/di/injection.dart
getIt.registerSingleton<AppRouter>(AppRouter());
getIt.registerSingleton<Dio>(DioClient.create());
getIt.registerSingleton<ExpenseLocalDatasource>(
  kIsWeb ? InMemoryExpenseDatasource() : /* IsarDatasource() */,
);
getIt.registerFactory(() => AddExpenseUseCase(getIt<ExpenseRepository>()));
// ...etc
```

---

## 🌐 Platform Handling

| Feature                  | Web (Chrome)         | Mobile (Android)          |
|--------------------------|----------------------|---------------------------|
| Storage                  | In-memory `List<>`   | Isar database (add manually) |
| ML Kit OCR               | Disabled (snackbar)  | `google_mlkit_text_recognition` |
| AI (Gemini)              | ✅ Works             | ✅ Works                   |
| Networking (Dio)         | ✅ Works             | ✅ Works                   |
| `dart:io`                | Never imported       | Available                 |

Platform check is done via:
```dart
import 'package:flutter/foundation.dart' show kIsWeb;

if (kIsWeb) {
  // web-safe code
} else {
  // mobile-only code (ML Kit, Isar, etc.)
}
```

---

## ✨ Features

### Animations
1. **Implicit Animation** — `StatsHeader` animates the total amount counter using `AnimationController` + `Tween<double>` whenever the total changes.
2. **Hero Animation** — The wallet logo morphs from the SplashScreen to the AppBar using `Hero(tag: 'app-logo')`.
3. **Staggered list entrance** — Each expense card fades+slides in with a delay via `flutter_animate`.

### Form Validation (GlobalKey)
```dart
final _formKey = GlobalKey<FormState>();

// Validators:
// Title: not empty, >= 2 chars
// Amount: not empty, valid double, > 0, <= 1,000,000
```

### Routing (auto_route)
```dart
// Routes defined in app_router.dart
SplashRoute    → /           (initial)
ExpenseListRoute → /expenses
AddExpenseRoute  → /add      (accepts optional Expense for editing)
```

### AI Integration (Gemini)
- Set your key in `lib/data/datasources/remote/ai_datasource.dart`
- `categorizeExpense(title, amount)` — auto-suggests a category
- `getSpendingInsight(categoryTotals)` — 1-sentence spending advice
- Falls back to mock responses when no key is provided

---

## 📱 Adding Isar (Mobile)

1. Add to `pubspec.yaml`:
```yaml
dependencies:
  isar: ^3.1.0+1
  isar_flutter_libs: ^3.1.0+1
dev_dependencies:
  isar_generator: ^3.1.0+1
```

2. Create `IsarExpenseDatasource` implementing `ExpenseLocalDatasource`.

3. In `injection.dart`, swap inside the `!kIsWeb` branch:
```dart
final isar = await Isar.open([ExpenseSchemaSchema]);
getIt.registerSingleton<ExpenseLocalDatasource>(
  IsarExpenseDatasource(isar),
);
```

---

## 🧪 Tests

```bash
flutter test                        # run all
flutter test test/unit/             # unit tests only
flutter test test/widget/           # widget tests only
```

| Test file                      | Coverage |
|-------------------------------|----------|
| `expense_usecases_test.dart`  | Add, Get, Delete, Update, Total, ByCategory |
| `add_expense_form_test.dart`  | Empty title, short title, empty amount, negative amount, non-numeric, valid submit, all-empty |

---

## 🔧 Note on auto_route

The `app_router.gr.dart` is manually written for this demo. In a real project, generate it with:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

---

## 📦 Key Dependencies

| Package               | Purpose                        |
|-----------------------|--------------------------------|
| `flutter_riverpod`    | State management               |
| `get_it`              | Dependency injection           |
| `auto_route`          | Declarative routing            |
| `dio`                 | HTTP client + interceptors     |
| `flutter_animate`     | Staggered animations           |
| `google_fonts`        | Typography (Space Grotesk)     |
| `uuid`                | Unique expense IDs             |
| `intl`                | Date/number formatting         |
