## 1. 목적
- SDK가 난독화되어있어 작동 과정을 정확하게 파악하지 못하는 상황에서 작동 과정을 밟아가며 추측해본다.
- 프로젝트에 필요한 비콘 신호를 관리하는 Ranging, Monitoring에 대한 작동을 파악한다.
- Foreground 및 Background에서 각각 정상 작동하는지 파악한다.
- Background에서의 설정 값을 바꾸어가며 가장 적절한 설정 값을 파악한다.


## 2. 방법
- 현재 Background에서만 진행을 한 상태이다. (Foreground에서는 안정적으로 작동되는 것을 확인함)
- Beacon Hardware Setting은 Tx만 -20dbm으로 변경(반경 3.5m)하고 나머지는 기본값으로 설정해놓았다.
- A구역 B구역을 각각 UUID(기본값, 기본값), major(701, 702)으로 값을 넣어 설정하였다.
- 예상 시나리오는 Ranging은 A in - A out - B in - B out, Monitoring은 A in - B in 으로 만들었다.
- 모든 케이스에서 사용된 비콘은 A구역, B구역 (A와 B 사이의 거리는 약 70미터) 각각 3개를 사용하여 총 6개를 사용하였다.
- SDK의 일부 설정값들을 바꾸어가며 진행하였다.
  - ExpirationTime과 ScanSleep 값을 바꾸어가며 진행하였다. 
  - ScanDuration값은 스캔하는데 걸리는 시간이 1초면 적당한 것 같아서 바꾸지 않았다. 
  - DiscontinuousScan값은 SDK 개발사에서 명시한 기기에 해당하지 않아서 false에서 바꾸지 않았다.
  - RangingTimeOut를 true로 주면 계속 Ranging을 하도록 하기 때문에 베터리소모가 너무 심할 것이라고 판단하여 바꾸지 않았다.

## 3. Case Format
- 양식은 모두 Case#{케이스 순서}({ScanDuration}, {ScanSleep}, {ExpirationTime}, {DiscountinuosScan}, {RangingTimeOut}) - {Ranging or Monitoring}으로 동일하다.

## 4. 진행
- 진행은 각 케이스마다 기본적으로 10번씩 진행하였으며, 최소로 3번 진행하고 진행하면서 가망이 없다고 판단되면 중단하였다.
- 결과는 3가지로 분류하였다. 
  - ○ : 예상 시나리오와 정확히 일치함
  - △ : 예상 시나리오와 일치하지 않으나 A in - B in 순서대로 왔으며 출퇴근을 판단 가능함
  - Ⅹ : 예상 시나리오와 일치하지 않으면서 A in - B in 순서대로 오지도 않아 출퇴근을 판단 불가능함
- Monitoring은 각 케이스마다 Max time과 Avg time을 계산하여 첨부하였다.
  - Max time : A in, B in 이벤트를 받기 전까지 기다린 시간 중 가장 오래 걸린 시간
  - Avg time : A in 10회, B in 10회 총 20회의 in 이벤트를 받기 전 까지 기다린 시간들의 총합을 20으로 나눈 값으로 소수점 둘째 자리에서 반올림 한다.
- Case #1 ~ Case #4에서는 Ranging을 진행하였고, Case #5 ~ Case #7에서는 Monitoring을 진행하였다.

## 5. 결과
- ExpirationTime을 크게 설정하면 exit을 받는데 까지 오래 걸린다. 매우 작게 설정하면 enter와 exit이 구역을 벗어나지 않아도 번갈아가면서 계속 주는 이슈와 Enter를 아예 받지 못하는 이슈가 있다. (아마도 현재 설정된 interval의 기본값인 0.64sec보다 낮추어야 안정적으로 진행될 것으로 판단된다. 하지만 interval값은 battery 수명과 직결된다.)
- ScanSleep을 크게 설정하면 enter를 판단하는데 걸리는 시간이 오래 걸릴 수 있다. 매우 작게 설정하면 enter와 exit을 받는데 불안정하여 오히려 더 오래 걸렸다.
- Background Ranging은 매우 불안하였다. 모든 케이스에서 불안정하였다. A in - A out - B in - B out을 받기 위해 ExpirationTime을 매우 작게 설정하여 불안정성이 높아진것으로 판단된다.
- Background Monitoring은 매우 안정적이었다. 모든 케이스에서 10번 모두 예상 시나리오와 일치하였다. 다만 설정값에 따라 Max time과 Avg time이 다르게 나왔다. 그 중 Case #5가 가장 안정적으로 나온 것을 확인할 수 있다.

## 6. 한계
- 이대로라면 출퇴근은 Background에서 진행되게 된다면 Monitoring방법을 이용해야한다. 다만 출퇴근을 판단받기 위해서는 최대 9초를 기다려야한다는 한계를 가지고 있다.
- Background Ranging으로 장소소개를 세부적으로 진행하고자 한다면 ExpirationTime을 더 크게 설정하고 진행하고 더 적당한 비콘 위치 셋팅이 된 테스트가 필요하다.
