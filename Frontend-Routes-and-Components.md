# Frontend Routes
The components are organized as follows:
* `Root`
   * `App`
       * `NavBar`
       * (main component goes here)
       * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

**When not logged in:**

* **`/`**
   * `FormContainer`
      * `SessionForm` (sign_up)
      * `Button` ("Log in")
      * `SplashGrid`


* **`/login`**
   * `FormContainer`
      * `SessionForm` (log_in)
      * `Button` ("Sign up")
      * `SplashGrid`

* **`/signup`**
   * `FormContainer`
      * `SessionForm` (sign_up)
      * `Button` ("Log in")
      * `SplashGrid`

**When logged in:**
* **`/`** 
   * `DiscoveryFeed`
      * `IdeaIndex`
         * `IdeaIndexItem`

* **`/users/user_id` & `users/user_id/boards`**
   * `UserProfileContainer`
      * `UserProfileHeader`
         * `UserProfileHeaderButtons`
         * `UserProfileHeaderBio`
      * `ProfileTabsContainer`
         * `ProfileTabsHeaders`
         * `BoardsIndex`
             * `BoardItem`

* **`users/user_id/ideas`**
   * `UserProfileContainer`
      * `UserProfileHeader`
         * `UserProfileHeaderButtons`
         * `UserProfileHeaderBio`
      * `ProfileTabsContainer`
         * `ProfileTabsHeaders`
         * `UserIdeaIndex`
             * `UserIdeaItem`


* **`/users/user_id/board`**
   * `UserProfileContainer`
      * `UserProfileHeader`
         * `UserProfileHeaderButtons`
         * `UserProfileHeaderBio`
      * `BoardTabsContainer`
         * `BoardTabsHeaders`
         * `BoardIdeasIndex`
             * `IdeaItem`

* **`/idea/:id`**
   * `IdeaFormContainer`
      * `IdeaForm`
         * `IdeaFormHeaderButtons`
         * `IdeaFormItem`
   * `RelatedIdeasContainer`
      * `RelatedIdeasIndex`
         * `RelatedIdeasItem`



