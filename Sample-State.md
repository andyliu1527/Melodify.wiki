```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Andy Liu",
                email: "cloudy@gmail.com",
                likedSongs: [2,4,7,9],
                playlists: [1]
            }
        },
        songs: {
            1: {
                id: 1,
                name: "Darling",
                artist_id: 2,
                album_id: 10,
                playlist_id: 1
            }
        },
        artists: {
            2: {
                id: 2,
                name: "Sik-K"
            }
        },
        albums: {
            10: {
                id: 10,
                name: "Headliner",
                artist_id: 2
            }
        },
        playlists: {
            1: {
                id: 1,
                name: "khiphop",
                user_id : 1
            }
        }
    },
    ui: {
        currentSong: 1
    },
    errors: {
        session: ["Invalid username of password"]
    },
    session: {
        currentUserId: 1
    }
}
```