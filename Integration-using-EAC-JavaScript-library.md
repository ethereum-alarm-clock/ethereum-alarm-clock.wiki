# Schedule first transaction on local network

This tutorial will let you schedule your first transaction on local blockchain network using [@ethereum-alarm-clock/lib](https://github.com/ethereum-alarm-clock/lib).

[If you prefer video version of this tutorial, click here.](https://youtu.be/DY0QYDQG4lw)

You need to use **NodeJS version 8** and **NPM version 6** when following this tutorial.

## 1. Initialize new project directory

At the begining we need to create new directory, and setup some basic stuff to get us started.

First, create new `schedule-project` directory.
1. `mkdir schedule-project`

Now, initialize new Node module, so you can install NPM dependencies and control them.

2. `cd schedule-project`
3. `npm init`

For `npm init` you can accept all default values.

#### Optional

4. `git init`
5. create `.gitignore` file with content: `node_modules`

These optional steps will let you version control your project and as well make it more convenient to work inside editor such as Visual Studio Code, because it will stop parsing this huge `node_modules` directory.

## 2. Install libraries

Now, we can install [@ethereum-alarm-clock/lib](https://github.com/ethereum-alarm-clock/lib) NPM package. We will also install `moment` because, it will let us easily work with time when we schedule transaction.

7. `npm i --save @ethereum-alarm-clock/lib moment`

We also need a local blockchain network, where we can test our application. We're going to use [ganache-cli](https://github.com/trufflesuite/ganache-cli) for that. Ganache CLI will let us run a local test Ethereum network. Make sure you install `ganache-cli` at least version 6.1.0, which introduced support for WebSockets.	

8. `npm i -g ganache-cli`

## 3. Deploy contracts to local network

Now, we need to deploy Ethereum Alarm Clock contracts, before we can interact with them on our local network.

First, let's start our local network:

9. `ganache-cli -i 1002 -b 1`

Our network will have id of `1002` and will create new block each second.

Now, let's deploy contracts:

10. `npx eac-deploy-contracts`


## 4. Schedule your first transaction

Our environment has been correctly setup. We can start writing code to schedule a first transaction using Ethereum Alarm Clock!

Let's begin by creating `index.js` file, which will contain our logic.

Step one, is we need to import `EAC` and `Util` from `@ethereum-alarm-clock/lib` package. We will also import `moment` to help us with time:

``` js
const { EAC, Util } = require('@ethereum-alarm-clock/lib');
const moment = require('moment');
```

Step two, we need to initialize Web3 v1.0:

``` js
const web3 = Util.getWeb3FromProviderUrl('ws://localhost:8545');
```

Step three, initialize EAC:

``` js
const eac = new EAC(web3);
```

Step four, schedule a transaction:

``` js
async function scheduleTransaction() {
    const receipt = await eac.schedule({
        toAddress: '0xe87529A6123a74320e13A6Dabf3606630683C029',
        windowStart: moment().add('1', 'day').unix() // 1 day from now
    });

    console.log(receipt);
}

scheduleTransaction();
```

We log the outcome of the scheduling, so you can observe in console if it worked.

Now, let's run this script:

- `node index.js`

You should see in console output like this:

```
{ transactionHash: '0x9193c7f94eda126cd305e2b21ae56183c3610aa3cca468b325dbcf454384e0aa',
  blockNumber: 49,
  from: '0x5950f1e73178206c4d0f6a44ea0c86b16ad9929d',
  to: '0xd9d9cc5662c615a9554f056bb7981da63e633bae',
  gasUsed: 523929,
  cumulativeGasUsed: 523929,
  status: true,
  // ...
}
```

If status field is equal to `true`, then you have successfully scheduled a transaction!

## 5. Check scheduled transaction details

Using EAC library you can also get details of transaction you've just scheduled. For example, we will check its address and when it's going to be executed.

Let's modify our `scheduleTransaction` function to look like this:

``` js
async function scheduleTransaction() {
    const receipt = await eac.schedule({
        toAddress: '0xe87529A6123a74320e13A6Dabf3606630683C029',
        windowStart: moment().add('1', 'day').unix() // 1 day from now
    });

    const scheduledTx = eac.transactionRequestFromReceipt(receipt);

    await scheduledTx.fillData();

    console.log(`
    Address of scheduled transaction is: ${scheduledTx.address}
    It is scheduled for: ${moment.unix(scheduledTx.windowStart.toNumber()).format()}
    `);
}
```

Let's run script again:

- `node index.js`

Now you should be able to see transaction details, example output:

```
Address of scheduled transaction is: 0x2c8bfe28d7a044244c0dbe660e0669a266c07e90
It is scheduled for: 2027-12-17T15:25:02+01:00
```

If you see that, it means you have successfully completed the tutorial to schedule your first Ethereum Alarm Clock transaction on local network! Congratulations!

If you have any question feel free to reach us on Telegram: https://t.me/chronologicnetwork.