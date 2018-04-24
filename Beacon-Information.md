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
|:----:|:---:|
| ScanDuration  | ! style="text-align:left;"비콘을 스캔하는데 걸리는 시간 <br> ex) 1sec = 비콘을 스캔하는데 1초 걸림 |
| ScanSleep  | 비콘을 스캔하는 사이의 간격 <br> ex) 3sec = 비콘을 3초마다 스캔함  |
| ExpirationTime  | 비콘 Region의 유효시간 <br> ex) 5sec 비콘 Region의 유효시간은 5초로서 해당 Region에 enter하는 순간 일단 5초간 유효하며 exit이 발생하지 않음  |
| DiscontinuosScan  | 불연속적으로 스캔하는지에 대한 변수 <br> 기본값 : false  |
| RangingTimeOut  | Background에서 Ranging 작동시 기본적으로 10초만 Ranging작업이 이루어지는데, <br> 이를 무시할 것인지에 대한 변수  <br>기본값 false (10초만 Ranging함)  |

### 3. 비콘 설정에 따른 정보
#### 3-1 tx
[[images/beacon_info_tx.png]]

#### 3-2 interval
[[images/beacon_info_interval.png]]