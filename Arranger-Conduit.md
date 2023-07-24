## ArrangerConduit

The ArrangerConduit is a Conduit that allows for an elected actor (`arranger`) to deploy capital after drawing funds from the Conduit.

The figure below outlines the relationship between the ArrangerConduit and all external actors and contracts. The ArrangerConduit is intended to be a singleton contract for each Arranger, allowing multiple `operator`s to use the same ArrangerConduit, and allowing each Arranger to only have to interface with one Conduit contract and interact with multiple `operator`s.

All permissioning related to `operator`s is delegated to the `roles` contract. All Conduits will use the same `roles` contract, allowing for a single point of permissioning for all Conduits.

The `BufferRegistry` will exist as a singleton contract for all Conduits, allowing for a single point of lookup from `ilk` to `buffer` for all Conduits.

<p align="center">
  <img src="https://github.com/makerdao/dss-conduits/assets/44272939/5b24a648-3bfb-4f88-aa01-6f3953201067" height="500" />
</p>

## Glossary
- `arranger`: The elected actor that can draw funds from the Conduit and allocate them to strategies.
- `buffer`: The address of the `buffer` contract for a given `ilk`. `buffer` contracts are where funds are sourced from.
- `ilk`: Unique identifier for a given Allocator SubDAO.
- `operator`: An actor that can behalf of a given `ilk` and move funds into and out of the Arranger Conduit.

## Integration Points

### `roles`
`roles` is a singleton contract for the Allocator System that allows `ilk` administrators to configure custom roles for contracts. In the case of the Arranger Conduit, this is used to control who has `ilkAuth` permissions for a given `ilk` and can act as an `operator` on behalf of an `ilk`.
Code for the `roles` contract is currently under active development and can be found [here](https://github.com/makerdao/dss-allocator/blob/dev/src/AllocatorRoles.sol).

### `registry`
`registry`, also referred to as BufferRegistry, is a central lookup contract to get the `buffer` contract for a given `ilk`. Code for the `registry` contract is currently under active development and can be found [here](https://github.com/makerdao/dss-allocator/blob/dev/src/AllocatorRoles.sol).

## Roles

There are three roles in the ArrangerConduit system:
### `wards`
Wards have permissions to do the following actions:
  - Add other `wards`
  - Upgrade the Conduit
  - Set `arranger`, `registry` and `roles` with `file`

### `arranger`
The `arranger` is the elected actor that can draw funds from the Conduit and allocate them to strategies. The `arranger` can do the following actions:
  - `drawFunds`
  - `returnFunds`

### `ilkAuth` (`operator`)
`ilkAuth` is a custom role that is configured by the `ilk` administrator. The `ilkAuth` can do the following actions on behalf of a given `ilk`:
  - `deposit`
  - `withdraw`

An `operator` **CANNOT** perform these actions for any other `ilk` than its own.

## State
There are four main values that are being tracked in the ArrangerConduit:
- `deposits(ilk, asset)`: The cumulative deposits for a given asset and ilk. This value only increases over time.
- `withdrawals(ilk, asset)`: The cumulative withdrawals for a given asset and ilk. This value only increases over time.
- `requestedFunds(ilk, asset)`: The amount of funds that have been requested to be drawn from the Conduit for a given asset and ilk. This value can increase when requests are made, and decrease when requests are cancelled or fulfilled.
- `withdrawableFunds(ilk, asset)`: The amount of funds that are currently available to be withdrawn for a given asset and ilk. This value can increase when requests are fulfilled by the Arranger, and decrease when funds are withdrawn.

These values are analogous to ERC20 `balanceOf` in that they track positions for each `ilk`. There are also values in the Arranger that are the `totalSupply` equivalents for all of these values, tracking the aggregate positions across all ilks for each of these values:
- `totalDeposits(asset)`
- `totalWithdrawals(asset)`
- `totalRequestedFunds(asset)`
- `totalWithdrawableFunds(asset)`

## Entry Points
### `ilkAuth` Functions
All of the functions below can only be called by an `operator` for a given `ilk`. The `operator` must have `ilkAuth` permissions for the given `ilk` in the `roles` contract.

#### `deposit`
- The `deposit` function moves funds from the buffer into the Arranger conduit.
- This function will increase the `deposits` and `totalDeposits` for the given `ilk` and `asset`.
- This funds will pull funds from the `buffer` into the ArrangerConduit.

#### `withdraw`
- The `withdraw` function moves funds from the Arranger conduit into the buffer.
- This function will increase the `withdrawals` and `totalWithdrawals` for the given `ilk` and `asset`.
- This function will decrease the `withdrawableFunds` and `totalWithdrawableFunds` for the given `ilk` and `asset`.
- This function will push funds from the ArrangerConduit into the `buffer`.

#### `requestFunds`
- The `requestFunds` function allows an `operator` to request funds to be drawn from the Arranger Conduit.
- This function will push a new `FundRequest` struct to the array of `FundRequests`.
- This function will increase the `requestedFunds` and `totalRequestedFunds` for the given `ilk` and `asset`.
- The `FundRequest` will be in a `PENDING` state until the `arranger` fulfills the request.
- The `FundRequest` can contain arbitraty `info` that is specified by the `operator` to communicate information about how to perform the returning of funds. This can include information such as time preferance and slippage tolerance.

#### `cancelFundRequest`
- The `cancelFundRequest` function allows an `operator` to cancel a `FundRequest` that has not yet been fulfilled by the `arranger`.
- This function will decrease the `requestedFunds` and `totalRequestedFunds` for the given `ilk` and `asset`.
- The `FundRequest` will be in a `CANCELLED` state after this function is called.

## `arranger` Functions
All of the functions below can only be called by the `arranger`.

### `drawFunds`
- The `drawFunds` function allows the `arranger` to draw funds from the Arranger Conduit.
- This function does not update any state. The reason that `deposits` and `totalDeposits` is not decremented is because the `arranger` is withdrawing the funds in aggregate on behalf of all `ilk`s simulatenously. There is no information available on which `ilk` the funds are being withdrawn for.
- This function will push funds from the ArrangerConduit into the `arranger`'s address.


### `returnFunds`
- The `returnFunds` function allows the `arranger` to return funds to the Arranger Conduit for a specified `FundRequest`.
- This function will increase the `withdrawableFunds` and `totalWithdrawableFunds` for the given `ilk` and `asset` by the **actual amount returned by the `arranger`.**
- This function will decrease the `requestedFunds` and `totalRequestedFunds` for the given `ilk` and `asset` by the amount requested in the `FundRequest`.
- This function will pull funds from the `arranger`'s address into the ArrangerConduit.
- The `FundRequest` will be set to COMPLETED after this function is called.

## `wards` Functions
### `file`
- The `file` function allows `wards` to set the `arranger`, `registry` and `roles` contracts.

### `rely`
- The `rely` function allows `wards` to add other `wards`.
### `deny`
- The `deny` function allows `wards` to remove other `wards`.
### `setImplementation`
- The `setImplementation` function allows `wards` to upgrade the ArrangerConduit to another implementation.

## Invariants
