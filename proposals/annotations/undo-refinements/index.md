---
title: Undo refinements (experimental annotation proposal)
---

> ⚠️ **Experimental proposal. Liable to change.** This builds on the
> [Undo and cost](../undo-cost/index.md) proposal and adds three optional facts
> to its `undo`. It is not part of the
> [`action-metadata`](../../../specification/draft/action-metadata.mdx) draft or
> any other extension. Field names, rules and placement may change or be dropped
> after review and implementation experience.

**Proposed by:** [@chinthave657](https://github.com/chinthave657) (Venkata
Ramanaiah Chintha), building on [@murthy-g](https://github.com/murthy-g)'s
[Undo and cost](../undo-cost/index.md) proposal.

## Summary

The [Undo and cost](../undo-cost/index.md) proposal says *whether* and *how* a
host can reverse a call. Three further facts change what a host should do, and
none of them can be expressed with it today:

- **Fidelity.** Some reversals put the affected state back exactly as it was
  (restoring a configuration checkpoint, a previous file version, a DNS record's
  old value). Others only offset the effect with a further action and leave
  traces behind (a cancellation after a booking, a refund after a charge, with
  any notices, fees or records of both actions). A host should not describe
  the second kind as "undo" in the same way as the first.
- **Per-call state.** Whether a particular call can be reversed, and until
  when, is often known only after the call: a booking can be cancelled until
  24 hours before departure, a change can be rolled back until the next
  scheduled sync. A static `windowSec` cannot say that. This answers the
  proposal's open question on whether some undos need conditions.
- **Default on inaction.** With an undo the host has to *request*, the change
  stays if nobody acts: the host crashes, the session ends, the user never sees
  the prompt, or the change itself cuts the agent off from the system it was
  changing (a firewall rule or route change that drops the management path).
  Network operators have handled this for decades with *confirm-or-revert*
  changes ([NETCONF confirmed commit, RFC 6241 §8.4](https://www.rfc-editor.org/rfc/rfc6241#section-8.4),
  and `commit confirmed` on common router platforms): the change is applied,
  and the device reverts it by itself unless it is confirmed within a timeout.

All fields below are optional. Rule numbers such as "rule 4 of `undo`" refer
to the `undo` rules of the [Undo and cost](../undo-cost/index.md) proposal.
The examples assume that proposal's likely home, the `action-metadata`
extension key.

## Proposed shape

```jsonc
{
  "name": "apply_interface_acl",
  "annotations": {
    "destructiveHint": true,
    "io.modelcontextprotocol/action-metadata": {
      "outcome": "consequential",
      "undo": {
        "mode": "unless-confirmed",   // on-request (default) | unless-confirmed
        "fidelity": "restore",        // restore | compensate
        "windowSec": 300,             // revert deadline for unless-confirmed
        "tool": "cancel_change",      // optional early revert
        "argumentsFrom": { "change_id": "/changeId" },
        "confirm": {
          "tool": "confirm_change",
          "argumentsFrom": { "change_id": "/changeId" }
        }
      }
    }
  }
}
```

| Field | Meaning |
| :--- | :--- |
| `undo.fidelity` | `restore`: a successful undo returns the state this call changed to its value immediately before the call. `compensate`: the undo is a further action that offsets the effect; some consequences of the original call remain. Absent means unknown, and hosts treat it as `compensate`. |
| `undo.mode` | `on-request` (default): the effect stays unless someone calls `undo.tool`. `unless-confirmed`: the server reverts the effect by itself at the deadline unless `undo.confirm.tool` is called successfully first. |
| `undo.confirm.tool` | Required when `mode` is `unless-confirmed`. Name of a tool on the same server whose successful call keeps the effect, so the server no longer reverts it at the deadline. Whether the kept effect can still be reversed later is declared on the confirm tool's own action metadata. |
| `undo.confirm.argumentsFrom` | Same form and rules as `undo.argumentsFrom`, for `undo.confirm.tool`. |

### Fidelity

1. Hosts MUST NOT present an undo as restoring the previous state unless
   `fidelity` is `restore`. For `compensate` or an absent value, hosts SHOULD
   describe the undo as the counter-action it is (for example "can be
   cancelled until 09:30") rather than as "undo".
2. Hosts that relax confirmation under rule 4 of `undo` SHOULD require
   `fidelity: restore` before doing so for tools whose effect reaches people
   outside the user's own systems, because a `compensate` undo cannot recall
   what those people have already seen or done.
3. A `restore` undo puts back only what this call changed. When state that the
   call changed has since been changed by someone else, servers SHOULD fail the
   undo call with an error rather than overwrite the later change, and SHOULD
   mark that error result with `"undoOutcome": "conflict"` under the extension
   key in the result's `_meta`. Hosts SHOULD NOT treat a failure marked
   `conflict` as evidence against the declaration under rule 5 of `undo`; they
   SHOULD tell the user that the undo was refused because the state has changed
   since.

### Per-call state

A server MAY report, for one specific call, whether and until when that call
can be reversed, under the extension key in the `CallToolResult`'s `_meta`:

```jsonc
{
  "structuredContent": { "bookingId": "BK-0018" },
  "_meta": {
    "io.modelcontextprotocol/action-metadata": {
      "undo": {
        "available": true,
        "notAfter": "2026-12-14T09:30:00Z",
        "arguments": { "booking_id": "BK-0018" }
      }
    }
  }
}
```

| Field | Meaning |
| :--- | :--- |
| `undo.available` | Required in this object. Whether this call's effect can be reversed through the tool's declared `undo`. |
| `undo.notAfter` | An [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) instant after which the undo is not expected to succeed. For `mode: unless-confirmed`, the instant at which the server will revert the effect unless it has been confirmed. Replaces `windowSec` for this call. |
| `undo.arguments` | The exact arguments for `undo.tool` for this call. Replaces `argumentsFrom` for this call. |
| `undo.confirmArguments` | The exact arguments for `undo.confirm.tool` for this call. Replaces `undo.confirm.argumentsFrom` for this call. |

4. Per-call state is response-level: it is not part of the tool definition and
   does not trigger `tools/list_changed`.
5. Per-call state refines a static declaration and never creates one. Hosts
   MUST ignore it for a tool that declares no `undo`, and MUST ignore
   `available: true` for a tool whose `outcome` is not `consequential`.
6. When `available` is `false`, hosts MUST NOT offer the undo for that call.
   A host that ran the call without confirmation because of the static `undo`
   MUST tell the user promptly that this particular effect could not be made
   reversible.
7. A server can express a conditional window ("until 24 hours before
   departure") by computing `notAfter` for each call. Hosts SHOULD stop
   offering the undo shortly before `notAfter` to allow for clock skew and
   latency.
8. Hosts MUST validate `arguments` and `confirmArguments` against the target
   tool's `inputSchema`, as for arguments built from `argumentsFrom`.

### Confirm-or-revert (`mode: unless-confirmed`)

With `on-request`, a lost prompt or a lost host leaves the change in place.
With `unless-confirmed`, the same failures take the change away. The approval
moves from before the call to after it, where the user, or the host's policy,
can look at what the change actually did before keeping it.

9. A tool that declares `mode: unless-confirmed` MUST declare
   `undo.confirm.tool`, naming a tool in the same server's `tools/list`, and
   MUST give a deadline, through `windowSec` or through per-call `notAfter`.
   Hosts MUST treat a declaration that lacks either as `on-request`.
10. The server MUST revert the effect, with the declared `fidelity`, if no call
    to `undo.confirm.tool` for that change has succeeded by the deadline. The
    deadline does not depend on the MCP session: the revert happens whether or
    not the session that made the change still exists. (NETCONF also reverts
    when the session closes; MCP sessions can be short-lived or absent, so the
    deadline is the only trigger here.) A host that finds an unconfirmed change
    still in place after the deadline SHOULD stop relying on the tool's `undo`
    claim, as for a failed undo under rule 5 of `undo`.
11. Hosts MUST NOT call `undo.confirm.tool` only because the original call
    succeeded. Hosts SHOULD apply to the confirm call the approval that the
    original call would have needed without this proposal: the user's
    confirmation, or the host policy's own check of the outcome. A model
    calling the confirm tool on its own is not that approval.
12. Before such a call, hosts SHOULD tell the user that the change will be
    undone automatically unless it is kept by the deadline, and after it SHOULD
    show the deadline and a way to keep the change.
13. If the call to `undo.confirm.tool` fails, hosts SHOULD tell the user that
    the change is still due to revert at the deadline.
14. `undo.tool`, when declared alongside `mode: unless-confirmed`, reverts the
    change before the deadline (like NETCONF `<cancel-commit>`). Its rules are
    those of on-request undo.
15. A host that relaxes confirmation under rule 4 of `undo` SHOULD prefer tools
    that declare `mode: unless-confirmed`, because their failure mode is the
    previous state rather than an unreviewed change.

## Reference implementation

A dependency-free prototype server and host policy, with tests for each of
rules 1 to 15 (link to be added when published).

## Open questions

- Whether a host should be able to extend an `unless-confirmed` deadline
  (NETCONF allows a follow-up confirmed commit), or whether a new deadline
  should always mean a new confirm call.
- Whether `restore` needs a way to say which state it covers (one record, one
  device, a whole configuration), since "the state this call changed" can be
  hard for a host to show.
- How `unless-confirmed` combines with long-running calls, where the effect
  may only exist after the call result arrives.
- Whether these fields should merge into the [Undo and cost](../undo-cost/index.md)
  proposal or stay a separate proposal.

## Changelog

| Date       | Change |
| ---------- | ------ |
| 2026-12-11 | First drafted as additions to `undo` in `action-metadata` (`undo.fidelity`, per-call `undo` state in `CallToolResult._meta`, `undo.mode: unless-confirmed` with `undo.confirm`). |
| 2026-12-18 | Recast as its own experimental annotation proposal under `proposals/annotations/undo-refinements/`, following the new `proposals/` layout. |
