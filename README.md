# GitHub user finder (React)

A single-page React app for searching GitHub users. It shows matching users as cards with their avatar and username, and a "More" button that opens the user's GitHub profile. Built in 2020 with Create React App.

![Search results for "Jack"](Search%20by%20%22Jack%22.png)

## Features

- Lists GitHub users on load and searches users by name through the GitHub REST API
- Loading spinner while requests are running
- Navbar styled after GitHub's colour theme, with a Font Awesome logo

## Tech stack

React 17, axios, Create React App.

## Running

The app reads GitHub OAuth app credentials from two environment variables, `REACT_APP_GITHUB_CLIENT_ID` and `REACT_APP_GITHUB_CLIENT_SECRET`, for example in a `.env.local` file. Then:

```bash
npm install
npm start
```

Note that Create React App embeds `REACT_APP_*` variables in the browser bundle, so the client secret is visible to anyone using the built app.
