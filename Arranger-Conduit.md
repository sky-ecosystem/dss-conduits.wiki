## Arranger Conduit

The Arranger Conduit is a Conduit that allows for an elected actor (`arranger`) to deploy capital after drawing funds from the Conduit.

<p align="center">
  <img src="https://github.com/makerdao/dss-conduits/assets/44272939/5b24a648-3bfb-4f88-aa01-6f3953201067" height="500" />
</p>

## Roles

There are three roles in the ArrangerConduit system:
- **Wards**: Has permissions to do the following actions:
  - Add other `wards`
  - Upgrade the Conduit
  - Set `arranger`: The actor that can draw funds from the conduit and allocate them to strategies.
  - Set `registry`: The lookup to get `buffer` addresses for a given `ilk`. `buffer` contracts are where funds are sourced from.
  - Set `roles`: