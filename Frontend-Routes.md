* `Root`
  * `App`
    * `NavBar`
      * (main components goes here)
    * `Footer` 

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`

* `/`
  * `entrypage`

* `/login`
  * `LoginForm`

* `/signup`
  * `SignupForm`

* `/account`
 *  `/trainingSessions`
    *  `/details`
    *  `NewCoachingSessionForm`

* `/trainingSessions`
   *  `/new`
      *  `NewCoachingSessionForm`
   *  `/:sportId`
      *  `/details`
   *  `/reviews`
      *  `/details`

* `/:sportId`
   *  `/sportIndex`

* `/coaches/:coachId` 
   *  `coachShow`
   *  `/:sportId`
      *  `ReviewShow`
   *  `/reviews`
      *  `/details`

* `/booking` 
   *  `SessionConfirmationForm`
