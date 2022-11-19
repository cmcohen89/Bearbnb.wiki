store = {  

  session: {},
  spots: {
    [spotId]: {
      spotData,
    }
  },
  reviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    }
  }
};