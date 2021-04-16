# Usage

sCELO tokens trade on Ubeswap directly like every other token. You can trade sCELO and add sCELO+CELO liquidity
from the Ubeswap interface. However, it is strongly recommended to use the "SavingsCELO" Celo Terminal app for all
sCELO interactions, including for trading on Ubeswap. 

SavingsCELO app provides a lot of safe guards to make sure you don't accidentally make mistakes and lose funds
unexpectedly. 

# Liquidity

Ubeswap Liquidity stats are still under development but they can be accessed here:
https://info.ubeswap.org/pair/0xa813bb1df70128d629f1a41830578fa616daeeec

When using SavingsCELO app to add liquidity to the pool, app will automatically:
- Calculate minimum amount of CELO required if you are adding sCELO tokens.
- Convert any excess amount of CELO tokens to sCELO to add liquidity in proportional way. 
  - This allows you to add any amount of CELO tokens safely, without needing to provide proportional sCELO tokens yourself.
- Warn if pool is not balanced and can cause large amounts of "divergence loss" due to future price changes.

If liquidity is added when the pool is properly balanced, there should be no dangers of "divergence losses".
If pool becomes dis-balanced due to price changes, that will only cause "divergence gains", this is because sCELO
tokens can always be redeemed back to CELO tokens through standard SavingsCELO withdraw flow.

Learn more about Ubeswap/Uniswap pools:
* https://uniswap.org/docs/v2/core-concepts/pools/
* https://pintail.medium.com/uniswap-a-good-deal-for-liquidity-providers-104c0b6816f2