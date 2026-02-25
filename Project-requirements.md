## Subject Requirements

<img width="566" height="783" alt="image" src="https://github.com/user-attachments/assets/9ad33639-764c-4fc5-861b-3c1c7096d8d5" />
<img width="560" height="230" alt="image" src="https://github.com/user-attachments/assets/c9bcd95e-41be-4ebd-8743-34b9a29989ba" />

For further information, PLEASE review the **[Subject.pdf](https://github.com/user-attachments/files/25547543/Subject.pdf)**

## Configuration file Requirements

<img width="542" height="496" alt="image" src="https://github.com/user-attachments/assets/00178226-bba4-4e87-9e6f-acd5448ef42e" />
<img width="545" height="465" alt="image" src="https://github.com/user-attachments/assets/d5d6e1d3-c573-434d-b401-6e4bffb4e5fe" />

### Config file (NGINX-like)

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

### CGI

Implementation with **fork() + execve() + pipes**:

- The CGI **MUST** receive the complete request and arguments. 
- If the request is chunked, the server **MUST** dechunk it before passing it to the CGI 
(the CGI expects EOF as the end of the body)

In the **CGI output**:

- If there is no Content-Length, the end is marked as **EOF**

- It **MUST** be executed in the correct directory for relative access

- It **MUST** support **at least one CGI** (php-cgi or python, ...)