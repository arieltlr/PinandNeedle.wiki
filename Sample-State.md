```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Sewcool01",
                email: "sewcool01@gmail.com",
                firstName: "Charlie",
                lastName: "Chappel",
                about: "I love to sew",
                gender: "F",

            },
            2: {
                id: 2,
                username: "Sewing_queen",
                email: "sewing_queen@gmail.com",
                firstName: "Claire",
                lastName: "Johnson",
                about: "Sewing is my life",
                gender: "F",

            },
        },
        settings: {
            10: {
                id: 10,
                userId: 1,
                location: "",
                country: "United States",
                language: "English",

            },
            11: {
                id: 11,
                userId: 2,
                location: "",
                country: "United States",
                language: "English",

            },
        },
        pins: {
            53: {
                id: 53,
                pinUrl: "www.thisisaurl.com",
                imgURL: "www.imageurl.com",
            },
            54: {
                id: 54,
                pinUrl: "www.thisisaurl.com",
                imgURL: "www.imageurl.com",
            },
        boards: {
            15: {
                id: 15,
                userId: 1,
                boardName: "Fancy Projects",
                coverImage1: "www.image1url.com",
                coverImage2: "www.image2url.com",
                coverImage3: "www.image3url.com",
            },
            16: {
                id: 16,
                userId: 1,
                boardName: "Quarantine Knitting",
                coverImage1: "www.image4url.com",
                coverImage2: "www.image5url.com",
                coverImage3: "www.image6url.com",
            },
        usersPins: {
            21: {
                id: 21,
                PinId: 53,
                userId: 1,
            },
            22: {
                id: 22,
                PinId: 54,
                userId: 2,
            },
        boardsPins: {
            33: {
                id: 33,
                PinId: 53,
                boardId: 15,
            },
            34: {
                id: 34,
                PinId: 54,
                boardId: 16,
            },
        follows: {
            87: {
                id: 87,
                userId: 2,
                followerId: 1,
            },
            88: {
                id: 88,
                userId: 1,
                followerId: 2,
            },
    },
    ui: {
        loading: true/false,
        modal: true/false,
        video: true/false,
    },
    errors: {
        login: ["Invalid email/password combination"],
        addPin: ["An image is required to create a Pin."],
        editProfile: ["Missed a spot!"],
        editSettings: ["Email is required"]
    },
    session: { createUserId: 1}
}