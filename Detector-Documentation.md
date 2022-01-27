# Plugin Detectors

List of Plugin detectors

## ERC20代币转账失败但交易成功
### Configuration
* Check: `abiencoderv2-array`
* Severity: `High`
* Confidence: `Low`

### Description
ERC20代币`transfer`时，会返回`bool`，若用户在转账失败时，未让交易失败，而是返回`false`，则具有假充值的风险

### Exploit Scenario:

```solidity
contract ERC20FackRecharge {
    // ...
    function transfer(address _to, uint256 _value) public returns (bool) {
        if (balances[msg.sender] >= _value && _value > 0) {
            balances[msg.sender] -= _value;
            balances[_to] += _value;
            return true;
        } else {
            return false;
        }
    }

    // ...
}
```

### Recommendation
转账失败时，使用`require`或者`revert`