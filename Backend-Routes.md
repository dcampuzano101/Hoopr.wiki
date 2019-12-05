# Backend Routes

## HTML
* GET / StaticPagesController#root


# API Endpoints

## users
   * GET /api/users - returns user profile
   * POST /api/users - creates user profile
   * DELETE /api/users - deletes user profile
  
## session
   * POST /api/session - creates user's session
   * DELETE /api/session - deletes user's session

## business
   * GET /api/biz/:bizId - returns business profile
   * POST /api/biz - creates business profile
   * DELETE /api/biz/:bizId - deletes business profile
   * PATCH /api/biz/:bizId - edit business profile
   * DELETE /api/biz/:bizId - deletes business profile

## reviews
   * GET /api/biz/:bizId/reviews/:reviewId - returns user review for business
   * POST /api/biz/:bizId/reviews - creates review for business profile
   * DELETE /api/biz/:bizId/reviews/:reviewId - deletes review for business profile
   * PATCH /api/biz/:bizId/reviews/:reviewId - edit review for business profile
   * DELETE /api/biz/:bizId/reviews/:reviewId - deletes review for business profile

## check-ins
   * POST /api/biz/:bizId/check-ins - creates review for business profile
   * DELETE /api/biz/:bizId/check-ins/:checkinId - deletes review for business profile
