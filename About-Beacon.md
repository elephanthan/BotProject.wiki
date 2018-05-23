### 1. 비콘이란?
Beacons are small devices that enable relatively accurate location within a narrow range. Beacons periodically transmit small amounts of data within a range of approximately 70 meters, and are often used for indoor location technology. Compared to devices based on Global Positioning System (GPS), beacons provide more accurate location information and can be used for indoor location. Various types of beacons exist, which can be classified based on their type of Beacon protocol, power solution and location technology.

### 2. 비콘 타입 (프로토콜)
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

### 3. 하드웨어 제품 비교
- 제조사별 basic 모델들을 비교

| 이미지  | 제조사 / 모델  | 지원 타입  | 배터리 수명<br/>(기본 설정)  | 오픈<br/>소스  | 가격 | 특징  |
|:----:|:--:|:-----:|:--:|:----:|:--:|:-----:|
| <img src="images/beacon_2.jpg" width="100"> | Reco <br/> (beacon starter) | Eddystone, iBeacon | 24-month | X | $25 | 가속, 온도센서, NFC 포함 |
| <img src="images/beacon_1.png" width="100"> | Estimote <br/> (Proximity Beacon)  | Eddystone, iBeacon | 36-month | [GitHub](https://github.com/Estimote) | $25 | 사운드 태그 지원, 개발자 지원 잘 돼있음 |
| <img src="images/beacon_3.png" width="100">  | Gimbal <br/> (Series 21)  | Eddystone, iBeacon | 22-month | X | $15 | 국내 서비스 미지원, 온도 센서 포함 |
| <img src="images/beacon_4.jpg" width="100">  | Kontakt <br/> (Beacon) | Eddystone, iBeacon | 48-month | [GitHub](https://github.com/kontaktio) | $20 | 평범함 |

### 4. 비콘 디바이스 구성요소
디바이스 외형은 업체마다 디자인을 통해 차별화를 두고 있지만, 내부의 구성요소를 거의 동일하다
구성요소는 Board, BLE Chipset, Battery로 구분 할 수 있다.

#### 4-1 BLE Chipset
대표적으로  CSR, Nordic, Ti,  Broadcom 등의 업체에서 칩셋을 공급하고 있다.
특히 Nordic은 BLE 4.2 칩셋을 출시하며,  시장 대응이 빠르게 대처 하고 있다.

#### 4-2 Battery
- 리튬전지 : (CR2450) : 동전만한 크기로 작다는 장점이 있지만 수명이 1년 이내로 짧은 편
- AA전지 : 배터리 수명이 상대적으로 길지만, 디바이스가 리듐전지 보다는 커진다는 단점 존재
- 외부전원 : USB나 외부 전원공급을 통해 안전적으로 전원관리를 할 수 있지만, 오프라인의 특성 상 설치가 어려울 수 있다.

### 5. 제품 선정
- 비콘의 구성은 대부분 비슷하므로 어떤 칩샛을 쓰는지가 중요하다. 즉 구성품이 같다면 하드웨어적으로는 비슷한 성능을 보일 것으로 추측
- 칩샛에 따른 성능 차이 조사 필요
- 이외에는 SDK의 완성도나 개발자 지원이 얼마나 잘되고있는지가 제일 중요하다.