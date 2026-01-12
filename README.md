<img width="1440" height="900" alt="Screenshot 2026-01-07 at 3 52 07 PM" src="https://github.com/user-attachments/assets/33d1b1ff-7635-414f-987c-a711c3fae418" />

🚦 Distributed Rate Limiting in Spring Boot using Bucket4j & Redis (Java 17)

This project demonstrates a production-ready distributed rate limiting implementation in Spring Boot using Bucket4j and Redis.

It uses the Token Bucket algorithm and stores bucket state in Redis so that rate limiting works correctly across multiple application instances.

📌 What This Project Does

Limits API requests per client

Allows 2 requests per minute per client

Rejects further requests with HTTP 429 (Too Many Requests)

Uses Redis to store bucket state

Works correctly in distributed environments

🧠 High-Level Concept

Each client is assigned a bucket

Each bucket contains tokens

Each request consumes one token

Tokens are refilled after a fixed time

If no tokens are available, the request is rejected

Redis is used as a shared store so that all application instances see the same bucket state.

🧱 Architecture Overview
Client
  ↓
Spring Interceptor
  ↓
Bucket4j
  ↓
Redis


The interceptor checks the rate limit before the request reaches the controller

Bucket4j manages token logic

Redis stores bucket state centrally

🛠 Tech Stack

Java 17

Spring Boot 3

Bucket4j (JDK 17 modules)

Redis

Lettuce Redis Client

Docker (for Redis)

📂 Project Structure
src/main/java/com/example/demo

├── RateLimitConfig.java        # Redis & ProxyManager configuration

├── RateLimitService.java       # Bucket configuration (capacity & refill)

├── RateLimitInterceptor.java  # Request interception & enforcement

├── WebConfig.java              # Interceptor registration

├── TestController.java         # Sample API endpoint

⚙️ Rate Limit Configuration

Capacity: 2 tokens

Refill: 2 tokens every 1 minute

Key: Client IP address (X-Forwarded-For header or remote IP)

This means:

First 2 requests → ✅ Allowed

3rd request → ❌ Rejected (HTTP 429)

🚀 Prerequisites

Before running the application, make sure you have:

Java 17

Docker

Maven

Postman (or any API client)

🐳 Running Redis using Docker (Required)

Redis must be running before starting the Spring Boot application.

Run the following command:

docker run -d --name redis -p 6379:6379 redis


Verify Redis is running:

docker ps

▶️ Running the Spring Boot Application

Clone the repository:

git clone <repository-url>
cd ratelimit-demo


Run the application:

mvn spring-boot:run


⚠️ Important:
Make sure you are using Java 17.
Bucket4j uses Java-version-specific modules.

🧪 Testing the Rate Limit (Postman)
Endpoint
GET http://localhost:8080/api/test/limited

Test Flow

Send the request → ✅ Success

Send again → ✅ Success

Send again → ❌ HTTP 429 (Too Many Requests)

Optional:

Wait 1 minute

Try again → ✅ Success (tokens refilled)

📤 Response Headers

The response includes:

X-Rate-Limit-Remaining


This shows how many requests are still allowed.

🔐 Why Redis is Used

Ensures rate limiting works across multiple instances

Prevents inconsistencies caused by in-memory buckets

Provides atomic updates using CAS operations

Automatically cleans unused buckets using key expiration

✅ Why This Is Production-Ready

Distributed rate limiting

Redis-backed bucket storage

Atomic token updates

Clean separation of concerns

Interceptor-based enforcement

No coupling with business logic

🔮 Possible Extensions

User-based rate limiting

API-key-based limits

Different limits per endpoint

Spring Security integration

Metrics with Prometheus

Redis Cluster support

📎 Notes

Redis must be running before starting the application

Java 17 is mandatory

Port 6379 must match Redis configuration

📜 License

This project is for learning and demonstration purposes.
You are free to use and extend it.