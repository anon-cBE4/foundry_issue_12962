Script Local Simulation with Trace

```shell
$ forge script script/RuntimeLib.s.sol -vvvvv
```

Execution Trace:

```
Traces:
  [194497] RuntimeLibScript::run()
    ├─ [0] VM::startBroadcast()
    │   └─ ← [Return]
    ├─ [147963] → new <unknown>@0x7FA9385bE102ac3EAc297483Dd6233D62b3e1496
    │   └─ ← [Return] 739 bytes of code
    ├─ [0] console::log("Deployed Router contract to:", 0x7FA9385bE102ac3EAc297483Dd6233D62b3e1496) [staticcall]
    │   └─ ← [Stop]
    ├─ [3296] 0x7FA9385bE102ac3EAc297483Dd6233D62b3e1496::fallback()
    │   ├─ emit Log(: "receive", : DefaultSender: [0x1804c8AB1F12E6bbf3894d4083f33e07309d1f38], : 0, : 0x)
    │   └─ ← [Stop]
    ├─ [0] console::log("Successfully called receive() function.") [staticcall]
    │   └─ ← [Stop]
    ├─ [0] VM::stopBroadcast()
    │   └─ ← [Return]
    └─ ← [Stop]


Script ran successfully.
Gas used: 215561

== Logs ==
  Deployed Router contract to: 0x7FA9385bE102ac3EAc297483Dd6233D62b3e1496
  Successfully called receive() function.

If you wish to simulate on-chain transactions pass a RPC URL.
```
