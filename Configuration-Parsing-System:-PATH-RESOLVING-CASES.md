## 📌 Path Resolution – Test Cases

| # | `uriPath` | Matched `loc.path` | `remainder` (after prefix) | Append `loc.index` | Final `fsPath` (example) | Explanation |
|---|-----------|--------------------|----------------------------|--------------------|--------------------------|-------------|
| 1 | `/` | `/` | *(empty)* | ✅ Yes | `loc.root/index.html` | Root URI → treated as site root directory → index is appended. |
| 2 | `/tours` | `/tours` | *(empty)* | ❌ No | `loc.root` | No trailing `/` → treated as directory path. Later logic (stat/redirect) may append index or redirect to `/tours/`. |
| 3 | `/tours/` | `/tours` | *(empty)* | ✅ Yes | `loc.root/index.html` | Trailing `/` means directory request → index file is appended. |
| 4 | `/tours/summer.html` | `/tours` | `summer.html` | ❌ No | `loc.root/summer.html` | Explicit file request → no index needed. |
| 5 | `/cgi-bin/time.py` | `/cgi-bin` | `time.py` | ❌ No | `loc.root/time.py` | Explicit CGI script → handled later by CGI detection. |
| 6 | `/cgi-bin/` | `/cgi-bin` | *(empty)* | ✅ Yes | `loc.root/index` (e.g. `time.py`) | Directory request inside CGI → index script may be executed. |
| 7 | `/unknown/path` | `/` (default) | `unknown/path` | ❌ No | `server.root/unknown/path` | No specific location match → falls back to `/` location. |


## Regla general [ESPAÑOL]

**1.** Primero se elige **LOCATION**:

      _**loc = matchLocation(cfg, uriPath)**_

**2.** Luego calculas **REST**:

     `Si loc.path == "/": REST= uriPath sin el primer /`

     `Si loc.path == "/tours":`

     `/tours → REST = ""`

     `/tours/summer.html → REST= "summer.html"`

**3.** Se construye el **FILESYTEM**:

     fsPath = join(loc.root, remainder)

**4.** Se añade **index** SOLO si la URI termina en /:

     si uriPath.endsWith('/'): fsPath = join(fsPath, loc.index)
