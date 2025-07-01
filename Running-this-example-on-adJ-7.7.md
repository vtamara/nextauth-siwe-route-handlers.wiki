We were able in the branch adJ.

We fixed it by using the solution of https://github.com/nextauthjs/next-auth/discussions/7923

Upgraded it.


Rainbowkit includes the example https://github.com/rainbow-me/rainbowkit/tree/main/packages/rainbowkit-siwe-next-auth.  That example has a client side and a server side. It allows: (1) To connect a wallet, (2) sign a message, (3) authenticate to the server with jwt, (4) the server identifies when a user is connected an its address.

However that exampl is for the page router of next.js.

The example that we forked does the same but using the app router.
