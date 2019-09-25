**The Component Hierarchy:**

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

***

**The following routes will be defined in `App`. Their corresponding components will be rendered between `NavBar` and `Footer`.**


* `/`
  * `Splash`

***

* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

***

* `/businesses`
  * `BusinessIndex`
  * `BusinessIndexItem`
* `/businesses/new`
  * `BusinessForm`
* `/businesses/:businessId`
  * `BusinessShow`
    * `ReviewIndex`
    * `ReviewIndexItem`
* `/businesses/:businessId/review/new`
  * `ReviewForm`
* `/businesses/:businessId/review/edit`
  * `ReviewForm`


***

* `/users/:userId`
  * `ProfileComponent`
    * `ReviewIndex`
      * `ReviewIndexItem`
        * Logged-in users can see all of their reviews
