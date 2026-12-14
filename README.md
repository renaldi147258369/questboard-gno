# QuestBoard — on-chain quest board with real GNOT escrow

QuestBoard is a Gno.land realm where a poster **locks real GNOT in escrow**
when posting a quest, a hunter claims it and submits proof, and approval
**pays the hunter from escrow by the realm itself**. Cancelling an open
quest refunds the poster. No backend, no frontend server: the board is the
realm's `Render()` output on gnoweb, and every action is a transaction.

Built for the Gnome Tavern Hackathon (DoraHacks × Gno.land, closes
18 Dec 2026 01:00 UTC).

## Live deployment (Onyx testnet, `onyx-1`)

- Board: https://onyx.testnets.gno.land/r/g197j27kp6nsl3fhkvlrl8xamqanenuceeztqctf/questboardv3
- Package path: `gno.land/r/g197j27kp6nsl3fhkvlrl8xamqanenuceeztqctf/questboardv3`
- Deploy tx: `jrFgW5NP1hhySx5iFB3ZYC3uSUEU/7J7CwTV167d0U0=` (height 1858742), GPAS passed
- Live state at submission: 4 quests, 3 open, 1 approved,
  10,000,000 ugnot locked in escrow, 2,000,000 ugnot paid out
- Escrow payout proof: approve tx `SgnYAESbjwacjmeDQRXgh3opsA2fAAOSl4MPH/yPWzA=`
  contains a bank TransferEvent of 2,000,000 ugnot from the realm to the hunter

Mainnet deployment will be added at the top of the DoraHacks build details
once mainnet GNOT is received (organizer batch) — same deployer key,
same package path.

## How it works

| Function | Who | Effect |
|---|---|---|
| `PostQuest(title, details)` + `-send <amount>ugnot` | anyone | locks the sent GNOT in escrow, opens the quest |
| `ClaimQuest(id)` | anyone but poster | assigns the quest to the hunter |
| `SubmitProof(id, proof)` | hunter | records proof hash/link |
| `ApproveQuest(id)` | poster | pays escrow to hunter, +1 reputation |
| `RejectQuest(id)` | poster | back to claimed for another attempt |
| `AbandonQuest(id)` | hunter | returns quest to the board |
| `CancelQuest(id)` | poster, open only | refunds escrow to poster |
| `GetQuest(id)` | anyone | one-line quest summary |

Views: board (`""`), status filters (`open`/`claimed`/`submitted`/
`approved`/`cancelled`), `leaderboard` (approvals, then GNOT earned),
`events` (full append-only activity log), `hunter/<address>` (profile).

## Safety design

- **Real escrow, not declared rewards.** The reward is the coin actually
  sent with `PostQuest`; the realm holds it until approval or refund.
- **Direct user calls only for deposits.** `PostQuest` rejects non-EOA
  callers (`cur.Previous().IsUserCall()`), so `unsafe.OriginSend()` always
  describes coins that really landed in the realm — an intermediate realm
  cannot fake a deposit and drain other quests' escrow (the pattern from
  Gno's official `atomicswap`/`disperse` examples).
- **No double payout.** Status flips to `approved`/`cancelled` before the
  transfer, and both paths abort from any other status (tested).
- **Bounded, escaped input.** Title ≤ 80, details ≤ 500, proof ≤ 280
  chars, board ≤ 500 quests; user text is markdown-escaped in `Render`.

## Run the tests

Requires the Gno toolchain v1.8.0 (https://docs.gno.land/builders/install/):

```sh
export GNOROOT=<gno-src> PATH="<gno-bin>:$PATH"
cd questboardv3 && gno test -v . && gno lint .
```

4 tests, all passing, lint clean: escrow happy path with real balance
assertions (hunter paid exactly the escrow), cancel refund, guards
(no-escrow post, self-claim, wrong actor, oversized title), and
reject/abandon/views/markdown-escaping.

## Try it on Onyx

```sh
gnokey maketx call -pkgpath gno.land/r/g197j27kp6nsl3fhkvlrl8xamqanenuceeztqctf/questboardv3 \
  -func PostQuest -args "My quest" -args "Details here" -send 1000000ugnot \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
```

## Roadmap

Mainnet deployment with the same path, quest deadlines with hunter
timeout release, and a small gnoweb-friendly claim flow so non-CLI users
can hunt quests from the browser wallet.
