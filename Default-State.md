{
  entities: {
    users: {
      1: {
        id: 1,
        email: "lliao@gmail.com",
        profileIds: [1, 2]
      },
      2: {
        id: 2,
        email: "lyttonliao@gmail.com",
        profileIds: [3, 4]
      }
    },
    profiles: {
      1: {
        id: 1,
        user_id: 1,
        user_name: "App"
      },
      2: {
        id: 2,
        user_id: 1,
        user_name: "Academy"
      },
      3: {
        id: 3,
        user_id: 2,
        user_name: "Is"
      },
      4: {
        id: 4,
        user_id: 2,
        user_name: "Great"
      }
    }
    movies: {
      1: {
        id: 1,
        title: "Up",
        year: 2012,
        genreIds: [2, 3]
        description: "A kid playing around with grown ups",
        thumbnail: "some url"
      },
      2: {
        id: 2,
        title: "Starwars, Return of the Jedis",
        year: 1983,
        genreIds: [1]
        description: "Luke returns to defeat Darth Vader",
        thumbnail: "some url"
      },
    }
    genres: {
      1: {
        id: 1,
        type: "Science Fiction"
      },
      2: {
        id: 2,
        type: "Drama"
      },
      3: {
        id: 3,
        type: "Fantasy"
      }
    }
    movie_genres: {
      1: {
        id: 1,
        movie_id: 1,
        genre_id: 2
      },
      2: {
        id: 2,
        movie_id: 1,
        genre_id: 3
      },
      3: {
        id: 3,
        movie_id: 2,
        genre_id: 1
      }
    }
    lists: {
      1: {
        id: 1,
        profile_id: 1
      },
      2: {
        id: 2,
        profile_id: 2
      }
    },
    list_movies: {
      1: {
        id: 1,
        list_id: 1,
        movie_id: 1
      },
      2: {
        id: 2,
        list_id: 3,
        movie_id: 2
      }
    }
  },
  session: { currentUserId: 1 },
  ui: {
    modalOpen: false
  },
  errors: {
    sessionErrors: ["Invalid credentials"]
  }
}