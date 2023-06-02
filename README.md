# PartyLine


## Features
- The application provides full CRUD functionality for messages, channels, and servers.
- User authentication is handled using Express sessions.
- Access to channels and WebSocket connections is restricted to authorized members.
- The system supports real-time events for instant updates.
- File uploads, including avatars, icons, and message attachments, are stored on Amazon S3.
- Users can communicate through direct messaging.
- The platform allows the creation and use of private channels.
- A friend system enables users to connect with each other.
- A notification system keeps users informed about relevant activities.
- Basic moderation tools are available for server owners, including deleting messages, and kicking or banning members.
- The application includes a basic voice chat feature, supporting one voice channel per server with options to mute and deafen users.

## Technologies

### Backend

- [Gin](https://gin-gonic.com/) for the HTTP server
- [Gorilla Websockets](https://github.com/gorilla/websocket) for WS communication
- [Gorm](https://gorm.io/) as the database ORM
- PostgreSQL
- Redis
- S3

### Frontend

- React with [Chakra UI](https://chakra-ui.com/)
- [React Query](https://react-query.tanstack.com/) & [Zustand](https://github.com/pmndrs/zustand)
- [Typescript](https://www.typescriptlang.org/)

---

## Installation

### Server

If you are familiar with `make`, take a look at the `Makefile` to quickly setup the following steps
or alternatively copy the commands into your CLI.

1. Install Docker and get the Postgresql and Redis containers (`make postgres` && `make redis`)
2. Start both containers (`make start`) and create a DB (`make createdb`)
3. Install the latest version of Go and get all the dependencies (`go mod tidy`)
4. Rename `.env.example` to `.env` and fill in the values

- `Required`

        PORT=4000
        DATABASE_URL=postgresql://<username>:<password>@localhost:5432/partyLine
        REDIS_URL=redis://localhost:6379
        CORS_ORIGIN=http://localhost:3000
        SECRET=SUPERSECRET
        HANDLER_TIMEOUT=5
        MAX_BODY_BYTES=4194304 # 4MB in Bytes = 4 * 1024 * 1024

- `Optional: Not needed to run the app, but you won't be able to upload files or send emails.`

        AWS_ACCESS_KEY=ACCESS_KEY
        AWS_SECRET_ACCESS_KEY=SECRET_ACCESS_KEY
        AWS_STORAGE_BUCKET_NAME=STORAGE_BUCKET_NAME
        AWS_S3_REGION=S3_REGION
        GMAIL_USER=GMAIL_USER
        GMAIL_PASSWORD=GMAIL_PASSWORD

5. Run `go run github.com/MustafaNova2/PartyLine` to run the server

### Web

1. Install Node 20 or the LTS version of Node.
2. Install [yarn](https://classic.yarnpkg.com/lang/en/)
3. Run `yarn` to install the dependencies
4. Run `yarn start` to start the client
5. Go to `localhost:3000`

## Endpoints

Once the server is running go to `localhost:<PORT>/swagger/index.html` to see all the HTTP endpoints
and `localhost:<PORT>` for all the websockets events.

### Server

All routes in `handler` have tests written for them.

Function calls in the `service` directory that do not just delegate work to the repository have tests written for them.

Run `go test -v -cover ./service/... ./handler/...` (`make test`) to run all tests

Thats it!