## Arranger Conduit

The Arranger Conduit is a Conduit that allows for an elected actor (`arranger`) to deploy capital after drawing funds from the Conduit.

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
  - Set `arranger`: The actor that can draw funds from the conduit and allocate them to strategies.
  - Set `registry`: The lookup to get `buffer` addresses for a given `ilk`. `buffer` contracts are where funds are sourced from.
  - Set `roles`:

### `arranger`

### `ilkAuth` (`operator`)

## Entry Points
### `deposit`
### `withdraw`
### `requestFunds`
### `cancelFundRequest`

### `drawFunds`
### `returnFunds`

### `file`
### `rely`
### `deny`
### `setImplementation`

## Invariants
