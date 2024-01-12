Hello, first of all, you are here to develop the Platform, let's start step by step.

You can start by creating the project with your own custom name or you can Fork it from Github.

> After downloading the project from GitHub, you can run the `npm install` command in the terminal to install the necessary packages. Once the installation is complete, you can start the client-side by running npm start. To run both the server and client sides, you can use the `npm starthost` command.
## If we start with your own project

let's enter the code: `npx create-react-app "enter your own project name"` from the Terminal.

Then `cd "enter your own project name"` to the correct directory.
let's enter the code "npm install" from the Terminal.


Start installing the required packages step by step, one by one.


***
### Let's install the necessary package for routes.

let's enter the code: "npm install react-router-dom" from the Terminal.

***
### We can use Tailwind or MUICore for our Design on our website.

`npm install -D tailwindcss`
`npx tailwindcss init`
OR
`npm install @mui/icons-material @mui/material @emotion/styled @emotion/react`

### For Icons etc. for Design on our website

let's enter the code: `npm install --save @fortawesome/free-solid-svg-icons` from the Terminal.

let's enter the code: `npm install --save @fortawesome/react-fontawesome` from the Terminal.

***
### For GET and POST operations on our website.
let's enter the code: `npm install axios` from the Terminal.

***

There are necessary components for the BackEnd server. You need to install some of these, you may need to install specific additional packages according to your own project.

let's enter the code: `npm install express` from the Terminal. It is a common method for BackEnd Server and is available in different methods.

let's enter the code: `npm install cors` from the Terminal. You can find details about Cors here.
https://en.wikipedia.org/wiki/Cross-origin_resource_sharing

let's enter the code: `npm install cookie-parser` from the Terminal. You can find details about "cookie-parser" here. https://www.npmjs.com/package/cookie-parser

### In my project, I used firebase for the database. It may vary depending on your preference.
let's enter the code: `npm install firebase` from the Terminal.

### If you want to run the website's BackEnd server on the same project 
let's enter the code: `npm install concurrently` from the Terminal.

Next, let's start the index.cjs inside the ServerMogart folder using the `npm run hostandstart` command. It will run with the default server port and address settings.
