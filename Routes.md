# 📋 Route Planning

## 🌍 Base URL
All routes begin with: `/api/...`

---

## 🛠️ Posts

### 🔍 View All Publicly Created Posts
- **GET** `/posts`

### ➕ Create New Post
- **POST** `/posts`

### 📝 Update Post
- **PUT** `/posts/{id}`

### 🗑️ Delete Post
- **DELETE** `/posts/{id}`

---

## 🗂️ Comments

### 🔍 View All Public Comments in a Server
- **GET** `/comments`

### ➕ Create New Comment on a Post
- **POST** `/posts/{postId}/comments`

### 📝 Update Comment
- **PUT** `/comments/{commentId}`

### 🗑️ Delete Comment
- **DELETE** `/comments/{commentId}`

---

## 💬 Channels

### 🔍 View All Messages in a Channel
- **GET** `/channels/{channelId}/posts`

### ➕ Create New Channel
- **POST** `/channels`

### 🗑️ Delete Message
- **DELETE** `/channels/{channelId}`

---

## ❤️ Reactions

### 🔍 View All Reactions on a Post or Comment
- **GET** `/posts/{postId}/reactions`
- **GET** `/comments/{commentId}/reactions`

### ➕ Add Reaction to a Post or Comment
- **POST** `/posts/{postId}/reactions`
- **POST** `/comments/{commentId}/reactions`

### 🗑️ Remove Reaction from a Post or Comment
- **DELETE** `/reactions/{reactionId}`
