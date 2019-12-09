# Frontend Routes

Application components will be organized in this order:

* Root
   * App
       * NavBar
       * SearchBar
       * Header
       * (main component)
       * HotBusinesses
       * Footer

The following routes will be rendered between Header and HotBusinesses.

* /biz/:bizId
   * BizProfileComponent
       * ReviewIndex
            * ReviewItem
       * RelatedBizComponent
   * bizCardComponent
       *

* /user/:userId
   * UserProfileComponent
       * UserReviewIndex
            * UserReviewItem
       * RelatedBizComponent

* /search?query
   * MapComponent
   * FilterComponent
   * BusinessListComponent
   * BusinessListItemComponent

* /login
   * NewSessionForm

* /sign-up
   * NewUserForm