This page describes the hidden special features implemented in CometOTP.
Most of these features will be **non-standard OTP algorithms** that were implemented on special request.
Since I don't have time to fully support every algorithm out there those are hidden and **only for users that know what they are doing**.
There will be **no further support** for those algorithms other than implementing them.
In most cases the user will have to figure out how to get their **shared secret** for the account they want to add by themselves. Remember: **Google is your friend**! Any questions on how to get the secret will be ignored (like I said, no further support).

# How to enable the special features

0. This only works with all versions of CometOTP, starting from **v1 (initial release)**
1. Go to the "About" page in CometOTP
2. Find the tile that says "Version"
3. Tap it seven times (will start to count after 3 taps)
4. Read **and understand** the dialog that pops up
5. Click on "OK"

After the features are enabled they will persist until you clear the apps data.
Even then already added accounts with non-standard algorithms (from a restored backup for example) will still work, you just won't be able to add new ones.

# Special features

## OTP tokens

### SteamGuard codes
* **Supported since**: **v1**
* **Description**: Steam uses a slightly modified version of the standard TOTP algorithm for its SteamGuard. This version uses letters in addition to numbers to encode the OTP token. Since only the encoding is different this was very easy to implement in addition to the standard TOTP tokens. The only challenging part is for the user to get the shared secret (see below).
* **Limitations**: Trading wont work if you just use CometOTP and not the official authenticator since you won't be able to confirm trades. This will never be implemented as it is far beyond the scope of a simple 2FA app, so please don't ask for it.
* **How to get the shared secret**: A few methods on how to get the shared secret are described [here](https://github.com/SteamTimeIdler/stidler/wiki/Getting-your-%27shared_secret%27-code-for-use-with-Auto-Restarter-on-Mobile-Authentication). The only problem is that the secret is stored base64-encoded and we need it base32-encoded. If you are using a Linux system you can use following command to re-encode it: `echo "< code goes here >" | base64 -d | base32` ([thanks @theo546](https://github.com/flocke/andOTP/issues/38#issuecomment-341259750)). On Windows and other systems you can also use these two online tools: first decode the base64-encoded secret with [this](http://tomeko.net/online_tools/base64.php?lang=en) and then re-encode the resulting hex-string to base32 with [this](http://tomeko.net/online_tools/hex_to_base32.php?lang=en). The resulting base32-string can be input into CometOTP as your accounts _Secret_. **Don't forget to check if CometOTP displays the same token as the app you used to extract the shared secret!**

## Settings

### Enable screenshots
* **Supported since**: **v1**
* **Description**: Allows developers (and users) to take screenshots of the main screen without having to re-compile the app.