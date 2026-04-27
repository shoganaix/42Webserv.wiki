## What exactly is *HTTP*?

HTTP (*HyperText Transfer Protocol*) is the communication protocol used between clients (browsers) and servers.

It follows a **request → response model**:

- Client sends a request (method, path, headers, body)
- Server processes it
- Server returns a structured response

### Structure

**Request:**
```http
GET /index.html HTTP/1.1
Host: example.com
```

**Response:**
```
HTTP/1.1 200 OK
Content-Type: text/html

<html>...</html>
```

### Key Concepts
- Stateless protocol (each request is independent)
- Text-based (easy to debug)
- Extensible via headers
- Works over TCP