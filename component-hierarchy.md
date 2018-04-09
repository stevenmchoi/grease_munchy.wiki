# Grease Munchy Component Hierarchy with Wireframes
## Functional Components
* `Root`
  * `App`
    * [`NavBar`](#navbar)
    * [`MainPage`](#mainpage)
    * [`Footer`](#footer)

## NavBar
* `NavBar`
  * `Logo` (`HomeButton`)
  * `NavigationButtonContainer`
    * `LoggedOutButton`
    * `LoggedInButton`
    * `MealPlanSignupButtonContainer`
  * `SessionButtonContainer`

## Footer
* `ConnectionContainer`
  * `SocialMediaContainer`
  * `EmailSubscription`
  * `BlogArticle`
* `SiteMapContainer`
* `MobileAppContainer`

**Note**: All other components are rendered inside of `MainPage`

## SessionForm
* `SessionFormContainer`
  * `SessionForm`
    * `/login`
    * `/signup`

## MealPlanForm
* `MealPlanFormContainer`
  * `MealPlanForm`
    * **Note**: show `MealPlanSignupButtonContainer` and hide footer here

## ChoosePlanForm / ManagePlanForm "Pricing/Upcoming"

## RecipeSearchIndex
* `RecipeSearchIndexContainer`
  * `RecipeSearchBar`
  * `RecipeIndexContainer`
    * `RecipeIndex`

## RecipeShow

## HomePage
* `SplashContainer`
  * `Splash`