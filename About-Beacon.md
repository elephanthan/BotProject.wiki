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

### 3. 하드웨어 제품 비교
