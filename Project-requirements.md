# SUBJECT REQUIREMENTS
For further information, review the [Subject.pdf](https://github.com/user-attachments/files/25547543/Subject.pdf)

## Config file (NGINX-like) Requirements

**MUST** be able to **define**:

* Multiple host:port (multiple server blocks)
* error_page
* client_max_body_size

*Allowed* **methods** by **location**:

* redirection
* root
* autoindex on/off
* index
* uploads (allowed + saved)
* CGI by extension (.php, .py...)

## CGI

Implementation with **fork() + execve() + pipes**:

- The CGI **MUST** receive the complete request and arguments. 
- If the request is chunked, the server **MUST** dechunk it before passing it to the CGI 
(the CGI expects EOF as the end of the body)

In the **CGI output**:

- If there is no Content-Length, the end is marked as **EOF**

- It **MUST** be executed in the correct directory for relative access

- It **MUST** support **at least one CGI** (php-cgi or python, ...)