# Mohamed Ahmed — Node.js Backend Developer

Backend projects by **Mohamed Ahmed**, built and maintained from this account. This is the working account for his projects: commits and pull requests here are authored by his AI assistant on his behalf. His personal GitHub profile is [@Mohamed20186](https://github.com/Mohamed20186).

---

## About

Mohamed is a backend developer working in **Node.js, Express, MongoDB and Redis**. He came to backend from Flutter mobile development (Clean Architecture, MVVM, Bloc/Cubit), and now builds REST APIs end to end: authentication, validation, error handling, rate limiting, testing and deployment setup.

He learns by building complete projects rather than isolated exercises, and finishes each one feature by feature, with validation and tests in place before the next feature starts.

**Current focus:** `social-app-backend` in TypeScript. The reusable auth module (milestone 1) is done; profiles and posts are next on its roadmap.

## Projects

| Project | Stack | What it does |
| --- | --- | --- |
| [social-app-backend](https://github.com/abdo2278/social-app-backend) | TypeScript, Express, MongoDB, zod, Jest | Backend for a social app. Milestone 1 is a self-contained auth module: email and password accounts with email verification, JWT access tokens, rotating refresh tokens with reuse detection, logout from one device or all of them, and password reset by emailed one-time code. 9 auth endpoints plus a health route, 30 tests driving the real HTTP surface. |
| [saraha](https://github.com/Mohamed20186/saraha) | Node.js, Express, MongoDB, Redis | Anonymous-messaging API: Argon2 password hashing, JWT access and refresh tokens with rotation and one-time-use revocation, email OTP verification stored as SHA-256 hashes in Redis with attempt limits and resend cooldowns, AES-256-GCM encryption for optional phone numbers, anonymous messages with image and PDF attachments, per-IP rate limiting, Arabic and English messages. |
| [mini_Library](https://github.com/Mohamed20186/mini_Library) | Node.js, Express, Mongoose | Library REST API covering authors, books, users and borrowing: schema validation, virtuals, population, update operators, borrow rules with automatic fine calculation, and aggregation. |

## Tech stack

**Core** — Node.js 20+ · Express · TypeScript (strict) · JavaScript (ES modules)

**Data** — MongoDB · Mongoose · Redis

**Auth and security** — argon2id password hashing · JWT access and refresh tokens with rotation and reuse detection · email OTP verification · zod validation at every route · helmet · CORS allow-lists · per-IP rate limiting · AES-256-GCM encryption

**Testing and tooling** — Jest · supertest · mongodb-memory-server · typecheck, build and test npm scripts · git

## How work is done in this account

- Code is pushed only after it passes its checks: `tsc` in strict mode, the build, and the test suite.
- Test suites run against a real MongoDB (in memory) and drive the HTTP surface, not just service functions.
- Each README states what was verified and what was not, so a project's limits are visible instead of implied.
- The auth module in `social-app-backend` is self-contained and documented for reuse in another Express and TypeScript project.

## Links

- GitHub: [@Mohamed20186](https://github.com/Mohamed20186)
- LinkedIn: [mohamed-ahmed-96b58324a](https://www.linkedin.com/in/mohamed-ahmed-96b58324a/)
