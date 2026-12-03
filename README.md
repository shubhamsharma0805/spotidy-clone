# Spotify Clone - Backend

A backend application inspired by Spotify, built using Node.js, Express.js, and MongoDB. It provides APIs for user authentication, music uploads, music listings, and album management.

## 🚀 Tech Stack

- Node.js - JavaScript runtime
- Express.js - Backend framework
- MongoDB - Database
- Mongoose - MongoDB object modeling
- JWT - Authentication
- Multer - File upload handling
- bcryptjs - Password hashing
- cookie-parser - Cookie handling
- ImageKit - Music file storage

## ✨ Features

- User and artist registration
- User login and logout
- JWT-based authentication using cookies
- Artist authorization middleware
- Password hashing with bcryptjs
- Music upload functionality
- Album creation and management
- RESTful API architecture
- File upload using Multer
- Cloud storage integration with ImageKit

## 📁 Project Structure

```text
main project/
├── src/
│   ├── controllers/
│   ├── db/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   └── services/
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## ⚙️ Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/shubhamsharma0805/spotidy-clone
```

2. Navigate to the project directory:

```bash
cd Spotify-Clone
```

3. Install dependencies:

```bash
npm install
```

4. Create a `.env` file from the example:

```bash
cp .env.example .env
```

5. Configure the environment variables:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

6. Start the development server:

```bash
npm run dev
```

The server runs on `http://localhost:3000`.

## 🔗 API Endpoints

| Method | Endpoint | Description | Access |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Register a user or artist | Public |
| `POST` | `/api/auth/login` | Login and receive a token cookie | Public |
| `POST` | `/api/auth/logout` | Clear the token cookie | Public |
| `POST` | `/api/music/upload` | Upload music | Artist |
| `POST` | `/api/music/album` | Create an album | Artist |
| `GET` | `/api/music` | Fetch all music | User |
| `GET` | `/api/music/album` | Fetch all albums | User |
| `GET` | `/api/music/album/:albumId` | Fetch an album by ID | User |

Protected routes require authentication through the `token` cookie.

### Register Example

```json
{
  "username": "example",
  "email": "example@email.com",
  "password": "strong-password",
  "role": "artist"
}
```

The `role` value can be `user` or `artist` and defaults to `user`.

### Music Upload Example

Send a multipart request with `music` as the file field and `title` as text:

```bash
curl -X POST http://localhost:3000/api/music/upload \
  -b cookies.txt \
  -F "title=My Song" \
  -F "music=@./song.mp3"
```

### Album Example

```json
{
  "title": "My Album",
  "musics": ["music-object-id"]
}
```

## 🔐 Security

- Sensitive credentials are stored in environment variables.
- `.env` and `node_modules` are excluded using `.gitignore`.
- Protected routes use authentication and authorization middleware.
- Use a strong, randomly generated `JWT_SECRET`.
- Never commit real MongoDB or ImageKit credentials.

## 👨‍💻 Author

**Shubham Sharma**

- GitHub: [@shubhamsharma0805](https://github.com/shubhamsharma0805)
- Repository: [spotidy-clone](https://github.com/shubhamsharma0805/spotidy-clone)

## License

ISC
