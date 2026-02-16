_This project implements a custom **Nginx-like configuration parser** that reads .conf files and transforms them into structured Config objects used by the server at runtime_

## Parsing Architecture Overview
The parsing process follows these **steps**:


    .conf file

         ↓
    
    Tokenizer → Token stream

         ↓

    Recursive Descent Parser

         ↓

    Server blocks (Config)
  
        ↓

    Normalization + Validation
   
       ↓

    Fully usable runtime configuration


## Tokenization Phase
The configuration file is first **tokenized**:

* Splits file into meaningful tokens [ words, { ,  } ,   ; ]

* Preserves line numbers for precise error reporting

* Produces a std::vector<Token>

If the parser tries to read beyond the **token list** → throws "Unexpected end of file" ❌

## Server Block Parsing
The parser reads **one or more** server blocks
### 📍 Supported Location Directives

| Directive | Description |
|-----------|------------|
| `autoindex` | Enable or disable automatic directory listing. |
| `root` | Defines a root directory specific to this location. |
| `index` | Defines a default index file for this location. |
| `return` | Performs an HTTP redirection. |
| `upload_path` | Specifies the directory where uploaded files are stored. |
| `allow_methods` | Lists the allowed HTTP methods (e.g., GET, POST, DELETE). |
| `cgi_path` + `cgi_ext` | Maps file extensions to their corresponding CGI interpreters. |


If **cgi_path and cgi_ext counts differ** → Exception thrown ❌

If **Unknown directive** → Configuration error ❌

## Normalization Phase
After parsing a server block, normalizing Server ensures that they have **default values** for a **safe default behaviour**

## Validation Phase
After normalizing, validating ensures **no invalid values**, logical **consistency** and **safe runtime** configurat

## Request Processing After Parsing [MATCHING + RESOLVING]
Once configuration is parsed, two additional systems determine how requests are handled

    Incoming HTTP Request

            ↓

    matchLocation()

            ↓

    resolvePath()
  
            ↓

    Filesystem access / CGI / Response

### Location Matching System
Implements **Longest Prefix Match Strategy**

  **Step 1:** Check Prefix Match

* URI must start with loc.path

* '/' matches everything

* Exact match is valid

* If longer URI → next character must be / (ensures directory boundary)

  **Step 2:** Longest Match Wins

* Iterates through all locations

* Keeps the match with the longest path

* Returns pointer to best match

* Returns NULL if none

### Path Resolution System
After a location is selected, the server resolves the final filesystem path

  **Step 1:** Compute Rest

* Removes the matched location prefix from the URI

  **Step 2:** Join Root + Rest

* Removes duplicate '/'

* Ensures clean filesystem path

  **Step 3:** Append Index If Directory

* If URI ends with '/'  → fsPath = root + rest + index


Example:

| **URI** | **RESULT** |
|---------|------------|
| `/tours/` | `/root/tours/index.html` |