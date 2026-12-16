# Open source

Pull requests I have opened on repositories I neither own nor work for, with
their state on GitHub. Every number here is what the API returns.

**Nine merged since 30 November 2026, across eight repositories.**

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

## Rust, beyond Solana

Three more, all merged on 16 December.

| Merged | PR | What it fixed |
|---|---|---|
| 16 Dec | [`apache/arrow-rs#12570`](https://github.com/apache/arrow-rs/pull/12570) | Parquet reported Duration column statistics as unknown, so no engine could prune row groups on them. |
| 16 Dec | [`nyx-space/hifitime#554`](https://github.com/nyx-space/hifitime/pull/554) | `Format::parse` stopped at a trailing `Z` before parsing the token in front of it, so `RFC3339.parse("2018-02-13T23:08:32Z")` returned `23:08:00` and silently lost the seconds. |
| 16 Dec | [`nyx-space/hifitime#556`](https://github.com/nyx-space/hifitime/pull/556) | The same parser dropped a one-character token at the end of the input, so `"2015-02-07T11:22:3"` lost its seconds and `"2015-02-7"` failed as an invalid date rather than parsing. |

Merged by `alamb` on arrow-rs and `ChristopherRabotin` on both hifitime fixes.
[#551](https://github.com/nyx-space/hifitime/issues/551) was somebody else's
report, which I reproduced before writing anything;
[#555](https://github.com/nyx-space/hifitime/issues/555) is a second bug I found
during that reproduction and filed separately, because the cause was different.
One report, two fixes.

## Open

| PR | |
|---|---|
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
