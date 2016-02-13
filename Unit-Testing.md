## Unit Testing
This repository uses [nodeunit](https://github.com/caolan/nodeunit) as it's primary unit testing framework. Check out the [documentation](https://github.com/caolan/nodeunit/blob/master/README.md) to learn more.

To run the unit test, run the following command: 

`$ npm test`

It's also important to note that all unit test are run against the settings found in the `example.env` file. Thus, to get the initial test to pass, it's best to temporarily set this as your `.env` file while running your unit test.

