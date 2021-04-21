Westend is a test network used to deploy the latest changes before they hit value-bearing networks.

### Runtime versioning

Live networks should always have a client release accompanying a runtime upgrade, as such it is easy to figure out what code was used to built a given runtime (just check out the git tag for that release). On Westend we might want to do multiple runtime upgrades without actually pushing a new client release as such this page is used to maintain a mapping of runtime version to git commit.

`Runtime version|


| Runtime version | Commit hash |
| --------------- | ----------- |
| v50 | 4b86755c3498a5336e32db20b2b65a50dc5a4cf4 |
| v51 | https://github.com/paritytech/polkadot/pull/2914 (will be filed out once merged) |
