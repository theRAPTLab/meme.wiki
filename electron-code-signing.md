While developing MEME requires a NodeJS environment, it is ultimately distributed to end users as a stand-alone macOS application so no additional technical knowledge is required to install it as was the case for NetCreate and STEP. 

Creating the application from the MEME source code is called "packaging", and we have an npm script (`npm run package`) that does this for you. However, for end users to run the packaged application, it must also be **digitally signed** so it passes the security tests of the macOS [Gatekeeper](https://en.wikipedia.org/wiki/Gatekeeper_(macOS)) subsystem. Additionally, developers may need to request additional access (e.g. to the network) through macOS' [Sandbox](https://developer.apple.com/library/archive/documentation/Security/Conceptual/AppSandboxDesignGuide/AboutAppSandbox/AboutAppSandbox.html) subsystem. 

This page will try to describe the process of signing a macOS application with supporting relevant concepts for developers who are unfamiliar with how it works.

## Code Signing Overview

*For the purposes of this article, "code signing" refers to Apple's procedure for "digitally signing" an application for GateKeeper and Sandbox.*

WORKING THEORY

GateKeeper is a subsystem that checks whether an app has been "signed" by a known developer that Apple has registered. If the developer is known, the user is allowed to run the app. Otherwise, macOS blocks the app from running, displaying a dialog box saying that the app is untrusted.

Apple uses the X.509 Public Key Infrastructure (PKIX) to create and verify trusted "certificates" that are issued from Apple's on "certificate authority" (CA). 

Certificates contain identity information and the public key of the "subject" that is used to decrypt that information. Since the identity information was signed with the private key of the "subject", only the public key can be used to decrypt it (therefore proving it is unmodified and trustworthy). See [public key cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography) for a refresher.

Certificates are part of any "digital signature", and there are multiple digital signature used by GateKeeper's validation process. GateKeeper works with the "code signature", which contains information that is used to confirm that an application has not been modified by anyone other than its registered creator. 


