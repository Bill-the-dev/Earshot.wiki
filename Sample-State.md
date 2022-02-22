[Placeholder Sample](https://www.ezilon.com/maps/images/usa/colorado_simple.gif)

```JS

{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'WillTheSongSmith',
        email: 'soFresh@example.com',
        avatar: 'http://the.img/here',
      },
      2: {
        id: 2,
        username: 'CousinCarlTune',
        email: 'soAire@example.com',
        avatar: 'http://the.img/here2',
      },
      3: {
        id: 3,
        username: 'JeffTheJazziest',
        email: 'bustTheMove@example.com',
        avatar: 'http://the.img/here3',
      },
      4: {
        id: 4,
        username: 'BeatsBeingButler',
        email: 'Geoffrey.Sir@example.com',
        avatar: 'http://the.img/here4',
      }

    },
    genres: {
      1: {
        id: 1,
        name: 'rock'
      },
      2: {
        id: 2,
        name: 'pop'
      },
      3: {
        id: 3,
        name: 'indie'
      },
      4: {
        id: 4,
        name: 'hip-hop'
      },
      5: {
        id: 5,
        name: 'R&B'
      }

    },
    artists: {
      1: {
        id: 1,
        name: 'Young the Giant',
        genre_id: 1,
        avatar: 'http://the.img/here4'
      },
      2: {
        id: 2,
        name: 'Childish Gambino',
        genre_id: 4,
        avatar: 'http://the.img/here5'
      },
      3: {
        id: 3,
        name: 'Lizzo',
        genre_id: 2,
        avatar: 'http://the.img/here6'
      },
      4: {
        id: 4,
        name: 'Black Pumas',
        genre_id: 5,
        avatar: 'http://the.img/here7'        
      },
      5: {
        id: 5,
        name: 'Vampire Weekend',
        genre_id: 3,
        avatar: 'http://the.img/here7' 
      }
    }, 
    albums: {
      1: {
        id: 1,
        title: 'Home of the Strange',
        artist_id: 1
      },
      2: {
        id: 2,
        title: '3.15.20',
        artist_id: 2
      },
      3: {
        id: 3,
        title: 'Good as Hell',
        artist_id: 3
      },
      4: { 
        id: 4,
        title: 'Black Pumas',
        artist_id: 4
      },
      5: {
        id: 5,
        title: 'Father of the Bride',
        artist_id: 5
      }
    }, 
    songs: {
      1: {
        id: 1,
        title: '19.10',
        album_id: 2,
        media_url: 'https://here.song/1'
      },
      2: {
        id: 2, 
        title: 'Colors',
        album_id: 4,
        media_url: 'https://here.song/2'
      },
      3: {
        id: 3,
        title: 'Good as Hell',
        album_id: 3,
        media_url: 'https://here.song/3'
      },
      4: {
        id: 4,
        title: 'Harmony Hall',
        album_id: 5,
        media_url: 'https://here.song/4' 
      },
      5: {
        id: 5,
        title: 'Something to Believe In',
        album_id: 1,
        media_url: 'https://here.song/5' 
      }
    }, 
    playlists: {
      1: {
        id: 1,
        title: 'Poolside',
        art: 'https://the.artwork/1',
        creator_id: 2

      },
      2: {
        id: 2,
        title: 'Nighttime Boogie',
        art: 'https://the.artwork/2',
        creator_id: 4
      },
    }, 
    playlists_songs: {
      1: {
        id: 1,
        playlist_id: 1,
        song_id: 1
      },
      2: {
        id: 2,
        playlist_id: 1,
        song_id: 2
      },
      3: {
        id: 3,
        playlist_id: 2,
        song_id: 1
      },
      4: {
        id: 4,
        playlist_id: 2,
        song_id: 5        
      }
    }, 
    likes: {
      1: {
        id: 1,
        user_id: ,
        likeable_id: ,
        likeable_type: 
      },
      2: {
        id: 1,
        user_id: ,
        likeable_id: ,
        likeable_type: 
      },
      3: {
        id: 1,
        user_id: ,
        likeable_id: ,
        likeable_type: 
      },
      4: {
        id: 1,
        user_id: ,
        likeable_id: ,
        likeable_type: 
      }
    }
  },
  ui: {
    load: true/false, 
    modalSplash: true/false
    }, 
  errors: {
    login: ['Incorrect username / password'],
    playlistForm: ['Title / songlist can't be empty'],
    }, 
  session: {  }
}

```

Note: review likable, UI, errors, and session