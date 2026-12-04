# Twitter Backend API

REST API for a Twitter-style app, built with Node.js and Express on a [SQLite] database with five tables (user, follower, tweet, reply, like). Built as part of NxtWave's backend course.

## Features
- Registration with validation (duplicate username, password under 6 characters) and login that returns a JWT
- JWT middleware protecting all tweet routes
- Feed of the latest tweets from followed users, 4 per request
- Follower and following lists
- Tweet details with like and reply counts, plus lists of who liked and replied
- Access rules: users can view only tweets of people they follow, and delete only their own tweets
- Create and delete tweets

## Tech Stack
Node.js, Express, [SQLite], JWT, [bcrypt]

## Database
| Table | Columns |
|---|---|
| user | user_id, name, username, password, gender |
| follower | follower_id, follower_user_id, following_user_id |
| tweet | tweet_id, tweet, user_id, date_time |
| reply | reply_id, tweet_id, reply, user_id, date_time |
| like | like_id, tweet_id, user_id, date_time |

## API Endpoints
| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | /register/ | No | Create a user |
| POST | /login/ | No | Return a JWT |
| GET | /user/tweets/feed/ | Yes | Latest 4 tweets from followed users |
| GET | /user/following/ | Yes | Names of people the user follows |
| GET | /user/followers/ | Yes | Names of the user's followers |
| GET | /tweets/:tweetId/ | Yes | Tweet with like and reply counts |
| GET | /tweets/:tweetId/likes/ | Yes | Usernames who liked |
| GET | /tweets/:tweetId/replies/ | Yes | Replies with names |
| GET | /user/tweets/ | Yes | The user's own tweets |
| POST | /user/tweets/ | Yes | Create a tweet |
| DELETE | /tweets/:tweetId/ | Yes | Delete own tweet |

## Run Locally
npm install
node app.js
Use `app.http` to try the endpoints. Sample login: JoeBiden / biden@123.

## Possible Improvements
Automated tests (Jest + Supertest), environment-based config for the JWT secret.
