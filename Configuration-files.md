## What is a Configuration File?
A configuration file defines how the web server behaves without changing the code.
It allows us to describe **servers**, **routes**, **permissions**, **uploads**, and **CGI execution** (using a readable text format inspired by NGINX)

In this projects we used a **_default.conf_** file to:

* [x] Define which ports the server listens on

* [ ] Control how URLs are handled

* [ ] Enable or restrict HTTP methods

* [ ] Configure file uploads

* [ ] Define CGI execution rules

* [ ] Customize error pages

> `The server reads this file at startup, validates it, and exposes the configuration to the rest of the program.`

## Blocks
### Example Configuration

      server
      {
          listen 8080;
          root /var/www/html;
          client_max_body_size 1000000;
          error_page 404 /404.html;

          location / 
          {
              methods GET;
              index index.html;
              autoindex off;
          }
 
          location /upload
          {
              methods POST;
              upload_path /tmp/uploads;
          }

          location /cgi 
          {
              methods GET POST;
              cgi .php /usr/bin/php-cgi;
          }
      }

### server { ... }
Represents **one server configuration**. It groups all settings related to: **ports**, **root directory**, **error pages** and **locations**...
> `The project requires the server to listen on multiple ports, which implies supporting multiple server blocks.`
#### listen 8080
Defines the port on which the server listens for incoming connections (8080)
> `Our server must be able to listen to multiple ports according to the subject`

#### root /var/www/html;
Defines the base directory for serving static files. It allows the server to correctly locate files on disk

    Example:

       * A request for:
           GET /images/logo.png
       * Maps to:
           var/www/html/images/logo.png


#### client_max_body_size 1000000
Limits the maximum size of HTTP request bodies (mainly for POST and uploads). If the body exceeds this limit, the server must return 413 Payload Too Large.
> `Subject requires to set the maximum allowed size for client request bodies`


#### error_page 404 /404.html
Defines a custom error page for a specific HTTP status code. It allows graceful error handling instead of generic error responses

     Example

          If a requested resource is not found, the server serves:
            /var/www/html/404.html


