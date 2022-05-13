## Frontend Routes
+ `/`
  + `Splash`
+ `/login` (there wont be a /login since its modalized)
+ `/signup` (there wont be a /signup since its modalized)
+ `/directory`
  + `VODIndex`
    + `VODIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
+ `/users/:userId/Followers`
  + `FollowerIndexComponent` (filtered by user_id)
+ `/users/:userId/VOD`
  + `VODIndex` (filtered by user_id)
    + `VODIndexItem`
+ `/about`
  + `ProgrammerSplashComponent`