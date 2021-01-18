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
                location: 'New York',
                language: 'English',
                country: 'USA',
                pins: [53],
                boards: [15],
                followers: [2],
                following: [2]

            },
            2: {
                id: 2,
                username: "Sewing_queen",
                email: "sewing_queen@gmail.com",
                firstName: "Claire",
                lastName: "Johnson",
                about: "Sewing is my life",
                gender: "F",
                location: 'San Francisco',
                language: 'English',
                country: 'USA',
                pins: [54],
                boards: [16],
                followers: [1],
                following: [1]

            },
        },
        pins: {
            53: {
                id: 53,
                userId: 1,
                boards: [15, 16],
                pinUrl: "www.thisisaurl.com",
                imgURL: "www.imageurl.com",
                description: "The best resource ever!"
            },
            54: {
                id: 54,
                userId: 1,
                boards: [15],
                pinUrl: "www.thisisaurlalso.com",
                imgURL: "www.imageurlagain.com",
                description: "How to sew your first pillow"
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
                coverImage3: "www.imageurl.com",
            }
        }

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
    session: { currentUser: 1}
}