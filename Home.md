# Setting up a MERN site with micro-service architecture

Some how-to's on developing a micro service site with node js, docker and vs code.
The whole site is one project in vs code 

# The project
1 - Create the root folder
2 - Open folder from vs code
3 - Init npm

## Tools
- Git
- node js
- npm
- Github
- Docker
- Mongo

## VS Code add-ins and settings
- Docker

## Docker
- Docker desktop


# Backend
The backend is developed with express. It ends with a REST API.

- Create the backend folder
- Create server.js in the backend folder
- Init node

```js

import express from 'express';

const port = 3000;

const app = express();

app.get('/', (req,res) => {
  res.send('Server is ready!');
});

app.listen(port, () => {
  console.log(`Server is running on port ${port}`);
}); 
```


[ ] - npm install express


## Create the docker files
In vs code, press shift+⌘+p and select *Docker: Add Docker Files to Workspace*
- Select Node.js when prompted for the application platform
- Choose the default *package.json* file.
- Enter 3000 when prompted for the application port.
- Select *Yes* when prompted to include Docker Compose files.

## Build the service image
- Press shift+⌘+p and select Docker Images: Build image...
- Open the Docker Explorer and verify that the new image is visible in the image tree

## Run the service container
- Right-click om the image and select *Run*
- Open the web browser and navigate to http://localhost:3000

# Debug the service container
The docker extension also adds .vscode/launch.json for debugging the service when running inside a container 
