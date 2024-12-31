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