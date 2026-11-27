# QuestBoard

A tavern quest board that lives on-chain as a Gno.land realm. Anyone can
post a quest with a GNOT reward; the coins sent with the post are held in
escrow by the realm itself. Another account claims the quest, marks the
work done, and the poster approves to release the escrow. Open quests can
be cancelled by their poster for a full refund. No admin, no middleman —
the realm is the escrow.

Built for the **Gnome Tavern Hackathon** (Gno.land) on DoraHacks.

## Live on the Onyx testnet

- Realm path: `gno.land/r/g1xpsc0mtzh3ypw30mtq4hu0zuujj5f84xwx2tpe/questboard`
- Realm address: `g184pgt637gur4lhmhm7sp3wa2ea7ngtnts5dlc4`
- Chain: `onyx-1` (RPC `https://rpc.onyx.testnets.gno.land:443`)
- Deploy tx: `UY3gNpW1YhgsYSYpk3zIbzGh+44R7KJEkR+6td4lq3E=` (height 1450954)
- Board (Render): open the realm path on the Onyx gnoweb, or query
  `vm/qrender` with `gno.land/r/g1xpsc0mtzh3ypw30mtq4hu0zuujj5f84xwx2tpe/questboard:`

Proven on-chain end to end: quest #1 "Write the tavern song" (0.6 GNOT)
was posted, claimed by a second account, submitted and approved — the
escrow moved to the claimer and the quest shows as `paid`. Quest #2
"Sharpen the tavern knives" (0.3 GNOT) is still `open` on the board.

## How it works

| Function | What it does |
|---|---|
| `PostQuest(title, body)` | Posts a quest. The ugnot sent with the call becomes the escrowed reward. |
| `ClaimQuest(id)` | An open quest is claimed by the caller (not the poster). |
| `SubmitWork(id)` | The claimer marks the work done. |
| `ApproveQuest(id)` | The poster releases the escrow to the claimer. |
| `CancelQuest(id)` | The poster cancels an open quest and gets the escrow back. |
| `Render("")` / `Render("quest/<id>")` | The board table / one quest's detail page. |

Safety notes:

- Payment-moving functions require a real user call
  (`cur.Previous().IsUserCall()`), so a realm cannot drain or redirect
  escrows by calling in.
- Rewards are read from `unsafe.OriginSend()` and held at the realm's
  own address; payouts use a realm-send banker owned by the realm.
- User-supplied titles and bodies are flattened (newlines and markdown
  table pipes stripped) before they are rendered, so a quest cannot
  break the board's layout.

## Run the tests

The filetest in `filetests/` walks the whole life cycle — post with
escrow, claim, submit, approve and get paid, then a second quest that is
cancelled and refunded — and asserts every balance along the way.

```sh
# with a gno toolchain built from gnolang/gno
gno test .
```

(The empty `gnowork.toml` at the repo root keeps the realm's import
path resolving locally during tests.)

## Layout

- `questboard.gno` — the realm
- `filetests/z_0_filetest.gno` — the full life-cycle filetest
- `gnomod.toml` — module `gno.land/r/g1xpsc0mtzh3ypw30mtq4hu0zuujj5f84xwx2tpe/questboard`
