* **`Root`**
  * `App`
    * `NavBar`
    * `DiscoverFeed`

* **`/`**
  * `PinIndex` (if logged in)
    * `PinItems`
  * `SessionForm` (if not logged in)

* **`/login`**
  * `SessionForm`
    * modal (Pinterest url doesn't change)

* **`/signup`**
  * `SessionForm`
    * modal (Pinterest url doesn't change)

* **`/users/:userId`**(pinterest url /username)
  * `Profile`
  * `BoardIndex`
    * `BoardIndexItems`

* **`/users/:userId/boards`** (same as profile)
  * `BoardIndex`
    * `BoardIndexItems`

* **`/users/:userId/pins`**
  * `PinIndex`
    * `PinIndexItems`

* **`/users/:userId/:boardId`**
  * `PinIndex`
    * `PinIndexItems`

* **`/pin/:pinId`**
  * `PinShow`

* **`/board/new`** 
  * `BoardForm`
    * modal (Pinterest url doesn't change)

* **`/pin/new`**
  * `PinForm`





