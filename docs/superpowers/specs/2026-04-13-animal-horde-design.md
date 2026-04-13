# Animal Horde — Game Design Spec

**Date:** 2026-04-13  
**Status:** Approved  
**Platform:** Mobile (iOS + Android)  
**Engine:** Flutter + Dart  

---

## 1. 게임 개요

**Animal Horde**는 다양한 동물을 수집하고 서식지에 배치하여 오프라인 상태에서도 자동으로 재화를 생성하는 모바일 방치형(Idle) 게임이다.

- **장르:** Idle / Collect-and-Manage
- **아트 스타일:** 귀여운 픽셀아트 (16×16 ~ 32×32 스프라이트)
- **세계관:** 현실 동물 기반 + 판타지 진화형 혼합

---

## 2. 핵심 게임 루프

```
접속 → 오프라인 보상 수령 → 가챠 뽑기 → 동물 관리/배치 → 오프라인 대기 → 반복
```

1. **접속** — 앱 실행 시 lastLogin 기준 경과 시간 계산
2. **오프라인 보상 수령** — 배치된 동물들이 자동 생성한 코인 수령 (최대 24시간 캡)
3. **가챠 뽑기** — 코인/젬을 소비하여 랜덤 동물 획득
4. **동물 관리** — 서식지 배치, 레벨업, 도감 확인
5. **오프라인 대기** — 배치 동물들이 자동으로 재화 생성

---

## 3. 수집 방식

Phase 1에서는 **가챠(뽑기)** 방식이 메인 수집 수단이다.

| 뽑기 종류 | 비용 | 비고 |
|-----------|------|------|
| 일반 뽑기 ×1 | 무료 (1일 1회) | 매일 초기화 |
| 일반 뽑기 ×1 | 코인 100 | 무제한 |
| 프리미엄 뽑기 ×10 | 젬 30 | Unique 확률 2배 |

> Phase 2에서 월드 맵 탐험(야생 동물 조우)과 번식 시스템 추가 예정.

---

## 4. 동물 등급 시스템

5단계 등급 체계. Common~Uncommon은 현실 동물, Rare~Unique는 판타지 변형.

| 등급 | 색상 | 확률 | 설명 | 수입 배율 |
|------|------|------|------|-----------|
| ⬜ Common | 회색 | 50% | 흔한 현실 동물 (고양이, 강아지, 토끼 등) | ×1.0 |
| 🟩 Uncommon | 초록 | 30% | 실제로 희귀한 동물 (아홀로틀, 설표, 벨루가 등) | ×1.8 |
| 🔷 Rare | 파랑 | 15% | 현실 동물 + 속성 결합 (화염 고양이, 빙결 곰 등) | ×3.5 |
| 🟠 Epic | 주황 | 4% | 반판타지 진화형 (달빛 늑대, 숲의 수호자 등) | ×8.0 |
| 💜 Unique | 보라 | 1% | 완전 판타지형 (고양이 드래곤, 구미호 등) | ×20.0 |

---

## 5. 색상 변형 (Color Variant) 시스템

같은 종류의 동물도 색상에 따라 별개의 수집 대상으로 분류된다.

| 등급 | 변형 방식 | 변형 수 | 예시 |
|------|-----------|---------|------|
| Common | 자연 색상 | 5종 | 황갈, 흰색, 검은, 회색, 삼색 고양이 |
| Uncommon | 자연 색상 | 4종 | 흰 설표, 검은 설표, 갈색 설표, 회색 설표 |
| Rare | 속성 색상 | 4종 | 화염, 빙결, 번개, 숲 (속성별 컬러) |
| Epic | 판타지 색상 | 3종 | 금빛, 흑요석, 은빛 |
| Unique | 특수 색상 | 2종 | 황금, 흑요석 |

---

## 6. Phase 1 동물 구성 (총 180종)

**Common/Uncommon** — 각자 별개의 현실 동물 기반.  
**Rare/Epic/Unique** — Common 기반 10종이 단계별로 판타지화된 형태. Uncommon 동물의 판타지 변형은 Phase 2에서 추가.

**Common 기반 동물 10종 (흔한 동물):**
고양이, 강아지, 토끼, 햄스터, 여우, 곰, 펭귄, 올빼미, 너구리, 수달

**Uncommon 기반 동물 10종 (실제 희귀 동물):**
아홀로틀, 설표, 벨루가, 퍼핀, 흰 공작, 바다거북, 문어, 플라밍고, 카피바라, 알파카

| 등급 | 기반 종 | 변형 수 | 소계 |
|------|---------|---------|------|
| Common | Common 10종 | 5 | 50종 |
| Uncommon | Uncommon 10종 | 4 | 40종 |
| Rare | Common 10종의 속성 변형 | 4 | 40종 |
| Epic | Common 10종의 반판타지 변형 | 3 | 30종 |
| Unique | Common 10종의 완전 판타지 변형 | 2 | 20종 |
| **합계** | | | **180종** |

---

## 7. 주요 화면 구성

### 7.1 메인 홈 화면
- 상단: 코인 / 젬 / 레벨 표시
- 중앙: 서식지 그리드 (배치된 동물 8슬롯)
- 오프라인 보상 배너 (접속 시 표시)
- 하단 네비게이션: 홈 / 도감 / 뽑기 / 내 정보

### 7.2 도감 화면
- 전체 / 등급별 필터 탭
- 수집 현황 표시 (23 / 180)
- 미획득 동물: ??? 실루엣으로 표시
- 동물 카드 탭 → 상세 화면 이동

### 7.3 가챠 화면
- 일반 뽑기 (무료 / 코인)
- 프리미엄 뽑기 (젬)
- 뽑기 연출 애니메이션

### 7.4 동물 상세 화면
- 동물 스프라이트, 이름, 등급
- 보유 수량, 시간당 수입, 현재 레벨
- 서식지 배치 버튼
- 레벨업 버튼 (코인 소비)

---

## 8. 기술 아키텍처

### 8.1 기술 스택
- **프레임워크:** Flutter (Dart)
- **상태 관리:** Riverpod
- **로컬 저장소:** Hive (오프라인 진행 데이터 저장)
- **타겟 플랫폼:** iOS + Android

### 8.2 폴더 구조
```
lib/
  models/
    animal.dart          # Animal, Rarity enum, ColorVariant
    player.dart          # Player, HabitatSlot
    gacha_pool.dart      # GachaPool, GachaResult
  screens/
    home_screen.dart
    collection_screen.dart
    gacha_screen.dart
    animal_detail_screen.dart
  providers/
    player_provider.dart
    animal_provider.dart
    idle_provider.dart
  services/
    idle_engine.dart     # 오프라인 경과 시간 → 수입 계산
    gacha_service.dart   # 확률 계산 및 결과 생성
    storage_service.dart # Hive 읽기/쓰기 추상화
  data/
    animals_data.dart    # 180종 동물 정의 데이터
```

### 8.3 핵심 데이터 모델

```dart
enum Rarity { common, uncommon, rare, epic, unique }

class Animal {
  final String id;           // "cat_orange"
  final String baseType;     // "cat"
  final String name;         // "황갈 고양이"
  final Rarity rarity;
  final String colorVariant;
  final double incomePerHour;
  int level;
}

class Player {
  double coins;
  int gems;
  DateTime lastLogin;
  List<Animal> collection;
  List<String?> habitatSlots; // 8슬롯, null = 빈 슬롯
}
```

### 8.4 아이들 엔진

```
앱 실행
  → SharedPreferences에서 lastLogin 읽기
  → 경과 시간 = now - lastLogin (최대 24시간 캡)
  → 배치된 동물들의 incomePerHour 합산
  → coins += totalIncome × elapsedHours
  → lastLogin = now 저장
  → UI에 보상 배너 표시
```

---

## 9. 개발 단계

### Phase 1 (현재 범위)
- [ ] 프로젝트 초기 설정 (Flutter + Riverpod + Hive)
- [ ] 동물 데이터 정의 (180종 메타데이터)
- [ ] 아이들 엔진 (오프라인 수입 계산)
- [ ] 가챠 시스템 (확률 계산 + 연출)
- [ ] 홈 화면 (서식지 그리드 + 보상 배너)
- [ ] 도감 화면 (필터 + 수집 현황)
- [ ] 동물 상세 화면 (배치 + 레벨업)

### Phase 2 (추후)
- [ ] 월드 맵 탐험 시스템
- [ ] 번식 시스템

### Phase 3 (추후)
- [ ] 진화 시스템 (현실 → 판타지)
- [ ] 수익화 모델 결정 및 구현

---

## 10. 미결 사항

- **수익화 모델:** 아직 미정. Phase 3에서 결정 예정.
- **서식지 슬롯 확장:** 초기 8슬롯, 코인/레벨로 확장 가능 여부 추후 결정.
- **중복 동물 처리:** 이미 보유한 동물 재획득 시 코인/재료 전환 여부 추후 결정.
