# 기획 보류·미정 및 검토 목록

최종 수정일: 2026년 12월 13일

공식 기획서: [마인크래프트 모드 서버 통합 기획서.md](마인크래프트%20모드%20서버%20통합%20기획서.md)

이 문서는 공식 기획서에서 분리한 미해결 항목을 관리한다. 기획서에는 확정된 결정과 그 이유를 유지한다. 아래의 검증 필요 항목은 기존 채택 결정을 보류로 바꾼다는 뜻이 아니며, 실제 설치·구현·테스트를 지금 진행하라는 지시도 아니다. 현재는 기획 단계다.

- 보류: 조건 충족이나 테스트 이후 결정
- 미정: 아직 결정되지 않은 사항
- 검토: 추가 논의·조사가 필요한 사항
- 복구 필요: 기존 기록을 확인해야 하는 사항
- 검증 필요: 확정된 방향의 기술적 가능성·설정·실행 결과 확인이 필요한 사항
- 조건부 재검토: 명시된 조건이 발생하면 다시 논의할 사항

## 1. 모드 채택 보류 및 조건부 검토

- [ ] **[보류] Dungeons and Taverns**: 채택 여부 결정. 기존 문서에는 구체적인 보류 해제 조건이 기록되어 있지 않다.

추가 보류·예비 후보의 상세 검증 조건은 9.6절과 9.8절에서 관리한다.

| 모드 | 상태 | 판단 기준 |
|---|---|---|
| Cosmetic Armor Reworked | 보류 | 방어구 외형·치장 슬롯 호환성 검증 후 채택 |
| Boss Battle Mode | 보류 | 나선비경에서 체력 회복 예외 처리 가능 시 채택, 불가능하면 미채택 |
| RPG Health Bar | 예비 후보 | BetterHP의 목표 체력 UI 구성이 불가능하거나 만족스럽지 않을 경우 검토 |

## 2. 운영 및 공동 마을

- [ ] **[미정] 운영 일정**: 1개월 운영 원칙에 맞는 정확한 개장일·종료일 결정.
- [ ] **[미정] 호스팅**: 업체와 요금제 선정. 사용자가 앞으로 업체를 알아볼 예정이다.
- [ ] **[미정] 마을·광장**: 위치와 배치 결정. 개장 후 친구들과 자원을 모아 함께 건설한다는 원칙은 확정되어 있다.
- [ ] **[미정] 월드 공유**: 운영 종료 후 다른 참여자에게 월드를 공유할지 결정. 사용자 본인의 파일 보관은 확정되어 있다.

## 3. 시간·환경·수면

- [ ] **[추후 논의·복구 필요] 야간 플레이 보완**: In Control!을 통한 지표면 적대적 몬스터 스폰 감소는 확정되었다. 이전에 찾아둔 야간 보완 모드와 동일한지 확인하고, 별도로 누락된 보완 내용이 있으면 복구한다. 기존 기록의 추후 논의 요청을 유지한다.
- [ ] 계절별 게임 내 날씨와 특수 이벤트 세부 설정을 검토한다.

## 4. 생활·음식

- [ ] **[검증 필요] Hands-On 연동 실행 확인**: Hands-On Delight와 신규 채택 Hands-On Let's Do의 실제 Forge 1.20.1 배포 버전·필수 의존성·동시 실행을 확인한다. 유지한 Farm & Charm, Vinery, Bakery, HerbalBrews, Candlelight의 조리 설비·레시피를 확인하고 미지원 설비가 추가 발견되면 확정된 제외 기준을 적용한다.
- [ ] **[검증 필요] 관련 애드온 의존성**: Brewery·Meadow·NetherVinery 제외 후 Let's Do Addon: Compat와 Seasonal Let's Do의 필수·선택 의존성과 남은 기능을 확인한다. 별도 애드온 카테고리의 채택을 이번 작업에서 임의로 취소하지 않는다.

- [ ] **[검토] 자동화 규칙 적용**: 자동화 해당 여부가 애매한 개별 기능의 적용 범위와 안내 정리. 생산·농업·운반 자동화 금지와 안내 중심 운영을 유지하되, 새로 허용한 인벤토리 조작·자동 보충·개인 선택 자동 도구 교체는 예외로 반영한다.
- [ ] **[검토] 식재료·레시피·음식 효과**: 중복 식재료와 조리 레시피 정리, 음식별 효과·획득 난이도·레시피 밸런스 및 음식 애드온의 식재료 호환성 검토.

### 2026-12-08 남은 음식·호환 애드온 소스 확인

자료 확인 결과이며 실제 모드팩 설치·실행·전체 레시피 검증 완료를 뜻하지 않는다. 아래 6개는 이번 조사로 임의 제외하지 않는다. Alex's Caves와 Cave Delight는 12월 9일 재채택했으며 검증 항목은 아래 별도로 기록한다.

| 애드온 | 확인 결과 | 남은 확인 |
|---|---|---|
| My Nether's Delight | Hands-On Delight 공식 조리대 지원표에서 1.20.1 100% 지원으로 표기 | 실제 사용 버전과 전체 요리 흐름 테스트 |
| Jaden's Nether Expansion Delight | 1.20.1-forge 소스에 Farmer's Delight 냄비 22개·도마 8개 레시피, 자체 BlockEntity·Recipe 클래스 없음 | Hands-On 냄비·도마 및 일반 제작·가열 경로 테스트 |
| Starcatcher's Delight | 1.20 브랜치에 Farmer's Delight 냄비 50개·도마 5개, Farm & Charm 냄비 50개·분쇄기 5개 레시피. 같은 음식에 대한 대체 조리 경로이므로 음식 수로 합산하지 않음 | Hands-On Fishing 어획물과 Hands-On Delight/Let's Do 조리 연동 테스트 |
| Legendary Delicacies | 공식 Hands-On 조리대 지원표는 Planned. 일반 FD 레시피 외 재구성 도마·합성 냄비·고대 가마솥 등 자체 설비 존재 | 사용자가 인게임에서 음식·전용 설비를 직접 확인한 뒤 유지·제외 결정. 그 전까지 기존 채택 유지 |
| Let's Do Addon: Compat | 데이터 기반 레시피·태그 호환 팩. 현 구성의 Farm & Charm 보리 수프를 FD 냄비에서 만드는 경로 등 존재. 해당 예시에는 두 모드의 설치 조건이 있음 | 제외한 모드 관련 데이터가 적절히 비활성화되는지 전체 조건 및 배포 파일 확인 |
| Seasonal Let's Do | 1.20.1에서 Serene Seasons 작물 태그에 Farm & Charm·Vinery·HerbalBrews 등을 연결. 작물 ID에 required:false 사용 | 현 버전 작물 ID와 계절·온실 설정 실제 검증. Hands-On 직접 조작 어댑터가 필요한 조리대 모드는 아님 |

Legendary Delicacies 조사 기준은 공식 저장소 커밋 `33a902c4618e1c6b49e7187bd0d60e4127eddbd9`(gradle.properties의 1.1.4/MC 1.20.1)다. 식품 속성이 직접 연결된 등록 아이템 133개를 확인했으며, 설치형 음식·별도 동작 음료까지 포함한 전체 음식 수는 아니다. 일반 FD 냄비 레시피 51개·도마 레시피 24개가 있지만 이것만으로 전용 설비 전체 Hands-On 지원을 의미하지 않는다.

출처:
- [Hands-On Delight 지원표](https://github.com/Pocky-l/handson-delight/blob/57ed5823d78a1cccce68ff5f289cb863f0e2994d/README.md)
- [My Nether's Delight](https://github.com/SoyTutta/MyNethersDelight/tree/1.20.1)
- [Jaden's Nether Expansion Delight](https://github.com/Chaolux1/NetherExpansionDelight/tree/1.20.1-forge)
- [Starcatcher's Delight](https://github.com/wdiscute/Starcatcher-Delight/tree/1.20)
- [Legendary Delicacies 식품 속성](https://github.com/rawchickenNEG/LegendaryDelicacies/blob/33a902c4618e1c6b49e7187bd0d60e4127eddbd9/src/main/java/io/github/rcneg/legendarydelicacies/init/LMDFoodValues.java)
- [Let's Do Addon: Compat](https://github.com/Ninjdai1/letsdo-addon-compat)
- [Seasonal Let's Do](https://github.com/xhyrom/seasonal-letsdo/tree/ver/1.20.1)


### 2026-12-09 탐험 모드 및 요리 애드온 추가 검증

- [ ] **[기술 검증] Alex's Caves + Cave Delight / L_Ender's Cataclysm + L_Ender's Cataclysm Delight**: 네 모드의 채택은 확정이다. Minecraft 1.20.1 Forge 배포 버전·필수 의존성과 동시 실행을 확인한다.
- [ ] **[기술 검증] Hands-On 조리·숙련도**: 두 요리 애드온의 전체 레시피·조리 설비·숙련도 연동을 실제 확인한다. 소스에서 FD 냄비 레시피를 확인했으나 완전 호환이나 실행 검증 완료를 뜻하지 않는다.
- [ ] **[밸런스 검토] L_Ender's Cataclysm Delight 음식 성장**: 공식 README의 음식 섭취 기반 능력치 성장 시스템에 대해 설정 가능 범위와 기존 서버 성장 설계와의 중복을 확인하고 적용 방식을 결정한다.

출처: [Cave Delight 소스](https://github.com/TheValiantSquidward/CaveDelight/tree/9895439522eb372abb41ad10359de9a7708fe7fa), [L_Ender's Cataclysm Delight 소스 및 설명](https://github.com/Chaolux1/LendersDelight/tree/b7ea6689cbadc2721bb1e27c2e3f951b70b1b43c).

## 5. 전투·성장·사망·이동

- [ ] **[검토] Weapons of Miracles 외형** 인계 기준 Forge 1.20.1 후보 중 [BD&Hill](https://modrinth.com/resourcepack/bdhill-reforge-the-sword-edge/version/1.20.1)의 교체 범위가 가장 넓다. 전종 교체 팩은 확인되지 않았다. Blackstar·Nova·Orbit은 손에 든 모델만 변경되며 인벤토리 아이콘은 그대로다. 대형 도끼 4종은 공격 잔상만 바뀐다.
  - [ ] **사츠진 검집 복구 테스트** BD&Hill을 켜면 칼은 바뀌지만 검집이 사라지고, 끄면 기본 검집이 보인다. 수정하지 않은 BD&Hill 원본 위에 검집 렌더 설정만 덮어쓰는 테스트 패치 `BDHill-Satsujin-Sheath-Patch-1.20.1.zip`을 놓는다. 게임에서 **BD&Hill의 새 검집**이 표시되는지 확인한다. 패치는 제작됐으나 복구 결과는 미확인이다.
- [ ] **Nightfall 무기 잠금** 설치본에서 무기 ID와 제작·전리품 등 획득 경로를 확인하고 차단한다. `efn` 전체를 차단하지 않고 방어구·스킬북과 P1nero's Epic X Cataclysm 연동이 유지되는지 검증한다.
- [ ] **[기술 검증·설정 결정] PlayerRevive**: 채택 확정. Forge 1.20.1 배포 버전·필수 의존성과 동시 실행을 확인한다. 구조 대기 시간·구조 소요 시간·부활 후 상태를 정하고, Spiral Abyss의 사망·전멸·웨이브 전환·재도전 처리, Epic RPG: In Combat의 행동 제한, Party HUD 표시와의 호환성을 검증한다. 실제 사망 시 기존 아이템·경험치 유지 정책이 정상 적용되는지도 확인한다.


- [ ] **[기술 검증·세부 기획] Born in Chaos → Spiral Abyss**: 모드 채택과 나선비경 몹 공급 용도는 확정이다. Forge 1.20.1 배포 버전·필수 의존성, 나선비경의 외부 모드 몹 등록·소환 가능 여부, 사용할 몹·난이도·드롭을 확인한다. 사용자 보고상 갑툭튀하는 몹이 있으므로 일반 월드 자연 스폰율은 대폭 조정한다. 대상 몹별 스폰 빈도·조건과 조정 가능한 설정을 확인하고 수치를 결정한다. 사용자가 말한 “은신했다가 튀어나오는 몹”은 Nightmare Stalker로 추정하며, 우선 스폰 조정 후보로 검토한다. 동일 몹 여부와 은신·기습 행동은 인게임에서 확인하기 전까지 미확정으로 둔다. 일반 월드 자연 스폰 허용 범위는 별도로 결정하며, 나선비경 전용 스폰이나 특정 몹 완전 제외로 임의 확정하지 않는다.

- [ ] **전투 전환** Celestisynth는 제외 방향이다. 최종 결정 전까지 해당 모드의 무기 조정·Keres 차단·보스 공통 추가 드롭 작업은 보류한다. 유지 시 기존 제작법과 획득 경로, Keres 제외, 재료 고확률·완성 무기 저확률 안을 재검토한다.
- [ ] [Epic Fight](https://github.com/Antikythera-Studios/epicfight/tree/1.20.1)의 `allowVanillaMelee=true`, `canSwitchPlayerMode=true`, `initialMode=0` 후보를 확인한다. Better Combat 및 Better Combat × Epic Fight Compat는 채택 방향으로, 모드 전환·혼합 파티·중복 공격·전환 악용 여부를 검증한다.
- [ ] Roll·Guard·Parrying 초기 제공 방안과 슬롯 중복, 지급 방법을 확인한다.
- [ ] [P1nero's Epic X Cataclysm](https://github.com/P1neapplell0/P1nero-s-Epic-Cataclysm)은 채택 방향이다. Epic Fight·WOM·Invincible 등 버전 조합, 패링·완벽 회피 시 1포인트와 2 HP 회복, 최대 5포인트 및 `global_charge`·`custom_charge` 설정을 설치본과 대조한다.
- [ ] Weapons of Legendary Monsters는 검토 단계다. 일반 전투와 모션·계수·다단히트·관통·경직·원본 특수기 공존 여부를 비교한다. 다른 모드 장비의 공격 유형 자동 배정도 확인한다.
- [ ] 한 달 안에 희귀 장비와 후반 보스에 접근할 수 있는지 확인한다.
- [ ] **[검토] Legendary Monsters**: 보스·장비 밸런스 검토.
- [ ] **[복구 필요] 기타 장비 모드**: 다른 무기·방어구 모드의 기존 검토 기록 복구. 복구만으로 채택을 확정하지 않는다.
- [ ] **[조건부 재검토] TPA**: 실제 플레이에서 이동이 부담스럽다는 의견이 나오면 도입을 재검토한다. 처음에는 TPA 없이 운영한다.

## 6. 오픈 전 장비·탐험 점검

- [ ] 장비 성능과 획득 난이도, 인챈트 획득·상한·수선, 구조물 빈도와 탐험 전리품에서 심각한 문제가 있는지 확인한다. 세밀한 조정은 후순위다.
## 7. 낚시 구성 전환 및 여가

- [ ] **[검증 필요] Hands-On Fishing + Starcatcher**: 채택은 확정이다. Forge 1.20.1 배포 파일과 Diegesis 공통 버전을 확정하고, 낚싯대 전환·부품·어종·도감·특수 어종·대회 점수의 실제 연동을 검증한다. 공식 소스 확인 기준은 Hands-On Fishing 1.1.1, Diegesis 1.0.0-beta.21 이상, Starcatcher 3.3.10 이상이다.
- [ ] **[검증 필요] Starcatcher's Delight**: Hands-On Fishing으로 잡은 물고기의 요리 재료·레시피 연동을 확인한다. 기존 Starcatcher 미니게임 및 Perfect Catch를 새 구성에 그대로 적용한다고 가정하지 않는다.

- [ ] **[검증 필요] Starcatcher 버전**: 기존에 검토한 Forge 1.20.1 개발 브랜치(3.3.11)와 실제 사용할 배포 버전의 일치 여부 및 해당 버전 소스 확인.

## 8. 모드팩 구성 및 공통 검증

- [ ] 제거 모드의 잔여 설정·데이터팩을 정리하고 Framework는 다른 의존 모드가 없을 때만 제거한다. Arclight 등 하이브리드 서버 검토는 보류한다.
- [ ] 서버·클라이언트의 `config`, `defaultconfigs`, `world/serverconfig`를 확인하고 필요한 항목만 조정한다. 월드 생성 설정을 먼저 적용하고 접속·저장·재시작·부하·백업·배포를 점검한다.
- [ ] **[미정] Forge·모드 배포 버전**: Minecraft 1.20.1 Forge 기준으로 정확한 배포 버전 확정. Let's Do의 유지 대상 Farm&Charm Compat 2종은 해당 환경의 파일 존재를 확인했지만 설치 버전은 확정하지 않았다. 기존 확인 예시는 Bakery 2.0.6, Candlelight 2.0.5이며 출처는 기획서 3.3절에 있다.
- [ ] **[미정] 필수 라이브러리**: Diegesis 포함을 확정했으며, 공통 호환 버전 및 나머지 라이브러리 목록과 버전을 정리한다.
- [ ] **[검증 필요] 설치 구분**: 클라이언트 전용·서버 전용 및 양쪽 설치 여부 분류.
- [ ] **[검증 필요] 모드팩 호환성**: 채택 모드 간 충돌과 실제 플레이 경험 검증, 최적화 모드 호환성 테스트. 모드 이름·지원 버전·기술적 구현 가능성은 최종 개발 전에 공식 자료로 재검증한다.

## 9. 신규 결정의 설정·구현·검증 작업

아래 항목은 확정된 기획을 실현하기 위해 남은 작업이다. 체크되지 않은 구현 항목은 미완료이며, 현재 요청은 문서 반영에 한정한다. 조건부 채택·예비 후보는 검증 통과 전까지 채택 확정으로 바꾸지 않는다.

### 9.2. 농업 및 온실

- [ ] 바닐라 뼛가루의 작물 성장 효과 차단.
- [ ] Farm & Charm 비료가 함께 차단되지 않도록 아이템 단위 예외 처리.
- [ ] Just A Greenhouse 원본 제작법 확인 및 난이도 결정.
- [ ] 일반 유리의 온실 효과 차단 여부 확인.
- [ ] 지하 농사를 통한 계절 제한 우회 차단 여부 확인.

### 9.3. 음식·음료 조정 및 검증

- [ ] [Starcatcher's Delight](https://github.com/wdiscute/Starcatcher-Delight/blob/1.20/src/main/java/com/wdiscute/starcatcher_delight/registry/FoodItem.java) 설치본에서 전설 흡수 V 6000틱, 등급별 허기 +0~4, 공유 SDNutrition의 등록 순서 영향, 필렛 1개당 초밥 4개 또는 단품 1개와 Hands-On 추가 생산량을 확인한다. Config 지원부터 확인한다. 생필렛 흡수 제거·전설 요리 흡수 II 3분은 미확정 후보다.
- [ ] [Vinery](https://github.com/Let-s-Do-Collection/Vinery/tree/1.20.1) 설치본에서 발효와 숙성을 구분하고 `getGameTime()`과 `dayTime` 중 어떤 시간을 쓰는지 확인한다. `daysPerYear`, `yearsPerEffectLevel`, `maxLevel`, 지속 시간 설정과 증폭기 해석을 확인한 뒤 숙성 기간·상한을 정한다.
- [ ] 계절 음식 추가 버프는 유지 여부 미정이다. 여름 찬 음식·겨울 따뜻한 음식에만 중첩 없는 바닐라 효과를 주고 페널티는 없는 기존 안을 검토한다. 채택 시 음식 분류 태그·설치형 음식 판정·강도·지속 시간을 정한다. 자체 개발이 필요하면 오픈 이후로 미루는 방안을 검토한다.

### 9.4. 요리

- [ ] Hands-On 두 냄비의 제작 통계 기준(0~7개 1성, 8~31개 2성, 32개 이상 3성)과 실제 생산량을 비교한다.
- [ ] Farm & Charm·Bakery의 Sweets와 회복 효과, Candlelight 재료 효과 계승·복제, HerbalBrews 히비스커스차의 보스 체력 감소와 파티 전파를 확인한다. 문제가 없으면 원본을 유지한다.

### 9.5. 시간 및 월드

- [ ] 한국천문연구원 출몰시각 API 연동.
- [ ] 강릉 기준 좌표를 확정하고 한국천문연구원 API 응답의 지역명과 일출·일몰 시각을 확인한다.
- [ ] 운영 기간 일출·일몰 데이터 사전 확보 및 저장.
- [ ] 실제 일출·일몰 시각에 맞춘 게임 시간 보정 구현.
- [ ] Serene Seasons와 현실 시간 동기화 시스템 연동 검증.
- [ ] 침대 시간 건너뛰기 차단 구현.
- [ ] 오버월드 지표면 적대적 몬스터 스폰 감소율 결정.
- [ ] In Control! 지표면 및 특수 구조물 예외 설정.
- [ ] 팬텀 막 및 관련 제작 재료의 대체 획득 경로 검토.
- [ ] 최종 모드팩 기준 필수 구조물 및 바이옴 목록 작성.
- [ ] 월드 크기와 시드 결정.
- [ ] SUNRISE Core 개발 저장소 준비.
- [ ] SUNRISE Core에서 월드 경계 안의 필수 구조물·바이옴 검증 기능을 구현하고 미생성 구역과 실제 누락을 구분하는지 확인.
- [ ] Chunky 사전 생성 완료 후 필수 구조물 존재 확인.
- [ ] SUNRISE Core에서 네더·엔드 개방 전 진입 차단을 구현하고 포털·명령어·모드 이동 우회 및 Chunky 사전 생성과의 호환성을 검증.
- [ ] 실제 차원 개방 날짜 결정.

### 9.6. 보스 및 전투

#### 자체 개발 모드 통합 검증

- [ ] SUNRISE Time의 일출·일몰과 계절 전환을 서버 모드팩에서 확인한다.
- [ ] SUNRISE Duel의 배포 빌드를 확인하고 기본 PvP 차단과 결투 중 제3자 피해 차단을 검증한다.

#### Spiral Abyss 파쿠르 — 오픈 첫 비경 필수

- [ ] **세부 기획** 파쿠르 적용 층, 한 명 또는 전원 도착, 제한 시간과 실패 조건, 비행·순간이동, 별 평가 기준를 정한다.
- [ ] **낙하 복귀 구현·검증** 웨이브 전환 시 복귀 지점을 갱신한다. 코스 중간과 끝에서 각각 떨어져도 현재 웨이브 시작점으로 돌아오고 이전 웨이브의 클리어 기록이 유지되는지 확인한다.
- [ ] **맵과 복구** 비경용 파쿠르 맵을 제작한다. 보스 생명주기에 묶인 `BossEnvironments.java`와 `TerrainLayers`의 배치·복구를 보스 없이 재사용할 수 있는지 확인한다. 별도 환경 관리, 구조물 템플릿 및 블록 엔티티 NBT 복구 범위를 검토한다.
- [ ] **판정 연동** 기본 데이터팩에서 전멸 대신 도착을 판정하는 기능은 확인되지 않았다. 기존 전투 판정을 유지하면서 파쿠르만 도착으로 완료하도록 애드온의 연결 지점과 Mixin 호환성을 확인한다.
- [ ] **통합 테스트 우선순위** 몹이 없어도 도착 전에 자동 완료되지 않는지, 도착 시 기존 진행도와 보상이 한 번만 처리되는지, 실패·재도전 때 맵이 복구되는지 확인한다. 서버 모드팩에서 통합 검증이 필요하다.
- 소스 검토: 1.20.1 브랜치 커밋 `139bc21bb4a19bac92c7bef4e60aa70962a8d475`에서 기본 층은 3웨이브 전투이고 마지막 웨이브 적 정리 후 완료된다. 도전 조건 목록에 파쿠르·도착 판정은 없다. 애드온 구현 가능성에 대한 판단이며 실행 검증 완료는 아니다.
- 출처: [FloorController](https://github.com/PlaIsMe/SpiralAbyss/blob/139bc21bb4a19bac92c7bef4e60aa70962a8d475/common/src/main/java/com/pla/spiral_abyss/encounter/FloorController.java), [Challenge](https://github.com/PlaIsMe/SpiralAbyss/blob/139bc21bb4a19bac92c7bef4e60aa70962a8d475/common/src/main/java/com/pla/spiral_abyss/encounter/challenge/Challenge.java).

#### 비경 보스 및 월드 생성

- [ ] **월드 생성 전** Cataclysm 보스의 필드 출현·소환 경로를 조사한다. `data/cataclysm/tags/worldgen/biome/has_structure/` 태그 재정의로 제어 가능한지 새 월드에서 검증한다. 구조물 전체 차단은 미확정이다.
  - 후보는 `soul_black_smith`, `burning_arena`, `cursed_pyramid`, `ancient_factory`, `ruined_citadel`, `sunken_city`, `frosted_prison`, `acropolis`다.
- [ ] Cataclysm 실제 투입 목록을 정하고 하위 몹은 하층 배치를 우선 검토한다. Legendary Monsters는 일부만 후보로 두고 등록 ID·보스 태그·자연 생성 방식을 확인한다.
- [ ] 전용화 후에도 보스 고유 드롭과 하위 몹 재료로 요리·장비를 만들 수 있는지 검증한다. 비경 내 사망 예외는 실제 동작 확인 후 결정한다.

**보류** — 보스 풀을 두 마리로 축소하거나 회차마다 교체하는 작업은 진행하지 않는다. 층별 고정 보스도 채택하지 않았다.

인계 및 [공식 데이터팩 가이드](https://github.com/PlaIsMe/SpiralAbyss/blob/1.20.1/docs/datapack-guide.md) 기준으로 층·웨이브별 잡몹 등급·역할·수·순서와 층별 보상을 조정할 수 있다. 몹 종류는 공용 카테고리 풀(`data/spiral_abyss/mob_pools/`)에서 뽑으므로 변경 시 다른 층과 무한 모드에도 영향이 갈 수 있다. 기본 보스 웨이브는 5층 3웨이브와 6층 2·3웨이브다. 보스도 공용 풀을 쓰며 기본 데이터팩의 층별 보스 고정 방법은 확인되지 않았다. 회차에 저장된 선택은 풀 편집만으로 즉시 재추첨되지 않는다.

#### 공통 전투 검증

- [ ] 공통 보스 태그 구성 및 모드별 누락 보스 확인.
- [ ] 나선비경 내부 몬스터의 일반 드롭 발생 여부 확인.
- [ ] 추가 드롭을 적용할 경우 비경 내부 발생 여부와 별도 차단 필요성을 확인한다.
- [ ] 엔더 드래곤 최대 체력 결정. 엔드 개방 시점의 예상 플레이어 장비 수준과 전투 테스트 결과를 기준으로 한다.
- [ ] 실제 플레이어 장비 수준을 기준으로 엔더 드래곤 전투 난이도 테스트.
- [ ] Average DPS의 기여도별 추가 보상 비활성화 가능 여부 확인.
- [ ] Average DPS의 나선비경 내부 통계 기능 확인.

#### Boss Battle Mode — 채택 보류

- [ ] 모드 자체 설정에서 차원별 적용 제외 기능 확인.
- [ ] 자체 설정으로 불가능할 경우 Mixin 기반 예외 처리 검토.
- [ ] 나선비경 내부에서는 보스 체력 회복이 발생하지 않도록 처리.
- [ ] 안정적인 예외 처리 검증 후 채택 여부를 반영한다. 현재 상태는 보류다.
- [ ] 채택 조건이 충족될 경우 MMORPG 모드 적용을 검증한다.
  - 참여자 사망 시 최대 체력의 10% 회복.
  - 참여자 전멸 시 최대 체력까지 회복.
- [ ] 안정적인 예외 처리가 불가능하면 미채택.

#### PvP 및 결투 시스템

- [ ] 기본 플레이어 간 피해 차단 구현.
- [ ] 1대1 결투 신청 및 수락 시스템 구현.
- [ ] 결투 참여자 사이에서만 PvP 허용.
- [ ] 실제 사망 기반 결투 종료 및 승패 판정 구현.
- [ ] 기권, 접속 종료, 차원 이동 처리.
- [ ] 일반 전투·Epic Fight의 광역 스킬과 혼합 파티에서 아군 피해 차단 검증. 기존 모드·팀 설정으로 처리할 수 없는 부분만 개발한다.
- [ ] 공격에 따른 넉백 및 상태 이상 차단 가능 범위 확인.
- [ ] 결투 신청 유효시간, 카운트다운 및 조작 방식 결정.

### 9.7. 편의성 모드 검증

- [ ] HT's TreeChop과 모드 추가 나무의 호환성 확인.
- [ ] Backpacked 54칸 설정 및 특수 인챈트 확인.
- [ ] Jade 몬스터 전투 정보 비활성화 설정 확인.
- [ ] Jade의 서버 측 정보 표시 제한 가능 여부 확인.
- [ ] BetterHP 숫자형 체력과 바닐라 하트 동시 표시 가능 여부 확인.
- [ ] BetterHP, AppleSkin, SeasonHud, Starcatcher HUD, Epic RPG: Party HUD 간 충돌 확인.
- [ ] **[정보 확인·기술 검증] Epic RPG: Party HUD**: 사용자 추가 보고로 채택은 확정. 현재 명칭은 사용자 표기이며 정확한 배포 페이지·공식 명칭·설치 버전·의존성을 확인한다. Spiral Abyss 파티 시스템과의 자동 연동은 확인 전까지 가정하지 않는다.
- [ ] **[기술 검증·설정 결정] Epic RPG: In Combat**: 채택 확정. 사용자 제공 설명으로 공격·피격 시 전투 상태 활성화 및 블록 설치 등 행동 제한, 설정 지원을 확인했다. Forge 1.20.1 배포 버전·의존성·동시 실행, 전투 해제 시간, 전체 제한 행동과 예외 설정을 확인한다. 차원·몹별 적용 범위 설정 지원 여부와 생활·건축 및 나선비경에 미치는 영향을 검토한 후 운영 설정을 정한다. 비경·보스전 한정 적용은 확정하지 않는다. 출처: [CurseForge](https://www.curseforge.com/minecraft/mc-mods/epic-rpg-incombat), [Modrinth](https://modrinth.com/mod/epic-rpg-incombat). 배포 페이지 직접 열람과 실행 검증은 미완료다.
- [ ] Inventory Profiles Next 자동 도구 교체 기본 비활성화.
- [ ] Simple Voice Chat UDP 포트 설정.
- [ ] Personality와 전투 애니메이션 호환성 확인.
- [ ] Forgematica 생존 모드 기능 및 자재 소모 확인.
- [ ] Effortless Building 대량 설치 시 서버 부하 검증.
- [ ] Effortless Building 블록 교체 및 실행 취소 검증.
- [ ] Effortless Building 아이템 복제 가능성 확인.
- [ ] Visual Anvil의 모드 전용 장비 및 인챈트 호환성 확인.
- [ ] 사망 시 아이템 및 경험치 유지 설정.
- [ ] 사망 좌표 및 차원 안내 기능 구현.
- [ ] Starcatcher 낚시 대회 점수 및 우승자 판정 관련 잠재적 오류 확인.

### 9.8. 채택 보류 모드 검증

#### Cosmetic Armor Reworked

- [ ] 모드 추가 방어구의 외형 렌더링 확인.
- [ ] Backpacked 및 Curios 외형 호환성 확인.
- [ ] 사망 시 치장 슬롯 아이템 보존 여부 확인.
- [ ] 치장 장비의 능력치 중복 적용 및 아이템 복제 가능성 확인.
- [ ] 검증 통과 시 채택.

#### RPG Health Bar

- [ ] BetterHP와 바닐라 하트의 동시 표시가 불가능하거나 만족스럽지 않을 경우 검토.
- [ ] BetterHP 및 AppleSkin과의 동시 사용 가능 여부 확인.
- [ ] 별도의 가로형 HP Bar가 필요한 경우에만 채택 검토.

### 9.9. Enchant Unbinder 기술 검증

채택은 확정이며, 아래 항목은 실제 동작 검증이다.

- [ ] 모드 전용 인챈트 추출 가능 여부 확인.
- [ ] 인챈트북 분리 기능 확인.
- [ ] Visual Anvil과의 호환성 확인.
- [ ] 특수 장비의 고유 데이터 보존 여부 확인.
- [ ] 아이템 및 인챈트 복제 가능성 확인.
- [ ] 멀티플레이 안정성 확인.
- [ ] 문제가 발생하면 대체 모드 없이 제외.

## 10. Hit It 기술 검증

Hit It 채택은 확정이다. 지원 버전·기능·호환성 검증은 별도로 진행한다.

- [ ] Minecraft 1.20.1 Forge 지원 버전 확인.
- [ ] 최종 전투 구성의 다단히트 공격 표시 정확도.
- [ ] 숫자의 가시성 및 애니메이션.
- [ ] 멀티플레이 호환성.
- [ ] 몬스터 최대 체력 및 방어력 비공개 유지.
- [ ] Average DPS와의 기능 중복 및 화면 혼잡도.

## 11. 잠정 일정 및 추가 확인

### 차원 개방 잠정안

차원의 순차 개방과 최초 엔더 드래곤 공동 토벌은 확정이다. 아래 주차 배치는 잠정안이며 확정 일정으로 취급하지 않는다.

| 운영 기간 | 개방 콘텐츠(잠정) |
|---|---|
| 1주차 | 오버월드 |
| 2주차 | 네더 |
| 3주차 | 엔드 및 엔더 드래곤 공동 토벌 |
| 4주차 | 전체 콘텐츠 자유 진행 및 새해 행사 |

- [ ] **[미정] 일정 확정**: 실제 개장·종료일을 기준으로 차원 개방 날짜와 새해 행사 배치 결정. 9.5절의 차원 개방 날짜 결정과 같은 안건으로 관리한다.
- [ ] **[검증 필요] 엔더 드래곤 모드 연동**: 첨부 문서에는 Bosslike Ender Dragon의 True Ending 공식 호환성 패치가 존재한다고 기록되어 있다. 실제 Forge 1.20.1 배포 파일·패치·설정과 동시 실행을 공식 자료 및 테스트로 확인한다. 두 모드의 채택 확정 상태는 유지한다.
- [ ] **Spiral Abyss** 인계에서 확인한 [Forge 1.20.1 배포본 1.0.9](https://www.curseforge.com/minecraft/mc-mods/spiral-abyss/files/9887318)와 실제 설치 파일을 대조하고 차원 ID를 확인한다. 도전·드롭·통계·보스 회복 예외는 9.6절에서 관리한다.
- [ ] **[검증 필요] 신규 채택 19종**: Forge 1.20.1 지원, 필수 선행 모드, 실제 설정 가능 여부 및 서버·클라이언트 설치 구분을 확인한다. 채택 확정과 검증 완료를 구분한다.

## 관리 원칙

- 새 결정이 내려지면 공식 기획서와 이 목록을 함께 갱신한다. 완료·철회된 항목은 미해결 목록에서 제거하고 결정과 사유는 CHANGELOG.md에 기록한다.
- 큰 항목의 일부만 해결되면 해결된 부분만 기획서에 반영하고 나머지는 이 문서에 남긴다.
- 이미 확정된 모드·기능과 아직 검증하지 않은 구현을 구분한다. 자료 확인만으로 실행 테스트 완료를 표시하지 않는다.
