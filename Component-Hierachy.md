# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
+ `NavBarContainer`
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`
    + `NavDropdown`
      + `NavDropDown`
      + `NavDropDownItem`
      + State: n/a
      + Path: `/#/dashboard/:mode` 
    + `UserScore`
      + `UserScore`
      + State: `current_user[score]`
    + `NotificationsDropDown`
      + `NotificationsIndex`
      + `NotificationItem`
      + State: `current_user[notifications]`
    + `UserMenu`
      + `UserProfileInfo`
      + `UserScore`
      + State: `current_user[score]`, `current_user[profile_pic]`, `session`, `current_user[username]`


**Note:** All other components are rendered inside of `MainPage`

## Landing Page
+ `SessionFormContainer`
  + Components:
    +`SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`

## NavContainer
+ `NavContainer`
+ Components:
    + `NavItem`
      + `NavItemInfo1` & `NavItemInfo2`
+ Route: `/#/dashboard`
+ State: 
  + `current_user[challenges_solved]`
  + `current_user[challenges_shortest]`
  + `current_user.bots[beaten]`
  + `current_user.arcade[lvls_completed]`

## Sub-Navs (Arcade, Bots)
+ `ArcadeSubNavContainer`
  + Components:
    + `ArcadeSubNav`
      + `LevelSetIndex`
        +`LevelSetIndexItem`
  + Route: `/#/arcade`
  + State: `entities.arcade.level_sets`, `current_user.arcade`, `current_user[default_language]`
+ `BotSubNavContainer`
  + Components:
    + `BotSubNav`
      + `BotIndex`
        +`BotIndexItem`
          +`BotStats`
  + Route: `/#/bots`
  + State: `entities.bots`

## REPL
+ `REPLContainer`
  + Components:
    + `Score`
    + `Description`
    + `IDE`
      + `LanguageDropDown`
      + `CodeArea`
      + `TestsIndex`
        + `TestsIndexItem`
  + Route: `/#/bots/repl/:taskId/:language`, `/#/arcade/repl/:taskId/:language`
  + State: `current_task.tests`, `current_task.info`