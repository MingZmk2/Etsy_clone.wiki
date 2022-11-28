```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "NightWing",
                email: "DGrayson28@gmail.com",
                firstName: "Richard"
                },
            2: {
                id: 2,
                username: "CrimsonBlack",
                email: "CrimsonBlackBro@hotmail.com",
                firstName: "Bakugo"
                },
            3: {
                id: 3,
                username: "DeadPool98",
                email: "OffTheWallsDeadP@gmail.com",
                firstName: "Terry"
                }
            },
        products: {
            18: {
                id: 18,
                sellerId: 3,
                name: "Custom Figurine",
                description: "Practice and making mistakes is the best way to develop your own signature style...",
                price: 120.00,
                },
            19: {
                id: 19,
                sellerId: 3,
                name: "Custom Mouse",
                description: "Custom-built mouse made from a 3D printer",
                price: 95.00
                },
            20: {
                id: 20,
                sellerId: 12,
                name: "Custom Keyboard",
                description: "Custom Aluminum frame keyboard",
                price: 311.00
                }
            },
        cart: {
            42: {
                id: 42,
                userId: 6,
                productId: 18,
                quantity: 4
                },
            43: {
                id: 43,
                userId: 12,
                productId: 19,
                quantity: 1
                },
            44: {
                id: 44,
                userId: 8,
                productId: 20,
                quantity: 7
                },
            },
        reviews: {
                5: {
                    id: 5,
                    authorId: 2,
                    productId: 18,
                    comment: "Very cool!",
                    rating: 4
                    },
                64: {
                    id: 64,
                    authorId: 46, 
                    productId: 54,
                    comment: "Was broken 😡",
                    rating: 2
                },
                28: {
                    id: 28,
                    authorId: 72,
                    productId: 32,
                    comment: "Excellent 👍 ",
                    rating: 5
                },
            },
        ui: {
            loading: true / false
            },
        errors: {
            login: ["Incorrect username/password combination!"],
            cart: ["Please log in to check out your order"], 
            reviewForm: ["Review body cannot be blank! Please leave a comment!"]
            },
        session: { 
            currentUserId: 5 
            }
    }
}
```