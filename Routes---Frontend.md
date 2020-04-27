* `Root`
  * `App`
    * `NavBar`
      * (main components goes here)
    * `Footer` 

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`

* `/login`
  * `LoginForm`

* `/signup`
  * `SignupForm`

* `/:user_id/account`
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

* `/sport_id`
   *  `/sportIndex`

* `/coaches/:coachId` 
   *  `coachShow`
   *  `/:sportId`
      *  `ReviewShow`
   *  `/reviews`
      *  `/details`

* `/booking` 
   *  `SessionConfirmationForm`
