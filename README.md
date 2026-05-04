# Enhanced JWKS Auth Server

A Flask-based JSON Web Key Set (JWKS) authentication server with AES-encrypted private keys, user registration, authentication logging, and rate limiting.

## Features

- RSA key pair generation with AES-256-GCM encryption at rest
- User registration with Argon2-hashed passwords
- JWT issuance signed with RSA-2048 keys
- Authentication request logging to SQLite
- Fixed-window rate limiter (10 requests/second per IP)
- JWKS endpoint for public key discovery

## Requirements

- Python 3.9+
- pip

## Setup

**1. Clone the repository and install dependencies:**

```bash
pip install -r requirements.txt
```

**2. Set the encryption key environment variable:**

```powershell
# PowerShell
$env:NOT_MY_KEY = "your_32_character_secret_key_here"
```

```bash
# Linux / macOS
export NOT_MY_KEY="your_32_character_secret_key_here"
```

The key must be at least 32 characters. It is used for AES-256-GCM encryption of RSA private keys stored in the database. **Never commit this value.**

**3. Start the server:**

```bash
python run.py
```

The server runs on `http://localhost:8080`.

## API Endpoints

### `POST /register`

Register a new user. Returns a generated UUIDv4 password.

**Request body:**
```json
{
  "username": "alice",
  "email": "alice@example.com"
}
```

**Response `201 Created`:**
```json
{
  "password": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Error responses:**
- `400` — username is missing
- `409` — username or email already exists

---

### `POST /auth`

Authenticate a user and receive a signed JWT.

**Request body:**
```json
{
  "username": "alice",
  "password": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Response `200 OK`:**
```json
{
  "token": "<JWT>"
}
```

**Query parameters:**
- `?expired=true` — returns a JWT signed with an expired key (for testing)

**Error responses:**
- `400` — missing username or password
- `401` — invalid credentials
- `429` — rate limit exceeded (10 requests/second per IP)

All requests to this endpoint are logged to the `auth_logs` table.

---

### `GET /.well-known/jwks.json`

Returns the public keys in JWKS format for JWT verification.

**Response `200 OK`:**
```json
{
  "keys": [
    {
      "kid": "1",
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "n": "...",
      "e": "AQAB"
    }
  ]
}
```

## Database

SQLite database file: `totally_not_my_privateKeys.db`

| Table | Description |
|---|---|
| `keys` | RSA private keys encrypted with AES-256-GCM |
| `users` | Registered users with Argon2-hashed passwords |
| `auth_logs` | Log of every `/auth` request (IP, timestamp, user ID) |

## Running Tests

```powershell
$env:NOT_MY_KEY = "your_32_character_secret_key_here"
python -m pytest tests/ -v --cov=server --cov-report=term-missing
```

## Running the Gradebot

Start the gradebot with `NOT_MY_KEY` embedded in the run command so the server subprocess always has it:

```powershell
.\gradebot project-3 "--run=cmd /c set NOT_MY_KEY=your_32_character_secret_key_here&& python run.py"
```

## Security Notes

- Private keys are encrypted with AES-256-GCM before storage; a random 12-byte IV is prepended to each ciphertext
- Passwords are hashed with Argon2id via `argon2-cffi`
- The `NOT_MY_KEY` environment variable is never logged or committed
