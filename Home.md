Welcome to the rubidium-api wiki!

To set up the repository, simply run `npm install`.
Because the server relies on environment variables for the port, MongoDB URI, and Riot API key, these can be set in a `.env` file in the root directory of the repository or can be set using `export` or equivalents.

To run the server, simply run `npm start`. This runs the following command in the background:

`node ./src/server.js --config=/path/to/config.yaml --endpoints=/path/to/endpoints.json`.