# MVP List
###  PinandNeedle, a Pinterest clone, is a social media platform that allows users to search, save, and share URLs, represented by images. Saved URL/images are referred to as pins. Users can organize their pins into groups called boards, follow other users, and discover new content on the home feed of pins. 

1. Hosting on Heroku (1 day 1/19/21)
2. New account creation, login, and guest/demo login (2 days 1/20/21)
* Users can create accounts, sign in, and logout
  * Usernames must be minimum of 5 characters
  * Password must be minimum of 8 characters and include numbers and letters
* Guest / demo users can: 
  * Browse the home feed
  * Search for other users
  * See other users' boards
* Guest/demo users must sign in to save pins, create boards, and follow other users
3. Production README (.5 days 1/29/21)
4. Profile (2 days 1/22/21)
* Shows user's name, their @username, and brief self provided description, limited to 140 characters 
* Includes an optional profile picture which users can upload 
* Edit profile option
  * A form that pre-loads user info and allow users to resubmit their profile information to the database. 
* Add new pin: 
  * User can import a pin directly by using a link. 
* Profile page has feed with two toggle options - 
  * Pins created by the user
  * Pins saved by the user
    * Pins saved by the user are organized into groups called boards 
5. Boards and Pins (2 days 1/25/21)
* Boards
  * Boards are containers for a subset of pins
  * Users must create a board to save pins onto
  * Board shoes preview image of first three pins
* Pins
  * Pins are images which house a link
  * On hover users can see:
    * Shortened version of the destination link
    * Dropdown list of the users boards 
    * Button to save the pin
  * On click the pin takes up the whole screen
    * Shortened version of the destination link
    * Dropdown list of the users boards 
    * Button to save the pin
    * Description of the pin
    * Option to follow the user who made the pin 
    * "More Like This" shows more pins below the selected pin
    * If user clicks the image again there is a redirect to the link housed by the pin
  * Saved pins show on board selected by the user
6. Follows (1 day 1/27/21)
* Users can follow other users
* When user A views the profile of user B, there is option to follow user B
* Following increments by 1 every time user A follows another user
* Num Following is a link that shows all users that user A follows
  * Each user that user A follows has option to "unfollow"
7. Discover feed on home page (2 days 1/29/21)
* Shows list of links represented by images in a grid layout
* Image height varies, but widths are uniform
* Links at the top page for home, user profile, and search bar
8. BONUS - Notifications
* When user saves a pin, a notification pops up telling the user that the pin has been saved
* User A notified if user B follows them
* User A notified if user B pins (saves) their pin
10. BONUS - pins display video content instead of images
* Pins can show video instead of image

