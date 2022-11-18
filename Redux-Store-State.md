```js
state = {
    session: {
        user: {
            id,
            email,
            firstName,
            lastName,
            username,
        }
    },
    spots: {
        allSpots: {
            spotId : {
                id,
                ownerId,
                address,
                city,
                state,
                country,
                lat,
                lng,
                name,
                description,
                price,
                createdAt,
                updatedAt,
                avgRating,
                previewImage,
            }
        },
        userSpots: {
            spotId : {
                id,
                ownerId,
                address,
                city,
                state,
                country,
                lat,
                lng,
                name,
                description,
                price,
                createdAt,
                updatedAt,
                avgRating,
                previewImage,
            }
        },
        spotDetails: {
            id,
            ownerId,
            address,
            city,
            state,
            country,
            lat,
            lng,
            name,
            description,
            price,
            createdAt,
            updatedAt,
            numReviews,
            avgStarRating,
            SpotImages: [
                id,
                url,
                preview
            ],
            Owner: {
                id,
                firstName,
                lastName,
            }
        }
    },
    reviews: {
        spotReviews: {
            reviewId: {
                User: {
                    id,
                    firstName,
                    lastName,
                },
                id,
                spotId,
                userId,
                review,
                stars,
                createdAt,
                updatedAt,
            }
        }
    }
}