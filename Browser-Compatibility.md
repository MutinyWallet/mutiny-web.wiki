Mutiny requires a modern browser that supports WebAssembly, LocalStorage, and IndexedDB. Some browsers disable these features in private mode.

(We'd love to support more private browsers, but we have to save your wallet data to browser storage or else you will lose funds.)

# Known issues include:

* Firefox in private mode (Or firefox forks with extra privacy settings like Focus). [Related issue](https://bugzilla.mozilla.org/show_bug.cgi?id=781982)
* Brave with "shield" on. [Related issue](https://community.brave.com/t/brave-doesnt-allow-indexeddb-to-function/361652)
* Tor Browser [Related issue](https://bugzilla.mozilla.org/show_bug.cgi?id=1639542)
* Vanadium needs Javascript JIT turned off for "app.mutinywallet.com" [Related issue](https://discuss.grapheneos.org/d/4196-webassembly-on-vanadium)
* Firefox Fennec on Android [Related issue](https://github.com/MutinyWallet/mutiny-web/issues/261)

# Officially supported browsers (we actually test them regularly):

* Safari iOS
* Chrome Desktop / Android
* Firefox Desktop
