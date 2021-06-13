```js

 const PlaylistSchema = new Schema({
    title: {
      type: String,
      required: true
  },
    songs: {
      type: Array,
      required: true
  },
    user: {
      type: Schema.Types.ObjectId,
      ref: 'users'
  }
})

const UserSchema = new Schema({
    handle: {
      type: String,
      required: true
    },
    email: {
      type: String,
      required: true
    },
    password: {
      type: String,
      required: true
    },
    date: {
      type: Date,
      default: Date.now
    },
    playlists: {
      type: [Playlist]
    }
})
```