```javascript...```

{
entities: {
    comments: {
        1: {
            id: 1,
                body: "The trail is the best trail in this city",
                    trailId: 1,
                        authorId: 11,
    }
        2: {
            id: 2,
                body: "I like it",
                    trailId: 2,
                        authorId: 25,
    }
        3: {
            id: 3,
                body: "Too challenging",
                    trailId: 3,
                        authorId: 11,
    }
    }
    users: {
        11: {
            id: 11,
                username: "Foris",
                    email: "fasdasd@gmail.com"
        },
        25: {
            id: 25,
                username: "Evelyn",
                    email: "aaaaad@gmail.com"
        }
    },
    likes: {
        1: {
            id: 1,
                userId: 11,
                    trailId: 1
        },
        2: {
            id: 2,
                userId: 11,
                    trailId: 3
        },
        3: {
            id: 3,
                userId: 25,
                    trailId: 2
        }
    },
    trails: {
        1: {
            id: 1,
                trailName: "Stanley Trail",
                    description: "Best trail in vancouver",
                        photo: "abc.jpg",
                            map: googleMap,
                                parkId: 1

        },
        2: {
            id: 1,
                trailName: "Yellowstone Trail",
                    description: "Best trail in Yellow stone",
                        photo: "yellowstone.jpg",
                            map: googleMap,
                                parkId: 2
        },
        3: {
            id: 3,
                trailName: "Purple Mountain Trail",
                    description: "Best trail in New York State",
                        photo: "Purple.jpg",
                            map: googleMap,
                                parkId: 3
        }
    },
    parks: {
        1: {
            id: 1,
                parkName: "Stanley park",
                    location: "Vancouver"
        },
        2: {
            id: 2,
                parkName: "Yellowstone Park",
                    location: "Yellow Stone"
        },
        3: {
            id: 3,
                parkName: "Purple Mountain",
                    location: "New York State"
        }
    }
},
ui: {
    loading: true / false,
        modal: true / false
},
errors: {
    login: ["Incorrect username/password combination"],
        chirpForm: ["Chirp body cannot be blank"],
},
session: { currentUserId: 25 }
}