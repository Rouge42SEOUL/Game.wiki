# 플레이어
![플레이어 상태 머신](https://user-images.githubusercontent.com/42938826/236988648-babb9531-0990-43bd-85a3-3eaa4e2efd01.PNG)

## 플레이어 상태 종류
- idle : 플레이어에게 아무런 입력값이 없는 상태
- Walking : 플레이어가 방향키로 상하좌우 입력값을 받아 움직이고 있는 상태
- Attacking : 플레이어가 스킬 버튼을 입력받아 공격하고 있는 상태
- PlayerDead : 플레이어의 체력이 0 이하가 되어 플레이어가 사망한 상태

## 플레이어 상태간 전이 조건

### from Idle to
- Idle 싱태에서 입력값 벡터(Movement)가 Vector2.zero가 아니면 Walking 상태로

### from Walking to
- Walking 싱태에서 입력값 벡터(Movement)가 Vector2.zero이면 Idle 상태로

### from Attacking to
- Attacking 상태 내부에 구현된 공격 사이클이 종료되면 Idle 상태로

### from Any State to
- Any State에서 플레이어가 스킬 키를 누르면 Attacking 상태로
- Any State에서 플레이어의 체력이 0 이하가 되어 Died메서드가 호출되면 PlayerDead 상태로

---  

# 적
![적 애니메이션 상태 머신](https://user-images.githubusercontent.com/42938826/236989403-4384b97c-151f-4b27-a92b-1c67b259afce.PNG)

## 적 상태 종류
- idle : 적이 타겟(플레이어)이 없어 가만히 있는 상태
- Walking : 적이 타겟을 찾아 타겟에게 가는 상태
- Attacking : 타겟이 적의 공격범위 안에 들어와 적이 공격을 하고있는 상태
- GetHit : 적이 플레이어에게 피격당한 상태
- Died : 적 체력이 0 이하가 되어 적이 사망한 상태

## 적 상태간 전이 조건

### from Idle to
- idle 싱태에서 타겟 발견 시 Walking으로
- idle 싱태에서 타겟을 발견하였고, 타겟이 공격 거리 안에 있으면 Attacking으로

### from Walking to
- walking 싱태에서 타겟이 공격 거리 안에 있으면 Attacking으로
- walking 싱태에서 타겟이 사라졌으면 idle로

### from Attacking to
- attacking 싱태에서 타겟이 사라지면 idle로

### from GetHit to
- GetHit내부 사이클이 끝난 이후에 idle 상태로

### from Any State to
- any state에서 피격당하면 GetHit 상태로
- any state에서 적의 체력이 0 이하가 되어 Died 함수가 호출되면 Died상태로