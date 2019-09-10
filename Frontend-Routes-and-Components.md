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

* `/companies`
  * `CompanyIndex`
  * `CompanyIndexItem`
* `/companies/new`
  * `CompanyForm`
* `/companies/:companyId`
  * `CompanyShow`
    * `ReviewIndex`
    * `ReviewIndexItem`
* `/companies/:companyId/review/new`
  * `ReviewForm`
* `/companies/:companyId/review/edit`
  * `ReviewForm`


***

* `/users/:userId`
  * `ProfileComponent`
    * `ReviewIndex`
      * `ReviewIndexItem`
        * Logged-in users can see all of their reviews
