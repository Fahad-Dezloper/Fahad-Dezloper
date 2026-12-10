# Open source

Pull requests I have opened on repositories I neither own nor work for, with
their state on GitHub. Every number here is what the API returns.

**Six merged into Solana infrastructure since 30 November 2026.**

---

## Solana infrastructure

Six fixes, six repositories, all merged by a maintainer of that repository.

| Merged | PR | What it fixed |
|---|---|---|
| 1 Dec | [`LiteSVM/litesvm#472`](https://github.com/LiteSVM/litesvm/pull/472) | A re-sent transaction overwrote its own history entry, so the record of the earlier attempt was lost. |
| 2 Dec | [`anza-xyz/kit#2241`](https://github.com/anza-xyz/kit/pull/2241) | `SolanaError` dropped its error code when context was attached, so callers could not branch on the failure. |
| 3 Dec | [`anza-xyz/mollusk#388`](https://github.com/anza-xyz/mollusk/pull/388) | The harness let programs write to sysvars and other reserved accounts that the real runtime keeps read-only. |
| 7 Dec | [`solana-foundation/kora#810`](https://github.com/solana-foundation/kora/pull/810) | A config with only part of the `spl_token` or nonce policy section failed to load instead of taking the defaults. |
| 8 Dec | [`magicblock-labs/magicblock-validator#2007`](https://github.com/magicblock-labs/magicblock-validator/pull/2007) | `getTokenAccountBalance` ignored the interest-bearing and scaled UI amount extensions, so it disagreed with `jsonParsed` on the same mint. |
| 9 Dec | [`solana-program/record#395`](https://github.com/solana-program/record/pull/395) | Closing a record only moved its lamports and left the account alive and reopenable. |

Merged by `Aursen`, `mcintyre94`, `buffalojoec`, `dev-jodee`, `bmuddha` and
`samkim-crypto` respectively.

## Open

| PR | |
|---|---|
| [`apache/arrow-rs#12570`](https://github.com/apache/arrow-rs/pull/12570) | Parquet reported Duration column statistics as unknown, so no engine could prune row groups on them. |
| [`quinn-rs/quinn#3076`](https://github.com/quinn-rs/quinn/pull/3076) | Constrain QUIC MTU discovery by the local interface MTU. |
| [`solana-foundation/surfpool#993`](https://github.com/solana-foundation/surfpool/pull/993) | Report the stake minimum delegation the way Agave does, from the feature set. |
| [`calcom/cal.diy#22162`](https://github.com/calcom/cal.diy/pull/22162) | Timezone normalisation. |

---

## Earlier

### Zero — an open-source Gmail alternative
[`Mail-0/Zero`](https://github.com/Mail-0/Zero) · **7 merged**

| PR | |
|---|---|
| [#1726](https://github.com/Mail-0/Zero/pull/1726) | Overflow scrollbar hidden from mail content |
| [#1594](https://github.com/Mail-0/Zero/pull/1594) | Text responsiveness corrected |
| [#1545](https://github.com/Mail-0/Zero/pull/1545) | Draft types |
| [#1527](https://github.com/Mail-0/Zero/pull/1527) | No-name placeholder |
| [#1441](https://github.com/Mail-0/Zero/pull/1441) | Navbar tooltip and connection type |
| [#1440](https://github.com/Mail-0/Zero/pull/1440) | AI chat example query buttons and hover |
| [#1316](https://github.com/Mail-0/Zero/pull/1316) | Nizzy sync `utils.ts` fixed for Windows |

### Solix — the universal data bridge for Solana
[`SolixDB/app`](https://github.com/SolixDB/app) · **5 merged**

Front-end work across [#12](https://github.com/SolixDB/app/pull/12),
[#13](https://github.com/SolixDB/app/pull/13),
[#14](https://github.com/SolixDB/app/pull/14),
[#15](https://github.com/SolixDB/app/pull/15) and
[#16](https://github.com/SolixDB/app/pull/16).

---

## My own, in the open

| | |
|---|---|
| [SolanaOSS](https://github.com/Fahad-Dezloper/SolanaOSS) | High-density index of active repositories on Solana. [solanaoss.com](https://www.solanaoss.com/) |
| [PerpExchange](https://github.com/Fahad-Dezloper/PerpExchange) | A perpetual futures exchange built from scratch: matching, margin, liquidation. |
| [MPC-Superdevs](https://github.com/Fahad-Dezloper/MPC-Superdevs) | Embedded wallet infrastructure in Rust. FROST threshold signatures across three MPC nodes, so there is no key to hand over or lose. |
| [Crowdify](https://github.com/Fahad-Dezloper/Crowdify) | Real-time music streaming: rooms, upvotes, admin session control. |
| [Phoenix-Redesign](https://github.com/Fahad-Dezloper/Phoenix-Redesign) | A redesign of Solana's fully on-chain order book exchange. |
| [Backpack-redesign](https://github.com/Fahad-Dezloper/Backpack-redesign) | A mobile redesign of Backpack's perpetual futures. |

---

[faahhad.com](https://www.faahhad.com) · [@dezloperr](https://x.com/dezloperr)
