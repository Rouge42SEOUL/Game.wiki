## 개요
- 책임자 : seonhjeo
- 추후 상황에 따라 업데이트 될 예정입니다

## 설명
- 플레이어의 현 움직임 상태를 정의 및 열거합니다.
  - 정의한 움직임 : 서있기(기본 상태), 걷기, 피격당하기, 죽음, 기본 공격중, 스킬 사용중 ...

## 유의점


---

# Player Movement State
- 이 구조체는 플레이어의 움직임의 종류를 나열하는 열거형 구조체입니다.
```
enum PlayerMovementState
{
    Standing,              // 서있는 상태, 아무것도 안 할 시의 상태
    Walking,               // 걷기 상태
    BeAttacked,            // 공격당하는 상태        
    Dead,                  // 사망한 상태
    DoAttack,              // 공격하는 상태
    DoSkill                // 액티브 스킬을 사용하는 상태
}
```