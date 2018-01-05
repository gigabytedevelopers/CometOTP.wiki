Most accounts provide you with a nice QR code to scan when enabling two-factor authentication with them.
But some want you to use a specific app (e.g. their own) even when they are only using a normal OTP algorithm.
On this page we try to collect and share with you ways to get the shared secret for such accounts so you can use them with CometOTP (or whatever APP you want).

**If you know of a way to get to the shared secrets of any accounts like this feel free to add them too.**

# Battle.net

* **Tested on**: Linux (Arch Linux)
* **Requirements**:
  * Python 3 
  * [python-bna](https://github.com/jleclanche/python-bna)
  * [qrencode](https://fukuchi.org/works/qrencode/)
* **Description**:
  1. Go to the [Security Settings](https://us.battle.net/account/management/authenticator.html) of your Battle.net account
  2. Click on [Set up your authenticator](https://us.battle.net/account/management/authenticator.html?authenticatorType=MA&ret=)
  3. Verify your account (e.g. by mail)
  4. Skip the download of the authenticator App by clicking on **Continue**
  5. Run `bna --new` to create a new authenticator and enter the serial it prints on the website
  6. Run `bna` without arguments to generate a code and enter that as well
  7. Check the box to verify that you want to enter a token every time you login
  8. You should get a message confirming the authenticator was added after finishing
  9. Run `bna --otpauth-url` to get your account in UriKey format
  10. Run `bna --otpauth-url | qrencode -t UTF8` to encode the UriKey as QR code
  11. Scan the QR code with CometOTP (or any other 2FA App)

# Symantec VIP (e.g. PayPal)

* **Tested on**: Linux (Arch Linux)
* **Requirements**:
  * Python
  * [python-vipaccess](https://github.com/dlenski/python-vipaccess)
  * [qrencode](https://fukuchi.org/works/qrencode/)
* **Disclaimer**: This description was created for PayPal, it might slightly differ for other pages
* **Short description**:
  1. Log in to PayPal normally and then visit [this link](https://www.paypal.com/cgi-bin/webscr?cmd=_setup-security-key)
  2. Select the second option "Activate your security key"
  3. Run `vipaccess provision -p -t VSMT` in a terminal which will give you an `otpauth://...` URL and an ID that looks something like this: `VSMT12345678`
  4. Copy the URL and run `qrencode -t UTF8 "otpauth://..."` to generate a QR code
  5. Scan the QR code with CometOTP (or any other 2FA App)
  6. Copy the ID and paste it into the first field on the website
  7. Wait for your 2FA App to generate two **consecutive** tokens and enter both in the remaining two fields
  8. Hit **Activate** and you're done
* **Full description / Source**: https://medium.com/@dubistkomisch/set-up-2fa-two-factor-authentication-for-paypal-with-google-authenticator-or-other-totp-client-60fee63bfa4f