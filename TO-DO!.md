## Configuration & CGI Engineer [MARIA + MAYRA]
- [X] Parses NGINX-like configuration files

- [X] Supports server blocks, location blocks, methods, roots, indexes, uploads, autoindex, redirections, and error pages

- [X] Validates configuration and exposes it to other subsystems

- [X] Implements CGI execution using fork(), execve(), and pipes
     * *pathResolver.(hpp/cpp)*
     * From **[Config, Location, uriPath]** ⮕ construct **resolvedPath** in FILE SYSTEM
     * *cgi_detector.(hpp/cpp)*
     * To decide whether a request should be done using CGI and, if so, which interpreter

- [X] Builds CGI environment variables and working directory context
     *  *cgi_executor.(hpp/cpp)* + parsing output

     **Steps:**

      1. Build environment variables (REQUEST_METHOD, QUERY_STRING, CONTENT_LENGTH, CONTENT_TYPE, SCRIPT_FILENAME, PATH_INFO, SERVER_NAME...)

      2. pipe() for stdin (parent → child) and stdout (child → parent)

      3. fork()

         Child: chdir() to working directory, dup2() pipes to STDIN/STDOUT, execve(interpreter, argv, envp)
         Parent: write req.body to stdin pipe and close(EOF), read stdout until EOF

      4. Parses CGI output
- [X] Integrate with poll loop: CGI SESSION
     * *cgi_session.(hpp/cpp)* (integrable with poll / non blocking)
     * Can't wait for the CGI to block with `read()`, MUST treat  CGI pipes as additional function blocks within the same event loop

## Networking & Event Loop Engineer [ANGELA + MAYRA]

 - [X] TCP socket creation (socket, bind, listen)

 - [X] Accept multiple client connections

 - [X] Non-blocking sockets (fcntl)

 - [X] epoll-based event loop

 - [X] Incoming connections

 - [X] Read events (requests)

 - [X] Write events (responses)

 - [X] CGI pipes integration

 - [X] Single-threaded, event-driven architecture

## HTTP & Response Handling Engineer [LORE + MAYRA]

 - [X] HTTP request parsing (method, path, headers, body)

 - [X] HTTP response building (status line, headers, body)

 - [X] GET method (file serving + autoindex)

 - [X] POST method (file uploads + multipart parsing)

 - [X] DELETE method (file removal)

 - [X] MIME type detection

 - [X] Custom error pages + fallback

 - [X] Redirections (301/302)

## General [ALL]

- [X] Custom error pages if specified, else default ones

- [X] Clean shutdown with signals

- [X] No memory leaks

- [X] File upload support (HTML + backend)
