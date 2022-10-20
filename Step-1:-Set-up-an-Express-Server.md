# Set Up an Express Server
The instructions provided for this step are as follows:
>Create a directory for your project and set up a basic Express server.  
Initialize a new project with NPM and create a JavaScript file to run your server. If you need a refresher on how to set up an Express server, take a look at the documentation [here](https://expressjs.com/en/starter/hello-world.html).

## Getting Started
The instructions leave quite a bit to be desired in terms of actually setting up the project, installing dependencies, directory structure, etc. None of these topics have really been covered for this kind of project, and what is required in order to set everything up from scratch.

### File Structure and Initialisation
From my understanding, the very first step should be to create a directory for the project and initialise it.

The project is initialised by running the command `npm init -y` to create a __package.json__ file for the project. The `-y` in the command is shorthand for 'yes' and just means that the initialisation will be done without asking any of the questions about the values for __package.json__. It will instead try to use 'sensible defaults'. These default values can be changed in the __package.json__ file if need be. I did some modification of the `"name"` and `"description"` values.

Next is to create the Express server. First, express must be installed as a dependency using: `npm i express`. It is probably a good idea to install [body-parser](https://github.com/expressjs/body-parser#readme) at this point. It is a handy middleware that helps to access the data returned in a HTTP request body. It is implemented like so:
```js
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));
```

For now, I have hardcoded the port to be listened on. It will be programmatically assigned later using an environment variable, once I know how that all works. The port is implemented using:
```js
app.listen(PORT, () => {
    console.log(`App running on port ${PORT}`);
});
```
No doubt there is more to be added here, but for now this is enough to get started.