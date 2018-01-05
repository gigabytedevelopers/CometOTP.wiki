

To migrate your accounts from other 2FA apps you have different options, here we will list the ones known to us.

# General purpose

## [android-otp-extractor](https://github.com/puddly/android-otp-extractor)
* **Language**: Python
* **Created by**: [puddly](https://github.com/puddly)
* **Requires**: a rooted phone and access to a PC with ADB and Python 3.6+
* **Generates**:
  - QR codes to be scanned with CometOTP
  - JSON file to be imported with CometOTP as backup (with the `--andotp-backup` option)
* **Supports**:
  - Google Authenticator
  - Microsoft Authenticator
  - Authy
  - Duo Mobile
  - FreeOTP

# FreeOTP

## [freeotp_migrate.py]
* **Language**: Python
* **Created by**: [skorokithakis](https://github.com/skorokithakis)
* **Requires**: access to a PC with ADB and Python 3
* **Generates**: JSON files to be imported as backup in CometOTP

## [freeotp-export](https://github.com/viljoviitanen/freeotp-export)
* **Language**: JavaScript
* **Created by**: [viljoviitanen](https://github.com/viljoviitanen)
* **Requires**: a rooted phone **or** access to a PC with ADB
* **Generates**: QR codes to be scanned with CometOTP
