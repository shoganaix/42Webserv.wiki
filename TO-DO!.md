## Configuration & CGI Engineer [MARIA]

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

## General [ALL]

- [X] Custom error pages if specified, else default ones

- [X] Closing cleanly main loop using signals 

- [X] No leaks

- [X] File Upload: button on index.html + folder creation
