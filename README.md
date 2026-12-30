# BidBlaze — Real-Time Crypto Auction Game (Frontend)

BidBlaze is a real-time, last-bidder-wins crypto auction game. Players join a live game room, place small bids against a countdown timer that resets with each bid, and the last bidder when the timer runs out wins the round.

**Live app:** https://bidblaze-app.vercel.app
**Backend:** [bidblaze-server](https://github.com/Emmacapella/bidblaze-server) — Node.js / Express / Socket.IO game server

## Features

- **Live game rooms** — lobby and game-room views with real-time bidding, countdown timer, bid history and round results pushed over Socket.IO
- **Two ways to sign in** — email account with OTP verification (including password-reset OTP), or wallet login via Privy
- **Wallet vault** — balance and credits view, deposits from BNB Smart Chain, Ethereum and Base (connected-wallet or by transaction hash), withdrawal requests and deposit/withdrawal history
- **Global chat** — live chat with message history, shared across players
- **Referrals** — personal referral code and referred-user tracking
- **Profile** — username editing and account balance at a glance
- **In-app help** — How to Play, FAQ and Terms covering the auction rules (timer reset per bid, last-bidder-wins, refund when a round has a single bidder)

## Tech stack

- React 18 + Vite
- React Router
- Socket.IO client (real-time game, chat, balance and history events)
- Privy for wallet authentication; ethers / viem / thirdweb for chain interaction
- Deployed on Vercel

## How it fits together

This repo is the browser client. It talks to the BidBlaze server over Socket.IO: the client emits actions such as placing a bid, sending chat, verifying a deposit or requesting a withdrawal, and the server pushes back game state, balance updates, chat messages and transaction history in real time. Authentication, game logic, balances and persistence live server-side — see [bidblaze-server](https://github.com/Emmacapella/bidblaze-server).

## Running locally

```bash
npm install
npm run dev
```

You will also need the BidBlaze server running (or pointed at a deployed instance) for live game, chat and account features.

## Author

Built by [Emmanuel Akinrinola](https://github.com/Emmacapella) — full-stack developer (Next.js, TypeScript, React, Node.js, Supabase) and product tester, Ila Orangun, Nigeria.
