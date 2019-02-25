The components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)

The following routes, defined in `App`, will render components between `NavBar`.

+ `/`
  + `Splash`
+ `/auth/login`
  + `SessionForm`
+ `/auth/signup`
  + `SessionForm`
+ `/my_home/activity_feed`
  + `CommentIndex`
    + `CommentIndexItem`
+ `/my_home/user_dashboard`
  + `ExercisesIndex`
    + `ExercisesIndexItem`
  + `ProfileComponent`
+ `/profile/:id/goals`
  + `GoalIndex`
    + `GoalIndexItem`
  + `UserComponent`
+ `/routes`
  + `ExercisesSearchForm`
+ `/routes/create`
  + `Form`
+ `/workouts`
  + `ExercisesIndex`
    + `ExercisesIndexItem`
