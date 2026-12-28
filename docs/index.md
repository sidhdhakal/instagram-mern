# Instagram MERN

Instagram MERN is a full-stack social photo-sharing application. The browser
client is a React single-page app; an Express API stores users, posts, chats,
and messages in MongoDB. Images are uploaded to Amazon S3, and Socket.IO
provides live chat events.

This guide documents the code in this repository. It focuses on the current
implementation; some interface elements are visual placeholders rather than
complete Instagram features.

## Contents

- [Architecture](#architecture)
- [Features and routes](#features-and-routes)
- [Local development](#local-development)
- [Configuration](#configuration)
- [Frontend structure](#frontend-structure)
- [Backend API](#backend-api)
- [Realtime messaging](#realtime-messaging)
- [Data model](#data-model)
- [Deployment](#deployment)
- [Implementation notes](#implementation-notes)

## Architecture

| Layer | Implementation | Local address |
| --- | --- | --- |
| Frontend | React 17, React Router 6, Redux, Tailwind CSS, Material UI | `http://localhost:3000` with the development server; `http://localhost:3020` with Docker |
| Backend | Node.js, Express, Socket.IO | `http://localhost:4000` |
| Database | MongoDB | `mongodb://localhost:27017/instagram` |
| Image storage | Amazon S3 using AWS SDK, Multer, and Multer S3 | AWS account and bucket required |
| Password-reset email | SendGrid dynamic template | SendGrid account and template required |

The browser calls the API under `/api/v1`. In local React development,
Create React App proxies these requests to `http://localhost:4000`. In the
Docker setup, Nginx serves the built frontend and proxies `/api/` and
`/socket.io/` to the backend service.

## Features and routes

| Browser route | Access | Purpose |
| --- | --- | --- |
| `/login` | Public | Sign in with email or username and password |
| `/register` | Public | Create an account with a profile image |
| `/password/forgot` | Public | Request a password-reset email |
| `/password/reset/:token` | Public | Choose a replacement password |
| `/` | Signed in | Home feed, suggested users, and post interactions |
| `/:username` | Signed in | View a profile, posts, followers, and following; view your own saved posts |
| `/accounts/edit` | Signed in | Edit profile details and avatar |
| `/accounts/password/change` | Signed in | Change the current password |
| `/direct/inbox` | Signed in | View chat list and start a conversation |
| `/direct/t/:chatId/:userId` | Signed in | Open a conversation |

The home feed loads posts from followed users, four at a time, with infinite
scroll. Users can create image posts with captions, like and unlike posts,
double-click an image to like it, add comments, save posts, search for users,
follow or unfollow profiles, and view likes and follower/following lists.
Chat screens support text messages, emoji selection, online indicators, and
typing indicators.

The stories row is populated with a fixed set of technology badges rather
than user stories. Explore, notifications, reels, and tagged-profile controls
are visual UI elements and do not have corresponding complete application
flows in this codebase.

## Local development

### Requirements

- Node.js and npm (the backend Docker image uses Node 18)
- MongoDB, either installed locally or provided by Docker
- AWS S3 credentials and a bucket for profile/post image uploads
- SendGrid settings for password-reset email delivery

### Install and run

1. Install backend dependencies from the repository root:

   ```sh
   npm install
   ```

2. Create `backend/config/config.env` using
   [`backend/config/config.env.example`](../backend/config/config.env.example)
   as a key reference. Replace example values with your own local settings;
   do not commit real credentials.

3. Start MongoDB and the backend:

   ```sh
   npm run dev
   ```

   The API listens on port `4000`. In development, `GET /` returns a simple
   server-running response.

4. In another terminal, install and start the React app:

   ```sh
   cd frontend
   npm install
   npm start
   ```

   Open `http://localhost:3000`. API requests use the frontend development
   proxy configured in `frontend/package.json`.

To run the frontend production build, use `npm run build` from `frontend/`.
The root `npm start` command runs the backend server; it does not start the
React development server.

### Docker Compose

From the repository root:

```sh
docker compose up --build
```

This starts MongoDB, the API, and Nginx on ports `27017`, `4000`, and `3020`
respectively. The database data is stored in the `mongo_data` named volume.
Open `http://localhost:3020`.

The Compose backend environment currently contains dummy AWS and SendGrid
credentials. Configure real service credentials before relying on image
uploads or password-reset email in this environment. The frontend Docker
image copies the existing `frontend/build` directory; rebuild that directory
with `npm run build` from `frontend/` after frontend source changes.

## Configuration

The backend loads `backend/config/config.env` when `NODE_ENV` is not
`production`. In production, provide configuration through the hosting
environment instead.

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP and Socket.IO server port; defaults to `4000` |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign and verify authentication tokens |
| `JWT_EXPIRE` | JWT lifetime, for example `7d` |
| `COOKIE_EXPIRE` | Authentication-cookie lifetime in days |
| `AWS_BUCKET_NAME` | S3 bucket for profile and post images |
| `AWS_IAM_USER_KEY` | AWS access key used by the S3 client |
| `AWS_IAM_USER_SECRET` | AWS secret key used by the S3 client |
| `AWS_BUCKET_REGION` | Bucket region listed in the example configuration; ensure AWS SDK/hosting configuration is set for the bucket's region |
| `SENDGRID_API_KEY` | SendGrid API key |
| `SENDGRID_MAIL` | Verified sender address |
| `SENDGRID_RESET_TEMPLATEID` | SendGrid dynamic template used for reset links |
| `NODE_ENV` | Set to `production` to use production server behavior and externally supplied environment variables |

Treat all credentials as secrets. The checked-in example file is for variable
names only; use unique, private values in local and hosted environments.

## Frontend structure

The frontend source is under [`frontend/src/`](../frontend/src/).

| Location | Responsibility |
| --- | --- |
| `App.js` | Route table, lazy-loaded screens, authentication bootstrap, and page metadata shell |
| `Routes/PrivateRoute.jsx` | Redirects unauthenticated visitors to `/login` |
| `components/Home/` | Feed, post cards, static story badges, and suggested-user sidebar |
| `components/Navbar/` | Authenticated navigation, user search, profile menu, and create-post dialog |
| `components/User/` | Login, registration, password reset, profiles, and account settings |
| `components/Chats/` | Inbox, chat list, message view, user search, and Socket.IO client |
| `actions/` | Redux thunk actions that call the REST API |
| `reducers/` | Redux request, success, failure, and reset state |
| `constants/` | Redux action names |
| `store.js` | Redux store and reducer composition |
| `utils/constants.js` | Socket.IO endpoint and fixed story badge data |

React Router handles client-side navigation. `App.js` dispatches `loadUser`
on startup so the browser can restore the session from its authentication
cookie. Redux Thunk handles asynchronous requests, and Toastify surfaces
operation feedback. Page components are loaded lazily and display a spinner
while loading.

The UI combines Tailwind utility classes with Material UI components. Axios
requests use relative `/api/v1/...` paths so they can go through the dev proxy
or Docker Nginx.

## Backend API

All routes below are prefixed with `/api/v1`. Unless marked public, routes
require a valid `token` cookie. JSON responses generally contain `success`;
errors are returned as `{ "success": false, "message": "..." }`.

### Authentication and users

| Method | Path | Access | Purpose / input |
| --- | --- | --- | --- |
| `POST` | `/signup` | Public | Register with multipart fields `name`, `email`, `username`, `password`, and image field `avatar` |
| `POST` | `/login` | Public | Sign in with JSON `{ "userId": "email-or-username", "password": "..." }` |
| `GET` | `/logout` | Public | Clear the authentication cookie |
| `GET` | `/me` | Signed in | Return the current account and populated posts |
| `DELETE` | `/me` | Signed in | Delete the current account and its posts, and remove its follow relationships |
| `GET` | `/user/:username` | Signed in | Return profile, posts, saved posts, followers, and following |
| `GET` | `/userdetails/:id` | Signed in | Return a user by MongoDB ID |
| `GET` | `/users/suggested` | Signed in | Return up to five users not followed by the current account |
| `GET` | `/users?keyword=...` | Signed in | Search names and usernames, case-insensitively |
| `GET` | `/follow/:id` | Signed in | Toggle follow/unfollow for the target user |
| `PUT` | `/update/profile` | Signed in | Update profile fields; multipart field `avatar` is optional |
| `PUT` | `/update/password` | Signed in | Change password with JSON `{ "oldPassword": "...", "newPassword": "..." }` |
| `POST` | `/password/forgot` | Public | Request a reset email with JSON `{ "email": "..." }` |
| `PUT` | `/password/reset/:token` | Public | Reset using JSON `{ "password": "..." }` and the emailed token |

### Posts

| Method | Path | Access | Purpose / input |
| --- | --- | --- | --- |
| `POST` | `/post/new` | Signed in | Create a post with multipart image field `post` and text field `caption` |
| `GET` | `/posts` | Signed in | Get followed users' feed; optional `page` query (four posts per page) |
| `GET` | `/posts/all` | Public | Return all posts without feed pagination |
| `GET` | `/post/detail/:id` | Signed in | Get one populated post |
| `GET` | `/post/:id` | Signed in | Toggle like/unlike |
| `POST` | `/post/:id` | Signed in | Toggle save/unsave |
| `PUT` | `/post/:id` | Signed in | Update caption with JSON `{ "caption": "..." }`; only the author may update |
| `DELETE` | `/post/:id` | Signed in | Delete a post; only the author may delete |
| `POST` | `/post/comment/:id` | Signed in | Add a comment with JSON `{ "comment": "..." }` |

The signup, profile-avatar, and post-image upload handlers accept files up to
5 MiB and store them under S3 `profiles/` or `posts/` keys.

### Chats and messages

| Method | Path | Access | Purpose / input |
| --- | --- | --- | --- |
| `POST` | `/newChat` | Signed in | Find or create a chat with JSON `{ "receiverId": "user-id" }` |
| `GET` | `/chats` | Signed in | List the current user's chats, most recently updated first |
| `POST` | `/newMessage` | Signed in | Store a message with JSON `{ "chatId": "chat-id", "content": "..." }` |
| `GET` | `/messages/:chatId` | Signed in | Return messages belonging to a chat |

Authentication uses a JWT stored in an HTTP-only cookie. Passwords are hashed
with bcrypt before storage. Password-reset tokens are generated randomly,
stored as SHA-256 hashes, and expire after 15 minutes.

## Realtime messaging

The backend creates a Socket.IO server alongside the Express HTTP server.
The current client/server event protocol is:

| Direction | Event | Data | Effect |
| --- | --- | --- | --- |
| Client → server | `addUser` | `userId` | Register a connected user's socket |
| Server → clients | `getUsers` | Array of `{ userId, socketId }` | Broadcast the in-memory online-user list |
| Client → server | `sendMessage` | `{ senderId, receiverId, content }` | Relay a live message to the recipient's socket |
| Server → recipient | `getMessage` | `{ senderId, content }` | Add an arriving message to the open conversation |
| Client → server | `typing` | `{ senderId, receiverId }` | Send a typing-start event |
| Server → recipient | `typing` | `senderId` | Show the typing indicator |
| Client → server | `typing stop` | `{ senderId, receiverId }` | Send a typing-stop event |
| Server → recipient | `typing stop` | `senderId` | Clear the typing indicator |

Messages are persisted separately through the REST API; Socket.IO events
provide immediate delivery and presence/typing updates. The online-user list
is held in memory, so it resets when the server restarts and is not shared
between multiple backend instances.

## Data model

| Model | Main fields and relationships |
| --- | --- |
| `User` | Name, unique email and username, bcrypt-hashed password, avatar URL, bio, website; references to posts, saved posts, followers, and following; password-reset token and expiry |
| `Post` | Caption, image URL, author (`postedBy`), likes, comments (`user` and `comment`), saved-by users, creation time |
| `Chat` | User IDs, latest-message reference, Mongoose timestamps |
| `Message` | Sender, chat ID, text content, Mongoose timestamps |

Relationships use MongoDB ObjectIds and Mongoose `ref` population for profile,
feed, and chat responses. Collections are created and managed by Mongoose;
there are no checked-in database migration scripts.

## Deployment

- **Docker Compose:** Builds the root backend image and frontend Nginx image,
  then starts MongoDB, backend, and frontend. The frontend is exposed on
  port `3020`.
- **Combined Node deployment:** In `NODE_ENV=production`, `server.js` serves
  `frontend/build` and falls back to `index.html` for client-side routes. The
  build can be produced with `npm run build --prefix frontend`; the root
  `heroku-postbuild` script installs frontend dependencies and builds it.
- **Frontend-only image:** [`frontend/Dockerfile`](../frontend/Dockerfile)
  packages the existing build output; its Nginx config proxies API and
  Socket.IO paths to a service named `backend`.
- **Vercel configuration:** [`vercel.json`](../vercel.json) routes requests
  through `server.js`; the deployment still requires a compatible MongoDB,
  S3, and environment setup.

Configure production secrets in the hosting platform, set `NODE_ENV` to
`production`, allow the actual frontend origin in Socket.IO CORS, and ensure
the frontend points its Socket.IO client at the deployed backend. Do not use
the sample secrets or dummy Compose values in a public deployment.

## Implementation notes

- The Socket.IO client endpoint is currently a fixed hosted URL in
  `frontend/src/utils/constants.js`, while the backend allows
  `http://localhost:3000` as its Socket.IO origin. Set these consistently for
  local, Docker, and production environments before testing realtime features.
- The frontend uses relative API paths and the Docker Nginx proxy. If hosting
  the frontend and API on separate origins, configure API URL/proxy behavior
  and cookie/CORS settings for that deployment.
- The authentication cookie is HTTP-only. Its options are currently set
  without explicit `secure` or `sameSite` attributes; configure these
  appropriately for production HTTPS and the deployment's origin layout.
- Password reset links are built from the incoming request host and the
  `/password/reset/:token` frontend route. Ensure the request host resolves
  to the deployed application.
- The current forgot-password email helper starts the SendGrid send operation
  without awaiting its promise. Configure and verify the email integration
  before treating delivery as confirmed.
- Some profile and post operations are implemented as toggle-style `GET`
  requests (`/follow/:id` and `/post/:id` for likes). Use the documented
  methods rather than assuming all `GET` routes are read-only.
