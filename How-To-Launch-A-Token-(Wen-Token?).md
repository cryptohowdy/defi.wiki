## Introduction

This is a prescriptive guide on how to launch a token successfully, based on my experience in launching many successful (and some poor) tokens.

If you would like more hands-on and tailored guidance, then let's chat on telegram https://t.me/cryptohowdy. Feel free to send feedback and comments to improve this doc. Credits at the bottom.

## General Steps
So, how do you launch your own token? The general steps are:
* Get your project, website and pitch deck right
* Decide Initial MC, Price, Liquidity, Tokenomics, Funds Needed
* Initial Fund Raising
* Decide Taxes
* Create Your Token
* Launch Plan
 * Adding Liquidity (The Launch!)
 * Launch Taxes
* After Launch
* Miscellaneous

## Website, Pitch Deck
Setup a strong clear website. Setup your Telegram/Discord community channel and an announcement channel. Add guardian bots such as Rose bot to help minimise spam.

Pitch deck: Make sure the first page says exactly what your product does. And how it will make the reader money. Circulate this to potential seed and presale holders for feedback. Be open and receptive for feedback - Remember they are your customers. Set plenty of time for seed. Set a tighter deadline on presale amount - This helps provide a little FOMO, excitement, and high presale fill.

## Decide Initial MC, Price, Liquidity, Tokenomics, Funds Needed
### Market Cap
Figure out your initial target MC. This will be a function of however much you raise.
Decide how many tokens you want to mint. It's a little arbitrary - 1,000,000 is a nice round number, and makes it easy for people to mentally convert price to MC. Some projects like to use 10M, 100M etc. to make things look good. The higher the token count, the lower the token price respectively.

Aim for the MC to be large enough that you don't get a massive initial pump and dump, but also small enough to give room for growth - Thus rewarding and encourage early buyers to buy and hold (including seed/presale).

A good initial MC is 50k MC - The liquidity calculations and additions below are based on this.

### Liquidity
A good initial MC is 50k MC with a 15k liquidity (LP). As price and MC rises, the LP value will rise at a lesser way. It's important to keep adding liquidity through the early period after launch, to avoid liquidity dropping to too thin levels.

Allocate a small portion of initial tokens for early liquidity. These give you half of the LP pair to add, so any ETH added doesn't need to be halved to buy tokens back. Make this small enough to cover the early liquidity add phase. After that, continue with buyback+LP (where you buy tokens back from the market and pair them with ETH) - This gives a nice little price pump. Don't sell tokens to ETH to add liquidity.

Here's a table of real-world examples:

| MC | LP | MC:Liquidity Ratio | Price Impact on $5k |
| :---: | :---: | :---: | :---: |
| $300k | $60k | 20% | ~14% | <- Significantly low liquidity
| $1.2m | $144k | 12% | ~7% | <- Slightly low liquidity
| $2.7m | $412k | 34% | ~2.7% | <- Aggressively added LP at the start, no further need
| $10.0m | $493k | 4.93% |  ~2.3% | <- Large MC; $5k buy is a small %
| $20.4m | $4.8m | 23.5% | ~0.5% | <- Large MC; Very healthy LP

Aim for 30% minimum initial liquidity, and regularly add liquidity to maintain 20-30% until you are above $1m. You probably won't need to add further liquidity at that point.

### Initial Price
The Initial Price is simply a function of MC and token count:
> Initial Price = MC / Token Count.

### Tokenomics
A typical tokenomics plan looks similar like this:
* Seed investors 5% - Including early advisors, KOLs and marketing
* Presale 10% - Allow people to reserve tokens, gaining you eth before token launch.
* Team allocation 10% - Reward for the team. Typically locked for 3-6 months and/or vesting slowly. You will hear "1 month cliff", which means "no tokens for the first month".
* Operations 5% - Used for ongoing costs. Servers, website designers etc. Note that this is in tokens, so paying in tokens will result in sell pressure.
* Liquidity 5% - This is to support your initial liquidity adds. Remainder can go to Team/Ops
* Remainder 65% - Open on the market


## Initial Fund Raising
Why would you want to do an initial fund raise, rather than a Fair Launch (Whereby a token is launched with liquidity, then team members, KOLs etc. buy immediately)?

Fund raising brings you money for the bootstrap and early phase liquidity, marketing, getting early supporters, pumping the initial community. Without this you will struggle with a strong launch trajectory, and struggle with bootstrapping your community.

Set limits on max amount per person, to avoid wallets that are too big. When someone sends you ETH in the seed/presale round, capture their wallet address, transaction id (txid), telegram/discord username. Review and follow up after launch to make sure people haven't dumped.

Seed round - Bring in your initial network. KOLs and other people that will bring interest to your token launch. Set the price lower than your target price. Low enough to get a 3-5-10x. But not too high, as otherwise your seeders will just dump. Everyone is doing this for money. You want them to think they can get 50-100x.

Presale round - Your KOLs should help you generate initial interest for presale. Aim for 2-3x.

Set the expectation that seed and pre-sale investors should only sell up to 1/3rd of their initial amount. This supports initial price and avoids the usual pattern of big pump -> drop -> mini second pump -> drop -> tail off. Most will probably still dump though. You get the initial capital which is the main thing to bootstrap you.

Vesting - Consider this for the seed round, to enforce HODL vs the gains the will get. If you do, stagger out the vesting so any periodic sells are smaller.

## Decide Taxes
Post-launch taxes: 5/5 is ok, but slows volume down. 2/2 is better for volume but has lesser tax income. Tax income isn't something you should rely on long term, as you should be finding other income from utility. Unless you're just launching a meme coin then have at it. Set taxes to 5/5 initially, see how that works with volume. If volume is low, you can consider dropping to 2/2 and announce it as a positive thing. If you reduce taxes, never re-raise them as that will erase holder trust ("What if they raise sell taxes to 100%?")

## Create Your Token
Create some wallets: Deployer wallet (Which will create your token contract). Marketing wallet (For tax), Other wallets (for Team/Ops distributions. Liquidity tokens can be held in the Ops wallet). Fund the deployer wallet with ~$300 in eth.
There are various token generator websites that you can use - [20lab.app](https://20lab.app/?xr=3vZkxr8hK3NRS5m7cFUpAYAZkGf3) and [team.finance](http://team.finance/) are examples. You can pay a dev to build a token contract, but if you don't need any special features then stick with a generator.
Mint the required amount of tokens into your Deployer wallet. Distribute as you need to Team and Ops wallets.

## Launch Plan
### Inform & Protect Community
Very frequently, a scammer will come into your room and announce a fake token. To protect from this, make sure you give an early warning that the token CA will only be announced via a pinned message. Communicate this regularly. Set a rough target date and time for launch. Mute the community 2hrs before launch, and 30 mins after. Make sure you communicate once the liquidity has been added and that taxes are high.

### Airdrop Tokens To Seed And Pre-sale Investors
Use an app like [disperse.app](http://disperse.app/) to airdrop from your deployer wallet to seed and presale wallets.

### Launch Taxes
Set taxes very high to start. Catch snipers. Reduce slowly. You want to suck as much tax back from snipers as possible, by encouraging them to sell early. Snipers buy on the first block or two (12-24s for ethereum) and they cause an initial price spike. You could blacklist block0/block1, but snipers will normally buy in block2 anyway. Getting that initial tax lump is good as it provides immediate capital.

### Add Initial Liquidity (The Launch!)
Add a good initial amount of liquidity 10k LP with a 50k initial MC is strong.

## Immediately After Launch
Lock liquidity - Lock the liquidity LP as soon as you can using something like [team.finance](http://team.finance/) (*Use 0xD1d901A6c61F7687c5c34b6445D4aFd81fa53452 referral address for 10% discount) for at least 1yr. This assures holders that you won't rugpull.

Reduce taxes - After an hour, reduce tax in a few steps down to your final tax level.

Announce when taxes are at their final level, and unmute the room.

### Post-Launch
Setup listing on dexscreener, dextools, CoinGecko, CMC, etherscan.

## Subsequent Liquidity
At the following MC levels add 1 eth+tokens further liquidity: 100k, 150k, 200k, 300k, 500k, 750k, 1m. Use your tokens reserved for liquidity first, then buyback & LP from initial money & taxes. After the initial phase, a 1 eth LP will be worth less % wise, but it's still important to feed the beast. LP makes price more sticky around the level you add it - minimising price impact for buy and sell. Yes it slows down price rises. But it also helps big holders to buy in and sell off more easily. That additional big holder volume is good for price impact too, supporting price when early buyers sell. Net-net, it's worth doing.

## Miscellaneous
### Presale vs Fair Launch
With a seed and pre-sale investment round, it's easier to gain KOLs and bootstrap an initial community. With a fair launch, there is none of that and is more of an uphill climb to get to a similar point.

### CEX Listing
CEX listings are typically bearish events - Bigger buyers can get out with less price impact so they will. If you don't have a large enough community or sufficient volume, then the CEX will eventually delist you - This doesn't look great for a project, and can indicate "this is a dead project". You will need to spend 60k+ for listing fees. You will also need to fill the CEX liquidity pool yourself - The CEX typically won't do this for you. For supplying liquidity, you will either have to MM yourself (hummingbot) or pay $kk in eth/tokens monthly to a MM. You need both sides for MM, which means you need to collect a lot of token and a lot of ETH. Whether that means buying tokens, or selling tokens. Just be sure you have capital to do this.

CEX exchanges also require a certain level of DEX volume. That needs to be maintained otherwise your token will be delisted.