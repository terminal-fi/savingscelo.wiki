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

There is an underlying exchange rate between sCELO and CELO tokens that continues to increase as SavingsCELO
contract continues to earn voter rewards every epoch. So even if the number of sCELO tokens remains the same in
the user's wallet, they can be redeemed for more and more CELO as time goes by. This is very similar to how 
[Compound cTokens](https://compound.finance/docs/ctokens) work.

***NOTE:*** While deposits are instant, redemptions are delayed by the 
[unlocking period](https://docs.celo.org/celo-codebase/protocol/proof-of-stake/locked-gold#unlocking-period) 
(3 days on Mainnet). 

Users can interact with the SavingsCELO smart contract using an app in [Celo Terminal](https://celoterminal.com), or
by using a command line tool: [savingscelo-cli](https://github.com/zviadm/savingscelo#usage)

# SavingsCELO x Ubeswap

sCELO tokens are fully fungible, standardized tokens, thus they can be easily integrated in most DeFi projects that
get deployed on the Celo network. First such integration will come through [Ubeswap](https://ubeswap.org). 

CELO <-> sCELO trading pair will be deployed on Ubeswap. Using this pool, sCELO tokens can be redeemed for CELO, instantly,
at a market price. Caveat is of course that market price will be variable depending on the demand and the supply. In
addition to that, Ubeswap will charge additional 0.03% trading fee for the trades. 

Once CELO <-> sCELO liquidity grows, it will become easier to make sCELO tokens a viable collateral asset in lending 
protocols, like [Moola](https://moola.market/).

# Contact & Discussions

To discuss the project or ask questions about it, join the [Celo Discord](https://chat.celo.org/) and ask questions
in `#general-users` channel. Make sure you tag `@zviad | WOTrust` in your questions.

 