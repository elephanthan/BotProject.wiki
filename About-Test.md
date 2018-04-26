## 1. 목적
- 프로젝트에 필요한 비콘 신호를 관리하는 Ranging, Monitoring에 대한 작동을 파악한다.
- Foreground 및 Background에서 각각 정상 작동하는지 파악한다.
- Background에서의 설정 값을 바꾸어가며 가장 적절한 설정 값을 파악한다.

## 2. 방법
- 테스트1(현재 진행하고 있는 테스트)는 출퇴근 봇을 위한 비콘 테스트로서 Background Ranging, Background Monitoring를 진행했다.
- A구역 B구역을 각각 UUID(기본값, 기본값), major(701, 702)으로 값을 넣어 설정하였다.
- 예상 시나리오는 Ranging은 A in - A out - B in - B out, Monitoring은 A in - B in 으로 만들었다.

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
  - Avg time : A in 10회, B in 10회 총 20회의 in 이벤트를 받기 전 까지 기다린 시간들의 총합을 20으로 나눈 값으로 소수점 둘째 자리에서 반올림하였다.