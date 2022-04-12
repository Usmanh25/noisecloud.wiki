```js
  entities: {
      users: {
          1: {
              id: 1,
              email: 'ilovemusic@gmail.com',
          },
          2: {
              id: 2,
              email: 'blackcat23@gmail.com',
          },
          3: {
              id: 3,
              email: 'waterbottle11@gmail.com',
          }
      },
      tracks: {
          11: {
              id: 11,
              title: 'Out of Time',
              genre: 'Pop',
              uploader_id: 1
          },
          12: {
              id: 12,
              title: 'No Interviews',
              genre: 'Rap',
              uploader_id: 2
          },
          13: {
              id: 13,
              title: 'La Cartera',
              genre: 'Latin',
              uploader_id: 3
          },
      },
      comments: {
          21: {
              id: 21,
              body: 'Love this song',
              track_id: 11,
              commenter_id: 3
          },
          22: {
              id: 22,
              body: 'great song!',
              track_id: 12,
              commenter_id: 1
          },
          23: {
              id: 23,
              body: 'great song',
              track_id: 13,
              commenter_id: 2
          },
      },


  },

  ui:{
      modal: true/false,
      trackPlaybar: true/false
  },
  
  errors:{
      login: ["Incorrect Username or Password"],
      track: ["Title cannot be blank"],
  },
  
  session: {
      currentUser: {
        id: 1
      }
  },
```
