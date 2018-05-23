### 1. 비콘이란?
비콘은 Bluetooth신호를 정기적으로 전송하는 작은 장치입니다. 이 신호는 특정 형식, 즉 통신 프로토콜에 의거하여 문자열과 숫자로 이루어진 신호를 브로드캐스트합니다.


### 2. 비콘 타입
#### 2-1. iBeacon (Apple)
In December 2013, Apple announced iBeacon: the first beacon protocol in the market. iBeacon works with Apple's iOS and Google's Android. The beacon using the iBeacon protocol transmits a so-called UUID. The UUID is a string of 24 numbers, which communicate with an installed Mobile App.

Advantages:
- Widely supported;
- Simple and easy to implement;
- Reliable performance on iOS.

#### 2-2. Eddystone (Google)
Google announced Eddystone in July 2015, after it was renamed from its former name UriBeacon. Beacons with support from Eddystone are able to transmit three different frame-types, which work with both iOS and Android.A single beacon can transmit one, two or all three frametypes. The three frametypes are:

Beacon protocol - Google's Eddystone
URL: a URL (i.e. a website link) is transmitted to the device, eliminating the need for an installed Mobile App.
UID (similar to Apple's UUID): a 16 digit string of characters, which can identify the individual beacon. This UID can activate an installed Mobile App.
TLM: sensor and administrative data from the beacon itself is communicated through telemetry. Currently, examples include the beacon's battery level and its temperature.

Advantages:
- Widely supported;
- Simple and easy to implement;
- Reliable performance on iOS.

#### 2-3 AltBeacon (Radius Networks)
Radius Networks announced AltBeacon in July 2014. This open source beacon protocol was designed to overcome the issue of protocols favouring one vendor over the other.

Advantages:
- Open source;
- Compatibility with other mobile operating platforms;
- More flexibility with a customizable source code.

#### 2-4 GeoBeacon (Tecno-World)
Tecno-World (Pitius Tec S.L., Manufacture-ID 0x015C) announced GeoBeacon in July 2017. This open source beacon protocol was designed for usage in GeoCaching applications due the very compact type of data storage.

Advantages:
- Open source
- Compatibility with other mobile operating platforms;
- High resolution coordinates
- TLM-Data support (Battery life)
- 8 Bytes of user data 

### 2. 비콘 SDK의 수신 신호 관리
#### 2-1 Monitoring
- 사용자(개발자)가 define한 beacon region에 진입 여부를 알 수 있다. (inside / outside / unknown 중 하나), 백그라운드에서 실행 가능하다.
#### 2-2 Ranging
- 근거리의 비콘이 내보내는 정보를 1초 단위로 받는다. (major, minor, accuracy, rssi 등등), monitoring과 함께 구현 시, 백그라운드에서 실행 가능하다.
#### 2-3 부연 설명
- Ranging시에 보여주는 거리정보(accuracy)는 애플의 공식문서에 따르면 약 68%의 정확도를 가지고 있다. (monitoring과 ranging의 백그라운드 실행 가능/불가능은 iOS에서 정해져있는 사항이며 안드로이드 SDK에도 동일하게 적용되어 있다.)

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
| 200ms  | 5회 |
| 318.75ms  | 약 3.12회 |
| 546.25ms  | 약 1.8회 |
| 640ms  | 약 1.56회(기본값) |
| 852.5ms  | 약 1.17회 |
| 1022.5ms  | 약 1회 |
| 1525ms  | 약 0.65회 |