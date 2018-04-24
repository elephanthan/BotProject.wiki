### 1. 비콘이란?

### 2. 비콘 설정값
| 항목  | 설명  |
|:----:|:---:|
| Interval  | 비콘이 신호를 보내는 간격. 단위는 sec |
| Tx  | 비콘의 신호 세기 단위는 dBm  |
| UUID  | 비콘 ID 상분류  |
| Major  | 비콘 ID 중분류  |
| Minor  | 비콘 ID 하분류  |

### 3. 비콘 SDK 설정값
| 항목  | 설명  |
|:--:|:-----|
| ScanDuration  | 비콘을 스캔하는데 걸리는 시간 <br> ex) 1초 -> 비콘을 스캔하는데 1초 걸림 |
| ScanSleep  | 비콘을 스캔하는 사이의 간격 <br> ex) 3초 -> 비콘을 3초마다 스캔함  |
| ExpirationTime  | 비콘 Region의 유효시간 <br> ex) 5초 -> 비콘 Region의 유효시간은 5초로서 해당 Region에 enter하는 순간 일단 5초간 유효하며 exit이 발생하지 않음  |
| DiscontinuosScan  | 불연속적으로 스캔하는지에 대한 변수 <br> 기본값 : false  |
| RangingTimeOut  | Background에서 Ranging 작동시 기본적으로 10초만 Ranging작업이 이루어지는데, 이를 무시할 것인지에 대한 변수  <br>기본값 false (10초만 Ranging함)  |

### 3. 비콘 설정에 따른 정보
#### 3-1 tx
| 신호세기(tx-power)  | 신호도달거리  |
|:----:|:---:|
| -20dbm  | 3.5m |
| -16dbm  | 7m |
| -12dbm  | 15m |
| -8dbm  | 30m (기본값) |
| -4dbm  | 40m |
| 0dbm  | 50m |
| 4dbm  | 60m |

#### 3-2 interval
| 신호주기(interval)  | 1초당 전송 횟수  |
|:----:|:---:|
| 100ms  | 10회 |
| 100ms  | 10회 |
| 100ms  | 10회 |
| 100ms  | 10회 |
| 100ms  | 10회 |
| 100ms  | 10회 |
| 100ms  | 10회 |
| -16dbm  | 7m |
| -12dbm  | 15m |
| -8dbm  | 30m (기본값) |
| -4dbm  | 40m |
| 0dbm  | 50m |
| 4dbm  | 60m |
