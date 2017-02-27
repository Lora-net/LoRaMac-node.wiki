The Wiki page will be updated as soon as new information is available.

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
* Available on develop branch at the end of January 2017.
* The implementation will be checked for compliance as soon as
the compliance tests of LoRaWAN Specification v1.0.2 are available. When the
stack passed all tests, we merge the develop branch into the master branch.

#### Contents:
* Update to LoRaWAN Specification v1.0.2.
* Implementation of Chinese 470-510MHz band.
* Implementation of Australian 915-928MHz band.
* Implementation of AS 923MHz band.
* Implementation of South Korea 920-923MHz band.

#### Status:
* In progress.
* Implementation of Chinese 470-510MHz band available on develop branch.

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
