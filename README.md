# TruvaLens · ASP.NET Core Analysis API

[![API build](https://github.com/alikorogluts/truvalens-api/actions/workflows/ci.yml/badge.svg)](https://github.com/alikorogluts/truvalens-api/actions/workflows/ci.yml)

[![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)](#)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Event_Driven-FF6600?logo=rabbitmq&logoColor=white)](#)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Storage-3ECF8E?logo=supabase&logoColor=white)](#)
[![Security](https://img.shields.io/badge/Security-Zero_Trust-DC143C?logo=shield&logoColor=white)](#)
[![Architecture](https://img.shields.io/badge/Architecture-Clean-22C55E?logo=blueprint&logoColor=white)](#)
[![API Version](https://img.shields.io/badge/API-v1-0EA5E9)](#)

TruvaLens decouples image analysis from the HTTP request lifecycle. The API accepts image uploads and returns an analysis identifier. The [Python worker](https://github.com/alikorogluts/truvalens-worker) receives the task through RabbitMQ. The [result listener](Deepfake.API/Workers/RabbitMqResultListener.cs) processes the outcome, while the [web client](https://github.com/alikorogluts/truvalens-web) queries the analysis status using the same identifier. This asynchronous design allows the API to remain responsive while machine-learning and forensic analysis execute in a separate service.

## Interpreting the response

This graduation project studies AI-generated image detection. The API transports the worker's outputs; it does not verify that an image is authentic. The class order of the deployed checkpoint has not yet been confirmed against its training export. Treat historical scores and payload examples as diagnostic data, not production accuracy.

## Getting started

Install the .NET 9 SDK and build from the repository root:

```sh
dotnet build Deepfake.API/Deepfake.API.csproj -c Release
```

[Program.cs](Deepfake.API/Program.cs) reads environment variables. Use separate infrastructure resources for development and keep sensitive configuration outside Git.

| Settings | Purpose |
| --- | --- |
| `DB_CONNECTION` | PostgreSQL connection string. Review the [schema migrations](Deepfake.Infrastructure/Migrations). |
| `SUPABASE_URL`, `SUPABASE_KEY` | Server-side access to image storage |
| `JWT_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE`, `JWT_EXPIRATION_MINUTES` | Server-side token generation and validation |
| `JWT_CLIENT_TOKEN` | Identifier sent by the client; it can be visible in a browser and should not be treated as a server-side secret. |
| `RABBITMQ_URL` | RabbitMQ connection shared with the Python worker |
| `ALLOWED_ORIGINS`, `PORT` | Allowed web origins and API listening port |

```sh
dotnet run --project Deepfake.API/Deepfake.API.csproj
```

First, verify that the API responds to `GET /health`. For an end-to-end test, start the worker, upload a sample image, and query the returned identifier through `GET /api/v1/analyses/{id}`. A successful health response alone does not establish that the model or the asynchronous processing pipeline is operational.

> **Model output:** The worker uses SwinV2 Tiny and supplies a simple visualization overlay in `gradcamImagePath`. The legacy field name is retained for client compatibility; the color is uniform across the image and provides no pixel-level explanation.

## Table of contents

- [Technology stack](#technology-stack)
- [System architecture](#system-architecture)
- [Asynchronous workflow](#asynchronous-workflow-polling-architecture)
- [API documentation](#api-documentation)
    - [1. Authentication](#1-authentication-auth)
    - [2. Image upload](#2-image-upload-and-analysis)
    - [3. Query analysis results](#3-query-analysis-results-polling)
    - [4. Analysis history](#4-list-analysis-history)
- [Architecture improvements — Phase 2](#architecture-improvements-phase-2-refactor)
- [Security and production refactor — Phase 3](#security-and-production-refactor-phase-3)
- [Completed features](#completed-features)
- [Roadmap](#roadmap-upcoming-tasks)
- [Live test results](#live-test-results-and-verification-report)

---

## Technology stack

| Layer | Technology | Description |
|---|---|---|
| **Core** | .NET 9 / ASP.NET Core | Web API foundation |
| **Database** | PostgreSQL (Supabase) | EF Core 9 reads optimized with `AsNoTracking` |
| **Storage** | Supabase Storage | Original image · Thumbnail · Visualization overlay · ELA · FFT |
| **Message queue** | RabbitMQ | Asynchronous distribution of AI analysis tasks |
| **Security** | JWT (Issuer/Audience) + Magic Numbers | Zero-trust approach to byte-level file validation |
| **Rate limiting** | Three chained .NET limiters | Separate authentication and upload quotas; mitigates abusive request traffic |
| **Image processing** | SixLabors.ImageSharp | 150×150 thumbnail generation |
| **Proxy support** | ASP.NET ForwardedHeaders | Client IP detection behind Railway/Docker proxies |

---

## System architecture

Clients initiate analysis through a single API. The API stores images in Supabase Storage, forwards tasks to the Python worker through RabbitMQ, and maintains analysis state in PostgreSQL.

```mermaid
flowchart TD
    C[Next.js and Flutter] -->|HTTPS| A[ASP.NET Core API]
    A -->|Image| S[Supabase Storage]
    A <-->|Analysis record| DB[(PostgreSQL)]
    A -->|Task| Q[analysis_queue]
    Q --> W[Python analysis worker]
    W --> R[result_queue]
    R --> L[.NET result listener]
    L --> S
    L --> DB
```

## Asynchronous workflow (Polling architecture)

The identifier returned by the upload response is used to query the same analysis record until processing is complete.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as .NET API
    participant W as Python worker
    C->>A: POST /api/v1/analyses
    A-->>W: Analysis task via RabbitMQ
    A-->>C: 200 and analysis identifier
    loop While processing
        C->>A: GET /api/v1/analyses/{id}
        A-->>C: 202 Processing
    end
    W-->>A: Result via RabbitMQ
    C->>A: GET /api/v1/analyses/{id}
    alt Successful
        A-->>C: 200 and analysis report
    else Analysis failed
        A-->>C: 500 Failed
    end
```

| Step | Description | UI behavior |
|---|---|---|
| **1. Auth** | Retrieve a token with `POST /api/v1/auth` | Runs silently in the background |
| **2. Upload** | Validate the image and dispatch the task to RabbitMQ | Store `analysisId` |
| **3. Polling** | Call `GET /api/v1/analyses/{id}` every 3 seconds | Show a loading animation |
| **4. Completion** | Receive `200 OK` when the worker provides the result | Stop the animation and render the result |

---

## API documentation

The following examples retain the original response property names, sample identifiers, and localized response messages. This keeps the examples representative of the existing API contract rather than changing application behavior during documentation translation.

> **Base URL:** `https://your-api-domain.com`
> **API Version:** `v1`
> **Content-Type:** `application/json`

---

### 1. Authentication (Auth)

The authentication endpoint combines two operations at a single address: use `POST` to obtain a token and `GET` to check its authentication status.

#### Check token status

```http
GET /api/v1/auth
Authorization: Bearer <JWT_TOKEN>
```

**Valid token — `200 OK`**

```json
{ "isAuthenticated": true }
```

> 💡 This endpoint is **not subject to the application rate limits described below.** Single-page applications can call it during initialization.

---

#### Generate a token

```http
POST /api/v1/auth
X-Client-Token: <APPLICATION_CLIENT_TOKEN>
X-Client-Platform: web | mobile
```

**Successful response (Web) — `200 OK`**

For the web platform, the token is **not returned in JSON.** Instead, the server writes it to an HttpOnly secure browser cookie:

```
set-cookie: jwt_token=eyJ...; HttpOnly; Secure; SameSite=None
```

```json
{
  "success": true,
  "expiresAt": "2026-03-08T22:06:10Z"
}
```

**Successful response (Mobile) — `200 OK`**

```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5c...",
  "expiresAt": "2026-03-08T22:06:10Z"
}
```

> 🚦 **Rate Limit:** `POST /api/v1/auth` — Limited to **3 requests per 5 minutes** from the same IP address.

---

### 2. Image upload and analysis

```http
POST /api/v1/analyses
Authorization: Bearer <JWT_TOKEN>   ← For mobile. Web clients automatically send the cookie.
Content-Type: multipart/form-data

Body (form-data):
  image: <file — Max 10MB, JPG or PNG>
```

> 🚦 **Rate Limit:** A maximum of **5 requests per minute** and **20 requests per hour** from the same IP address.

**Successful response — `200 OK`**

```json
{
  "success": true,
  "message": "Görsel başarıyla yüklendi ve analiz sıraya alındı",
  "analysisId": "87f5035c-8355-40db-b52d-d8002103eefc",
  "timestamp": "2026-02-21T22:06:10Z"
}
```

> 💡 **Always retain the `analysisId` value.** It is required for polling and accessing analysis history.

**Possible errors**

| Code | Reason | UI action |
|---|---|---|
| `400 Bad Request` | Invalid file signature or maximum size exceeded | Display an error message |
| `429 Too Many Requests` | Rate limit exceeded (minute or hour) | Display a meaningful message with the remaining waiting time |

---

### 3. Query analysis results (Polling)

```http
GET /api/v1/analyses/{analysisId:guid}
Authorization: Bearer <JWT_TOKEN>
```

**Processing — `202 Accepted`** *(Display a loading animation in the UI)*

```json
{
  "success": true,
  "status": "Processing",
  "message": "Analiz işlemi devam etmektedir"
}
```

**Completed — `200 OK`** *(Stop the animation and render the result)*

```json
{
  "success": true,
  "analysisId": "87f5035c-8355-40db-b52d-d8002103eefc",
  "status": "Completed",
  "result": {
    "isDeepfake": true,
    "cnnConfidence": 0.9452,
    "elaScore": 0.78,
    "fftAnomalyScore": 0.82,
    "exifAnalysis": {
      "hasMetadata": true,
      "cameraInfo": "Apple iPhone 13",
      "suspiciousIndicators": [
        "Software signature mismatch",
        "Missing GPS data"
      ]
    },
    "originalImagePath": "https://[supabase-url]/originals/87f5...jpg",
    "gradcamImagePath":  "https://[supabase-url]/gradcam/87f5...gradcam.jpg",
    "elaImagePath":      "https://[supabase-url]/ela/87f5...ela.jpg",
    "fftImagePath":      "https://[supabase-url]/fft/87f5...fft.jpg",
    "processingTimeSeconds": 2.34,
    "createdAt": "2026-02-21T22:06:10Z"
  }
}
```

**Possible errors**

| Code | Reason |
|---|---|
| `404 Not Found` | Invalid `analysisId` |
| `500 Internal Server Error` | `status: "Failed"` — AI worker error or timeout |

---

### 4. List analysis history

This endpoint is **not subject to the application upload rate limits.**

```http
GET /api/v1/analyses?page=1&pageSize=10
Authorization: Bearer <JWT_TOKEN>
```

**Successful response — `200 OK`**

```json
{
  "success": true,
  "totalCount": 45,
  "page": 1,
  "pageSize": 10,
  "data": [
    {
      "analysisId": "87f5035c-8355-40db-b52d-d8002103eefc",
      "isDeepfake": true,
      "cnnConfidence": 0.9452,
      "thumbnailPath": "https://[supabase-url]/thumbnails/87f5...jpg",
      "createdAt": "2026-02-21T22:06:10Z"
    }
  ]
}
```

> 💡 `thumbnailPath` — An optimized 150×150 pixel image. Use this instead of the full-sized original image.

**Pagination:**

```
?page=1&pageSize=10  →  First 10 records
?page=2&pageSize=10  →  Next 10 records
```

---

## Architecture improvements (Phase 2 refactor)

In the second phase, configuration responsibilities were moved out of an overloaded `Program.cs` into dedicated extensions, adopting the **Extension Pattern** to improve readability, separation of responsibilities, and maintenance.

### File structure

```
Deepfake.API/
├── Controllers/
│   ├── AuthController.cs          ← GET /api/v1/auth + POST /api/v1/auth
│   └── AnalysesController.cs      ← RESTful /api/v1/analyses
├── Extensions/
│   ├── RateLimiterExtensions.cs   ← Three chained rate limiters moved here
│   └── JwtExtensions.cs           ← JWT configuration moved here
├── Middlewares/
│   └── IpValidationMiddleware.cs  ← X-Forwarded-For support added
└── Program.cs                     ← Concise application composition root
```

---

### `Program.cs` — Final structure

```csharp
using Deepfake.API.Extensions;
using Microsoft.AspNetCore.HttpOverrides;

// ForwardedHeaders — configure first for Railway/Docker proxy support
builder.Services.Configure<ForwardedHeadersOptions>(options => {
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    options.KnownNetworks.Clear();
    options.KnownProxies.Clear();
});

// Register services cleanly through extensions
var jwtSecret = Environment.GetEnvironmentVariable("JWT_SECRET") ?? throw new Exception("JWT_SECRET missing");
builder.Services.AddCustomJwtAuth(jwtSecret);
builder.Services.AddCustomRateLimiter();
builder.Services.AddHealthChecks();

// ...

// Middleware order is critical!
app.UseForwardedHeaders();   // 1. Resolve the client IP
app.UseCors("AllowAll");     // 2. CORS
app.UseRateLimiter();        // 3. Rate limiting before authentication
app.UseAuthentication();     // 4. Authenticate the caller
app.UseAuthorization();      // 5. Authorize the request
app.UseMiddleware<IpValidationMiddleware>(); // 6. Verify token-IP consistency

app.MapControllers();
app.MapHealthChecks("/health");

var port = Environment.GetEnvironmentVariable("PORT") ?? "80";
app.Run($"http://0.0.0.0:{port}");
```

---

### Route migration table

| Previous route | Current route | Method | Description |
|---|---|---|---|
| `/api/Token` | `/api/v1/auth` | `POST` | Generate a token |
| — | `/api/v1/auth` | `GET` | Check token status |
| `/api/Analysis/upload` | `/api/v1/analyses` | `POST` | Start analysis |
| `/api/Analysis/result/{id}` | `/api/v1/analyses/{id:guid}` | `GET` | Query results |
| `/api/Analysis/history` | `/api/v1/analyses` | `GET` | List history |

---

## Security and production refactor (Phase 3)

### 1. Enhanced JWT validation (`JwtExtensions.cs`)

JWT validation was strengthened. In addition to signature validation, tokens are validated against their intended issuer and audience.

```csharp
options.TokenValidationParameters = new TokenValidationParameters {
    ValidateIssuer   = true,        // Issuer validation enabled
    ValidateAudience = true,        // Audience validation enabled
    ValidateLifetime = true,
    ValidateIssuerSigningKey = true,
    ValidIssuer    = issuer,
    ValidAudience  = audience,
    IssuerSigningKey = new SymmetricSecurityKey(...),
    ClockSkew = TimeSpan.FromSeconds(30)  // Reduced from 5 minutes to 30 seconds
};
```

| Parameter | Previous value | Current value | Effect |
|---|---|---|---|
| `ValidateIssuer` | `false` | `true` | Rejects tokens with an unexpected issuer |
| `ValidateAudience` | `false` | `true` | Rejects tokens intended for a different audience |
| `ClockSkew` |  `5 minutes` |  `30 seconds` | Expired tokens are rejected much closer to their expiration time |

---

### 2. Three chained rate limiters (`RateLimiterExtensions.cs`)

Instead of applying the same rule to every endpoint, a layered rate-limiting configuration assigns different quotas to different resource types.

```
┌─────────────────────────────────────────────────────────────┐
│                   RATE LIMITER CHAIN                        │
├──────────────────┬──────────────────┬───────────────────────┤
│  CHAIN 1         │  CHAIN 2         │  CHAIN 3              │
│  Auth guard      │  Upload/minute   │  Upload/hour          │
├──────────────────┼──────────────────┼───────────────────────┤
│ GET /auth → ∞   │ POST /analyses   │ POST /analyses        │
│ POST /auth →    │ Per IP           │ Per IP                │
│ 3 req / 5 min   │ 5 req / 1 min   │ 20 req / 1 hour       │
└──────────────────┴──────────────────┴───────────────────────┘
```

**Actionable error messages:** When a request is rejected, the `RetryAfter` duration identifies the exceeded quota and tells the user when to retry. The original localized response messages are shown below:

```json
// When the per-minute quota is exceeded:
{ "message": "Dakikalık yükleme sınırınızı (5 resim) aştınız. Lütfen 45 saniye sonra tekrar deneyin." }

// When the per-hour quota is exceeded:
{ "message": "Saatlik yükleme sınırınızı (20 resim) aştınız. Lütfen 38 dakika sonra tekrar deneyin." }
```

---

### 3. Proxy-aware IP detection (`IpValidationMiddleware.cs`)

In environments such as Railway or Docker behind a reverse proxy, `context.Connection.RemoteIpAddress` can represent the proxy rather than the originating client. With `UseForwardedHeaders` integrated, the middleware resolves the forwarded client address from `X-Forwarded-For`.

```
Previous behavior: All requests → Railway Proxy IP (10.x.x.x)
Current behavior:  All requests → Client IP (85.x.x.x)
```

Without this change behind Railway:
- The rate limiter sees all users as the same IP address, causing them to share one quota.
- IP validation can reject requests repeatedly, resulting in a `403 Forbidden` loop.

In production, forwarded headers must only be accepted from a trusted proxy or isolated forwarding infrastructure. The historical illustrative configuration above clears the known proxy/network lists; review the deployment's trust boundary before exposing the service directly.

---

### 4. `AuthController.cs` — One address, two operations

The original `TokenController` was replaced by `AuthController` with a resource-oriented REST API design.

```
GET  /api/v1/auth  →  [Authorize] — Is the token valid? { isAuthenticated: true }
POST /api/v1/auth  →  [Anonymous] — Generate token (web: cookie, mobile: JSON)
```

---

## Completed features

- [x] **N-Tier Clean Architecture** — Layered architecture with DTOs and the Repository Pattern
- [x] **Event-driven AI integration** — Asynchronous communication with the Python AI worker through RabbitMQ
- [x] **Three chained rate limiters** — Separate authentication/upload rules with actionable error messages
- [x] **Magic number file validation** — Byte-level input signature validation
- [x] **Paginated History & Nested JSON** — Optimized pagination and structured EXIF data
- [x] **Extension Pattern Refactor** — Simplified `Program.cs` as the composition root
- [x] **RESTful v1 route standardization** — `/api/v1/resource` format with standard HTTP methods
- [x] **Enhanced JWT (Issuer + Audience + ClockSkew)** — Enforces issuer and audience validation
- [x] **Railway-compatible ForwardedHeaders** — Client IP resolution behind a reverse proxy
- [x] **AuthController (GET + POST)** — Token status and generation at one RESTful address
- [x] **Automatic database migration** — Automatically updates the database schema when the application starts

---

## Roadmap (Upcoming tasks)

- Add an integration test that exercises the message queue, storage, and result listener together.
- Define retention periods for old analysis files and validate the deletion process in a dry-run mode first.
- Align the visualization field names with the actual model output while preserving compatibility for existing clients.

## Live test results and verification report

The following results are the original recorded verification report, not a new deployment test performed as part of this documentation update.

---

### 1. Token generation and platform separation

- **Web mode** → The `POST /api/v1/auth` request created an `HttpOnly; Secure; SameSite=None` cookie. The token was not exposed to JavaScript. ✅
- **Mobile mode** → The same endpoint returned the token in JSON format. ✅
- **Status check** → `GET /api/v1/auth` returned `isAuthenticated: true` with a valid token. ✅

---

### 2. Magic number validation

A fake JPEG named `sahte.jpg`, containing executable data, was submitted to the system:

| Metric | Result |
|---|---|
| Detection time | **24ms** |
| HTTP response | `400 Bad Request` |
| Validation method | Byte-level Magic Numbers |

The API did not trust the file extension; it inspected the byte signature and rejected the invalid test upload in **24 milliseconds**. This test demonstrates file signature validation, not a full malware scan. ✅

---

### 3. Layered rate limiting

| Scenario | Expected | Result |
|---|---|---|
| 6th upload request (within 1 minute) | `429` + minute-quota message | ✅ |
| 21st upload request (within 1 hour) | `429` + hour-quota message | ✅ |
| 4th authentication request (within 5 minutes) | `429` | ✅ |
| `GET /api/v1/auth` (unlimited by this limiter) | `200 OK` each time | ✅ |

---

### 4. History unaffected by upload rate limits

After exhausting the upload quota, the test sent a `GET /api/v1/analyses?page=1` request:

```
HTTP 200 OK ✅
```

A user who could not upload another image was still able to view their analysis history successfully. ✅

---

### Backend completion summary

| Component | Status |
|---|---|
| Database connection (PostgreSQL) | ✅ Completed |
| JWT — Issuer + Audience + ClockSkew | ✅ Completed |
| Magic number file validation | ✅ Completed |
| Three chained rate limiters | ✅ Completed |
| RabbitMQ message queue | ✅ Completed |
| Asynchronous polling architecture | ✅ Completed |
| Extension Pattern Refactor | ✅ Completed |
| RESTful v1 route standardization | ✅ Completed |
| AuthController (GET + POST) | ✅ Completed |
| ForwardedHeaders (Railway Proxy) | ✅ Completed |
| IP Validation Middleware | ✅ Completed |
| Automatic database migration | ✅ Completed |

**The documented .NET backend gateway phases were completed. The next development stage at the time was the Python AI worker, now maintained in the [companion repository](https://github.com/alikorogluts/truvalens-worker).**

---

## Developer notes

- The documented authenticated API endpoints require `Authorization: Bearer <token>` or an `HttpOnly Cookie`, except for token generation at `POST /api/v1/auth`. The health endpoint is separate.
- Uploads must use `multipart/form-data`.
- The recommended polling interval is **3 seconds**; more aggressive polling may be affected by rate limiting.
- `thumbnailPath` — Use the optimized 150×150 px image in the history view rather than the original.
- The documented API routes are versioned under `/api/v1/...`; the former `/api/Analysis/...` or `/api/Token` routes are no longer valid.
- For Railway deployments, ensure that the `PORT`, `JWT_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE`, and `JWT_CLIENT_TOKEN` environment variables are defined.

---
