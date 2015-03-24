## 1. User
### 1.1 Get all users
* get all users
* path "/users"
* method GET
* returns JSON

### 1.2 Create user
* create new user
* path "/users"
* method POST
* returns JSON

### 1.3 Upadate user
* upadate user
* path "/users"
* method PUT
* returns JSON

### 1.4 Delete user
* delete user
* parameter "id"
* path "/users"
* method DELETE
* returns JSON

### 1.5 Get user by usernale
* get user
* parameter "username"
* path "/users/[username]"
* method GET
* returns JSON

## 2. Project_Controller

###   2.1 Get all projects
* get projects 
* path "/projects"
* method GET
* returns JSON

### 2.2 Get project by ID
* get project
* parameter id
* path "/projects/[id]"
* method GET
* returns JSON

### 2.3 Create project
* create new project
* path "/projects"
* method POST
* returns JSON

### 2.4 Update project
* edit project
* path "/projects"
* method PUT
* returns JSON

### 2.5 Delete project
* delete project
* path "/projects/[id]"
* method DELETE
* returns JSON

### 2.6 Search projects
* search project by name
* path "/projects/search/[text]"
* parameter "text"
* method GET 
* returns JSON
## 3. Task_Controller