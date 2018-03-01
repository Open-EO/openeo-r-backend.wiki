1. What is the status / are the current capabilities of the backend driver?
   * Supporting Use Case 1
   * Developed against API version 0.0.1 for backend versions < v0.1.x and develop branch
   * Api v0.0.2 support in respective feature branch (status in development)
   * supported endpoints:
      * **API information**
         - [x] [GET] /capabilities 
      * **EO Data Discovery**
         - [x] [GET] /data 
         - [ ] [GET] /data/opensearch
         - [x] [GET] /data/{product_id}
      * **Process Discovery**
         - [x] [GET] /processes
         - [ ] [GET] /processes/opensearch
         - [x] [GET] /processes/{process_id}
      * **UDF**
         - [ ] [GET] /udf
         - [ ] [GET] /udf/{lang}/{udf_type}
      * **User Content**
         - [x] [GET] /users/{user_id}/files
         - [x] [GET] /users/{user_id}/files/{path}
         - [x] [PUT] /users/{user_id}/files/{path}
         - [x] [DELETE] /users/{user_id}/files/{path}
         - [x] [GET] /users/{user_id}/jobs
         - [ ] [GET] /users/{user_id}/credits
      * **Authentication**
         - [x] [GET] /auth/login
      * **Job Management**
         - [x] [POST] /jobs
            - [ ] Batch
            - [x] Lazy
            - [x] Sync
         - [x] [GET] /jobs/{job_id}
         - [x] [DELETE] /jobs/{job_id}
         - [ ] [GET] /jobs/{job_id}/subscribe
         - [ ] [GET] /jobs/{job_id}/cancel
      * **Data Download**
         - [ ] [GET] /download/{format}/{job_id}

[GET] /users/{user_id}/jobs

2. A general short description of the driver / system overview

3. Programming language and libraries/packages/dependencies used
   * R (developed with version >= 3.3)
   * see [DESCRIPTION](https://github.com/Open-EO/openeo-r-backend/blob/master/DESCRIPTION) for reference

4. Special requirements / system configurations for using the driver
5. Public URI to reach the openEO driver
6. Installation instructions
7. Working REST sample queries to the backend
8. ...
