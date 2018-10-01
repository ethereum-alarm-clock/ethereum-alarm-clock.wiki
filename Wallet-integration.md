# Wallet integration
## Introduction
Ethereum Alarm Clock is a permission-less scheduling protocol that can be implemented by any wallet vendor. The interaction with the protocol is conducted via the publicly available [ABI definitions](https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/tree/master/build/contracts). Since the Ethereum Alarm Clock protocol is built using Ethereum Smart Contracts, it can be used by any web3 compatible library for e.g [web3.js](https://github.com/ethereum/web3.js/).

## Minimal integration for scheduling

The minimal integration consist requires use of 3 functions and is focused only on scheduling part.

### Definitions

* `toAddress` - [address] - destination address for scheduled transaction
* `callData`  - [bytes]   - 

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
        public view returns (bool[6])
```

ABI: https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/build/contracts/RequestFactory.json#L3-L346

Address: https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/blob/4955bb490c45e4aa9d5cecf44c8793710c3bee23/networks/1.0.0-rc.1/mainnet/mainnet.info#L8

     