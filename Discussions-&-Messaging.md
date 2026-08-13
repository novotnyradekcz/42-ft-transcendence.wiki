# 💬 Discussions & Messaging

This page documents the social communication infrastructure in **`ft_transcendence` (FT_BBS)**, including the **Public Bulletin Board Discussions** engine and the **Private Direct Mail** system.

---

## 🏛️ System Overview

Inspired by classic 1980s Bulletin Board Systems, `ft_transcendence` provides two complementary messaging paradigms:

```mermaid
flowchart TD
    subgraph Communications ["💬 Communication Systems"]
        subgraph PublicBBS ["Public Bulletin Board (/discussions)"]
            Discussions["Topic Threads\n(ftt_discussions)"]
            Posts["Thread Replies & Posts\n(ftt_posts)"]
        end

        subgraph PrivateMail ["Private Direct Messaging (/mail)"]
            Mail["Point-to-Point Mail\n(ftt_mail)"]
        end
    end

    User1["👤 User A"] -->|Post Reply| Discussions
    User2["👤 User B"] -->|Post Reply| Discussions
    User1 -->|Send Private Message| Mail
    Mail -->|Inbox Notification| User2
```

---

## 📢 Public Bulletin Board Discussions

Public discussions operate like traditional BBS forum boards. Any registered user can create a topic thread or post replies to existing threads.

### 🗄️ Database Tables (`ftt_discussions` & `ftt_posts`)
* **`ftt_discussions`**: Stores topic metadata (`id`, `name`, `info`, `image`, `n_posts`).
* **`ftt_posts`**: Stores individual messages (`id`, `author`, `discussion_id`, `name`, `perex`, `body`, `images`).

---

### 🌐 API Endpoints (`/api/discussions`)

| Method | Endpoint | Authorization | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/discussions` | Required (JWT) | Retrieves all public discussion topics and post counts |
| `GET` | `/api/discussions/{id}` | Required (JWT) | Fetches single discussion details along with all nested posts |
| `POST` | `/api/discussions` | Required (JWT) | Creates a new discussion topic |
| `POST` | `/api/discussions/{id}/posts` | Required (JWT) | Appends a new post reply to discussion `{id}` |

#### Discussion Payload Example (`POST /api/discussions`)
```json
{
  "name": "General retro gaming chat",
  "info": "Discussion about classic 80s arcade games and ASCII aesthetics"
}
```

#### Post Payload Example (`POST /api/discussions/1/posts`)
```json
{
  "body": "Does anyone remember playing Zork or NetHack on dial-up BBS?"
}
```

---

## 📬 Private Mail & Direct Messaging

The Mail system provides asynchronous, non-live point-to-point messaging between registered platform users.

### 🗄️ Database Table (`ftt_mail`)
Stores private messages between sender and recipient (`id`, `sender`, `recipient`, `title`, `body`, `images`).

---

### 🌐 API Endpoints (`/api/mail`)

| Method | Endpoint | Authorization | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/mail?userId={id}` | Required (JWT) | Retrieves incoming & outgoing mail for user `{id}` |
| `GET` | `/api/mail/{id}` | Required (JWT) | Fetches message detail for mail `{id}` |
| `POST` | `/api/mail` | Required (JWT) | Sends a new private mail message |

#### Send Mail Payload Example (`POST /api/mail`)
```json
{
  "recipient": 102,
  "title": "Challenging you to Pong!",
  "body": "Hey spalevi, let's play a match on the games terminal tonight."
}
```

---

## 🖥️ Terminal Commands Reference

Both communication channels are fully integrated into the terminal shell interface:

| Command | Aliases | Target View | Action |
| :--- | :--- | :--- | :--- |
| `discussions` | `d` | `DiscussionsPage.tsx` | Opens public discussion topics board |
| `mail` | `m` | `MailPage.tsx` | Opens personal direct mail inbox |
| `enter <num>` | `open`, `e` | Detail Views | Opens discussion thread or mail message `<num>` |
| `write` | `w` | Write Flow | Initiates interactive command-line creation for posts/mail |
| `list` | `li` | Active Page | Refreshes current discussions or mail list |

---

## 🎯 Next Steps
* Learn about i18n & Accessibility in **[Internationalization & Accessibility](Internationalization-&-Accessibility)**.
* Check out the REST API reference in **[Public REST API Reference](Public-REST-API-Reference)**.
* Check out the 42 compliance matrix in **[42 Module Compliance Matrix](42-Module-Compliance-Matrix)**.
