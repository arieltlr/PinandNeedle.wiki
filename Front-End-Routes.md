# Frontend Routes
Aside from the Splash landing page, the following components will render on every pages: 
* Root
  * `NavigationComponent` note: contains `SearchBar` everywhere except the splash
  * (Insert component)
  * `PinForm`
  * `Footer` - `PinForm` and `Footer` will float on the right side of the page, over any content rendered by other components. 

* `/`
  * `Splash`
* `/feed`
  * `PinIndex`
* `/pin/:id`
  * `ShowPin`
  * `BoardList` - list of all the `current_user`'s boards as a dropdown
    * `BoardIndexItem`
* `/pin/new`
  * `PinForm`
* `/user/:id`
  * `Profile`
  * `BoardIndex` - all boards belonging to /user/:id
  * `Follows`
* `/boards`
  * `BoardShow` - boards belonging to the specified user
  * `Follows`
* `/user/:id/edit/profile`
  * `AccountNav` - pinterest includes a navigation with several different components related to profile like account settings, notifications, privacy and data, security. I am not planning to implement all of those features. I do plan to include the nav so it looks the same and break out profile information into two components - `EditProfileForm` and `AccountSettingsForm`, which are both from the `users` table, but broken out into two separate presentational components. 
    * `EditProfileForm` 
    * `AccountSettingsForm` 
  







