# Architecture

## Why look at Taproot for HNS at all

Bitcoin's Taproot upgrade (BIP340/341/342) solved a specific problem: most
spends are the "boring" cooperative case (single signer, or a cooperative
multisig collapsed via MuSig), but a UTXO's script often has to account for
uncommon cases too (timelocked recovery, multisig fallback, escrow). Before
Taproot, every one of those conditions had to be visible in the scriptPubKey
or witness, whether or not it was ever used — a privacy leak and a fee cost.
Taproot's fix: commit to *all* the conditions in a Merkle tree, but only
reveal the branch actually used. The common case (key path) reveals nothing
extra at all — it looks like a single-sig spend no matter how complex the
underlying policy is.

HNS name ownership has the same shape. A name's controlling output changes
hands via routine covenant transitions (`TRANSFER` → `FINALIZE`, `UPDATE`,
`RENEW`) that ideally look identical on-chain and cost the minimum, but an
owner may reasonably want:

- a **timelocked fallback** claim path (e.g. "if this key is inactive for
  90 days, a backup key can reclaim the name"),
- a **registrar- or guardian-cosigned recovery** path for lost-key scenarios,
  without giving that cosigner day-to-day control,
- an **emergency revoke** path distinct from the owner's normal key.

Today, doing any of this on HNS means either not doing it, or building it
as an out-of-band custody arrangement that isn't enforced by the chain at
all. A MAST-wrapped output makes those conditions chain-enforced *and*
invisible until invoked.

## What this repo implements vs. what a real deployment needs

| Piece | Status here | What's needed for real deployment |
|---|---|---|
| Schnorr sign/verify (BIP340) | Implemented, tested | Same math; hsd/consensus would need script-interpreter support for a new sighash + verification opcode |
| MAST tree + control blocks | Implemented, tested | Same construction; needs a canonical serialization matching whatever HNS opcodes encode leaf scripts |
| Key tweaking (BIP341-style) | Implemented, tested | Same; the open design question is whether HNS wants BIP341's exact tweak formula or a variant tied to covenant type |
| Witness-v1 address encoding | Implemented (Bech32m) | HNS would need to reserve a witness version + update hsd's address parser |
| Recovery leaf scripts (`simple_timelock_script`, `multisig_recovery_script`) | Placeholder byte encodings | Real hsd opcode sequences (CSV-equivalent, multisig `CHECKMULTISIG`-equivalent) once/if consensus support exists |
| Covenant transition enforcement | Not touched | This repo only wraps the *output key*; covenant validity (is this actually a legal TRANSFER given the current name state) stays exactly as hsd already enforces it — this is additive, not a replacement |

## Open questions for anyone taking this further

1. **Soft fork vs. sidechain vs. off-chain custody layer.** Changing hsd's
   consensus rules to recognize a new witness version is a real soft fork;
   worth weighing against building this as a custody convention on top of
   existing multisig-style covenant scripts instead.
2. **Sighash design.** BIP341 introduced a new sighash algorithm alongside
   Schnorr. HNS's existing sighash would need review for whether it already
   composes safely with Schnorr signing or needs its own update.
3. **Fee/weight accounting.** Part of Taproot's appeal on Bitcoin is
   witness discount weighting. HNS's fee model would need an equivalent
   story for this to actually be cheaper than the status quo, not just more
   private.
4. **Leaf script language.** This repo's placeholder leaf scripts
   (`CSV`-prefixed timelock, `MULTI`-prefixed multisig) are stand-ins. A
   real proposal needs actual opcode sequences hsd's script interpreter
   can execute.

None of this is a promise that HNS will or should adopt Taproot — it's a
working sketch of what the primitives look like if it did, so the trade-offs
above can be discussed concretely instead of abstractly.
