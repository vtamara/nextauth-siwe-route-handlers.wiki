Rainbowkit includes the example https://github.com/rainbow-me/rainbowkit/tree/main/packages/rainbowkit-siwe-next-auth.  It has a client side and a server side. It allows: (1) To connect a wallet, (2) sign a message, (3) authenticate to the server with jwt, (4) the server identifies when a user is connected an its address.

However that example is for the page router of next.js.

The example https://github.com/0xRowdy/nextauth-siwe-route-handlers (that we forked here) tries to the same but using the app router.  It has a problem with a solution proposed at  https://github.com/nextauthjs/next-auth/discussions/7923

This fork in the branch adJ:
* Includes the mentioned fix
* Upgrades dependencies
* Works on adJ 7.7

We notice also:

* When we change the wallet it disconnects automatically, so it is necessary to connect and sign again with the new wallet.
* After signing it produces two messages in the console of the backend:
```
-  ┌ POST /api/auth/callback/credentials 200 in 111ms
   │
   └──── GET http://localhost:3000/api/auth/csrf 200 in 66ms (cache: MISS)
```

# Integratin into learn.tg

Upgrading and mixing slowly with learn.tg we were able to integrate in it auth with the next.js backend in the branch `swig` of that repository.

To integrate with the RoR backend we have though as options:

1. Share secret between next.js and RoR backend, keep using next.js for wallet integration and try to send the auth header in requests with axios.  In first tests, checking in chrome console we see it goes but it doesn't appear in the controller.
2. Put the ROR as the AUTH backend that would have to answer some API requests


The second approach seems not to help with the first one that is more needed.
