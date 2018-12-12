While developing MEME requires a NodeJS environment, it is ultimately distributed to end users as a stand-alone macOS application so no additional technical knowledge is required to install it as was the case for NetCreate and STEP. 

Creating the application from the MEME source code is called "packaging", and we have an npm script (`npm run package`) that does this for you. However, for end users to run the packaged application, it must also be **digitally signed** so it passes the security tests of the macOS [Gatekeeper](https://en.wikipedia.org/wiki/Gatekeeper_(macOS)) subsystem. Additionally, developers may need to request additional access (e.g. to the network) through macOS' [Sandbox](https://developer.apple.com/library/archive/documentation/Security/Conceptual/AppSandboxDesignGuide/AboutAppSandbox/AboutAppSandbox.html) subsystem. 

This page will try to describe the process of signing a macOS application with supporting relevant concepts for developers who are unfamiliar with how it works.

## Code Signing Overview

*For the purposes of this article, "code signing" refers to Apple's procedure for "digitally signing" an application for macOS GateKeeper and Sandbox.*

WORKING THEORY

GateKeeper is a subsystem that checks whether an app has been "signed" by a known developer that Apple has registered. If the developer is known, the user is allowed to run the app. Otherwise, macOS blocks the app from running, displaying a dialog box saying that the app is untrusted.

Apple's online developer portal can be used to create "trusted certificates" that are used to "sign" an application. Apple creates [X.509 Public Key Infrastructure](https://en.wikipedia.org/wiki/X.509) (PKIX) certificates from its own "certificate authority" (CA). *ONLY* Apple's certificates are recognized by Gatekeeper, so you must have a paid Apple Developer account and be a "Team Agent" (the account owner, not a member) to create them.

An X.509 certificates contains:

* identity information (including "subject", the entity that the certificate is representing as being trustworthy).
* the "public key" of the "subject" that is used to decrypt the identify information, thus ensuring it has not been modified. See [public key cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography) for a refresher.
* various other information about the format of the certificate, specific data...not sure yet how this can vary. 

For the purposes of GateKeeper, an application must be "signed" with a "digital signature". This digital signature is specific for the [app bundle](https://developer.apple.com/library/archive/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html#//apple_ref/doc/uid/10000123i-CH101-SW1) which comprises all "runnable code". When you double-click an app icon in the Finder to run it, you are clicking on an app bundle file.

An application's digital signature is commonly called a "code signature", and contains:

* An encrypted "seal", which contains a "digest" of checksums for the runnable code in the bundle.
* A "digital signature" for the developer, which is a certificate as described above. Importantly, it contains the public key that can be used to decrypt the seal.
* A set of "code requirements", which is Apple's terminology for the way GateKeeper will conduct its validation of the app. Code requirements are written in a language of their own.

To sign an app, XCODE provides a command-line utility called `codesign` that is used to write, verify, and display a code signature for an app bundle. Essentially, `codesign` scans the app bundle's runnable code, creates the code signature, then attaches the code signature to the bundle.

The syntax looks like this:
```
codesign --sign SIGNER [--identifier APP_IDENTITY] [-r CODEREQ] [-fv] [path ...]
```
`SIGNER` is a string used to select which certificate (which represents YOU) in your macOS keychain to use for "signing" the code.

`APP_IDENTITY` is a string optionally used to set the "unique identifier string" in the code signature. Every app must have a unique identifier; `codesign` with infer one from the app bundle itself if this string is not provided.

`CODEREQ` specifies a path to the code requirement source files, which are written in the "Code Signing Requirement Language". There is another XCODE utility called `csreq` that can be used to manipulate these files. 
