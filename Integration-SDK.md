# Wallet integration
## Introduction
Ethereum Alarm Clock is a permission-less scheduling protocol that can be implemented by any wallet vendor. The interaction with the protocol is conducted via the publicly available [ABI definitions](https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/tree/master/build/contracts). Since the Ethereum Alarm Clock protocol is built using Ethereum Smart Contracts, it can be used by any web3 compatible library for e.g [web3.js](https://github.com/ethereum/web3.js/).

## Minimal integration for scheduling

The minimal integration consist requires use of 3 functions and is focused only on scheduling part.

### Definitions

* `toAddress`   - [address] - The address destination of the transaction.
* `callData`    - [bytes]   - (optional) The bytecode that will be included with the transaction.
* `callGas`     - [uint256] - The amount of gas to be used when calling destination address.
* `callValue`   - [uint256] - The value of ether to be sent with the transaction.
* `windowSize`  - [uint256] - The size of the execution window of the transaction.
* `windowStart` - [uint256] - The (block or timestamp) of when the execution window starts.
* `gasPrice`    - [uint256] - The minimal gasPrice which will be used to execute this transaction.
* `fee`         - [uint256] - The fee attached to this transaction.
* `bounty`      - [uint256] - The bounty attached to this transaction.
* `requiredDeposit` - [uint256] - The deposit required to claim this transaction.

(Validation only)
* `claimWindowSize` - [uint256] - The size of the claiming window. Default: 255 blocks or 60 minutes
* `freezePeriod`    - [uint256] - The size of the freeze window before execution. Default: 10 blocks or 3 minutes
* `reservedWindowSize` - [uint256] - The size of the exclusive execution window for claimed transaction. Default: 16 blocks or 5 minutes.
* `temporalUnit` - [uint256] - (1: block, 2: timestamp)

### Validation

Before using `schedule` function it's recommended to validate the input parameters against the `RequestFactory` `validateRequestParams` function. Additionally, `schedule` function expects the right amount of ETH to be sent as `msg.value`, in order to use exact amount it's recommended to use `computeEndowment` on `BlockScheduler` or `TimestampScheduler` contracts.

* `validateRequestParams`


```
/**
     * @dev Validate the constructor arguments.
     *
     * @param _addressArgs [0] -  meta.owner
     * @param _addressArgs [1] -  paymentData.feeRecipient
     * @param _addressArgs [2] -  txnData.toAddress
     * @param _uintArgs [0]    -  paymentData.fee
     * @param _uintArgs [1]    -  paymentData.bounty
     * @param _uintArgs [2]    -  schedule.claimWindowSize
     * @param _uintArgs [3]    -  schedule.freezePeriod
     * @param _uintArgs [4]    -  schedule.reservedWindowSize
     * @param _uintArgs [5]    -  schedule.temporalUnit
     * @param _uintArgs [6]    -  schedule.windowSize
     * @param _uintArgs [7]    -  schedule.windowStart
     * @param _uintArgs [8]    -  txnData.callGas
     * @param _uintArgs [9]    -  txnData.callValue
     * @param _uintArgs [10]   -  txnData.gasPrice
     * @param _uintArgs [11]   -  claimData.requiredDeposit
     * @param _callData        -  The call data
     */
function validateRequestParams(
        address[3]  _addressArgs,
        uint[12]    _uintArgs,
        uint        _endowment
    )
        public view returns (bool[6]) {}
```

ABI: https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/build/contracts/RequestFactory.json#L3-L346

Address: https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/networks/1.0.0-rc.1/mainnet/mainnet.info#L8

* `computeEndowment`

This function will return the amount of wei that is required to be sent when using `schedule` function.

```
function computeEndowment(
        uint _bounty,
        uint _fee,
        uint _callGas,
        uint _callValue,
        uint _gasPrice
    )
        public view returns (uint) {}
```

ABI: https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/build/contracts/BlockScheduler.json#L3-L140

Address: 
* BlockScheduler - https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/networks/1.0.0-rc.1/mainnet/mainnet.info#L2
* TimestampScheduler - https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/networks/1.0.0-rc.1/mainnet/mainnet.info#L13

### Scheduling

The protocol exposes 2 separate schedulers that can be used to schedule transactions.
* `BlockScheduler` - where time units are represented in blocks
* `TimestampScheduler` - where time units are represented in seconds (timestamps)

`schedule`

Main function for scheduling, take a look on [definitions](#Definitions) for parameters description.

```
/**
     * @dev Schedules a new TransactionRequest using the 'full' parameters.
     * @param _toAddress The address destination of the transaction.
     * @param _callData The bytecode that will be included with the transaction.
     * @param _uintArgs [0] callGas
     * @param _uintArgs [1] callValue
     * @param _uintArgs [2] windowSize
     * @param _uintArgs [3] windowStart
     * @param _uintArgs [4] gasPrice
     * @param _uintArgs [5] fee
     * @param _uintArgs [6] bounty
     * @param _uintArgs [7] requiredDeposit
     * @return The address of the new TransactionRequest.   
     */ 
    function schedule (
        address   _toAddress,
        bytes     _callData,
        uint[8]   _uintArgs
    )
        public payable returns (address newRequest) {}

```

Address: 
* BlockScheduler - https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/networks/1.0.0-rc.1/mainnet/mainnet.info#L2
* TimestampScheduler - https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/networks/1.0.0-rc.1/mainnet/mainnet.info#L13

## Integration using `eac.js-lib`

[`eac.js-lib`](https://github.com/ethereum-alarm-clock/eac.js-lib) is the wrapper js library for easier protocol usage. An example DApp application using this library can be found here [eac-ico-starter](https://github.com/chronologic/eac-ico-starter)
