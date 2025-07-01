Rainbowkit includes the example https://github.com/rainbow-me/rainbowkit/tree/main/packages/rainbowkit-siwe-next-auth.  It has a client side and a server side. It allows: (1) To connect a wallet, (2) sign a message, (3) authenticate to the server with jwt, (4) the server identifies when a user is connected an its address.

However that example is for the page router of next.js.

The example https://github.com/0xRowdy/nextauth-siwe-route-handlers (that we forked here) tries to the same but using the app router.  It has a problem with a solution proposed at  https://github.com/nextauthjs/next-auth/discussions/7923

This fork in the branch adJ:
* Includes the mentioned fix
* Upgrades dependencies
* Works on adJ 7.7
