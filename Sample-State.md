```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "user1",
        createdBoardIds: [4, 12, 15],
        createdPinIds: [9, 21],
        followedBoardsIds: [6, 27, 34, 40],
        followedUserIds: [2, 11, 26]
      }
      2: {
        id: 2,
        username: "user2",
        createdBoardIds: [6, 10, 17, 21],
        createdPinIds: [7, 28, 35],
        followedBoardsIds: [5, 14],
        followedUserIds: [3, 18, 28, 39],
      }
      3: {
        id: 3,
        username: "user3",
        createdBoardIds: [5, 13, 25, 33, 50],
        createdPinIds: [8, 15, 20],
        followedBoardsIds: [4, 16, 23, 30],
        followedUserIds: [1, 10, 23]
      }
    }
    boards: {
      4: {
        id: 4,
        title: "animals",
        description: "",
        creatorId: 1,
        boardPinIds: [7, 29, 31]
      }
      5: {
        id: 5,
        title: "architecture",
        description: "",
        creatorId: 3,
        boardPinIds: [9, 26, 37, 41]
      }
      6: {
        id: 6,
        title: "nature",
        description: "",
        creatorId: 2,
        boardPinIds: [8, 15, 23, 42, 50]
      }
    }
    pins: {
      7: {
        id: 7,
        title: "parrot",
        description: "red parrot",
        link: "https://marsala2015.tumblr.com/post/107278612596",
        creatorId: 2
      }
      8: {
        id: 8,
        title: "mountain creek",
        description: "beautiful mountain",
        link: "https://www.insider.com/worlds-most-beautiful-mountains-2017-12",
        creatorId: 3
      }
      9: {
        id: 9,
        title: "structure",
        description: "great architecture",
        link: "http://www.nikon-me.com/ar_ME/nikon_school/nikon_school_article?lang=&ID=templatedata/en_Asia/taggable_content/data/learn_and_explore/A-blueprint-to-architecture-photography&Category=learn-and-explore-new&Section=",
        creatorId: 1
      }
    }
  },

  ui: {
    loading: true/false
    modal: ["create board", "create pin"]
  },

  errors: {
    login: "Incorrect username or password"
    createPinForm: ["Title cannont be blank", "Image url cannot be blank"]
    createBoardForm: "Board name cannot be blank"
  },

  session: {
    currentUser: 3
  }
}
```