# Usage

sCELO tokens trade on Ubeswap directly like every other token. You can trade sCELO and add sCELO<->CELO liquidity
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
- Warn if pool is not balanced and can cause large amounts of "impermanent loss" due to future price changes.

If liquidity is added when the pool is properly balanced, there should be no dangers of "impermanent losses".
If pool becomes dis-balanced due to price changes, that will only cause "impermanent gains".
