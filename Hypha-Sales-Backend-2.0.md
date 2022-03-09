Changes / Delta to existing

### New API endpoints
- /register/[acct] API to register an account
- /scanbtc/[blocknum] API to manually initiate a scan on this BTC block

This will remove a lot of manual digging for errors in case something goes wrong - we can then re-register account and re-run block scans


### Improvements
- Generate BTC address and add to redis on demand (DONE)
- Change the redis keys in case we run on the same redis server as Seeds sale
- Create different API machine endpoint, sale-api.hypha.earth

