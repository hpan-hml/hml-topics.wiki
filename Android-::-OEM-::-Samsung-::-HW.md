# Upgrade Process - Samsung Android Appliances

## Overview

**Outline - Complete Update Procedure**

1. Begin Appliance Update
2. **_Back up device_** (ADB)
3. **Upgrade OS** (OTA OS Upgrade)
4. **Update Apps** for New OS (App stores may vary - Google Play, Samsung, Amazon.com, AppBrain, Fdroid) 
5. **_Back up device_** (ADB)
6. **Upgrade firmware** (Samsung Kies)
7. Normal Usage Resumes

**Duration:** Varies by availability of media for OTA OS upgrades, Android App updates, and appliance firmware upgrades.

**Official Documentation**
* _[How Do I Update the Firmware on my Tab 4](http://www.samsung.com/us/support/answer/ANS00032911/243627/)_ - Official Samsung (Android OEM) Support 

**Departures from Official Documentation**
* ADB is applied as a utility for producing a complete device _backup_, before each action of: (1) _OS update_; (2) _Firmware update_. 
    * Although this additional step will require a manner of a familiarity with the ADB shell command line, on the part of the _Device manager_, but this additional step may serve to provide a manner of _data integrity_ for individual _Android appliance users_. 
    * Ideally, this step would be integrated as an option in Samsung Kies, or any analogous OEM-provided desktop software toool -- such that a complete Android OS upgrade could be performed with a minimum of interaction by the user, beginning at the initial OS backup (via ADB) as previous to any OS upgrade on the individual Android appliance.
    * For applications of the Android operating system in Small and Medium Enterprise (SME) and Corporate Enterprise networks, the _Android backup_ procedure may serve to entail a manner of _Content management_ -- such as, insofar as that any individual _Appliance backup image_ would comprise a manner of _Administrative content_, moreover such that the same _Appliance backup image_ must be accessible to the _Appliance manager_, as in the event that an official re-imaging procedure must be performed, using the original _Appliance backup image_ (e.g. in event of device filesystem corruption, or loss of appliance)
* An app update is advised, in this article, before beginning the firmware upgrade

**Notes**
* As Samsung being a company developing a role of an Android platform _Original Equipment Manufacturer_ (OEM), Samsung provides a notable extent of support for the individual Android appliance user
* Functionally, Samsung distributes (1) _Over the Air_ (OTA) _OS updates_ for the baseline Android operating system, on individual Samsung appliance platforms -- so far as that the Android operating system is adapted by Samsung, as per OEM standards for Samsung customers. Samsung also provides (2) _firmware updates_ for individual Samsung appliance models. The firmware updates are available for individual installation from desktop personal computers, via the Samsung Kies platform.
* As provided by the OEM to individual Samsung customers with Samsung devices running newer editions of the _baseline_ Android OS (e.g Android OS major version 5, tag name "Lollipop"),  the Samsung Knox platform is included as a notable feature in newer Samsung distributions of the Android baseline OS.

