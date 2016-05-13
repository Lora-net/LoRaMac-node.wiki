The Wiki page will be updated as soon as new information is available.

# 1. Roadmap
## 1.1 Release Version 4.2.0
#### Release date:
13.05.2016
#### Contents:
* Update of STM32 Standard Peripheral Library to new STM32 HAL drivers library.
* Only RTC-timer based time will be available from this version on.
* Change time base from microseconds to milliseconds.

#### Status:
* The version has passed all compliance tests.
* Released.


## 1.2 Release Version 4.3.0
#### Release date:
30.05.2016 - 03.06.2016
#### Contents:
* Update to LoRaWAN Specification v1.0.1 ( v1.0.RevB ).
* Push preliminary version of Class B implementation on the develop branch.

#### Status ( 13.05.2016 ):
* Available on develop branch.
* Fixed:
  * Guarantee a maximum time on air.
  * Correct JoinAccept MIC.
  * Remove possibility to not encrypt the payload.
  * Corrected the channels impacted by ChMask.
  * Update DR offset table.
  * Make the RxTimingSetupAns and RxParamSetupAns sticky.
  * Correct maximum payload size for DR2 in NA.
  * Preamble length on EU band.
  * Retransmissions back-off.
* In progress:
  * Simplify RTC timer implementation.
  * Wait for feedback from the LoRa Alliance regarding the back-off algorithm.
  * Testing in progress. Run compliance tests starting at 17.05.2016.

## 1.3 Release Version 5.0.0
#### Release date:
06.06.2016 - 17.06.2016
#### Contents:
* Update to LoRaWAN Specification v1.1
* Class B implementation for EU 863-870MHz ISM band and US 902-928MHz ISM band according to LoRaWAN Specification v1.1. Experimental implementation, as Class B specification isn't fully finalized yet.
* Stop support for v3 wrapper implementation.

## 1.4 Release Version 5.1.0
#### Release date:
20.06.2016 - 30.06.2016
#### Contents:
* Implementation of Chinese 470-510MHz band.
* Implementation of Australian 915-928MHz band.

# 2. API Documentation

A Doxygen documentation is available at: http://stackforce.github.io/LoRaMac-doc/.

# 3. Repository Branches

The workflow of the repository applies to the gitflow workflow. For detailed information, please take a look at: https://github.com/nvie/gitflow or http://nvie.com/posts/a-successful-git-branching-model/.

The repository contains different branches:

* master

  The master branch contains the only stable versions which passes the LoRaWAN compliance tests. Therefore if you checkout the repo without switching the branch, you're automatically using the most recent stable version of the stack.

* develop

  The develop branch provides updates to master branch. It shows the progress of development for the repository. When the develop branch is ready for a release, a release branch will be created at this point. The repository must contain only one develop branch! In general, the develop branch is not a stable version and might not pass the LoRaWAN compliance tests.

* release

  As soon as we branch from develop to release branch, no further features will be integrated for the upcoming release. This branch is basically for polishing and fixing issues that relevant for the upcoming release only. As soon as this version passes the compliance test, it'll be merged into master branch.

* feature

  A feature branch reflects the development process on a specific feature. The repository might contain several feature branches. If a feature is ready, the related feature branch will be merged into the develop branch.
