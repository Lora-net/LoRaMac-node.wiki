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

## Release Version 4.4.0
#### Release date:
* Compliance tests are in progress. The version will be released if the implementation
passed all compliance tests.

#### Contents:
* Update to LoRaWAN Specification v1.0.2.
* Current version is based on LoRaWAN_Regional_Parameters_v1_0-20161012_1397_1.pdf document.
* Implementation of Chinese 470-510MHz band.
* Implementation of Australian 915-928MHz band.
* Implementation of AS923MHz band.
* Implementation of South Korea 920-923MHz band.
* Implementation of India 865Hz band.

#### Compliance Test Status:

| Region        | Verdict       | Comments      |
| ------------- |:-------------:|:-------------:|
| EU868         | <font color='green'>PASS</font> | - |
| US915         | <font color='green'>PASS</font> | - |
| CN779         | <font color='orange'>In Progress</font> | - |
| EU433         | <font color='orange'>In Progress</font> | - |
| AU915         | <font color='orange'>In Progress</font> | - |
| CN470         | <font color='orange'>In Progress</font> | - |
| AS923         | <font color='orange'>In Progress</font> | - |
| KR920         | <font color='orange'>In Progress</font> | - |
| IN865         | <font color='orange'>In Progress</font> | Part of v1.1 draft |

#### Status:
* Compliance tests are in progress.
* This version is available on the develop branch now. We have merged the feature/v4.4.0 into the develop branch.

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
