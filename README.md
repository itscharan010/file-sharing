**FILE SHARING SERVICE**

``POST /files`` uploads a file and save it to disks.\
``GET /files{id}`` streams it back without loading it all into memory.\
Store the name, size and upload time with SQLx.\
Add size limits, input validation and proper error response.\
Add expiring links, using a background Tokio task to delete old files.\
Add user login.\


