Our tools:
- Time lock contracts: release X tokens after Y time to beneficiary B
- Vesting contracts that vests its balance of any ERC20 token to the _beneficiary, gradually in a linear fashion until _start + _duration. By then all of the balance will have vested. _cliff: duration in seconds of the cliff in which tokens will begin to vest. Revocable or not.
- Direct token allocation: Transfer done of X tokens to beneficiary B at token issuance; freely transferable if token unpaused
- Manual allocation: Manual transfer of X tokens to beneficiary B (needed for things like bonus that needs to be earned by some effort); freely transferable if token unpaused
- Multisig: An account that requires multiple parties to unlock
- Pause/unpause token: All transfers of token paused/unpaused; all holders, not selectively

Token issuance procedure (WIP):

* Token is deployed, owner gets 1B ZIPT
* Ecosystem 40% is assigned to time lock contracts of length:
* * X% released in Y days
* * Z% released in B days
