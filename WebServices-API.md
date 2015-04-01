## 1. User
### 1.1 Get all users
* get all users
* path "/users"
* method GET
* returns JSON/XML

### 1.2 Get user by id
* get user
* parameter "id"
* path "/users/[id]"
* method GET
* returns JSON/XML

### 1.3 Get user by username
* get user
* parameter "username"
* path "/users/[username]"
* method GET
* returns JSON/XML

### 1.4 Create user
* create new user
* path "/users"
* method POST
* returns User URI

### 1.5 Update user
* update user
* path "/users"
* method PUT
* returns JSON/XML

### 1.6 Delete user
* delete user
* parameter "id"
* path "/users/[id]"
* method DELETE

### 1.7 Search users
* search user
* parameter "text"
* path "/users/search/[text]"
* method GET
* _NOT IMPLEMENTED_

### 1.8 Get all user's projects
* get all user's projects
* parameters "userId", "projectId"
* path "/users/[userId]/projects/[projectId]"
* method GET
* _NOT IMPLEMENTED_

### 1.9 Get all user's tasks
* get all user's tasks
* parameters "userId", "taskId"
* path "/users/[userId]/tasks/[taskId]"
* method GET
* _NOT IMPLEMENTED_

### 1.10 Get all user's comments
* get all user's comments
* parameters "userId", "commentId"
* path "/users/[userId]/comments/[commentId]"
* method GET
* _NOT IMPLEMENTED_


## 2. Project

###   2.1 Get all projects
* get all projects 
* path "/projects"
* method GET
* returns JSON/XML

### 2.2 Get project by ID
* get project
* parameter id
* path "/projects/[id]"
* method GET
* returns JSON/XML

### 2.3 Create project
* create new project
* path "/projects"
* method POST
* returns Project URI

### 2.4 Update project
* edit project
* path "/projects"
* method PUT
* returns JSON/XML

### 2.5 Delete project
* delete project
* path "/projects/[id]"
* method DELETE

### 2.6 Search projects
* search project
* path "/projects/search/[text]"
* parameter "text"
* method GET 
* returns JSON/XML

# 3. Task

###   3.1 Get all tasks
* get tasks 
* path "/tasks"
* method GET
* returns JSON

### 3.2 Get task by ID
* get task
* parameter id
* path "/tasks/[id]"
* method GET
* returns JSON

### 2.3 Create task
* create new task
* path "/tasks"
* method POST
* returns JSON

### 3.4 Update task
* edit task
* path "/tasks"
* method PUT
* returns JSON

### 2.5 Delete task
* delete task
* path "/tasks/[id]"
* method DELETE
* returns JSON

### 2.6 Search task
* search task
* path "/tasks/search/[text]"
* parameter "text"
* method GET 
* returns JSON

