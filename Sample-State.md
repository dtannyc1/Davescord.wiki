```js 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Luke",
                email: "luke@skywalker.com",
                profilePicture: "https://upload.wikimedia.org/wikipedia/en/b/b1/Luke_Skywalker_in_Return_of_the_Jedi_and_The_Last_Jedi.jpg",
                status: "online"
            },
            2: {
                id: 2,
                username: "Vader",
                email: "vader@skywalker.com",
                profilePicture: "https://upload.wikimedia.org/wikipedia/en/f/f7/Darth_Vader.png",
                status: "online"
            }
        },
        servers: {
            1: {
                id: 1,
                serverName: "Shakespeare's The Empire Striketh Back",
                ownerId: 1
            }
        },
        categories: {
            5: {
                id: 5,
                categoryName: "Act V",
                serverId: 1
            }
        },
        channels: {
            3: {
                id: 3,
                channelName: "Scene 3",
                categoryId: 5
            }
        },
        messages: {
            1: {
                id: 1,
                authorId: 2,
                channelId: 3,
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
                authorId: 2,
                channelId: 3,
                body: "- No, I am thy father."
            },
            4: {
                id: 4,
                authorId: 1,
                channelId: 3,
                body: "Nay, 'tis not true! It is impossible!"
            },
            5: {
                id: 5,
                authorId: 2,
                channelId: 3,
                body: "Pray, search thy feelings, Luke. Thou knowest it Is true."
            },
            6: {
                id: 6,
                authorId: 1,
                channelId: 3,
                body: "- Nay!"
            }
        },
        privateChats: {
            1: {
                id: 1,
                user1Id: 1,
                user2Id: 2
            }
        },
        privateMessages: {
            1: {
                id: 1,
                authorId: 2,
                privateChatId: 1,
                body: "Son, that was such great delivery"
            },
            2: {
                id: 2,
                authorId: 1,
                privateChatId: 1,
                body: "Thanks Dad"
            }
        },
        subscriptions: {
            1: {
                id: 1,
                subscriberId: 1,
                serverId: 1
            },
            2: {
                id: 2,
                subscriberId: 2,
                serverId: 1
            }
        },
        friends: {
          1: {
             id: 1,
             frienderId: 1,
             friendeeId: 2
          }
        }
    },
    ui: {
     loading: false,
     modal: false
    },
    errors: {
     1: {
       id: 1,
       message: "Username can't be blank"
     },
     2: {
       id: 2,
       message: "Password must be at least 30 characters long"
     }
    },
    session: {
      currentUserId: 2
    }
}
```