# Mainnet
* SavingsCELO: [0x2879BFD5e7c4EF331384E908aaA3Bd3014b703fA](https://repo.sourcify.dev/contracts/full_match/42220/0x2879BFD5e7c4EF331384E908aaA3Bd3014b703fA/)
* SavingsCELOVoterV1: [0x91b315A678f2518e7c717aDD49b417c6872905e2](https://repo.sourcify.dev/contracts/full_match/42220/0x91b315A678f2518e7c717aDD49b417c6872905e2/)

* Owner & Group Manager:
  * ***NOTE*** See details of owner privileges in the [source code](https://github.com/zviadm/savingscelo#smart-contract-architecture).
Owner & Group Manager control various permissions related to voting and selecting the validator groups. No one other than the users
themselves have control over the funds itself. 
  * Owner: MultiSig: 0x7D2BCa77a248D7A9D306aDee837132e19c8B6096
    * 2 out of 3 MultiSig:
      * [WOTrust Validator Group](https://thecelo.com/group/wotrust)
      * [Censusworks Validator Group](https://thecelo.com/group/censusworks)
      * [Ubeswap Labs](https://ubeswap.org/)
  * Group Manager: WOTrust: 0x4d82BfC8823a4F3AF82B0AdE52ff3e2d74A04757
    * Voted Group: WOTrust: [0x7C75B0B81A54359E9dCCDa9cb663ca2e3De6B710](https://thecelo.com/group/wotrust)

```
> celocli multisig:show 0x7D2BCa77a248D7A9D306aDee837132e19c8B6096
Owners: 
  0: 0x4d82BfC8823a4F3AF82B0AdE52ff3e2d74A04757   // WOTrust (Validator)
  1: 0x489AAc7Cb9A3B233e4a289Ec92284C8d83d49c6f   // UbeswapLabs (DeFI protocol)
  2: 0x351aEbCDeD9240aE77Dd0a3987e2110b15E0f038   // Censusworks (Validator)
Required confirmations: 2 
Required confirmations (internal): 2 
```
  

# Baklava & Alfajores

* https://github.com/zviadm/savingscelo/tree/main/src/deploy