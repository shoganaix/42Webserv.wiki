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