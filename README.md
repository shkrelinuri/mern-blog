# MERN Blog

A blog built with MongoDB, Express, React and Node.js. Users can register, write posts with a cover image, and edit or delete their own posts.

## Features

- Register, log in and log out, with hashed passwords and a JWT cookie
- Rich text editor for writing posts
- Cover image upload
- Only the author can edit or delete a post
- Home page with the 20 newest posts
- Profile page

## Tech stack

- **Client:** React, React Router, React Quill, date-fns
- **API:** Node.js, Express, Mongoose, Multer, bcrypt, JSON Web Token
- **Database:** MongoDB

## Run locally

1. In `api/index.js`, set your MongoDB connection string in `mongoose.connect()`.
2. Start the API on port 4000:

   ```sh
   cd api
   npm install
   node index.js
   ```

3. Start the client on port 3000:

   ```sh
   cd client
   npm install
   npm start
   ```

This is a learning project. Before using it in production, move the connection string and the JWT secret into environment variables.

## Author

Built by [Nuri Shkreli](https://shkrelinuri.github.io/portfolio/) ([shkrelinuri](https://github.com/shkrelinuri)), backend and web developer in Tirana, Albania.
