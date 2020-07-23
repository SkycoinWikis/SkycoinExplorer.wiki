![SkycoinExplorer](../../Images/blob/master/headers/explorer.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**SOFTWARE**](../../SkycoinProject/wiki#software) » [**SKYCOIN**](../../Skycoin/wiki) » [**EXPLORER**](./) » **RUNNING THE EXPLORER**

# Running the explorer

For running the explorer, you need 3 things:
1) A compiled version of the frontend (the application that will be shown in the browser).
2) A Skycoin node running (for getting the blockchain data).
3) A server running (for being able to access the frontend and for it to be able to get the blockchain data).

The frontend will not work if it is not opened with the server, unless you follow the steps to run a test version with the Angular test server.

### Build the explorer frontend

You can compile the frontend by running this command in the root of the repository:

```sh
make build-ng
```

Note: if you do not want to install NPM or build the frontend, you can use a docker image to run the explorer.

### Run a skycoin node

You can clone the code of the Skycoin node in your `$GOPATH` folder and start a node instance by running the following commands:

```sh
go get github.com/SkycoinProject/skycoin/cmd/...
cd $GOPATH/src/github.com/SkycoinProject/skycoin
make run-client
```

If you already have a copy of the Skycoin node code, you can skip the first line.

For more information, go to [https://github.com/SkycoinProject/skycoin](https://github.com/SkycoinProject/skycoin).

### Start the server

To start the server, run this command in the repository root:

```sh
make run
```

The explorer assumes that the Skycoin node is running on `localhost:6420` (the default location of the Skycoin node). If the node is running in a different URL (even a remote one), then run this command instead:

```sh
SKYCOIN_ADDR={NODE_URL} make run
```

Replace the `{NODE_URL}` part with the URL of the node, including the `http://` or `https://` part.

If you want to run the server in api-only mode (it will respond to API calls but will not serve the frontend), replace the `make run` with `make run-api`.

### Open the frontend

If the Skycoin node and the server are already running, simply open [http://127.0.0.1:8001](http://127.0.0.1:8001) in a web browser.