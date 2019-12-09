# Backend Routes

## HTML
* GET / StaticPagesController#root


# API Endpoints

## users
   * GET /api/users/:userId - returns user profile
   * POST /api/users - creates user profile
  
## session
   * POST /api/session - creates user's session
   * DELETE /api/session - deletes user's session

## business
   * GET /api/biz/:bizId - returns business profile
   * GET /api/biz/ returns multiple business'


## reviews
   * GET /api/reviews/:reviewId - returns user review for business
   * GET /api/biz/:bizId/reviews - displays all review for business profile
   * POST /api/biz/:bizId/reviews - creates review for business profile
   * DELETE /api/reviews/:reviewId - deletes review for business profile
   * PATCH /api/reviews/:reviewId - edit review for business profile

