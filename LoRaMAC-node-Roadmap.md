The Wiki page will be updated as soon as new information is available.

## Roadmap

[[images/roadmap.png]]

## Release Version 5.0.0
#### Release date:
Approximately two weeks after the release of the LoRaWAN Specification 1.1.
#### Contents:
* Update to LoRaWAN Specification v1.1.
* Class B implementation for EU 863-870MHz ISM band and US 902-928MHz ISM band according to LoRaWAN Specification v1.1.

#### Status:
* Preliminary version available on feature/class_b branch.

***

## Release Version 4.4.2
#### Release date:
-

#### Contents:
* Fix reported issues.
* ClassB feature merge to develop
* Add support for Secure Elements.

#### Compliance Test Status:
-

#### Status:
-

***

## Release Version 4.4.1
#### Release date:
-

#### Contents:
* Fix reported issues:
  * MAC commands do not get flushed on tx [#310]
  * CalculateBackOff is called twice for delayed transmissions? [#282]
  * Any plans to add a flag to prevent delayed transmissions (EU868 duty cycle) [#296]
  * class c & rx2 & crc bad [#283]
  * TX datarate used after join accept [#251]
  * Rx2Channel.Datarate never takes into account [#250]
  * Antenna gain clobbered during joins [#312]
  * sequence of callback calls [#327]
* Addition of a new platform
* Remove interrupt driven events
* Add a notification to inform the application layer to perform an uplink as soon as possible.

#### Compliance Test Status:

#### Status:
-

***

## Release Version 4.4.0
#### Release date:
08.09.2017

#### Contents:
* Update to "LoRaWAN Specification v1.0.2".
* Current version is based on "LoRaWAN Regional Parameters v1.0.2rB" document.
* Implementation of Chinese 470-510MHz band.
* Implementation of Australian 915-928MHz band.
* Implementation of AS923MHz band.
* Implementation of South Korea 920-923MHz band.
* Implementation of India 865Hz band.

#### Compliance Test Status:

| Region        | Verdict       | # Test houses | Comments      |
| ------------- |:-------------:|:-------------:|:--------------|
| EU868         | <font color='green'>PASS</font> | 2 | - |
| US915         | <font color='green'>PASS</font> | 2 | - |
| CN779         | <font color='orange'>Partial PASS</font> | 1 | No certification specification - tests based on EU868 certification - All tests PASS except 1. Join Accept Rx2 parameters not being applied (under investigation) |
| EU433         | <font color='green'>PASS</font> | 1 | No certification specification - tests based on EU868 certification |
| AU915         | <font color='orange'>Not tested yet</font> | 0 | No certification specification |
| CN470         | <font color='orange'>Not tested yet</font> | 0 | No certification specification |
| AS923         | <font color='green'>PASS</font> | 2 | - |
| KR920         | <font color='green'>PASS</font> | 2 | |
| IN865         | <font color='orange'>PASS</font> | 1 | No certification specification - tests based on EU868 certification |

#### Status:
* Released.

***

## Release Version 4.3.2 ( **Last version which is based on LoRaWAN v1.0.1** )
#### Release date:
19.04.2017

#### Contents:
* Compliance according to LoRaWAN Specification v1.0.1.
* Bug fixes for version 4.3.1.

#### Compliance Test Status:

| Region        | Verdict       |
| ------------- |:-------------:|
| EU868         | <font color='green'>PASS</font> |
| US915         | <font color='green'>PASS</font> |

#### Status:
* Released.

***

## Release Version 4.3.1
#### Release date:
27.02.2017

#### Contents:
* US915 compliance according to LoRaWAN Specification v1.0.1.
* Stop support for v3 wrapper implementation.

#### Status:
* The version has passed all compliance tests (EU868 and US915).
* Released.

***

## Release Version 4.3.0
#### Release date:
22.06.2016
#### Contents:
* Update to LoRaWAN Specification v1.0.1.
* Push experimental version of Class B implementation on the branch feature/class_b. Based on LoRaWAN Specification v1.1 experimental Class B Specification.
* Guarantee a maximum time on air.
* Correct JoinAccept MIC.
* Remove possibility to not encrypt the payload.
* Corrected the channels impacted by ChMask.
* Update DR offset table.
* Make the RxTimingSetupAns and RxParamSetupAns sticky.
* Correct maximum payload size for DR2 in NA.
* Preamble length on EU band.
* Retransmissions back-off.
* Simplify RTC timer implementation.

#### Status:
* The version has passed all compliance tests.
* Released.

***

## Release Version 4.2.0
#### Release date:
13.05.2016
#### Contents:
* Update of STM32 Standard Peripheral Library to new STM32 HAL drivers library.
* Only RTC-timer based time will be available from this version on.
* Change time base from microseconds to milliseconds.

#### Status:
* The version has passed all compliance tests.
* Released.
