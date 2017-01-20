# PPAP the Game: wiki repository

PPAP 프로젝트 위키

Unity 5.5 기반 개발 중

참고자료: 제안서

문서 수정자는 List-Table Xref 꼬이지 않도록 항상 확인할 것

## Glossary

* 스크린: landscape 1920x1080 (reference: Nexus 5X)
* 손(Hand): 화면 상의 가상의 손, 잡기 판정과 놓기 판정이 있음
    * Lh, Rh: 각각 왼손, 오른손
    * UI/Input system과 잡기 판정
        * FromWherever system: Fruit Ninja와 유사한 드래그 시스템으로 클릭/터치 시작 이후 손이 지나가는 위치에 있는 첫 물체가 손에 잡기 판정을 받음. 화면을 반분해 왼쪽에서 시작하는 터치를 Lh, 오른쪽에서 시작하는 터치를 Rh 처리함. 둘 이상의 터치-손이 잡기 판정을 위해 존재할 수 없음 -- 첫 터치만 잡기를 위해 유효한 손임.
        * FromHandle system: Surgeon Simulator와 유사하게 화면 상에 손 모델이 있고, 이를 손 부위를 눌러 끌어다 쓰는 Virtual Joystick 유사 UI. 왼손과 오른손에서 클릭/터치를 시작해, 클릭/터치가 끝나는 지점에 있는 물체가 손에 잡기 판정을 받음
    * 손의 잡기 판정은 물체에 대해 한 번만 적용되고, 물체는 해당 손이 잡고 있는 물체 리스트에 순서대로 더해짐 (제안서 참조)
    * 놓기 판정은 두 손이 약 1/2 inch 미만의 거리에 접근하는 경우. 그 결과로 양 손 모두 비워짐
* 물체(Target): 제안서에서 '오브젝트'로 표현함
    * Stage 0, 1에서는 P, Ap, Pap만 있음

## Tasks list

Update 2017. 1. 12.

### Input system: prefix A

1. FromWherever system
    1. 잡기 판정 작동 고치기 (잡기 판정은 물체에 대해 한 번만: disable when drag-update)
    2. 놓기 판정 구현하기
2. FromHandle system

### Intro, Stage 시스템: prefix B

1. 시작 화면
2. 스테이지 선택 화면 (Tutorial, Stage 1, Stage 2)
3. 스테이지별 진입조건 및 클리어조건 시스템 (Tutorial clear 시 Stage 1 해금)
    * Tutorial (Stage 0): 항상 진입 가능, PPapApP 완성 시 클리어
    * Stage 1: Tutorial 클리어 시 진입 가능, 40초 점수 2000점 달성 시 클리어
4. Stage 2, Stage 3 구상 (WIP)

### Tutorial 및 Stage 1 공통 시스템: prefix C

1. 비주얼: P, Ap, Pap 구분되게 만들기
    1. 리소스. 기본 Sphere에 Material Shader 입히기
    2. 리소스. 적절한 모델과 텍스처 찾아 적용하고 테스트
    3. 이펙트. 타깃 터치하면 사라지며 이펙트 적용하기
    4. 드래그 트레일러 그리기
2. 어럴: 배경 및 사운드 리소스
    1. Lh P, Lh ApP, Rh P, RhPapP, Lh+Rh PPapApP 각각 사운드 루프 쪼개기 (Stage 0 한정)
    2. "Uh" (Stage 0 한정)
3. 각 target 잡기 판정에 대해 반응 구축하기
    1. 테스트용: 왼쪽 아래, 오른쪽 아래에 UI 텍스트 두고 텍스트에 손 상태 표시하기
    2. 왼쪽 아래, 오른쪽 아래 가장자리에 손 상태 나타내는 이미지 리스트 구현하기 (from side to center)
    3. target object가 사라지거나, 특정 shader가 적용되면서 animate 되어야 함
4. target이 camera space를 벗어나는 경우 없애기 (`Assets/Scripts/TargetDisappear.cs`)
5. Scoring system (`Assets/Scripts/StateMgmtStageGlobal.cs`)
6. Timeout system (`Assets/Scripts/StateMgmtStageGlobal.cs`)

## Done+Todo table

* Done: 완료된 작업
* Todo/Postponed: 요구사항이었으나 구현 불필요하다고 여겨져 구현 미뤄짐
* Todo/Normal: 요구사항임
* Todo/Urgent: 요구사항이며 구현 급함

| prefix | Done | Todo/Postponed | Todo/Normal | Todo/Urgent |
| --- | --- | --- | --- | --- |
| A | A1.1 |  | A1.2 |  |
| B | B1 | B4 | B2, B3 |  |
| C | C1.1, C1.2, C3.1, C5 |  | C2.1, C2.2, C4 | C3.2, C3.3, C1.3, C1.4, C6 |
