```js 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Luke",
                email: "luke@skywalker.com",
                profile_picture: "https://upload.wikimedia.org/wikipedia/en/b/b1/Luke_Skywalker_in_Return_of_the_Jedi_and_The_Last_Jedi.jpg"
            },
            2: {
                id: 2,
                username: "Vader",
                email: "vader@skywalker.com",
                profile_picture: "https://upload.wikimedia.org/wikipedia/en/f/f7/Darth_Vader.png"
            }
        },
        servers: {
            1: {
                id: 1,
                server_name: "Shakespeare's The Empire Striketh Back",
                owner_id: 1
            }
        },
        categories: {
            5: {
                id: 5,
                category_name: "Act V",
                server_id: 1
            }
        },
        channels: {
            3: {
                id: 3,
                channel_name: "Scene 3",
                category_id: 5
            }
        },
        messages: {
            1: {
                id: 1,
                author_id: 2,
                channel_id: 3,
                body: "If thou but knewest all the power of The dark side, Obi-Wan hath never told Thee of what happen'd to thy father, Luke."
            },
            2: {
                id: 2,
                author_id: 1,
                channel_id: 3,
                body: "O, he hath spoken much. And he hath told Me of the truth - that thou didst slay him, aye, And without cause or mercy, murderer Most vile and wretched!"
            },
            3: {
                id: 3,
                author_id: 2,
                channel_id: 3,
                body: "- No, I am thy father."
            },
            4: {
                id: 4,
                author_id: 1,
                channel_id: 3,
                body: "Nay, 'tis not true! It is impossible!"
            },
            5: {
                id: 5,
                author_id: 2,
                channel_id: 3,
                body: "Pray, search thy feelings, Luke. Thou knowest it Is true."
            },
            6: {
                id: 6,
                author_id: 1,
                channel_id: 3,
                body: "- Nay!"
            }
        },
        private_chats: {
            1: {
                id: 1,
                user_1_id: 1,
                user_2_id: 2
            }
        },
        private_messages: {
            1: {
                id: 1,
                author_id: 2,
                private_chat_id: 1,
                body: "Son, that was such great delivery"
            },
            2: {
                id: 2,
                author_id: 1,
                private_chat_id: 1,
                body: "Thanks Dad"
            }
        },
        subscriptions: {
            1: {
                id: 1,
                subscriber_id: 1,
                server_id: 1
            },
            2: {
                id: 2,
                subscriber_id: 2,
                server_id: 1
            }
        },
        friends: {}
    },
    ui: {
     loading: false,
     modal: false
    },
    errors: {},
    session: {
      currentUserId: 2
    }
}
```