# Jortle — Tier-2 Project Specification

> Daily word-guessing game with on-chain rewards and competitive streaks

## 1. Overview

**Jortle** is "Wordle meets crypto" — a daily word puzzle game where players guess a 5-letter word in 6 tries, earning $JORT tokens for successful solves. Streak bonuses, difficulty tiers, and competitive leaderboards create an engaging play-to-earn loop that rewards consistency and skill.

### Core Loop
1. New puzzle drops daily at 00:00 UTC
2. Players guess words, receiving color-coded feedback
3. Successful solvers earn $JORT based on performance
4. Maintain streaks for multiplied rewards
5. Compete on leaderboards for seasonal prizes

**Tagline:** *"One word. Six tries. Infinite gains."*

## 2. Token Economics

### $JORT Token
- **Supply:** 100,000,000 $JORT (fixed)
- **Network:** Base L2
- **Distribution:**
  - 50% — Daily rewards pool (vested over 5 years)
  - 20% — Liquidity provision
  - 15% — Team & development (2-year cliff, 4-year vest)
  - 10% — Treasury & partnerships
  - 5% — Initial community airdrop

### Token Utility
- **Play:** Free daily puzzle, $JORT for bonus attempts and hints
- **Stake:** Stake $JORT to boost daily reward multiplier
- **Guess Staking:** Wager tokens on your performance (see below)
- **Word NFTs:** Mint past winning words as collectibles
- **Governance:** Vote on word lists, difficulty settings, seasonal themes

## 3. Game Mechanics

### Daily Puzzle System
- **Puzzle Reset:** 00:00 UTC daily
- **Word Source:** Curated 10,000-word list (common English, no obscenities)
- **Guess Limit:** 6 attempts per puzzle
- **Feedback System:**
  - 🟩 Green: Correct letter, correct position
  - 🟨 Yellow: Correct letter, wrong position
  - ⬛ Gray: Letter not in word

### Difficulty Tiers
| Tier | Word Length | Guesses | Base Reward | Unlock |
|------|-------------|---------|-------------|--------|
| Classic | 5 letters | 6 tries | 10 $JORT | Default |
| Hard | 6 letters | 6 tries | 25 $JORT | 7-day streak |
| Expert | 7 letters | 7 tries | 50 $JORT | 30-day streak |
| Brutal | 5 letters | 4 tries | 100 $JORT | 100 solves |

### Performance Multipliers
| Solve Speed | Multiplier | Bonus |
|-------------|------------|-------|
| 1st guess (Jorthole!) | 10x | +NFT badge |
| 2nd guess | 5x | — |
| 3rd guess | 2.5x | — |
| 4th guess | 1.5x | — |
| 5th guess | 1.2x | — |
| 6th guess | 1x | — |

### Streak System
Consecutive daily solves multiply all rewards:
| Streak | Multiplier | Badge |
|--------|------------|-------|
| 3 days | 1.2x | 🔥 |
| 7 days | 1.5x | 🔥🔥 |
| 14 days | 1.8x | 🔥🔥🔥 |
| 30 days | 2.5x | 👑 |
| 100 days | 5x | 💎 + Legendary NFT |
| 365 days | 10x | 🏆 + Unique 1-of-1 NFT |

**Streak Protection:**
- Miss a day? Burn 50 $JORT to preserve streak (once per 7 days)
- "Vacation Mode": Pre-burn 100 $JORT for 3-day protection

## 4. Guess Staking (Risk Mode)

Optional high-stakes mode for confident players:

### Stake Tiers
| Stake | Win Payout | Fail Penalty |
|-------|------------|--------------|
| 10 $JORT | 2x stake | Lose stake |
| 50 $JORT | 2.5x stake | Lose stake |
| 100 $JORT | 3x stake | Lose stake |
| 500 $JORT | 4x stake | Lose stake |

### Prediction Markets
- Bet on your solve speed (e.g., "I'll get it in 3 or less")
- Community can bet against you (parimutuel pool)
- Higher confidence = higher risk/reward

## 5. Social Features

### Spoiler-Free Sharing
Generate shareable result grids (like OG Wordle):
```
Jortle #247 🟢 3/6

⬛⬛🟨⬛⬛
🟨🟩⬛🟩⬛
🟩🟩🟩🟩🟩

🔥 14-day streak | 50 $JORT earned
```

### Multiplayer Modes
| Mode | Description | Entry |
|------|-------------|-------|
| Duel | 1v1 race to solve | 20 $JORT each |
| Squad | 4-player team relay | 10 $JORT/person |
| Tournament | 64-player bracket | 50 $JORT entry |
| Daily Race | First 100 solvers win bonus | Free |

### Leagues & Leaderboards
- **Daily:** Top 10 fastest solves
- **Weekly:** Most points (speed + streak combo)
- **Seasonal:** 12-week competitive season with prize pool
- **All-Time:** Longest streak, most Jortholes, total earnings

## 6. Word NFTs

### Minting System
- Each daily word becomes mintable NFT after puzzle closes
- **Solver Priority:** Anyone who solved gets 24h early mint
- **Mint Price:** 25 $JORT (10 $JORT to solver discount)
- **Royalties:** 5% secondary sales → treasury

### NFT Rarity
| Type | Criteria | Perks |
|------|----------|-------|
| Common | Standard words | Display flex |
| Rare | <1000 solvers that day | +5% reward boost when held |
| Epic | <100 solvers | +15% reward boost |
| Legendary | <10 solvers | +30% boost + exclusive chat badge |
| Mythic | Solo solve (1 solver) | Unique 1-of-1 + permanent 50% boost |

### Collections
- **Themed Sets:** Complete word categories for bonuses
  - "Kitchen" (SPOON, KNIFE, PLATE, etc.) → +10% permanent boost
  - "Animals" → Exclusive pet avatar
  - "Crypto" → Airdrop eligibility

## 7. Progression System

### Player Tiers
| Tier | Title | Requirements | Perks |
|------|-------|--------------|-------|
| 1 | Newbie | Connect wallet | 1 free puzzle/day |
| 2 | Wordsmith | 10 solves | Hint unlock (1 free/week) |
| 3 | Linguist | 50 solves + 7-day streak | Hard mode unlock |
| 4 | Lexicon | 200 solves + 30-day streak | Expert mode + custom themes |
| 5 | Jortle Master | 500 solves + 100-day streak | All modes + governance voting |

### Achievement System
- **First Blood:** Solve your first puzzle
- **Speed Demon:** Solve in 1 guess
- **Consistent:** 30-day streak
- **Immortal:** 365-day streak
- **Collector:** Own 50 Word NFTs
- **High Roller:** Win 10 staked games
- **Social Butterfly:** Refer 10 players

## 8. Technical Architecture

### Smart Contracts (Solidity/Base)
- **JortleCore.sol:** Daily puzzle hash commits, solve verification, reward distribution
- **JORTToken.sol:** ERC-20 with staking and burn mechanics
- **StreakManager.sol:** Streak tracking, protection burns, multiplier calculation
- **StakePool.sol:** Guess staking escrow and payout logic
- **WordNFT.sol:** ERC-721 with rarity tiers and boost metadata
- **Tournament.sol:** Bracket management and prize distribution

### Puzzle Integrity
- **Commit-Reveal:** Daily word hash committed 24h in advance
- **Verifiable Randomness:** Chainlink VRF for word selection
- **Anti-Cheat:** Rate limiting, captcha for suspicious patterns
- **Fair Launch:** No admin backdoor to words

### Frontend (Next.js)
- Responsive grid interface (mobile-first)
- Keyboard with letter state tracking
- Streak calendar visualization
- Real-time leaderboard updates
- Social share card generator

## 9. Revenue Model

### Protocol Revenue Streams
- 10% of staking pool losses
- 5% NFT royalties
- Tournament entry fees (20% rake)
- Premium cosmetics (themes, avatars)
- Sponsored daily words (brand partnerships)

### Sustainability
- Deflationary pressure: Streak protection burns, failed stakes
- Treasury grows via fees for long-term prize pools
- Seasonal resets keep engagement fresh

## 10. Launch Roadmap

### Phase 1: Foundation (Weeks 1-4)
- [ ] Smart contract deployment (testnet)
- [ ] Core game UI
- [ ] Daily puzzle system
- [ ] Basic rewards

### Phase 2: Competition (Weeks 5-8)
- [ ] Mainnet launch
- [ ] Streak system
- [ ] Leaderboards
- [ ] Duel mode

### Phase 3: Expansion (Weeks 9-12)
- [ ] Word NFTs
- [ ] Tournaments
- [ ] Difficulty tiers
- [ ] Mobile PWA

### Phase 4: Scale (Q2+)
- [ ] Leagues system
- [ ] Cross-chain expansion
- [ ] API for third-party integrations
- [ ] Localized word lists (Spanish, German, etc.)

---

*"One word. Six tries. Infinite gains."* 🎯
