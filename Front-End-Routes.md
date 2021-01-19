# Frontend Routes
Aside from the Splash landing page, the following components will render on every pages: 
* Root
  * `NavigationComponent` note: contains `SearchBar` everywhere except the splash
  * (Insert component)
  * `/PinForm` - everywhere except the splash. `PinForm` is represented by a floating icon.
  * `Footer` -  everywhere except the splash. `Footer` is represented by a floating icon. It is a modal.
* `/`
  * `Splash`
* `/feed`
  * `PinIndex`
* `/pin/:id`
  * `ShowPin`
  * `BoardList` - list of all the `current_user`'s boards as a dropdown
    * `BoardIndexItem`
  * `Follows` - Button. follow actions will need to be passed to ShowPin as props so that the button on pin can dispatch an action that creates a new follow relationship. `Follow` modal does not pup up here. It's just a button. 
* `/pin/new`
  * `PinForm`
* `/user/:id`
  * `Profile`
  * `BoardIndex` - all boards belonging to `userId`
  * `Follows` - this component is a modal. User can click either "following" or "followers" and see own modal with respective list (can only see following if `currentUser is `userId`).
* `/boards/:id`
  * `Profile` - shows profile picture, name for `userId` belonging to the `boardId`
  * `Follows` - this is a modal. Num following `boardId` is link to modal. If `userdId` is `currentUser` also shows link to followers.
  * `BoardShow` - all pins belonging to `boardId`
* `/user/:id/edit/profile`
  * `AccountNav` - pinterest includes a navigation with several different components related to profile like account settings, notifications, privacy and data, security. I am not planning to implement all of those features. I do plan to include the nav so it looks the same and break out profile information into two components - `EditProfileForm` and `AccountSettingsForm`, which are both from the `users` table, but broken out into two separate presentational components. 
    * `EditProfileForm` 
    * `AccountSettingsForm` 
  







