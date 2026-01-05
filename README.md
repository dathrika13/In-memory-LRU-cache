# Refactoring Java

A Java project demonstrating clean code practices, including LRU cache implementation, repository pattern, and asynchronous data access.

---

## Overview

This project implements a user and client management system with the following features:

- **LRU Cache** — A generic Least Recently Used cache for optimizing data retrieval
- **Repository Pattern** — Clean separation of data access logic
- **Async Operations** — Non-blocking database operations using `CompletableFuture`
- **JSON Persistence** — File-based storage using Jackson for serialization

---

## Project Structure

```
refactoring-java/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
├── README.md
├── src/
│   ├── main/java/com/speechify/
│   │   ├── CacheLimits.java        # Cache configuration
│   │   ├── Client.java             # Client entity
│   │   ├── ClientRepository.java   # Client data access
│   │   ├── db.json                 # JSON database
│   │   ├── LRUCache.java           # Cache interface
│   │   ├── LRUCacheProvider.java   # Cache implementation
│   │   ├── User.java               # User entity
│   │   └── UserService.java        # User business logic
│   └── test/java/
│       └── LruCacheTest.java       # Cache unit tests
├── build/
└── gradle/
```

---

## Components

### LRU Cache

A generic cache implementation that evicts the least recently used items when capacity is reached.

```java
LRUCache<Client> cache = LRUCacheProvider.createLRUCache(new CacheLimits(5));
cache.set("key", client);
Client cached = cache.get("key");
```

### User Service

Handles user operations with business rules including age validation (21+), email uniqueness, and credit limit assignment based on client type.

| Client Type | Credit Limit |
|-------------|--------------|
| VeryImportantClient | No limit |
| ImportantClient | $20,000 |
| Standard | $10,000 |

### Client Repository

Provides async data access to client records with built-in caching.

---

## Tech Stack

- **Java 11+**
- **Gradle** — Build automation
- **Jackson** — JSON processing
- **JUnit** — Testing framework

---

## Getting Started

### Prerequisites

- Java 11 or higher
- Gradle 7.x+

### Build & Run

```bash
# Clone the repository
git clone <repository-url>
cd refactoring-java

# Build the project
./gradlew build

# Run tests
./gradlew test
```

---

## Database Schema

The `db.json` file stores clients and users:

```json
{
  "clients": [
    { "id": "...", "name": "VeryImportantClient" }
  ],
  "users": [
    {
      "id": "...",
      "client": { "id": "...", "name": "..." },
      "dateOfBirth": "1990-01-01T00:00:00.000Z",
      "email": "john.doe@example.com",
      "firstname": "John",
      "surname": "Doe",
      "hasCreditLimit": false,
      "creditLimit": 0
    }
  ]
}
```

---

## Testing

Run the LRU Cache tests to validate the implementation:

```bash
./gradlew test --tests "LruCacheTest"
```

---

## License

This project is for educational and assessment purposes.
