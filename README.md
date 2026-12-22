# [WRITTES](https://writtes.com)

### An article writing and sharing web platform with secure authentication

## Table of Contents

- [About](#about)
- [Demo Access](#demo-access)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Database Design](#database-design)
- [System Architecture](#system-architecture-diagram)
- [Backend Working](#backend-working)
  - [Authentication Flow](#authentication-flow)
  - [HTTP Communication Flow](#http-communicaton-flow)
- [Frontend Working](#frontend-working)
  - [Axios Interceptor Flow](#axios-interceptor-flow)
- [Roadmap](#roadmap)

## About

WRITTES is a full-stack blog writing and sharing web platform currently in development with a focus on security and developer-grade architecture. It features JWT-based token rotation auth system, cloud-based media management via ImageKit, a rich text editor powered by Lexical which is currently in development, MongoDB aggregation-based post feeds.

## Demo Access

- username: test_username
- password: Test@5025

## Tech Stack

### Frontend

- React JS
- Redux Toolkit
- Ant Design
- Lexical Rich Text Editor
- Axios
- React Hook Form (RHF)

### Backend

- Express JS
- Bcrypt
- JSON Web Token (JWT)
- Mongoose ODM
- Multer
- Resend Mail Service

### Database

- MongoDB Atlas
- ImageKit (File & Media Uploads)

### Deployment

- Docker
- Nginx
- DigitalOcean Droplet

## Features

### Current V-1 Working Features

### Authentication System

- Register & Login with JWT Access & Refresh Token rotation system
- OTP-based email verification on registration
- Forgot Password via OTP email flow
- Google OAuth 2.0 login & registration integration
- Bcrypt password hashing
- Secure httpOnly cookie-based token storage

### User Features

- Avatar upload via Multer to ImageKit pipeline
- Profile update — bio, about, social links
- User public profile page (as author)

### Posts & Feed

- Read blog posts uploaded for demo use case
- Like / Unlike posts
- User liked posts list
- Paginated blog post feed with configurable page size in browser URL
- Paginated search results
- Post aggregation with author info & like status in a single DB query

## Database Design

### ER diagram

![alt text](./images/er_diagram.png)

### Collections Overview

| Collection     | Purpose                                                                          |
| -------------- | -------------------------------------------------------------------------------- |
| `users`        | Stores user credentials, profile, OAuth info, passcode(otp)                      |
| `feedbacks`    | Feedbacks for project improvements and feature demands                           |
| `posts`        | Blog posts with metadata, slug, and counters                                     |
| `comments`     | Comments linked to posts and users                                               |
| `postLikes`    | Junction collection tracking which user liked which post                         |
| `commentLikes` | Junction collection tracking likes on comments                                   |
| `readHistory`  | readHistory linked to users and posts to show users what contents they have read |

### Key Design Decisions

- `postLikes` and `commentLikes` as separate collections, provides efficient querying of "did this user like this post" without scanning embedded arrays, and allows paginated like lists
- `likesCount` and `commentsCount` are denormalized on posts to avoid expensive count queries on every feed load, updated atomically on like/unlike
- `authProvider` as enum distinguishes local and Google OAuth users

## System Architecture Flow

![alt text](./images/sys_architecture.png)

## Backend Working

### Authentication Flow

#### Registration Flow

##### Control - 1

- User submits essential information - username, password, email, fullName
- Client validates form data and sends registration request to server
- Server validates & creates a user document in the atlas
- Server generates the one time passcode and saves to the user document
- Server delivers the one time passcode to the registered email for verification
- Server generates JWT `verificationToken` and sends the token to the client (browser cookie)

##### Control - 2

- User submits the verification one time passcode
- Client validates the passcode and sends verification request to server with the `verificationToken` in the cookie
- Server validates passcode & `verificationToken`
- Server decodes the `verificationToken` and finds the user
- Server validates the one time passcode and its expiry
- Server generates `accessToken` & `refreshToken` and sends the tokens to the client (browser cookie)

#### Login Flow

##### Flow Diagram

![alt text](./images/login_system.png)

- User submits credentials (username/email + password)
- Client validates the fields and sends a login request to the server
- Server validates the credentials and finds the user from the db
- Server calls the bcrypt password match method
- Bcrypt matches the credential password with the db password
- Server validates the password match & generates `accessToken` & `refreshToken` for login
- Server sends the response with user tokens to client (browser cookie)

### HTTP Communication Flows

#### File Upload Flow

The file management is handled by the multer middleware, because express parses nothing by default middlewares manage the data parsing while http requests are made with the data to the server. So Multer middleware intercepts the http requests and handles the incoming raw bytes of the file.

#### Multer Flow Diagram

![alt text](./images/multer_working.png)

## Frontend Working

### Axios Interceptor Flow

![alt text](./images/interceptor_flow.png)

### Working of silent token refresh

- Client sends req-1 to the server with accessToken attached
- Axios intercepts the request when the server throws `401` unauthorized due to accessToken expiry
- Subsequent requests (req-2, req-3, ...) are pushed to failedQueue (array)
- Axios calls the `/refresh-access-token` end point with refreshToken in the cookie
- Server validates the refreshToken - generates and sends new accessToken & refreshToken
- Client receives the new accessToken -> Axios Interceptor retries the failed requests from failedQueue
- All queued requests are resolved with new accessToken
- Client receives responses for the requests made

## Roadmap

### v0 — Current developed features

- JWT auth with token rotation
- OTP based account verification
- OTP based password update (Forgot password)
- Google OAuth
- Like / Unlike Post
- Paginated Post Feeds and Query Feeds
- Avatar + profile updates (profile management)
- Axios token refresh interceptor
- Docker + Nginx deployment on DigitalOcean Droplet

### v1 — (In Development)

- Lexical editor Integration (in progress)
- Post View Counts
- Post CRUD

### v2 — Planned

- Comment system (schema prepared)
- Comment likes
- Follow / unfollow authors
- Author dashboard with analytics
- Email newsletter / subscriber system
- Post bookmarks / reading list
