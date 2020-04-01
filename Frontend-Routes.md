* `Root`
  * `App`
    * `NavBar`
    * `DiscoverFeed`

* `/`
  * `PinIndex` (if logged in)
    * `PinItems`
  * `SessionForm` (if not logged in)

* `/login`
  * `SessionForm`
    * modal (pinterest url doesn't change)

* `/signup`
  * `SessionForm`
    * modal (pinterest url doesn't change)

* `/users/:userId`(pinterest url /username)
  * `Profile`
  * `BoardIndex`
    * `BoardIndexItems`

* `/users/:userId/boards` (same as profile)
  * `BoardIndex`
    * `BoardIndexItems`

* `/users/:userId/:boardId`
  * `PinIndex`
    * `PinIndexItems`

* `/users/:userId/pins` 
  * `PinIndex`
    * `PinIndexItems`

*/pin/:pinId
  * `PinShow`




