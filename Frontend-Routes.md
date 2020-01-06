Our components are organized as follows:

* `Root`
* * `App`
* * * `NavBar`
* * * `(main component goes here)`
* * * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
* * `Splash`
* * * `Login`
* * * `Signup`
* * * `PinIndex`
* * * * `PinIndexItem`
* `/:userId`
* * `ProfileComponent`
* * `PinIndex`
* * * `PinIndexItem`
* `/:userId/boards`
* * `BoardIndex`
* * * `BoardIndexItem`
* `/pin-builder`
* * `PinForm`
* `/pin/:pinId`
* * `PinShow`
* * * `EditPinForm`
* `/board/:boardId`
* * `BoardShow`
* * * `EditBoardForm`