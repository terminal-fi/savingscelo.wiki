# Introduction

The goal of the SavingsCELO project is to make the Locked CELO a more useful asset overall. As it is today,
CELO that is locked in the core protocol is unusable for anything else. It can not be transferred, it can not
be sold, it can be used as a collateral and so on. Only thing it can do is earn 5-6% APY but otherwise all that 
capital remains completely unused.

SavingsCELO aims to improve this by providing a tokenized version of the locked and interest bearing CELO. This way
users can still earn 5-6% APY, but can also maintain flexibility to sell the tokens on an open market, 
can potentially use it as a collateral or use it in any other DeFi project that gets deployed on the Celo platform. 

For deeper technical details refer to the README and the source code: https://github.com/zviadm/savingscelo#readme

# Usage

SavingsCELO has a very simple design from the user's perspective:
* User can deposit X amount of CELO to receive back Y amount of sCELO tokens.
* After some time passes, user can return Y amount of sCELO tokens to redeem >X amount of CELO tokens back.

While the number of sCELO tokens a user holds doesn't change over time, the value of sCELO vs CELO increases as 
voter rewards come in. When a user eventually redeems their sCELO for CELO they will receive roughly the same 
amount of CELO back as if they had staked it on a validator group. sCELO interest accrual mechanism is very similar 
to how [Compound cTokens](https://compound.finance/docs/ctokens) work.

***NOTE:*** While deposits are instant, redemptions are delayed by the 
[unlocking period](https://docs.celo.org/celo-codebase/protocol/proof-of-stake/locked-gold#unlocking-period) 
(3 days on Mainnet). 

Users can interact with the SavingsCELO smart contract using an app in [Celo Terminal](https://celoterminal.com), or
by using a command line tool: [savingscelo-cli](https://github.com/zviadm/savingscelo#usage)

# Risks

* Smart Contract risk is the biggest risk associated with the SavingsCELO project. Deposited CELO can be potentially 
stolen or lost if there are unexpected bugs or exploits in the contract code. For more details, check out the 
documentation and source code itself: https://github.com/zviadm/savingscelo#readme
* More minor risk is that sCELO tokens may not accrue as much rewards if SavingsCELO ends up voting for badly 
performing validator groups. This risk is fairly minimal since voted group can be easily changed in case of a slashing
incident, and groups that don't get slashed have been earning roughly the same amount of voter rewards in the
Celo network.

# Limitations

There are 2 main limitations that come with the SavingsCELO compared to using the native Locked CELO protocol directly:

1. As a SavingsCELO user you can not control which validators are receiving your votes. Election voting is controlled by the 
SavingsCELO Group Manager.
2. As a SavingsCELO user you can not participate in Governance voting.

While first limitation is fundamental in the design and will not change, second limitation can and will be removed in 
future by implementing additional mechanisms that will allow SavingsCELO users to participate in the Governance voting safely. See
[launch phases](https://github.com/zviadm/savingscelo/wiki/Launch-Phases) for more details on the timelines.

# SavingsCELO x Ubeswap

sCELO tokens are fully fungible, standardized tokens, thus they can be easily integrated in most DeFi projects that
get deployed on the Celo network. First such integration will come through [Ubeswap](https://ubeswap.org). 

[CELO+sCELO trading pair](https://info.ubeswap.org/pair/0xa813bb1df70128d629f1a41830578fa616daeeec) is deployed on Ubeswap. Using this pool, sCELO tokens can be sold for CELO instantly,
at a market price. Caveat is of course that market price will be variable depending on the demand and the supply. In
addition to that, Ubeswap charges additional 0.3% trading fee for the trades. 

Once CELO+sCELO liquidity grows, it will become easier to make sCELO tokens a viable collateral asset in lending 
protocols, like [Moola](https://moola.market/).

SavingsCELO x Ubeswap integration is accessible from SavingsCELO Celo Terminal app. It is strongly recommended to use
the SavingsCELO app for all sCELO interactions to avoid making costly unexpected mistakes. [Learn more here](https://github.com/zviadm/savingscelo/wiki/SavingsCELO-x-Ubeswap).

# Contact & Discussions

To discuss the project or ask questions about it, join the [Celo Discord](https://chat.celo.org/) and ask questions
in `#general-users` channel. Make sure to tag `@zviad | WOTrust` in your questions.

 