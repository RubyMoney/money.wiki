## Redis store

https://github.com/DarthSim/money-distributed

Usage:

```
Money.default_bank = EuCentralBank.new(Money::Distributed::Storage.new(REDIS))
```