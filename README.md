<div align="center">

<img src="Frontend/src/assets/Alfred.png" alt="Alfred logo" width="200" />

# Alfred

**A ChatGPT-style AI chat application built with the MERN stack.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22+-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991)

</div>

## Overview

Alfred is a personal AI assistant with a chat interface. The React frontend sends prompts to an Express API, which gets a reply from OpenAI's `gpt-4o-mini` model and stores conversations in MongoDB as threads.

## Features

- Chat with an AI model through a clean, ChatGPT-like interface
- Conversation threads stored in MongoDB
- Sidebar to start, reopen and delete chats
- Markdown rendering with syntax-highlighted code blocks
- Typing-style animation for new replies
- Loading indicator while a response is being generated

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Context API, react-markdown, rehype-highlight, react-spinners, uuid |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| AI | OpenAI Chat Completions API (`gpt-4o-mini`) |

## Architecture

```mermaid
flowchart LR
    A[React client] -->|REST / JSON| B[Express API]
    B -->|Mongoose| C[(MongoDB)]
    B -->|HTTPS| D[OpenAI API]
```

## Project Structure

```
Alfred/
├── Backend/
│   ├── models/
│   │   └── Thread.js        # Thread and message schemas
│   ├── routes/
│   │   └── chat.js          # API routes
│   ├── utils/
│   │   └── openai.js        # OpenAI API call
│   └── server.js            # Express app and database connection
└── Frontend/
    ├── public/
    └── src/
        ├── assets/          # Logos
        ├── App.jsx          # Root component and shared state
        ├── Sidebar.jsx      # Chat history
        ├── ChatWindow.jsx   # Navbar and prompt input
        ├── Chat.jsx         # Message rendering
        └── MyContext.jsx    # React context
```

## Getting Started

### Prerequisites

- Node.js 22.12 or later
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- An [OpenAI API key](https://platform.openai.com/api-keys)

### 1. Clone the repository

```bash
git clone https://github.com/NYvenom/Alfred.git
cd Alfred
```

### 2. Set up the backend

```bash
cd Backend
npm install
```

Create a `.env` file inside `Backend/`:

```env
MONGODB_URL=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_api_key
```

Start the server:

```bash
npx nodemon server.js
```

The API runs at `http://localhost:8080`.

### 3. Set up the frontend

In a second terminal, from the project root:

```bash
cd Frontend
npm install
npm run dev
```

Open the URL printed by Vite (by default `http://localhost:5173`).

## API Reference

Base URL: `http://localhost:8080/api`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/threads` | List all threads, most recently updated first |
| `GET` | `/threads/:threadId` | Get the messages in a thread |
| `DELETE` | `/threads/:threadId` | Delete a thread |
| `POST` | `/chat` | Send a message and receive a reply |

**Example request: `POST /chat`**

```json
{
  "threadId": "a-unique-thread-id",
  "message": "Explain closures in JavaScript"
}
```

**Response**

```json
{
  "reply": "A closure is..."
}
```

## Data Model

```
Thread
├── threadId    String (unique)
├── title       String (taken from the first message)
├── messages[]
│   ├── role        "user" | "assistant"
│   ├── content     String
│   └── timestamp   Date
├── createdAt   Date
└── updatedAt   Date
```

## Roadmap

- [ ] Send conversation history to the model for context-aware replies
- [ ] Stream responses from the API
- [ ] User authentication and per-user chat history
- [ ] Working Settings, Upgrade Plan and Log out menu options
- [ ] Configurable API base URL through environment variables

## Author

**Yash** ([@NYvenom](https://github.com/NYvenom))
