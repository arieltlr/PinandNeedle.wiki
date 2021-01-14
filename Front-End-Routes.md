# Frontend Routes
Aside from the Splash landing page, the following components will render on every pages: 
* Root
  * `NavigationComponent`
  * `SearchBar`
  * (Insert component)
  * `PinForm`
  * `Footer` - `PinForm` and `Footer` will float on the right side of the page, over any content rendered by other components. 

* `/`
  * `Splash`
* `/login`
  * `SigninForm`
* `/signup`
  * `SignupForm`
* `/feed`
  * `PinIndex`
* `/pin/:id`
  * `ShowPin`
  * `BoardList` - list of all the `current_user`'s boards as a dropdown
    * `BoardIndexItem`
* `/pin/:id/edit`
  * `PinForm`
* `/pin/new`
  * `PinForm`
* `/user/:id`
  * `Profile`
  * `BoardIndex` - all boards belonging to /user/:id
  * `Follows`
* `/user/:id/boards/:id`
  * `BoardShow` - all pins belonging /user/:id on /board/:id
  * `Follows`
* `/user/:id/edit/profile`
  * `EditProfileForm` - optional info about user
  * `AccountNav` - pinterest includes a navigation with several different components related to profile like account settings, notifications, privacy and data, security. I am not planning to implement all of those features. I do plan to include the nav so it looks the same and break out profile information into two components - Edit Profile and Account Settings.
* `/user/:id/edit/profile`
  * `EditAccountForm` - optional info about user
  * `AccountNav`







