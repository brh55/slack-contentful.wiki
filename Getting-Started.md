# Getting Started
Install all the required things to get started:
- [Node.js](https://nodejs.org/en/)

After node is install, install all the project dependencies.

`$ npm install`

## Recommended Tools
It's also highly recommended to install Ngrok, as it will make developing with `webhooks` significantly easier, along with Nodemon.

- [Ngrok](https://ngrok.com/)
- [Nodemon](http://nodemon.io/)

     `$ npm install -g nodemon`

## Start Server
To start the server, run the command: 

`$ npm start`

However, it's best to use Nodemon as your changes will automatically reload the server:

 `$ nodemon`

## Unit Testing
To run your unit test, run the following command: 

`$ npm test`

All unit test are run against the `example.env` file. It's best set this as your `.env` file to run your unit test 