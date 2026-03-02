## What exactly is *CGI*?

CGI stands for *Common Gateway Interface*. It's a standard protocol that allows a server to **run an external program and use its output as an HTTP response**

- *Without CGI*, server can only read files, send them to the client [STATIC]

- *With CGI*, it can **run scripts**, **process forms** and / or **generate dynamic content** [DYNAMIC]

### Steps

1. 🔹 Create a child process (fork)

2. 🔹 In the child process → execve()

3. 🔹 Redirect stdout to a pipe

4. 🔹 The parent process reads the pipe

5. 🔹 This becomes the HTTP body

### Example

Request → **GET /cgi-bin/time.py**

Server internally executes → **/usr/bin/python3 ./time.py**

Asumming *time.py* contains:

```python
   print("Content-Type: text/html\n")
   print("<html><body>")
   print("Current time is:", __import__("time").ctime())
   print("</body></html>")
```
Server returns: (**GET /cgi-bin/time.py**)

```html
   HTTP/1.1 200 OK
   Content-Type: text/html

   <html>
   <body>
   Current time is: Mon Mar 2 12:45:01 2026
   </body>
   </html>
```
## HTTP Methods [SUMMARY]

This is a summary that explains how the HTTP methods **GET**, **POST**, and **DELETE** work in Webserv **with CGI**, what they do and what they return to the client

### GET
- Requests a resource from the server
- Does NOT modify server data
- Used to retrieve files or execute CGI scripts
- Parameters are sent in the URL

**Example:**
```html
   HTTP/1.1 200 OK
   Content-Type: text/html

   <html>
   <body>
   Current time is: Mon Mar 2 12:45:01 2026
   </body>
   </html>
```

### POST
- Sends data to the server
- Used for forms, uploads, API calls
- Data is sent in the request body
- Can modify server state

**Example:**
```html
HTTP/1.1 200 OK
Content-Type: text/plain

Received: name=maria
``` 

### DELETE
- Requests deletion of a resource
- Can delete a file or trigger deletion logic in CGI
- Modifies server state

**Example:**
```html
HTTP/1.1 200 OK
Content-Type: text/plain

File deleted successfully
``` 