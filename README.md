# Smart Campus REST API (JAX-RS)

## Overview

This project implements a RESTful API for managing rooms, sensors, and sensor readings in a Smart Campus environment using JAX-RS and an embedded Grizzly server.

---

## How to Run

1. Clone the repository
2. Open in VS Code
3. Run:
   mvn clean install
4. Run Main.java
5. Server starts at:
   http://localhost:8080/api/v1/

---

## Sample CURL Commands

### Get API Info

curl http://localhost:8080/api/v1/

### Create Room

curl -X POST http://localhost:8080/api/v1/rooms
-H "Content-Type: application/json"
-d '{"id":"LIB-301","name":"Library","capacity":50}'

### Create Sensor

curl -X POST http://localhost:8080/api/v1/sensors
-H "Content-Type: application/json"
-d '{"type":"CO2","status":"ACTIVE","roomId":"LIB-301"}'

### Get Sensors (Filter)

curl http://localhost:8080/api/v1/sensors?type=CO2

### Add Reading

curl -X POST http://localhost:8080/api/v1/sensors/{id}/readings
-H "Content-Type: application/json"
-d '{"value":22.5}'

---

## Coursework Report Answers

### Part 1

### Question 1

JAX-RS follows a per-request lifecycle, where a new instance of each resource class is created for every incoming HTTP request.
Hence in this Smart Campus API, classes such as RoomResource and SensorResource are not shared between requests. While this avoids issues with instance-level variables being shared, the application uses in-memory data structures such as the HashMaps in service classes to persist data across requests.
Because these data structures are shared, this design introduces potential race conditions when multiple requests modify the same collection simultaneously. For example, concurrent requests creating or deleting sensors could lead to inconsistent state if not managed carefully.
To mitigate this issue data is stored in centralized service classes (e.g., RoomService, SensorService) and access patterns are controlled logically (e.g., validation before modification).

### Question 2

Hypermedia (HATEOAS) refers to including links and navigational information within API responses, allowing clients to dynamically discover available actions.
In the Smart Campus API, the discovery endpoint (/api/v1) returns links to core resources such as /rooms and /sensors. This reduces the need for hardcoded client knowledg and better benefits client developers because clients do not need to rely on static documentation, APIs become self-descriptive and discoverable, and changes to endpoints can be communicated dynamically via responses.
Compared to static documentation, HATEOAS improves flexibility, maintainability, and decoupling between client and server.

---

### Part 2

### Question 1

Returning only the IDs when listing rooms reduces the network bandwidth usage, as the payload size is smaller. However, this requires clients to make additional requests to retrieve the full details.
In contrast to this, returning full room objects, as is implemented in the SmartCampus API, improves client usability, since all relevant data is immediately available in a single response.
In the Smart Campus API, returning full objects is appropriate because the dataset is small (in-memory), it simplifies client interaction and it avoids unnecessary round-trip requests.

### Question 2

The DELETE operation in this API is idempotent where when a client sends a DELETE request for a room, where if no sensors are linked, then the room is deleted. Subsequent identical requests → The room no longer exists, so the API returns a 404 Not Found. Despite the different response, the system state remains unchanged after the first deletion and therefore the operation satisfies idempotency because repeated requests do not produce additional side effects.

---

### Part 3

### Question 1

The @Consumes(MediaType.APPLICATION_JSON) annotation ensures that the API only accepts JSON-formatted request bodies.
If a client sends data in another format (e.g., text/plain or application/xml), JAX-RS will reject the request automatically and return an HTTP 415 Unsupported Media Type response.
This behavior ensures strict API contracts and prevents the server from attempting to process incompatible data formats.

### Question 2

Filtering sensors by type was implemented using "/api/v1/sensors?type=CO2".
Using @QueryParam is preferred for filtering because it allows optional and combinable parameters (e.g., type, status),it keeps the endpoint focused on a collection resource and it also supports flexible queries without changing the URL structure.
In contrast to this, a path-based design like "/api/v1/sensors/type/CO2" is less flexible and harder to extend for multiple filters. Therefore, query parameters provide a more scalable and RESTful approach for searching and filtering collections.

---

### Part 4

### Question 1

The Sub-Resource Locator pattern allows nested resources (e.g., sensor readings) to be handled by separate classes rather than a single large controller. In this API "/sensors/{id}/readings" is assigned to a dedicated resource class.This provides several architectural benefits, such as:
-Separation of concerns: Each resource handles its own logic
-Improved readability: Avoids overly complex resource classes
-Scalability: Easier to extend functionality (e.g., adding reading-specific operations)
-Maintainability: Changes to one resource do not impact others

Without this pattern, all nested routes would be handled in one class, leading to a monolithic structure which would be difficult to maintain.

---

### Part 5

### Question 1

HTTP 422 (Unprocessable Entity) is more semantically accurate when the request is structurally valid but contains invalid data, such as referencing a non-existent room when creating a sensor.
In this Smart Campus API the endpoint exists and the JSON is valid but the roomId does not correspond to an existing resource.
Using 404 would incorrectly suggest that the endpoint itself is missing. Therefore, 422 better represents a semantic validation failure within the request payload.

### Question 2

Exposing internal Java stack traces to API consumers is a significant security risk.
A stack trace can reveal internal class names, package structure, frameworks and libraries in use and file paths and line numbers.
An attacker could use this information to identify vulnerabilities in specific libraries, understand the system architecture and then craft targeted attacks.
In this API, a GlobalExceptionMapper is used to return a clean JSON response instead of exposing internal details and improving security.

### Question 3

Using JAX-RS filters for logging is advantageous because it provides a centralized mechanism for handling cross-cutting concerns. A LoggingFilter logs all incoming requests and outgoing responses.
The benefits of this compared to manual logging is where no code duplication can occur across resource methods, consistency is maintained in logging format, separation of concerns (business logic vs infrastructure concerns) and it is easier to maintain and update logging behavior.
This approach ensures that all API interactions are logged uniformly without cluttering individual resource methods.
