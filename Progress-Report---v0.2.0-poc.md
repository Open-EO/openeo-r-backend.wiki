# Progess report on v0.2.0-poc

| | |
| --- | --- |
| API | v0.0.2|
| Back-end version | v0.2.0-poc |

Implemented Endpoints:
   * **API information**
      - [x] [GET] /capabilities
      - [x] [GET] /capabilities/output_formats
      - [ ] [GET] /capabilities/services 
   * **EO Data Discovery**
      - [x] [GET] /data 
      - [ ] [GET] /data/opensearch
      - [x] [GET] /data/{product_id}
   * **Process Discovery**
      - [x] [GET] /processes
      - [ ] [GET] /processes/opensearch
      - [x] [GET] /processes/{process_id}
    * **Service Discovery**
      - [ ] [GET] /services/types
    * **UDF**
      - [ ] [GET] /udf_runtimes
      - [ ] [GET] /udf_runtimes/{lang}/{udf_type}
    * **User Content**
      - [x] [GET] /users/{user_id}/process_graphs
      - [x] [POST] /users/{user_id}/process_graphs
      - [x] [GET] /users/{user_id}/process_graphs/{process_graph_id}
      - [x] [PUT] /users/{user_id}/process_graphs/{process_graph_id}
      - [x] [DELETE] /users/{user_id}/process_graphs/{process_graph_id}
      - [x] [GET] /users/{user_id}/files
      - [x] [GET] /users/{user_id}/files/{path}
      - [x] [PUT] /users/{user_id}/files/{path}
      - [x] [DELETE] /users/{user_id}/files/{path}
      - [x] [GET] /users/{user_id}/jobs
      - [ ] [GET] /users/{user_id}/services
      - [x] [GET] /users/{user_id}/credits
    * **Authentication**
      - [x] [GET] /auth/login
      - [ ] [POST] /auth/register
    * **Job Management**
      - [x] [POST] /execute
      - [ ] [POST] /services
      - [x] [POST] /jobs
      - [ ] [PATCH] /jobs/{job_id}
      - [x] [GET] /jobs/{job_id}
      - [ ] [GET] /jobs/{job_id}/subscribe
      - [ ] [PATCH] /jobs/{job_id}/queue
      - [ ] [PATCH] /jobs/{job_id}/pause
      - [ ] [PATCH] /jobs/{job_id}/cancel
      - [x] [GET] /jobs/{job_id/download
   * **Services**
      - [ ] [POST] /services
      - [ ] [PATCH] /services/{services_id}
      - [ ] [GET] /services/{service_id}
      - [ ] [DELETE] /services/{service_id}
      - [ ] [GET] /users/{user_id}/services