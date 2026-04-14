# Animal Horde — Phase 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Flutter mobile idle game where players collect 180 animals via gacha and place them in an 8-slot habitat that generates offline coin income.

**Architecture:** Pure Flutter app with Riverpod for reactive state management, Hive for local persistence of player state and owned animals, and a pure-Dart service layer (IdleEngine + GachaService) that is fully testable without Flutter.

**Tech Stack:** Flutter ≥3.22, Dart ≥3.4, flutter_riverpod ^2.5.1, hive ^2.2.3, hive_flutter ^1.1.0, hive_generator ^2.0.1, build_runner ^2.4.9, flutter_test (built-in)

---

## File Map

| File | Purpose |
|------|---------|
| `lib/models/animal_def.dart` | `AnimalDef` immutable species definition, `Rarity` enum |
| `lib/data/animals_data.dart` | All 180 `AnimalDef` instances, keyed map |
| `lib/models/owned_animal.dart` | `OwnedAnimal` Hive model (owned instance: id, count, level) |
| `lib/models/player_state.dart` | `PlayerState` Hive model (coins, gems, lastLogin, habitatSlots) |
| `lib/services/storage_service.dart` | Hive read/write abstraction |
| `lib/services/idle_engine.dart` | Offline earnings calculator |
| `lib/services/gacha_service.dart` | Weighted random pull logic |
| `lib/providers/player_provider.dart` | Riverpod `StateNotifier` for player state |
| `lib/providers/gacha_provider.dart` | Riverpod provider for gacha operations |
| `lib/screens/home_screen.dart` | Habitat grid + offline reward banner + bottom nav |
| `lib/screens/collection_screen.dart` | Filterable animal grid with ???silhouettes |
| `lib/screens/gacha_screen.dart` | Three pull buttons + result display |
| `lib/screens/animal_detail_screen.dart` | Animal info, place-in-habitat, level-up |
| `lib/main.dart` | Hive init, ProviderScope root, MaterialApp |
| `test/services/idle_engine_test.dart` | Unit tests for idle earnings |
| `test/services/gacha_service_test.dart` | Unit tests for gacha probability distribution |

---

### Task 1: Flutter project setup & pubspec

**Files:**
- Modify: `pubspec.yaml`

- [ ] **Step 1: Create the Flutter project (if not already created)**

```bash
flutter create animal_horde --org com.example --platforms ios,android
cd animal_horde
```

If the project already exists at `/Users/gdragonlee/animal-horde`, skip flutter create and just verify `flutter doctor` passes.

- [ ] **Step 2: Replace pubspec.yaml dependencies block**

Open `pubspec.yaml` and update the `dependencies` and `dev_dependencies` sections to:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.5.1
  hive: ^2.2.3
  hive_flutter: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  hive_generator: ^2.0.1
  build_runner: ^2.4.9
  flutter_lints: ^3.0.0
```

- [ ] **Step 3: Install packages**

```bash
flutter pub get
```

Expected output: `Resolving dependencies... Got dependencies!`

- [ ] **Step 4: Verify build**

```bash
flutter analyze
```

Expected: `No issues found!` (or only lint warnings from default template code)

- [ ] **Step 5: Commit**

```bash
git add pubspec.yaml pubspec.lock
git commit -m "chore: add riverpod and hive dependencies"
```

---

### Task 2: Rarity enum and AnimalDef model

**Files:**
- Create: `lib/models/animal_def.dart`
- Create: `test/models/animal_def_test.dart`

- [ ] **Step 1: Write the failing test**

Create `test/models/animal_def_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:animal_horde/models/animal_def.dart';

void main() {
  group('Rarity', () {
    test('incomeMultiplier returns correct values for each tier', () {
      expect(Rarity.common.incomeMultiplier, 1.0);
      expect(Rarity.uncommon.incomeMultiplier, 1.8);
      expect(Rarity.rare.incomeMultiplier, 3.5);
      expect(Rarity.epic.incomeMultiplier, 8.0);
      expect(Rarity.unique.incomeMultiplier, 20.0);
    });

    test('gachaWeight returns correct probabilities summing to 100', () {
      final total = Rarity.values.fold(0.0, (sum, r) => sum + r.gachaWeight);
      expect(total, 100.0);
    });
  });

  group('AnimalDef', () {
    test('effectiveIncome at level 1 equals baseIncomePerHour', () {
      final def = AnimalDef(
        id: 'cat_orange',
        baseType: 'cat',
        name: '황갈 고양이',
        rarity: Rarity.common,
        colorVariant: 'orange',
        baseIncomePerHour: 1.0,
      );
      expect(def.effectiveIncome(level: 1), 1.0);
    });

    test('effectiveIncome scales linearly with level', () {
      final def = AnimalDef(
        id: 'cat_orange',
        baseType: 'cat',
        name: '황갈 고양이',
        rarity: Rarity.common,
        colorVariant: 'orange',
        baseIncomePerHour: 1.0,
      );
      expect(def.effectiveIncome(level: 3), 3.0);
      expect(def.effectiveIncome(level: 10), 10.0);
    });
  });
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
flutter test test/models/animal_def_test.dart
```

Expected: `FAILED` — file not found / type not defined

- [ ] **Step 3: Implement `lib/models/animal_def.dart`**

```dart
enum Rarity {
  common,
  uncommon,
  rare,
  epic,
  unique;

  double get incomeMultiplier => switch (this) {
        Rarity.common => 1.0,
        Rarity.uncommon => 1.8,
        Rarity.rare => 3.5,
        Rarity.epic => 8.0,
        Rarity.unique => 20.0,
      };

  double get gachaWeight => switch (this) {
        Rarity.common => 50.0,
        Rarity.uncommon => 30.0,
        Rarity.rare => 15.0,
        Rarity.epic => 4.0,
        Rarity.unique => 1.0,
      };

  String get displayName => switch (this) {
        Rarity.common => 'COMMON',
        Rarity.uncommon => 'UNCOMMON',
        Rarity.rare => 'RARE',
        Rarity.epic => 'EPIC',
        Rarity.unique => 'UNIQUE',
      };
}

class AnimalDef {
  final String id;
  final String baseType;
  final String name;
  final Rarity rarity;
  final String colorVariant;
  final double baseIncomePerHour;

  const AnimalDef({
    required this.id,
    required this.baseType,
    required this.name,
    required this.rarity,
    required this.colorVariant,
    required this.baseIncomePerHour,
  });

  double effectiveIncome({required int level}) => baseIncomePerHour * level;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
flutter test test/models/animal_def_test.dart
```

Expected: `All tests passed!`

- [ ] **Step 5: Commit**

```bash
git add lib/models/animal_def.dart test/models/animal_def_test.dart
git commit -m "feat: add Rarity enum and AnimalDef model"
```

---

### Task 3: 180 animals data

**Files:**
- Create: `lib/data/animals_data.dart`
- Create: `test/data/animals_data_test.dart`

- [ ] **Step 1: Write the failing test**

Create `test/data/animals_data_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:animal_horde/data/animals_data.dart';
import 'package:animal_horde/models/animal_def.dart';

void main() {
  group('allAnimals', () {
    test('contains exactly 180 animals', () {
      expect(allAnimals.length, 180);
    });

    test('all IDs are unique', () {
      final ids = allAnimals.map((a) => a.id).toList();
      expect(ids.toSet().length, 180);
    });

    test('common count is 50', () {
      expect(allAnimals.where((a) => a.rarity == Rarity.common).length, 50);
    });

    test('uncommon count is 40', () {
      expect(allAnimals.where((a) => a.rarity == Rarity.uncommon).length, 40);
    });

    test('rare count is 40', () {
      expect(allAnimals.where((a) => a.rarity == Rarity.rare).length, 40);
    });

    test('epic count is 30', () {
      expect(allAnimals.where((a) => a.rarity == Rarity.epic).length, 30);
    });

    test('unique count is 20', () {
      expect(allAnimals.where((a) => a.rarity == Rarity.unique).length, 20);
    });

    test('animalById lookup works for known ID', () {
      expect(animalById('cat_orange'), isNotNull);
      expect(animalById('cat_orange')!.name, '황갈 고양이');
    });

    test('animalById returns null for unknown ID', () {
      expect(animalById('nonexistent'), isNull);
    });

    test('all baseIncomePerHour values match rarity multiplier', () {
      for (final animal in allAnimals) {
        expect(
          animal.baseIncomePerHour,
          animal.rarity.incomeMultiplier,
          reason: '${animal.id} has wrong baseIncomePerHour',
        );
      }
    });
  });
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
flutter test test/data/animals_data_test.dart
```

Expected: `FAILED` — file not found

- [ ] **Step 3: Implement `lib/data/animals_data.dart`**

```dart
import '../models/animal_def.dart';

// ─── Common (10 base × 5 color variants = 50) ───────────────────────────────

const _commonBases = [
  ('cat', '고양이'),
  ('dog', '강아지'),
  ('rabbit', '토끼'),
  ('hamster', '햄스터'),
  ('fox', '여우'),
  ('bear', '곰'),
  ('penguin', '펭귄'),
  ('owl', '올빼미'),
  ('raccoon', '너구리'),
  ('otter', '수달'),
];

const _commonVariants = [
  ('orange', '황갈'),
  ('white', '흰'),
  ('black', '검은'),
  ('gray', '회색'),
  ('tricolor', '삼색'),
];

// ─── Uncommon (10 base × 4 color variants = 40) ─────────────────────────────

const _uncommonBases = [
  ('axolotl', '아홀로틀'),
  ('snow_leopard', '설표'),
  ('beluga', '벨루가'),
  ('puffin', '퍼핀'),
  ('white_peacock', '흰 공작'),
  ('sea_turtle', '바다거북'),
  ('octopus', '문어'),
  ('flamingo', '플라밍고'),
  ('capybara', '카피바라'),
  ('alpaca', '알파카'),
];

const _uncommonVariants = [
  ('natural', '자연색'),
  ('pale', '연한'),
  ('dark', '어두운'),
  ('albino', '알비노'),
];

// ─── Rare: Common bases × 4 elemental variants = 40 ─────────────────────────

const _rareVariants = [
  ('fire', '화염'),
  ('ice', '빙결'),
  ('lightning', '번개'),
  ('forest', '숲'),
];

// ─── Epic: Common bases × 3 fantasy color variants = 30 ─────────────────────

const _epicVariants = [
  ('gold', '금빛'),
  ('obsidian', '흑요석'),
  ('silver', '은빛'),
];

const _epicSuffixes = [
  ('cat', '달빛 고양이'),
  ('dog', '수호 강아지'),
  ('rabbit', '달토끼'),
  ('hamster', '황금 햄스터'),
  ('fox', '달빛 늑대'),
  ('bear', '숲의 수호자'),
  ('penguin', '빙하 왕'),
  ('owl', '지혜의 올빼미'),
  ('raccoon', '어둠의 너구리'),
  ('otter', '물의 정령'),
];

// ─── Unique: Common bases × 2 ultimate variants = 20 ────────────────────────

const _uniqueVariants = [
  ('golden', '황금'),
  ('obsidian', '흑요석'),
];

const _uniqueNames = [
  ('cat', '고양이 드래곤'),
  ('dog', '신성한 늑대'),
  ('rabbit', '달의 여신 토끼'),
  ('hamster', '우주 햄스터'),
  ('fox', '구미호'),
  ('bear', '신수 곰'),
  ('penguin', '빙하 군주'),
  ('owl', '예언의 올빼미'),
  ('raccoon', '그림자 너구리'),
  ('otter', '하천의 신'),
];

// ─── Generator helpers ───────────────────────────────────────────────────────

List<AnimalDef> _generateCommon() => [
      for (final (baseId, baseName) in _commonBases)
        for (final (colorId, colorName) in _commonVariants)
          AnimalDef(
            id: '${baseId}_$colorId',
            baseType: baseId,
            name: '$colorName $baseName',
            rarity: Rarity.common,
            colorVariant: colorId,
            baseIncomePerHour: Rarity.common.incomeMultiplier,
          ),
    ];

List<AnimalDef> _generateUncommon() => [
      for (final (baseId, baseName) in _uncommonBases)
        for (final (colorId, colorName) in _uncommonVariants)
          AnimalDef(
            id: '${baseId}_$colorId',
            baseType: baseId,
            name: '$colorName $baseName',
            rarity: Rarity.uncommon,
            colorVariant: colorId,
            baseIncomePerHour: Rarity.uncommon.incomeMultiplier,
          ),
    ];

List<AnimalDef> _generateRare() => [
      for (final (baseId, _) in _commonBases)
        for (final (elementId, elementName) in _rareVariants)
          AnimalDef(
            id: '${baseId}_${elementId}_rare',
            baseType: baseId,
            name: _rareNameFor(baseId, elementName),
            rarity: Rarity.rare,
            colorVariant: elementId,
            baseIncomePerHour: Rarity.rare.incomeMultiplier,
          ),
    ];

String _rareNameFor(String baseId, String elementName) {
  final baseName = _commonBases
      .firstWhere((e) => e.$1 == baseId)
      .$2;
  return '$elementName $baseName';
}

List<AnimalDef> _generateEpic() {
  final result = <AnimalDef>[];
  for (int i = 0; i < _commonBases.length; i++) {
    final (baseId, _) = _commonBases[i];
    final (_, epicName) = _epicSuffixes[i];
    for (final (colorId, colorName) in _epicVariants) {
      result.add(AnimalDef(
        id: '${baseId}_${colorId}_epic',
        baseType: baseId,
        name: '$colorName $epicName',
        rarity: Rarity.epic,
        colorVariant: colorId,
        baseIncomePerHour: Rarity.epic.incomeMultiplier,
      ));
    }
  }
  return result;
}

List<AnimalDef> _generateUnique() {
  final result = <AnimalDef>[];
  for (int i = 0; i < _commonBases.length; i++) {
    final (baseId, _) = _commonBases[i];
    final (_, uniqueName) = _uniqueNames[i];
    for (final (colorId, colorName) in _uniqueVariants) {
      result.add(AnimalDef(
        id: '${baseId}_${colorId}_unique',
        baseType: baseId,
        name: '$colorName $uniqueName',
        rarity: Rarity.unique,
        colorVariant: colorId,
        baseIncomePerHour: Rarity.unique.incomeMultiplier,
      ));
    }
  }
  return result;
}

// ─── Public API ──────────────────────────────────────────────────────────────

final List<AnimalDef> allAnimals = [
  ..._generateCommon(),
  ..._generateUncommon(),
  ..._generateRare(),
  ..._generateEpic(),
  ..._generateUnique(),
];

final Map<String, AnimalDef> _animalMap = {
  for (final a in allAnimals) a.id: a,
};

AnimalDef? animalById(String id) => _animalMap[id];

List<AnimalDef> animalsByRarity(Rarity rarity) =>
    allAnimals.where((a) => a.rarity == rarity).toList();
```

- [ ] **Step 4: Run test to verify it passes**

```bash
flutter test test/data/animals_data_test.dart
```

Expected: `All tests passed!`

- [ ] **Step 5: Commit**

```bash
git add lib/data/animals_data.dart test/data/animals_data_test.dart
git commit -m "feat: add 180 animal definitions with generator helpers"
```

---

### Task 4: Hive models — OwnedAnimal and PlayerState

**Files:**
- Create: `lib/models/owned_animal.dart`
- Create: `lib/models/player_state.dart`

These are Hive `HiveObject` subclasses. After writing, run `build_runner` to generate `.g.dart` adapter files.

- [ ] **Step 1: Implement `lib/models/owned_animal.dart`**

```dart
import 'package:hive/hive.dart';

part 'owned_animal.g.dart';

@HiveType(typeId: 1)
class OwnedAnimal extends HiveObject {
  @HiveField(0)
  String animalId; // matches AnimalDef.id

  @HiveField(1)
  int count; // number of copies owned

  @HiveField(2)
  int level;

  OwnedAnimal({
    required this.animalId,
    this.count = 1,
    this.level = 1,
  });
}
```

- [ ] **Step 2: Implement `lib/models/player_state.dart`**

```dart
import 'package:hive/hive.dart';

part 'player_state.g.dart';

@HiveType(typeId: 0)
class PlayerState extends HiveObject {
  @HiveField(0)
  double coins;

  @HiveField(1)
  int gems;

  @HiveField(2)
  DateTime lastLogin;

  /// 8 slots; empty slot = null (empty string stored as null sentinel)
  @HiveField(3)
  List<String> habitatSlots; // length 8, empty slot = ''

  @HiveField(4)
  bool freePullUsedToday;

  @HiveField(5)
  DateTime? freePullDate;

  PlayerState({
    this.coins = 0,
    this.gems = 0,
    DateTime? lastLogin,
    List<String>? habitatSlots,
    this.freePullUsedToday = false,
    this.freePullDate,
  })  : lastLogin = lastLogin ?? DateTime.now(),
        habitatSlots = habitatSlots ?? List.filled(8, '');
}
```

- [ ] **Step 3: Run build_runner to generate Hive adapters**

```bash
dart run build_runner build --delete-conflicting-outputs
```

Expected output: `[INFO] build_runner: Succeeded after ...`
This generates `lib/models/owned_animal.g.dart` and `lib/models/player_state.g.dart`.

- [ ] **Step 4: Verify generated files exist**

```bash
ls lib/models/*.g.dart
```

Expected:
```
lib/models/owned_animal.g.dart
lib/models/player_state.g.dart
```

- [ ] **Step 5: Commit**

```bash
git add lib/models/owned_animal.dart lib/models/owned_animal.g.dart \
        lib/models/player_state.dart lib/models/player_state.g.dart
git commit -m "feat: add OwnedAnimal and PlayerState Hive models"
```

---

### Task 5: StorageService

**Files:**
- Create: `lib/services/storage_service.dart`

- [ ] **Step 1: Implement `lib/services/storage_service.dart`**

(StorageService wraps Hive operations. It is initialized once in `main.dart` before the app runs. No unit tests here — Hive requires a file system; integration is tested via the app.)

```dart
import 'package:hive_flutter/hive_flutter.dart';
import '../models/owned_animal.dart';
import '../models/player_state.dart';

const _playerBoxName = 'player';
const _collectionBoxName = 'collection';

class StorageService {
  late Box<PlayerState> _playerBox;
  late Box<OwnedAnimal> _collectionBox;

  Future<void> init() async {
    await Hive.initFlutter();
    Hive.registerAdapter(PlayerStateAdapter());
    Hive.registerAdapter(OwnedAnimalAdapter());
    _playerBox = await Hive.openBox<PlayerState>(_playerBoxName);
    _collectionBox = await Hive.openBox<OwnedAnimal>(_collectionBoxName);
  }

  // ── PlayerState ──────────────────────────────────────────────────────────

  PlayerState getOrCreatePlayer() {
    if (_playerBox.isEmpty) {
      final player = PlayerState();
      _playerBox.put('player', player);
      return player;
    }
    return _playerBox.get('player')!;
  }

  Future<void> savePlayer(PlayerState player) async {
    await _playerBox.put('player', player);
  }

  // ── Collection ────────────────────────────────────────────────────────────

  Map<String, OwnedAnimal> getCollection() {
    return Map.fromEntries(
      _collectionBox.keys.map((k) => MapEntry(k as String, _collectionBox.get(k)!)),
    );
  }

  Future<void> addOrIncrementAnimal(String animalId) async {
    if (_collectionBox.containsKey(animalId)) {
      final existing = _collectionBox.get(animalId)!;
      existing.count += 1;
      await existing.save();
    } else {
      await _collectionBox.put(animalId, OwnedAnimal(animalId: animalId));
    }
  }

  OwnedAnimal? getOwnedAnimal(String animalId) => _collectionBox.get(animalId);

  Future<void> levelUpAnimal(String animalId) async {
    final animal = _collectionBox.get(animalId);
    if (animal != null) {
      animal.level += 1;
      await animal.save();
    }
  }
}

final storageService = StorageService();
```

- [ ] **Step 2: Verify no analysis errors**

```bash
flutter analyze lib/services/storage_service.dart
```

Expected: `No issues found!`

- [ ] **Step 3: Commit**

```bash
git add lib/services/storage_service.dart
git commit -m "feat: add StorageService wrapping Hive boxes"
```

---

### Task 6: IdleEngine

**Files:**
- Create: `lib/services/idle_engine.dart`
- Create: `test/services/idle_engine_test.dart`

- [ ] **Step 1: Write the failing test**

Create `test/services/idle_engine_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:animal_horde/services/idle_engine.dart';

void main() {
  group('IdleEngine.calculateOfflineEarnings', () {
    test('returns 0 when no time has elapsed', () {
      final now = DateTime(2026, 4, 13, 12, 0);
      final earnings = IdleEngine.calculateOfflineEarnings(
        lastLogin: now,
        now: now,
        totalIncomePerHour: 10.0,
      );
      expect(earnings, 0.0);
    });

    test('returns correct earnings for 2 hours elapsed', () {
      final lastLogin = DateTime(2026, 4, 13, 10, 0);
      final now = DateTime(2026, 4, 13, 12, 0);
      final earnings = IdleEngine.calculateOfflineEarnings(
        lastLogin: lastLogin,
        now: now,
        totalIncomePerHour: 10.0,
      );
      expect(earnings, closeTo(20.0, 0.001));
    });

    test('caps earnings at 24 hours even if more time has passed', () {
      final lastLogin = DateTime(2026, 4, 11, 12, 0);
      final now = DateTime(2026, 4, 13, 12, 0); // 48 hours later
      const income = 5.0;
      final earnings = IdleEngine.calculateOfflineEarnings(
        lastLogin: lastLogin,
        now: now,
        totalIncomePerHour: income,
      );
      expect(earnings, closeTo(24 * income, 0.001));
    });

    test('returns 0 when totalIncomePerHour is 0', () {
      final lastLogin = DateTime(2026, 4, 13, 10, 0);
      final now = DateTime(2026, 4, 13, 12, 0);
      final earnings = IdleEngine.calculateOfflineEarnings(
        lastLogin: lastLogin,
        now: now,
        totalIncomePerHour: 0.0,
      );
      expect(earnings, 0.0);
    });

    test('handles partial hours correctly', () {
      final lastLogin = DateTime(2026, 4, 13, 10, 0);
      final now = DateTime(2026, 4, 13, 10, 30); // 30 minutes
      final earnings = IdleEngine.calculateOfflineEarnings(
        lastLogin: lastLogin,
        now: now,
        totalIncomePerHour: 2.0,
      );
      expect(earnings, closeTo(1.0, 0.001));
    });
  });

  group('IdleEngine.levelUpCost', () {
    test('level 1 costs 50 coins', () {
      expect(IdleEngine.levelUpCost(currentLevel: 1), 50);
    });

    test('level 5 costs 250 coins', () {
      expect(IdleEngine.levelUpCost(currentLevel: 5), 250);
    });

    test('cost scales linearly with level', () {
      expect(IdleEngine.levelUpCost(currentLevel: 10), 500);
    });
  });
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
flutter test test/services/idle_engine_test.dart
```

Expected: `FAILED` — type not defined

- [ ] **Step 3: Implement `lib/services/idle_engine.dart`**

```dart
class IdleEngine {
  static const double _maxOfflineHours = 24.0;

  /// Calculates coins earned while the app was closed.
  /// [totalIncomePerHour] is the sum of incomePerHour for all habitat animals.
  static double calculateOfflineEarnings({
    required DateTime lastLogin,
    required DateTime now,
    required double totalIncomePerHour,
  }) {
    final elapsed = now.difference(lastLogin);
    final hours = elapsed.inSeconds / 3600.0;
    final cappedHours = hours.clamp(0.0, _maxOfflineHours);
    return cappedHours * totalIncomePerHour;
  }

  /// Cost in coins to level up from [currentLevel] to currentLevel+1.
  /// Formula: 50 × currentLevel (linear).
  static int levelUpCost({required int currentLevel}) => 50 * currentLevel;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
flutter test test/services/idle_engine_test.dart
```

Expected: `All tests passed!`

- [ ] **Step 5: Commit**

```bash
git add lib/services/idle_engine.dart test/services/idle_engine_test.dart
git commit -m "feat: add IdleEngine with offline earnings and level-up cost"
```

---

### Task 7: GachaService

**Files:**
- Create: `lib/services/gacha_service.dart`
- Create: `test/services/gacha_service_test.dart`

- [ ] **Step 1: Write the failing test**

Create `test/services/gacha_service_test.dart`:

```dart
import 'dart:math';
import 'package:flutter_test/flutter_test.dart';
import 'package:animal_horde/models/animal_def.dart';
import 'package:animal_horde/services/gacha_service.dart';

void main() {
  group('GachaService.pull', () {
    test('returns an AnimalDef', () {
      final service = GachaService(random: Random(42));
      final result = service.pull();
      expect(result, isA<AnimalDef>());
    });

    test('rarity distribution approximates spec over many pulls', () {
      final service = GachaService(random: Random(0));
      final counts = <Rarity, int>{for (final r in Rarity.values) r: 0};

      const total = 10000;
      for (int i = 0; i < total; i++) {
        counts[service.pull().rarity] = counts[service.pull().rarity]! + 1;
      }

      // Common ~50%: allow ±5% tolerance
      expect(counts[Rarity.common]! / total, closeTo(0.50, 0.05));
      // Uncommon ~30%
      expect(counts[Rarity.uncommon]! / total, closeTo(0.30, 0.05));
      // Rare ~15%
      expect(counts[Rarity.rare]! / total, closeTo(0.15, 0.05));
      // Epic ~4%
      expect(counts[Rarity.epic]! / total, closeTo(0.04, 0.02));
      // Unique ~1%
      expect(counts[Rarity.unique]! / total, closeTo(0.01, 0.01));
    });

    test('pullTen returns exactly 10 results', () {
      final service = GachaService(random: Random(1));
      final results = service.pullTen(premiumBoost: false);
      expect(results.length, 10);
    });

    test('pullTen with premiumBoost doubles unique weight', () {
      // With boost, unique weight is 2%; run enough pulls to see it show up
      final service = GachaService(random: Random(99));
      final uniqueCounts = <int>[];
      for (int trial = 0; trial < 100; trial++) {
        final results = service.pullTen(premiumBoost: true);
        uniqueCounts.add(results.where((a) => a.rarity == Rarity.unique).length);
      }
      // At least some unique animals should appear across 1000 premium pulls
      final totalUniques = uniqueCounts.fold(0, (a, b) => a + b);
      expect(totalUniques, greaterThan(0));
    });
  });

  group('GachaService.canPullFree', () {
    test('returns true when freePullDate is null', () {
      expect(GachaService.canPullFree(freePullDate: null), isTrue);
    });

    test('returns true when freePullDate is yesterday', () {
      final yesterday = DateTime.now().subtract(const Duration(days: 1));
      expect(GachaService.canPullFree(freePullDate: yesterday), isTrue);
    });

    test('returns false when freePullDate is today', () {
      final today = DateTime.now();
      expect(GachaService.canPullFree(freePullDate: today), isFalse);
    });
  });
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
flutter test test/services/gacha_service_test.dart
```

Expected: `FAILED` — type not defined

- [ ] **Step 3: Implement `lib/services/gacha_service.dart`**

```dart
import 'dart:math';
import '../models/animal_def.dart';
import '../data/animals_data.dart';

class GachaService {
  final Random _random;

  GachaService({Random? random}) : _random = random ?? Random();

  /// Single pull. [premiumBoost] doubles the unique weight (used by premium ×10).
  AnimalDef pull({bool premiumBoost = false}) {
    final rarity = _rollRarity(premiumBoost: premiumBoost);
    final pool = animalsByRarity(rarity);
    return pool[_random.nextInt(pool.length)];
  }

  /// Premium pull: 10 animals, unique chance doubled.
  List<AnimalDef> pullTen({required bool premiumBoost}) {
    return List.generate(10, (_) => pull(premiumBoost: premiumBoost));
  }

  Rarity _rollRarity({bool premiumBoost = false}) {
    double uniqueWeight = Rarity.unique.gachaWeight;
    if (premiumBoost) uniqueWeight *= 2;

    // Rebuild weights with boosted unique
    final weights = {
      Rarity.common: Rarity.common.gachaWeight,
      Rarity.uncommon: Rarity.uncommon.gachaWeight,
      Rarity.rare: Rarity.rare.gachaWeight,
      Rarity.epic: Rarity.epic.gachaWeight,
      Rarity.unique: uniqueWeight,
    };

    final total = weights.values.fold(0.0, (a, b) => a + b);
    double roll = _random.nextDouble() * total;

    for (final entry in weights.entries) {
      roll -= entry.value;
      if (roll <= 0) return entry.key;
    }
    return Rarity.common; // fallback (should never reach)
  }

  /// Returns true if the player can use their free daily pull.
  static bool canPullFree({required DateTime? freePullDate}) {
    if (freePullDate == null) return true;
    final now = DateTime.now();
    return freePullDate.year != now.year ||
        freePullDate.month != now.month ||
        freePullDate.day != now.day;
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
flutter test test/services/gacha_service_test.dart
```

Expected: `All tests passed!`

- [ ] **Step 5: Commit**

```bash
git add lib/services/gacha_service.dart test/services/gacha_service_test.dart
git commit -m "feat: add GachaService with weighted pull and free-pull logic"
```

---

### Task 8: Riverpod providers

**Files:**
- Create: `lib/providers/player_provider.dart`
- Create: `lib/providers/gacha_provider.dart`

- [ ] **Step 1: Implement `lib/providers/player_provider.dart`**

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/player_state.dart';
import '../models/owned_animal.dart';
import '../models/animal_def.dart';
import '../services/storage_service.dart';
import '../services/idle_engine.dart';

class PlayerNotifier extends StateNotifier<PlayerState> {
  final StorageService _storage;

  PlayerNotifier(this._storage) : super(_storage.getOrCreatePlayer());

  /// Call on app launch: calculate offline earnings and update lastLogin.
  /// Returns the coins earned (for showing the banner).
  Future<double> applyOfflineEarnings({required double totalIncomePerHour}) async {
    final earned = IdleEngine.calculateOfflineEarnings(
      lastLogin: state.lastLogin,
      now: DateTime.now(),
      totalIncomePerHour: totalIncomePerHour,
    );
    state.coins += earned;
    state.lastLogin = DateTime.now();
    await _storage.savePlayer(state);
    // Trigger rebuild by reassigning state
    state = state;
    return earned;
  }

  Future<void> spendCoins(double amount) async {
    state.coins -= amount;
    await _storage.savePlayer(state);
    state = state;
  }

  Future<void> spendGems(int amount) async {
    state.gems -= amount;
    await _storage.savePlayer(state);
    state = state;
  }

  Future<void> addCoins(double amount) async {
    state.coins += amount;
    await _storage.savePlayer(state);
    state = state;
  }

  Future<void> placeAnimalInSlot({required int slot, required String animalId}) async {
    state.habitatSlots[slot] = animalId;
    await _storage.savePlayer(state);
    state = state;
  }

  Future<void> removeAnimalFromSlot(int slot) async {
    state.habitatSlots[slot] = '';
    await _storage.savePlayer(state);
    state = state;
  }

  Future<void> markFreePullUsed() async {
    state.freePullUsedToday = true;
    state.freePullDate = DateTime.now();
    await _storage.savePlayer(state);
    state = state;
  }

  Future<void> levelUpAnimal(String animalId) async {
    await _storage.levelUpAnimal(animalId);
    state = state; // force rebuild
  }
}

final playerProvider = StateNotifierProvider<PlayerNotifier, PlayerState>((ref) {
  return PlayerNotifier(storageService);
});

/// Derived provider: sum of incomePerHour for all placed animals.
final habitatIncomeProvider = Provider<double>((ref) {
  final player = ref.watch(playerProvider);
  final collection = storageService.getCollection();
  double total = 0;
  for (final slotId in player.habitatSlots) {
    if (slotId.isEmpty) continue;
    final owned = collection[slotId];
    if (owned == null) continue;
    final def = animalById(slotId);
    if (def == null) continue;
    total += def.effectiveIncome(level: owned.level);
  }
  return total;
});

/// Derived provider: all owned animals map.
final collectionProvider = Provider<Map<String, OwnedAnimal>>((ref) {
  ref.watch(playerProvider); // rebuild when player changes
  return storageService.getCollection();
});
```

- [ ] **Step 2: Implement `lib/providers/gacha_provider.dart`**

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/animal_def.dart';
import '../services/gacha_service.dart';
import '../services/storage_service.dart';
import 'player_provider.dart';

const int _normalPullCoinCost = 100;
const int _premiumPullGemCost = 30;

class GachaNotifier extends StateNotifier<List<AnimalDef>> {
  final GachaService _service;
  final Ref _ref;

  GachaNotifier(this._service, this._ref) : super([]);

  /// Free daily pull. Returns null if not available.
  Future<AnimalDef?> pullFree() async {
    final player = _ref.read(playerProvider);
    if (!GachaService.canPullFree(freePullDate: player.freePullDate)) return null;

    final result = _service.pull();
    await storageService.addOrIncrementAnimal(result.id);
    await _ref.read(playerProvider.notifier).markFreePullUsed();
    state = [result];
    return result;
  }

  /// Normal pull (costs 100 coins).
  Future<AnimalDef?> pullNormal() async {
    final player = _ref.read(playerProvider);
    if (player.coins < _normalPullCoinCost) return null;

    final result = _service.pull();
    await storageService.addOrIncrementAnimal(result.id);
    await _ref.read(playerProvider.notifier).spendCoins(_normalPullCoinCost.toDouble());
    state = [result];
    return result;
  }

  /// Premium pull × 10 (costs 30 gems, doubles unique rate).
  Future<List<AnimalDef>?> pullPremiumTen() async {
    final player = _ref.read(playerProvider);
    if (player.gems < _premiumPullGemCost) return null;

    final results = _service.pullTen(premiumBoost: true);
    for (final animal in results) {
      await storageService.addOrIncrementAnimal(animal.id);
    }
    await _ref.read(playerProvider.notifier).spendGems(_premiumPullGemCost);
    state = results;
    return results;
  }

  void clearResults() => state = [];
}

final gachaProvider = StateNotifierProvider<GachaNotifier, List<AnimalDef>>((ref) {
  return GachaNotifier(GachaService(), ref);
});
```

- [ ] **Step 3: Verify no analysis errors**

```bash
flutter analyze lib/providers/
```

Expected: `No issues found!`

- [ ] **Step 4: Commit**

```bash
git add lib/providers/player_provider.dart lib/providers/gacha_provider.dart
git commit -m "feat: add Riverpod providers for player state and gacha"
```

---

### Task 9: main.dart wiring

**Files:**
- Modify: `lib/main.dart`

- [ ] **Step 1: Replace `lib/main.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'services/storage_service.dart';
import 'screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await storageService.init();
  runApp(const ProviderScope(child: AnimalHordeApp()));
}

class AnimalHordeApp extends StatelessWidget {
  const AnimalHordeApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Animal Horde',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF6366F1),
          brightness: Brightness.dark,
        ),
        useMaterial3: true,
        scaffoldBackgroundColor: const Color(0xFF0F172A),
      ),
      home: const HomeScreen(),
    );
  }
}
```

- [ ] **Step 2: Verify app builds**

```bash
flutter build apk --debug 2>&1 | tail -5
```

Expected: `Built build/app/outputs/flutter-apk/app-debug.apk`

- [ ] **Step 3: Commit**

```bash
git add lib/main.dart
git commit -m "feat: wire Hive init and ProviderScope in main.dart"
```

---

### Task 10: Home screen

**Files:**
- Create: `lib/screens/home_screen.dart`

The home screen shows: top bar (coins/gems/level), habitat grid (8 slots), offline reward banner (shown on first load), bottom nav.

- [ ] **Step 1: Implement `lib/screens/home_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../providers/player_provider.dart';
import '../providers/gacha_provider.dart';
import '../data/animals_data.dart';
import 'collection_screen.dart';
import 'gacha_screen.dart';

class HomeScreen extends ConsumerStatefulWidget {
  const HomeScreen({super.key});

  @override
  ConsumerState<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends ConsumerState<HomeScreen> {
  int _currentTab = 0;
  double? _pendingReward;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) => _applyOfflineEarnings());
  }

  Future<void> _applyOfflineEarnings() async {
    final income = ref.read(habitatIncomeProvider);
    final earned = await ref
        .read(playerProvider.notifier)
        .applyOfflineEarnings(totalIncomePerHour: income);
    if (earned > 0 && mounted) {
      setState(() => _pendingReward = earned);
    }
  }

  @override
  Widget build(BuildContext context) {
    final player = ref.watch(playerProvider);
    final tabs = [
      _buildHomeTab(player),
      const CollectionScreen(),
      const GachaScreen(),
      const _ProfileTab(),
    ];

    return Scaffold(
      body: SafeArea(
        child: Column(
          children: [
            Expanded(child: tabs[_currentTab]),
            _BottomNav(
              currentTab: _currentTab,
              onTap: (i) => setState(() => _currentTab = i),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildHomeTab(dynamic player) {
    return Column(
      children: [
        _TopBar(coins: player.coins, gems: player.gems),
        if (_pendingReward != null)
          _RewardBanner(
            coins: _pendingReward!,
            onCollect: () => setState(() => _pendingReward = null),
          ),
        const Expanded(child: _HabitatGrid()),
      ],
    );
  }
}

class _TopBar extends StatelessWidget {
  final double coins;
  final int gems;

  const _TopBar({required this.coins, required this.gems});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
      color: const Color(0xFF1E293B),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          Row(children: [
            const Text('🪙', style: TextStyle(fontSize: 18)),
            const SizedBox(width: 4),
            Text(
              coins.toStringAsFixed(0),
              style: const TextStyle(
                  color: Color(0xFFFBBF24),
                  fontWeight: FontWeight.bold,
                  fontSize: 16),
            ),
          ]),
          Row(children: [
            const Text('💎', style: TextStyle(fontSize: 18)),
            const SizedBox(width: 4),
            Text(
              '$gems',
              style: const TextStyle(
                  color: Color(0xFF34D399),
                  fontWeight: FontWeight.bold,
                  fontSize: 16),
            ),
          ]),
        ],
      ),
    );
  }
}

class _RewardBanner extends StatelessWidget {
  final double coins;
  final VoidCallback onCollect;

  const _RewardBanner({required this.coins, required this.onCollect});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onCollect,
      child: Container(
        width: double.infinity,
        margin: const EdgeInsets.all(12),
        padding: const EdgeInsets.symmetric(vertical: 12, horizontal: 16),
        decoration: BoxDecoration(
          color: const Color(0xFF14532D),
          border: Border.all(color: const Color(0xFF16A34A)),
          borderRadius: BorderRadius.circular(8),
        ),
        child: Column(
          children: [
            const Text('오프라인 보상',
                style: TextStyle(color: Color(0xFF86EFAC), fontSize: 12)),
            const SizedBox(height: 4),
            Text(
              '+ 🪙 ${coins.toStringAsFixed(0)} 수령하기',
              style: const TextStyle(
                  color: Color(0xFF4ADE80),
                  fontWeight: FontWeight.bold,
                  fontSize: 16),
            ),
          ],
        ),
      ),
    );
  }
}

class _HabitatGrid extends ConsumerWidget {
  const _HabitatGrid();

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final player = ref.watch(playerProvider);

    return Padding(
      padding: const EdgeInsets.all(12),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          const Text('🏡 서식지',
              style: TextStyle(color: Color(0xFF93C5FD), fontSize: 14)),
          const SizedBox(height: 8),
          Expanded(
            child: GridView.builder(
              gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 4,
                crossAxisSpacing: 6,
                mainAxisSpacing: 6,
              ),
              itemCount: 8,
              itemBuilder: (context, index) {
                final slotId = player.habitatSlots[index];
                if (slotId.isEmpty) {
                  return Container(
                    decoration: BoxDecoration(
                      color: const Color(0xFF0F172A),
                      borderRadius: BorderRadius.circular(6),
                      border: Border.all(color: const Color(0xFF1E293B)),
                    ),
                    child: const Icon(Icons.add,
                        color: Color(0xFF334155), size: 24),
                  );
                }
                final def = animalById(slotId);
                return Container(
                  decoration: BoxDecoration(
                    color: const Color(0xFF1E3A5F),
                    borderRadius: BorderRadius.circular(6),
                  ),
                  child: Center(
                    child: Text(
                      _emojiFor(def?.baseType ?? ''),
                      style: const TextStyle(fontSize: 24),
                    ),
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }

  String _emojiFor(String baseType) {
    const map = {
      'cat': '🐱', 'dog': '🐶', 'rabbit': '🐰', 'hamster': '🐹',
      'fox': '🦊', 'bear': '🐻', 'penguin': '🐧', 'owl': '🦉',
      'raccoon': '🦝', 'otter': '🦦', 'axolotl': '🦎', 'snow_leopard': '🐆',
      'beluga': '🐳', 'puffin': '🐦', 'white_peacock': '🦚',
      'sea_turtle': '🐢', 'octopus': '🐙', 'flamingo': '🦩',
      'capybara': '🐀', 'alpaca': '🦙',
    };
    return map[baseType] ?? '🐾';
  }
}

class _BottomNav extends StatelessWidget {
  final int currentTab;
  final ValueChanged<int> onTap;

  const _BottomNav({required this.currentTab, required this.onTap});

  @override
  Widget build(BuildContext context) {
    const tabs = [
      ('🏠', '홈'), ('📖', '도감'), ('🎰', '뽑기'), ('👤', '내 정보')
    ];
    return Container(
      color: const Color(0xFF1E293B),
      padding: const EdgeInsets.symmetric(vertical: 6, horizontal: 8),
      child: Row(
        children: [
          for (int i = 0; i < tabs.length; i++)
            Expanded(
              child: GestureDetector(
                onTap: () => onTap(i),
                child: Container(
                  padding: const EdgeInsets.symmetric(vertical: 6),
                  decoration: BoxDecoration(
                    color: currentTab == i
                        ? const Color(0xFF1E40AF)
                        : Colors.transparent,
                    borderRadius: BorderRadius.circular(6),
                  ),
                  child: Column(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      Text(tabs[i].$1,
                          style: const TextStyle(fontSize: 18)),
                      Text(
                        tabs[i].$2,
                        style: TextStyle(
                          fontSize: 10,
                          color: currentTab == i
                              ? const Color(0xFF93C5FD)
                              : const Color(0xFF64748B),
                        ),
                      ),
                    ],
                  ),
                ),
              ),
            ),
        ],
      ),
    );
  }
}

class _ProfileTab extends StatelessWidget {
  const _ProfileTab();

  @override
  Widget build(BuildContext context) {
    return const Center(
      child: Text('내 정보 (Phase 2)',
          style: TextStyle(color: Color(0xFF64748B))),
    );
  }
}
```

- [ ] **Step 2: Run a hot-reload check**

```bash
flutter analyze lib/screens/home_screen.dart
```

Expected: `No issues found!`

- [ ] **Step 3: Commit**

```bash
git add lib/screens/home_screen.dart
git commit -m "feat: add HomeScreen with habitat grid and offline reward banner"
```

---

### Task 11: Collection screen

**Files:**
- Create: `lib/screens/collection_screen.dart`

- [ ] **Step 1: Implement `lib/screens/collection_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/animal_def.dart';
import '../data/animals_data.dart';
import '../providers/player_provider.dart';
import 'animal_detail_screen.dart';

class CollectionScreen extends ConsumerStatefulWidget {
  const CollectionScreen({super.key});

  @override
  ConsumerState<CollectionScreen> createState() => _CollectionScreenState();
}

class _CollectionScreenState extends ConsumerState<CollectionScreen> {
  Rarity? _filterRarity; // null = all

  @override
  Widget build(BuildContext context) {
    final collection = ref.watch(collectionProvider);
    final filtered = _filterRarity == null
        ? allAnimals
        : animalsByRarity(_filterRarity!);

    return Column(
      children: [
        _FilterBar(
          selected: _filterRarity,
          onSelect: (r) => setState(() => _filterRarity = r),
        ),
        Padding(
          padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 4),
          child: Align(
            alignment: Alignment.centerLeft,
            child: Text(
              '수집 완료: ${collection.length} / 180',
              style: const TextStyle(color: Color(0xFF64748B), fontSize: 12),
            ),
          ),
        ),
        Expanded(
          child: GridView.builder(
            padding: const EdgeInsets.all(8),
            gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
              crossAxisCount: 5,
              crossAxisSpacing: 4,
              mainAxisSpacing: 4,
              childAspectRatio: 0.75,
            ),
            itemCount: filtered.length,
            itemBuilder: (context, index) {
              final def = filtered[index];
              final owned = collection[def.id];
              return _AnimalCard(
                def: def,
                owned: owned != null,
                onTap: owned != null
                    ? () => Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (_) => AnimalDetailScreen(animalId: def.id),
                          ),
                        )
                    : null,
              );
            },
          ),
        ),
      ],
    );
  }
}

class _FilterBar extends StatelessWidget {
  final Rarity? selected;
  final ValueChanged<Rarity?> onSelect;

  const _FilterBar({required this.selected, required this.onSelect});

  @override
  Widget build(BuildContext context) {
    const filters = [
      (null, '전체'),
      (Rarity.common, '⬜'),
      (Rarity.uncommon, '🟩'),
      (Rarity.rare, '🔷'),
      (Rarity.epic, '🟠'),
      (Rarity.unique, '💜'),
    ];

    return SingleChildScrollView(
      scrollDirection: Axis.horizontal,
      padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 8),
      child: Row(
        children: [
          for (final (rarity, label) in filters)
            Padding(
              padding: const EdgeInsets.only(right: 6),
              child: GestureDetector(
                onTap: () => onSelect(rarity),
                child: Container(
                  padding:
                      const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
                  decoration: BoxDecoration(
                    color: selected == rarity
                        ? const Color(0xFF1E40AF)
                        : const Color(0xFF1E293B),
                    borderRadius: BorderRadius.circular(6),
                  ),
                  child: Text(
                    label,
                    style: TextStyle(
                      color: selected == rarity
                          ? const Color(0xFF93C5FD)
                          : const Color(0xFF64748B),
                      fontSize: 12,
                    ),
                  ),
                ),
              ),
            ),
        ],
      ),
    );
  }
}

class _AnimalCard extends StatelessWidget {
  final AnimalDef def;
  final bool owned;
  final VoidCallback? onTap;

  const _AnimalCard({required this.def, required this.owned, this.onTap});

  @override
  Widget build(BuildContext context) {
    final borderColor = _rarityColor(def.rarity);
    return GestureDetector(
      onTap: onTap,
      child: Opacity(
        opacity: owned ? 1.0 : 0.35,
        child: Container(
          decoration: BoxDecoration(
            color: owned ? const Color(0xFF1E293B) : const Color(0xFF0F172A),
            borderRadius: BorderRadius.circular(6),
            border: Border.all(color: borderColor),
          ),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(
                owned ? _emojiFor(def.baseType) : '❓',
                style: const TextStyle(fontSize: 22),
              ),
              const SizedBox(height: 2),
              Text(
                owned ? def.name : '???',
                textAlign: TextAlign.center,
                maxLines: 2,
                overflow: TextOverflow.ellipsis,
                style: TextStyle(
                  fontSize: 8,
                  color: owned ? Colors.white : const Color(0xFF475569),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }

  Color _rarityColor(Rarity rarity) => switch (rarity) {
        Rarity.common => const Color(0xFF475569),
        Rarity.uncommon => const Color(0xFF065F46),
        Rarity.rare => const Color(0xFF0EA5E9),
        Rarity.epic => const Color(0xFF7C2D12),
        Rarity.unique => const Color(0xFF7C3AED),
      };

  String _emojiFor(String baseType) {
    const map = {
      'cat': '🐱', 'dog': '🐶', 'rabbit': '🐰', 'hamster': '🐹',
      'fox': '🦊', 'bear': '🐻', 'penguin': '🐧', 'owl': '🦉',
      'raccoon': '🦝', 'otter': '🦦', 'axolotl': '🦎', 'snow_leopard': '🐆',
      'beluga': '🐳', 'puffin': '🐦', 'white_peacock': '🦚',
      'sea_turtle': '🐢', 'octopus': '🐙', 'flamingo': '🦩',
      'capybara': '🐀', 'alpaca': '🦙',
    };
    return map[baseType] ?? '🐾';
  }
}
```

- [ ] **Step 2: Verify analysis**

```bash
flutter analyze lib/screens/collection_screen.dart
```

Expected: `No issues found!`

- [ ] **Step 3: Commit**

```bash
git add lib/screens/collection_screen.dart
git commit -m "feat: add CollectionScreen with rarity filter and silhouettes"
```

---

### Task 12: Gacha screen

**Files:**
- Create: `lib/screens/gacha_screen.dart`

- [ ] **Step 1: Implement `lib/screens/gacha_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/animal_def.dart';
import '../providers/player_provider.dart';
import '../providers/gacha_provider.dart';
import '../services/gacha_service.dart';

class GachaScreen extends ConsumerStatefulWidget {
  const GachaScreen({super.key});

  @override
  ConsumerState<GachaScreen> createState() => _GachaScreenState();
}

class _GachaScreenState extends ConsumerState<GachaScreen> {
  bool _pulling = false;

  @override
  Widget build(BuildContext context) {
    final player = ref.watch(playerProvider);
    final results = ref.watch(gachaProvider);
    final canFree = GachaService.canPullFree(freePullDate: player.freePullDate);

    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        children: [
          const SizedBox(height: 16),
          const Text('🎁', style: TextStyle(fontSize: 64)),
          const SizedBox(height: 8),
          const Text('Animal Gacha',
              style: TextStyle(
                  color: Colors.white,
                  fontSize: 20,
                  fontWeight: FontWeight.bold)),
          const Text('180종의 동물을 모아보세요!',
              style: TextStyle(color: Color(0xFF64748B), fontSize: 12)),
          const SizedBox(height: 24),
          _PullButton(
            title: '일반 뽑기 ×1',
            subtitle: canFree ? '매일 1회 무료' : '오늘 이미 사용',
            badge: canFree ? 'FREE' : null,
            badgeColor: const Color(0xFF16A34A),
            buttonColor: const Color(0xFF16A34A),
            buttonLabel: canFree ? '무료 뽑기' : '내일 갱신',
            enabled: canFree && !_pulling,
            onTap: _onFreePull,
          ),
          const SizedBox(height: 8),
          _PullButton(
            title: '일반 뽑기 ×1',
            subtitle: '🪙 100',
            buttonColor: const Color(0xFF1E40AF),
            buttonLabel: '뽑기',
            enabled: player.coins >= 100 && !_pulling,
            onTap: _onNormalPull,
          ),
          const SizedBox(height: 8),
          _PullButton(
            title: '프리미엄 뽑기 ×10',
            subtitle: '💎 30 (Unique 확률 2배)',
            titleColor: const Color(0xFFA78BFA),
            borderColor: const Color(0xFF7C3AED),
            buttonColor: const Color(0xFF7C3AED),
            buttonLabel: '뽑기',
            enabled: player.gems >= 30 && !_pulling,
            onTap: _onPremiumPull,
          ),
          if (results.isNotEmpty) ...[
            const SizedBox(height: 24),
            _ResultDisplay(results: results),
          ],
        ],
      ),
    );
  }

  Future<void> _onFreePull() async {
    setState(() => _pulling = true);
    await ref.read(gachaProvider.notifier).pullFree();
    setState(() => _pulling = false);
  }

  Future<void> _onNormalPull() async {
    setState(() => _pulling = true);
    await ref.read(gachaProvider.notifier).pullNormal();
    setState(() => _pulling = false);
  }

  Future<void> _onPremiumPull() async {
    setState(() => _pulling = true);
    await ref.read(gachaProvider.notifier).pullPremiumTen();
    setState(() => _pulling = false);
  }
}

class _PullButton extends StatelessWidget {
  final String title;
  final String subtitle;
  final String? badge;
  final Color? badgeColor;
  final Color? titleColor;
  final Color? borderColor;
  final Color buttonColor;
  final String buttonLabel;
  final bool enabled;
  final VoidCallback onTap;

  const _PullButton({
    required this.title,
    required this.subtitle,
    this.badge,
    this.badgeColor,
    this.titleColor,
    this.borderColor,
    required this.buttonColor,
    required this.buttonLabel,
    required this.enabled,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 14, vertical: 12),
      decoration: BoxDecoration(
        color: const Color(0xFF1E293B),
        borderRadius: BorderRadius.circular(8),
        border: Border.all(
            color: borderColor ?? const Color(0xFF475569)),
      ),
      child: Row(
        children: [
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(title,
                    style: TextStyle(
                        color: titleColor ?? Colors.white,
                        fontWeight: FontWeight.bold,
                        fontSize: 14)),
                Text(subtitle,
                    style: const TextStyle(
                        color: Color(0xFF64748B), fontSize: 11)),
              ],
            ),
          ),
          if (badge != null)
            Container(
              margin: const EdgeInsets.only(right: 8),
              padding:
                  const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
              decoration: BoxDecoration(
                color: badgeColor,
                borderRadius: BorderRadius.circular(4),
              ),
              child: Text(badge!,
                  style: const TextStyle(
                      color: Colors.white,
                      fontSize: 11,
                      fontWeight: FontWeight.bold)),
            ),
          GestureDetector(
            onTap: enabled ? onTap : null,
            child: Container(
              padding:
                  const EdgeInsets.symmetric(horizontal: 14, vertical: 8),
              decoration: BoxDecoration(
                color: enabled ? buttonColor : const Color(0xFF334155),
                borderRadius: BorderRadius.circular(6),
              ),
              child: Text(
                buttonLabel,
                style: TextStyle(
                    color: enabled ? Colors.white : const Color(0xFF64748B),
                    fontSize: 12,
                    fontWeight: FontWeight.bold),
              ),
            ),
          ),
        ],
      ),
    );
  }
}

class _ResultDisplay extends StatelessWidget {
  final List<AnimalDef> results;

  const _ResultDisplay({required this.results});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        const Text('획득!',
            style: TextStyle(
                color: Colors.white,
                fontWeight: FontWeight.bold,
                fontSize: 16)),
        const SizedBox(height: 8),
        Wrap(
          spacing: 8,
          runSpacing: 8,
          children: results
              .map((a) => _ResultCard(animal: a))
              .toList(),
        ),
      ],
    );
  }
}

class _ResultCard extends StatelessWidget {
  final AnimalDef animal;

  const _ResultCard({required this.animal});

  @override
  Widget build(BuildContext context) {
    final borderColor = switch (animal.rarity) {
      Rarity.common => const Color(0xFF475569),
      Rarity.uncommon => const Color(0xFF065F46),
      Rarity.rare => const Color(0xFF0EA5E9),
      Rarity.epic => const Color(0xFF7C2D12),
      Rarity.unique => const Color(0xFF7C3AED),
    };

    return Container(
      width: 64,
      padding: const EdgeInsets.all(8),
      decoration: BoxDecoration(
        color: const Color(0xFF1E293B),
        borderRadius: BorderRadius.circular(8),
        border: Border.all(color: borderColor, width: 2),
      ),
      child: Column(
        children: [
          Text(_emojiFor(animal.baseType),
              style: const TextStyle(fontSize: 24)),
          const SizedBox(height: 2),
          Text(
            animal.name,
            textAlign: TextAlign.center,
            maxLines: 2,
            overflow: TextOverflow.ellipsis,
            style: const TextStyle(color: Colors.white, fontSize: 8),
          ),
        ],
      ),
    );
  }

  String _emojiFor(String baseType) {
    const map = {
      'cat': '🐱', 'dog': '🐶', 'rabbit': '🐰', 'hamster': '🐹',
      'fox': '🦊', 'bear': '🐻', 'penguin': '🐧', 'owl': '🦉',
      'raccoon': '🦝', 'otter': '🦦', 'axolotl': '🦎', 'snow_leopard': '🐆',
      'beluga': '🐳', 'puffin': '🐦', 'white_peacock': '🦚',
      'sea_turtle': '🐢', 'octopus': '🐙', 'flamingo': '🦩',
      'capybara': '🐀', 'alpaca': '🦙',
    };
    return map[baseType] ?? '🐾';
  }
}
```

- [ ] **Step 2: Verify analysis**

```bash
flutter analyze lib/screens/gacha_screen.dart
```

Expected: `No issues found!`

- [ ] **Step 3: Commit**

```bash
git add lib/screens/gacha_screen.dart
git commit -m "feat: add GachaScreen with three pull options and result display"
```

---

### Task 13: Animal detail screen

**Files:**
- Create: `lib/screens/animal_detail_screen.dart`

- [ ] **Step 1: Implement `lib/screens/animal_detail_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../data/animals_data.dart';
import '../models/animal_def.dart';
import '../providers/player_provider.dart';
import '../services/idle_engine.dart';
import '../services/storage_service.dart';

class AnimalDetailScreen extends ConsumerWidget {
  final String animalId;

  const AnimalDetailScreen({super.key, required this.animalId});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final def = animalById(animalId);
    if (def == null) {
      return const Scaffold(body: Center(child: Text('Animal not found')));
    }

    final player = ref.watch(playerProvider);
    final collection = ref.watch(collectionProvider);
    final owned = collection[animalId];
    final level = owned?.level ?? 1;
    final count = owned?.count ?? 0;
    final income = def.effectiveIncome(level: level);
    final levelCost = IdleEngine.levelUpCost(currentLevel: level);
    final canLevelUp = player.coins >= levelCost && owned != null;

    final isInHabitat = player.habitatSlots.contains(animalId);
    final hasEmptySlot = player.habitatSlots.contains('');

    return Scaffold(
      backgroundColor: const Color(0xFF0F172A),
      appBar: AppBar(
        backgroundColor: const Color(0xFF1E293B),
        title: Text(def.name,
            style: const TextStyle(color: Colors.white, fontSize: 16)),
        iconTheme: const IconThemeData(color: Colors.white),
      ),
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            children: [
              const SizedBox(height: 16),
              Text(_emojiFor(def.baseType),
                  style: const TextStyle(fontSize: 72)),
              const SizedBox(height: 8),
              Text(def.name,
                  style: const TextStyle(
                      color: Colors.white,
                      fontWeight: FontWeight.bold,
                      fontSize: 20)),
              const SizedBox(height: 4),
              _RarityBadge(rarity: def.rarity),
              const SizedBox(height: 24),
              Container(
                padding: const EdgeInsets.all(16),
                decoration: BoxDecoration(
                  color: const Color(0xFF1E293B),
                  borderRadius: BorderRadius.circular(8),
                ),
                child: Column(
                  children: [
                    Text('보유 수량: $count마리',
                        style: const TextStyle(
                            color: Color(0xFF64748B), fontSize: 13)),
                    const SizedBox(height: 12),
                    Row(
                      children: [
                        Expanded(
                          child: _StatBox(
                            label: '재화 생성',
                            value: '+${income.toStringAsFixed(1)}/hr',
                            valueColor: const Color(0xFFFBBF24),
                          ),
                        ),
                        const SizedBox(width: 8),
                        Expanded(
                          child: _StatBox(
                            label: '레벨',
                            value: 'Lv.$level',
                            valueColor: const Color(0xFF34D399),
                          ),
                        ),
                      ],
                    ),
                  ],
                ),
              ),
              const SizedBox(height: 16),
              Row(
                children: [
                  Expanded(
                    child: _ActionButton(
                      label: isInHabitat ? '서식지에서 제거' : '서식지 배치',
                      enabled: isInHabitat || (hasEmptySlot && owned != null),
                      color: const Color(0xFF1E40AF),
                      onTap: () => isInHabitat
                          ? _removeFromHabitat(ref, player)
                          : _placeInHabitat(ref, player),
                    ),
                  ),
                  const SizedBox(width: 8),
                  Expanded(
                    child: _ActionButton(
                      label: '레벨업 🪙$levelCost',
                      enabled: canLevelUp,
                      color: const Color(0xFF1E293B),
                      onTap: () => _levelUp(context, ref),
                    ),
                  ),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }

  Future<void> _placeInHabitat(WidgetRef ref, dynamic player) async {
    final emptySlot = (player.habitatSlots as List<String>).indexOf('');
    if (emptySlot == -1) return;
    await ref
        .read(playerProvider.notifier)
        .placeAnimalInSlot(slot: emptySlot, animalId: animalId);
  }

  Future<void> _removeFromHabitat(WidgetRef ref, dynamic player) async {
    final slot = (player.habitatSlots as List<String>).indexOf(animalId);
    if (slot == -1) return;
    await ref.read(playerProvider.notifier).removeAnimalFromSlot(slot);
  }

  Future<void> _levelUp(BuildContext context, WidgetRef ref) async {
    final player = ref.read(playerProvider);
    final owned = storageService.getOwnedAnimal(animalId);
    if (owned == null) return;
    final cost = IdleEngine.levelUpCost(currentLevel: owned.level);
    if (player.coins < cost) return;

    await ref.read(playerProvider.notifier).spendCoins(cost.toDouble());
    await ref.read(playerProvider.notifier).levelUpAnimal(animalId);

    if (context.mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text('레벨 ${owned.level + 1}로 업그레이드!'),
          backgroundColor: const Color(0xFF16A34A),
        ),
      );
    }
  }

  String _emojiFor(String baseType) {
    const map = {
      'cat': '🐱', 'dog': '🐶', 'rabbit': '🐰', 'hamster': '🐹',
      'fox': '🦊', 'bear': '🐻', 'penguin': '🐧', 'owl': '🦉',
      'raccoon': '🦝', 'otter': '🦦', 'axolotl': '🦎', 'snow_leopard': '🐆',
      'beluga': '🐳', 'puffin': '🐦', 'white_peacock': '🦚',
      'sea_turtle': '🐢', 'octopus': '🐙', 'flamingo': '🦩',
      'capybara': '🐀', 'alpaca': '🦙',
    };
    return map[baseType] ?? '🐾';
  }
}

class _RarityBadge extends StatelessWidget {
  final Rarity rarity;
  const _RarityBadge({required this.rarity});

  @override
  Widget build(BuildContext context) {
    final (color, bg) = switch (rarity) {
      Rarity.common => (const Color(0xFFE2E8F0), const Color(0xFF475569)),
      Rarity.uncommon => (const Color(0xFF34D399), const Color(0xFF065F46)),
      Rarity.rare => (const Color(0xFF38BDF8), const Color(0xFF1E3A5F)),
      Rarity.epic => (const Color(0xFFFB923C), const Color(0xFF7C2D12)),
      Rarity.unique => (const Color(0xFFA78BFA), const Color(0xFF3B0764)),
    };
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 4),
      decoration: BoxDecoration(color: bg, borderRadius: BorderRadius.circular(4)),
      child: Text(rarity.displayName,
          style: TextStyle(color: color, fontSize: 11, fontWeight: FontWeight.bold)),
    );
  }
}

class _StatBox extends StatelessWidget {
  final String label;
  final String value;
  final Color valueColor;

  const _StatBox({required this.label, required this.value, required this.valueColor});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(10),
      decoration: BoxDecoration(
        color: const Color(0xFF0F172A),
        borderRadius: BorderRadius.circular(6),
      ),
      child: Column(
        children: [
          Text(label,
              style: const TextStyle(color: Color(0xFF94A3B8), fontSize: 11)),
          const SizedBox(height: 4),
          Text(value,
              style: TextStyle(
                  color: valueColor,
                  fontWeight: FontWeight.bold,
                  fontSize: 16)),
        ],
      ),
    );
  }
}

class _ActionButton extends StatelessWidget {
  final String label;
  final bool enabled;
  final Color color;
  final VoidCallback onTap;

  const _ActionButton({
    required this.label,
    required this.enabled,
    required this.color,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: enabled ? onTap : null,
      child: Container(
        padding: const EdgeInsets.symmetric(vertical: 12),
        decoration: BoxDecoration(
          color: enabled ? color : const Color(0xFF334155),
          borderRadius: BorderRadius.circular(8),
        ),
        child: Text(
          label,
          textAlign: TextAlign.center,
          style: TextStyle(
            color: enabled ? Colors.white : const Color(0xFF64748B),
            fontWeight: FontWeight.bold,
            fontSize: 13,
          ),
        ),
      ),
    );
  }
}
```

- [ ] **Step 2: Verify analysis**

```bash
flutter analyze lib/screens/animal_detail_screen.dart
```

Expected: `No issues found!`

- [ ] **Step 3: Commit**

```bash
git add lib/screens/animal_detail_screen.dart
git commit -m "feat: add AnimalDetailScreen with habitat placement and level-up"
```

---

### Task 14: Full app smoke test

- [ ] **Step 1: Run all unit tests**

```bash
flutter test
```

Expected: All tests pass. Count should be ≥14 (animal_def, animals_data, idle_engine, gacha_service tests).

- [ ] **Step 2: Run full static analysis**

```bash
flutter analyze
```

Expected: `No issues found!`

- [ ] **Step 3: Run debug build**

```bash
flutter build apk --debug
```

Expected: `Built build/app/outputs/flutter-apk/app-debug.apk`

- [ ] **Step 4: Commit final state**

```bash
git add -A
git commit -m "feat: complete Phase 1 Animal Horde app — all screens and services wired"
```

---

## Spec Coverage Checklist

| Spec section | Tasks that implement it |
|---|---|
| 핵심 게임 루프 (idle income on launch) | Task 6 (IdleEngine), Task 8 (playerProvider.applyOfflineEarnings), Task 10 (HomeScreen banner) |
| 가챠 시스템 (3 pull types) | Task 7 (GachaService), Task 8 (gachaProvider), Task 12 (GachaScreen) |
| 5단계 등급 시스템 | Task 2 (Rarity enum), Task 7 (weighted pull) |
| 색상 변형 시스템 (180종) | Task 3 (animals_data.dart generators) |
| 홈 화면 (서식지 그리드 + 보상 배너) | Task 10 |
| 도감 화면 (필터 + ??? 실루엣) | Task 11 |
| 가챠 화면 | Task 12 |
| 동물 상세 화면 (배치 + 레벨업) | Task 13 |
| Hive 오프라인 저장 | Task 4 (models), Task 5 (StorageService) |
| Riverpod 상태 관리 | Task 8 |
| Flutter + Dart 설정 | Task 1 |
