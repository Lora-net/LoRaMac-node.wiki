# The Wiki page will be updated as soon as new information is available

## Roadmap (to be updated)

![Roadmap](images/roadmap.png)

## Release Version 5.0.0

#### Release date

* When at least 2 test houses have certified the implementation

#### Contents

* Please refer to [Release Version 5.0.0](https://github.com/Lora-net/LoRaMac-node/milestone/3)

* Update to [LoRaWAN Specification v1.1](https://lora-alliance.org/resource-hub/lorawantm-specification-v11) and [LoRaWAN Regional Parameters v1.1rB](https://lora-alliance.org/resource-hub/lorawantm-regional-parameters-v11rb) specifications.

* Software emulated secure-element implementation. Please refer to the [Secure element API](https://github.com/Lora-net/LoRaMac-node/wiki/secure-element) document for further information.

#### Compliance Test Status

| Region        | Verdict       | # Test houses | Comments      |
| ------------- |:-------------:|:-------------:|:--------------|
| EU868         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| US915         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| CN779         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| EU433         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| AU915         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| CN470         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| AS923         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| KR920         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| IN865         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| RU864         | <font color='orange'>Not tested</font> | 0 | No certification specification |

#### Status

* Under development, current development implementation available on [feature/5.0.0](https://github.com/Lora-net/LoRaMac-node/tree/feature/5.0.0) branch. Not fully tested due to the lack of known network server implementations.

***

## Release Version 4.4.2

#### Release date

* When at least 2 test houses have certified the implementation

#### Contents

* Please refer to [Release Version 4.4.2](https://github.com/Lora-net/LoRaMac-node/milestone/2)

* Update to [LoRaWAN Specification v1.0.3](https://lora-alliance.org/resource-hub/lorawantm-specification-v103) and [LoRaWAN Regional Parameters v1.0.3rA](https://www.lora-alliance.org/resource-hub/lorawantm-regional-parameters-v103ra) specifications.

* Software emulated secure-element implementation. Please refer to the [Secure element API](https://github.com/Lora-net/LoRaMac-node/wiki/secure-element) document for further information.

#### Compliance Test Status

| Region        | Verdict       | # Test houses | Comments      |
| ------------- |:-------------:|:-------------:|:--------------|
| EU868         | <font color='orange'>Not tested</font> | 0 | - |
| US915         | <font color='orange'>Not tested</font> | 0 | - |
| CN779         | <font color='orange'>Not tested</font> | 0 | No certification specification - tests based on EU868 certification |
| EU433         | <font color='orange'>Not tested</font> | 0 | No certification specification - tests based on EU868 certification |
| AU915         | <font color='orange'>Not tested</font> | 0 | No certification specification - tests based on US915 certification |
| CN470         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| AS923         | <font color='orange'>Not tested</font> | 0 | - |
| KR920         | <font color='orange'>Not tested</font> | 0 | - |
| IN865         | <font color='orange'>Not tested</font> | 0 | - |
| RU864         | <font color='orange'>Not tested</font> | 0 | No certification specification |

#### Status

* Under development, current development implementation available on [develop](https://github.com/Lora-net/LoRaMac-node/tree/develop) branch.

***

## Release Version 4.4.1

#### Release date

07.03.2018

#### Contents

* General
    1. Release based on "LoRaWAN specification 1.0.2" and "LoRaWAN Regional Parameters v1.0.2rB"
    2. Added SX126x radio support.
    3. Added NucleoL073 and NucleoL152 board platforms support.
    4. Added Microchip/Atmel SAML21 Xplained Pro hardware platform support.
    5. Added CMAKE build system support
    6. Removed CoIDE projects support
    7. Removed Keil projects support

* LoRaWAN
    1. GitHub reported issues corrections. Please refer to [Release Version 4.4.1](https://github.com/Lora-net/LoRaMac-node/milestone/1)

#### Compliance Test Status

| Region        | Verdict       | # Test houses | Comments      |
| ------------- |:-------------:|:-------------:|:--------------|
| EU868         | <font color='green'>PASS</font> | 2 | - |
| US915         | <font color='green'>PASS</font> | 2 | - |
| CN779         | <font color='green'>PASS</font> | 1 | No certification specification - tests based on EU868 certification |
| EU433         | <font color='orange'>Not tested</font> | 1 | No certification specification - tests based on EU868 certification |
| AU915         | <font color='green'>PASS</font> | 0 | No certification specification - tests based on US915 certification |
| CN470         | <font color='orange'>Not tested</font> | 0 | No certification specification |
| AS923         | <font color='green'>PASS</font> | 2 | - |
| KR920         | <font color='green'>PASS</font> | 1 | - |
| IN865         | <font color='green'>PASS</font> | 2 | - |

#### Status

* Released.

***

## Release Version 4.4.0

#### Release date

08.09.2017

#### Contents

* Update to "LoRaWAN Specification v1.0.2".
* Current version is based on "LoRaWAN Regional Parameters v1.0.2rB" document.
* Implementation of Chinese 470-510MHz band.
* Implementation of Australian 915-928MHz band.
* Implementation of AS923MHz band.
* Implementation of South Korea 920-923MHz band.
* Implementation of India 865Hz band.

#### Compliance Test Status

| Region        | Verdict       | # Test houses | Comments      |
| ------------- |:-------------:|:-------------:|:--------------|
| EU868         | <font color='green'>PASS</font> | 2 | - |
| US915         | <font color='green'>PASS</font> | 2 | - |
| CN779         | <font color='orange'>Partial PASS</font> | 1 | No certification specification - tests based on EU868 certification - All tests PASS except 1. Join Accept Rx2 parameters not being applied (under investigation) |
| EU433         | <font color='green'>PASS</font> | 1 | No certification specification - tests based on EU868 certification |
| AU915         | <font color='orange'>Not tested yet</font> | 0 | No certification specification |
| CN470         | <font color='orange'>Not tested yet</font> | 0 | No certification specification |
| AS923         | <font color='green'>PASS</font> | 2 | - |
| KR920         | <font color='green'>PASS</font> | 2 | - |
| IN865         | <font color='orange'>PASS</font> | 1 | No certification specification - tests based on EU868 certification |

#### Status

* Released.

***

## Release Version 4.3.2 ( **Last version which is based on LoRaWAN v1.0.1** )

#### Release date

19.04.2017

#### Contents

* Compliance according to LoRaWAN Specification v1.0.1.
* Bug fixes for version 4.3.1.

#### Compliance Test Status

| Region        | Verdict       |
| ------------- |:-------------:|
| EU868         | <font color='green'>PASS</font> |
| US915         | <font color='green'>PASS</font> |

#### Status

* Released.

***

## Release Version 4.3.1

#### Release date

27.02.2017

#### Contents

* US915 compliance according to LoRaWAN Specification v1.0.1.
* Stop support for v3 wrapper implementation.

#### Status

* The version has passed all compliance tests (EU868 and US915).
* Released.

***

## Release Version 4.3.0

#### Release date

22.06.2016

#### Contents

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

#### Status

* The version has passed all compliance tests.
* Released.

***

## Release Version 4.2.0

#### Release date

13.05.2016

#### Contents

* Update of STM32 Standard Peripheral Library to new STM32 HAL drivers library.
* Only RTC-timer based time will be available from this version on.
* Change time base from microseconds to milliseconds.

#### Status

* The version has passed all compliance tests.
* Released.
