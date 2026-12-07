CineCircle stores users, follows, movies, reviews, watchlist items, and recommendation lists in MongoDB. TMDB supplies movie search and details; the server stores movie records by TMDB ID so local features can refer to them.

```mermaid
classDiagram
direction LR
class User {
  +String _id
  +String username
  +String password
  +String firstName
  +String lastName
  +String email
  +String phone
  +String role
  +String status
  +Date createdAt
}
class Member {
  +String[] favoriteGenres
}
class Curator {
  +String specialty
  +String bio
}
class Admin {
  +String[] permissions
}
class Movie {
  +String _id
  +String title
  +String posterPath
  +String releaseDate
  +String[] genres
}
class Review {
  +String user
  +String movie
  +Number rating
  +String text
  +Date createdAt
  +Date updatedAt
}
class RecommendationList {
  +String curator
  +String title
  +String description
  +Array items
}
class WatchlistItem {
  +String user
  +String movie
  +Date createdAt
}
class Follow {
  +String follower
  +String following
}
User <|-- Member
User <|-- Curator
User <|-- Admin
User "1" --> "0..*" Review : authors
Movie "1" --> "0..*" Review : receives
User "1" --> "0..*" RecommendationList : owns
RecommendationList "0..*" --> "0..*" Movie : contains
User "1" --> "0..*" WatchlistItem : saves
Movie "1" --> "0..*" WatchlistItem : saved through
User "1" --> "0..*" Follow : follower
User "1" --> "0..*" Follow : following
```

## Implementation notes

- All nine classes shown here are implemented. User IDs are UUID strings; movie IDs are TMDB IDs stored as strings.
- The User `password` field stores a bcrypt hash and is excluded from normal query results. Member, Curator, and Admin are Mongoose discriminators of User.
- Movies are fetched from TMDB by the server and cached locally. `releaseDate` is a date string; the record also stores its title, poster path, genres, and timestamps.
- A Review references one User and one Movie and stores an integer rating from 1 to 10, text, and timestamps. A user can have one review per movie.
- A RecommendationList belongs to a Curator. Its embedded items contain a movie ID, an optional note, and an order. Lists remain publicly readable after a curator is demoted, but only current Curators can edit them.
- WatchlistItem and Follow are association records with unique user/movie and follower/following pairs, respectively.
- User deletion runs cleanup for follows, reviews, recommendation lists, and watchlist items.

## Home feed status

`GET /api/feed/recent` supplies recent reviews and newest members. The planned following feed (`GET /api/feed/me`) and Curator-specific Home section are not yet implemented.
