# Blockchain Explorer

An open source blockchain explorer written in Node.js.

Originally developed as the **Iquidus Explorer**, this project provides a complete web interface for browsing blockchain data including blocks, transactions, wallet addresses, network statistics and market information through JSON-RPC communication with a compatible cryptocurrency daemon.

This repository preserves the original implementation and history while serving as part of my software engineering portfolio focused on blockchain infrastructure and cryptocurrency development.

---

## Features

* Block explorer
* Transaction explorer
* Address explorer
* Rich List
* Network statistics
* Peer information
* Market data
* JSON-RPC integration
* MongoDB backend
* Cluster mode support
* Multi-wallet compatible
* Responsive web interface

---

## Technologies

* Node.js
* Express
* MongoDB
* JavaScript
* HTML
* CSS
* JSON-RPC

---

## Repository Structure

```
bin/
lib/
locale/
markets/
plugins/
public/
routes/
scripts/
tmp/
views/

app.js
package.json
settings.json.template
```

---

## See it in action

https://explorer.win.win

---

## Requires

* node.js >= 0.10.28
* mongodb 2.6.x
* *coind

---

## Create database

Enter MongoDB cli:

```
$ mongo
```

Create database:

```
> use explorerdb
```

Create user with read/write access:

```
> db.createUser( { user: "iquidus", pwd: "3xp!0reR", roles: [ "readWrite" ] } )
```

*If you're using MongoDB shell 2.4.x, use:*

```
> db.addUser( { user: "username", pwd: "password", roles: [ "readWrite"] })
```

---

## Get the source

```
git clone https://github.com/FelicioX/blockchain-explorer.git
```

---

## Install node modules

```
cd Blockchain-Explorer

npm install --production
```

---

## Configure

```
cp ./settings.json.template ./settings.json
```

Make the required changes in **settings.json** before starting the explorer.

---

## Start Explorer

```
npm start
```

**Note:** `mongod` must be running before starting the explorer.

As of version **1.4.0**, the explorer runs in cluster mode by default, creating one process per CPU core. This improves performance, load balancing and process recovery.

To launch a single instance:

```
node --stack-size=10000 bin/instance
```

To stop the cluster:

```
npm stop
```

---

## Syncing databases with the blockchain

`sync.js` (located in `scripts/`) updates the local databases.

Run from the explorer root directory.

Usage:

```
node scripts/sync.js [database] [mode]
```

Database:

```
index [mode] Main index: coin info/stats, transactions & addresses

market       Market data: summaries, orderbooks, trade history & chartdata
```

Mode:

```
update       Updates index from last sync to current block

check        Checks index for missing transactions and addresses

reindex      Clears the database and rebuilds it from genesis
```

Notes:

* "Current block" refers to the latest block available when the script starts.
* The market database supports only reindex mode.
* If **check** repeatedly finds missing data, increase `index_timeout` inside `settings.json`.

---

## Cron Example

It is recommended to synchronize the databases automatically.

Example crontab:

```
*/1 * * * * cd /path/to/explorer && /usr/bin/nodejs scripts/sync.js index update > /dev/null 2>&1

*/2 * * * * cd /path/to/explorer && /usr/bin/nodejs scripts/sync.js market > /dev/null 2>&1

*/5 * * * * cd /path/to/explorer && /usr/bin/nodejs scripts/peers.js > /dev/null 2>&1
```

---

## Wallet

The explorer is designed to be generic and compatible with wallets that implement the standard JSON-RPC interface.

The daemon should be started with at least:

```
-daemon

-txindex
```

---

## Known Issues

### Script is already running

If synchronization stops unexpectedly, remove the PID file:

```
rm tmp/index.pid
```

---

### Exceeding stack size

```
RangeError: Maximum call stack size exceeded
```

To check the current stack size:

```
node --v8-options | grep -B0 -A1 stack_size
```

To increase it:

```
node --stack-size=[SIZE] scripts/sync.js index update
```

The optimal stack size depends on the blockchain being indexed.

---

## Credits

Original project:

* Iquidus Technology
* Luke Williams

This repository preserves the original implementation and complete Git history while maintaining compatibility with blockchain daemons supporting the standard JSON-RPC interface.

---

## Historical Note

This repository has been preserved as part of my software engineering portfolio to demonstrate practical experience with blockchain infrastructure, blockchain explorers, Node.js applications and cryptocurrency ecosystems.

---

## License

Copyright (c) 2015, Iquidus Technology

Copyright (c) 2015, Luke Williams

All rights reserved.

This project remains distributed under the original BSD 3-Clause License.
