```js {
  entities: {
    boards: {
      1: {
        id: 1,
        title: "gardening",
        secret: false,
        userId: 11,
      },
      2: {
        id: 2,
        body: "style and fashion",
        secret: false,
        userId: 25,
      },
      3: {
        id: 3,
        body: "conspiracy theories",
        secret: true,
        userId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        email: "pinnywise@gmail.com",
        image_url: "https://unsplash.com/photos/rDEOVtE7vOs",
        authoredBoardIds: [1, 3],  
        authoredPinIds: [10, 11]
      },
      25: {
        id: 25,
        email: "pinster@gmail.com",
        image_url: "https://unsplash.com/photos/nd0AqhGk5ZI",
        authoredBoardIds: [2],
        authoredPinIds: [12]
      }
    },
    pins: {
      10: {
        id: 10,
        title: "succulents",
        url: "http://succulents.com/",
        imageUrl: "https://unsplash.com/photos/hDyO6rr3kqk",
        description: "you can probably keep these alive",
        userId: 11
      },
      11: {
        id: 11,
        title: "shoes",
        url: "https://allthatsinteresting.com/fascinating-history-footwear",
        imageUrl: "https://unsplash.com/photos/ugZxwLQuZec",
        userId: 25
      },
      12: {
        id: 12,
        title: "the pyramids",
        url: "https://io9.gizmodo.com/10-bizarre-theories-about-the-pyramids-that-dont-involv-1648634533",
        imageUrl: "https://unsplash.com/photos/1fg4qCY8rw0",
        userId: 11
      }
    },
    follows: {
      10: {
        followerId: 11,
        followeeId: 25,
      },
      11: {
        followerId: 25,
        followeeId: 11,
      },
    }, 
    boardFollows: {
      10: {
        followerId: 25,
        boardId: 1,
      },
      11: {
        followerId: 11,
        boardId: 2,
      },
      12: {
        followerId: 25,
        boardId: 3,
      }
    },
    pinnings: {
      10: {
        boardId: 1,
        pinId: 10,
      },
      11: {
        boardId: 2,
        pinId: 11,
      },
      12: {
        boardId: 3,
        pinId: 12,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pinForm: ["Title cannot be blank", "Image cannot be blank"],
    boardForm: ["Title cannot be blank"],
  },
  session: { currentUserId: 25 }
} 
```