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
* Compliance tests are in progress. The version will be released if the implementation
passed all compliance tests.

#### Contents:
* Update to LoRaWAN Specification v1.0.2.
* Add new regions according to LoRaWAN_Regional_Parameters_v1_0-20161012_1397_1-2.pdf
* Update Europe 863-870MHz and US 902-928MHz regions.
* Implementation of Chinese 470-510MHz region.
* Implementation of Australian 915-928MHz region.
* Implementation of AS 923MHz region.
* Implementation of South Korea 920-923MHz region.
* Implementation of India 865MHz region.

#### Status:
* Available on feature/v4.4.0 branch.
* Compliance tests are in progress.
* Implementation of all regions is available on feature/v4.4.0 branch.

#### Known Issues:
* RX problem in IN 865MHz region.
* After some time, nodes operating in KR920 and AS923 regions stop sending uplinks.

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
