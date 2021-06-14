```js
{
  entities: {
    playlists:{
      1: {
        id: 1,
        title: "Sunset jammin",
        posterId: 25
      },
      2: {
        id: 2,
        description: "Skyline to heaven",
        posterId: 99
      }
    },
    users: {
      1: {
        id: 1,
        username: "goldenhour"
      },
      2: {
        id: 2,
        username: "filmOnly"
      }
    },
    likes: {
      1: {
        id: 1,
        playlistId: 5,
        likerId: 7
      },
      2: {
        id: 2,
        playlistId: 9,
        likerId: 20
      }
    },
    comments: {
      1: {
        id: 1,
        playlistId: 1,
        commenterId: 2,
        commentText: "Nice jams"
      },
      2: {
        id: 2,
        playlistId: 2,
        commenterId: 2,
        commentText: "Is that Led Zepp???"
      }
    }

  },
  ui: {
    loading: true/false,
    currentImage: "aws.com/photos/576",
    imageBlowup: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post description cannot be blank", "Post must contain an image"]
  },
  session: {
    { 
      currentUserId: 25
    }
  }
}
```