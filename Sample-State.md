{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'ilovemusic@gmail.com',
                username: 'ilovemusic'
            },
            2: {
                id: 2,
                email: 'blackcat23@gmail.com',
                username: 'blackcat23'
            },
            3: {
                id: 3,
                email: 'waterbottle11@gmail.com',
                username: 'waterbottle11'
            },
        }
        tracks: {
            11: {
                id: 11,
                title: 'Thriller',
                genre: 'Pop',
                uploader_id: 1
            },
            12: {
                id: 12,
                title: 'Only God Can Judge Me',
                genre: 'Hip-Hop',
                uploader_id: 2
            },
            13: {
                id: 13,
                title: 'Smells Like Teen Spirit',
                genre: 'Rock',
                uploader_id: 3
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
                body: 'RIP Tupac',
                track_id: 12,
                commenter_id: 1
            },
            23: {
                id: 23,
                body: 'Nirvana>>>',
                track_id: 13,
                commenter_id: 2
            },
        }
        likes: {
            31: {
                id: 21,
                liker_id: 2,
                track_id: 11,
                commenter_id: 3
            },
            32: {
                id: 22,
                liker_id: 3,
                track_id: 12,
                commenter_id: 1
            },
            33: {
                id: 23,
                liker_id: 1,
                track_id: 13,
                commenter_id: 2
            },
        }
        follows: {
            41: {
                id: 21,
                follower_id: 2,
                user_id: 11,
            },
            42: {
                id: 22,
                follower_id: 3,
                user_id: 12,
            },
            43: {
                id: 23,
                follower_id: 1,
                user_id: 13,
            },
        }
    }

    ui:{
        loading: true/false,
        modal: true/false,
        continuousPlayer: true/false
    },
    
    errors:{
        login: ["Incorrect Username or Password"],
        trackForm: ["Title cannot be blank"],
        comments: ["Comments cannot be blank"],
    },
    
    session: {
        currentUser: {
          id: 7
        }
    },

}
