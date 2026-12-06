# xmip-core-transport-oracle

Oracle Database transport: a Receive Location runs a query and each row is one
Stream; a Send Location inserts a Stream as one row. Its wire is this crate's
own and not yet Oracle's, so it reaches only the far end it carries, never a
real Oracle listener (see *Not built yet*). A technology of
[xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).
Oracle is a transport here and nothing more: no Storage server speaks it, and
nothing of it is in the foundation (the owner, 2026-10-14).

The transport is every SQL technology's, `transport::sql::SqlTransport`, over
this crate's `Oracle` wire: its name and scheme, its settings — `service` in
place of a database — the Oracle dialect, the commit after every statement,
and the wire below, both halves, which stays here (`accept_one` serves the far
end).

## What it speaks

A session goes as Oracle Net goes: a TNS (Transparent Network Substrate)
connect naming the service and its accept (`tns.rs`), then, inside data
packets, the order of the two-task common layer (TTC, `ttc.rs`) — a protocol
exchange, a data-type exchange, a challenge and its answer, a statement
executed and its rows fetched, a logoff. A message over one packet is cut into
as many as it takes and joined whole, up to `net::MAX_BODY`.

## Rows and the payload column

The SQL it writes and its far end reads — `"…"` identifiers, `'…'` literals
with the quote doubled, `HEXTORAW('…')`, the one INSERT with its table and
column always quoted identifiers so a target can name nothing but them, and a
statement's verb — is Oracle's as `xmip-core-library-sql` writes it
(`sql::ORACLE`), the one SQL in the estate. A quoted identifier keeps its case,
so a target names a table as the dictionary stores it: `INBOX/PAYLOAD` for one
created unquoted.

Where a send target puts its row —
`oracle://host:port/<service>/<table>/<column>`,
`host:port/<service>/<table>/<column>` or `<table>/<column>` — is
`xmip-core-transport`'s `sql` module; this crate hands it its scheme, `oracle`.

The payload column holds bytes unless the Location declares otherwise
(ADR-0038: a payload is bytes). `column = "binary"`, the default, writes every
Stream as `HEXTORAW('…')` and reads a value back only as bare hex, so a binary
column's receive query spells it out: `SELECT id, RAWTOHEX(payload) FROM inbox`.
`column = "text"` decodes the Stream strictly in its `encoding` and encodes a
value read back to that form. A Stream or a value that is not its declared form
is refused, never repaired; so is a row value that is not UTF-8. The two
settings and the rule are `xmip-core-transport`'s `sql` module, shared by every
SQL transport.

A Location's receive runs its query and returns at once (`Waiting::Polled`):
after a receive that found nothing, the runtime waits its poll interval.

## Acknowledgement

`accept` is every SQL technology's (`transport::sql::accept`):
[xmip-core-transport](https://github.com/xmip-io/xmip-core-transport)'s
README. On Oracle it is a statement — `DELETE FROM inbox WHERE id = :1`, an
`UPDATE` of a status column — with the row's name in place of `:1`, written as
Oracle's string literal; it runs on the session kept for the server and
service, and is committed.

A Send Location inserts on a session logged in once per server and service and
kept (`transport::Pool`), and commits each insert. A Receive Location runs its
query on a session kept the same way, replaced where the listener closed it.

## Security

- **The wire.** In the clear on receive and on send.
- **What it presents.** A login (`Configured::FRAMES`, `Login`, through `transport::sql` as every SQL technology's): the Location's own `secret`, a password, beside its `user` setting, or a Party's `password` identity for the user that identity names (ADR-0019 clause 3), read at each login. The answer to the challenge is a keyed mix of the password (`ttc::verifier`) that only this crate's own far end checks.
- **Not spoken yet.** Oracle's own login, O5LOGON with the 11g verifier (SHA-1) or the 12c verifier (PBKDF2 over SHA-512), and TCPS, Oracle Net over TLS (Transport Layer Security), which will be `xmip-core-library-tls`'s (ADR-0033; open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme `oracle`, which the wire hands `transport::sql`'s `Configured`; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). Every setting but `service` is what every SQL Location declares (`transport::sql`); `service` is `declaration::SERVICE`, which the wire names its database by.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `service` | both | required | the Oracle service connected for |
| `user` | both | required | the user logged in as |
| `query` | receive | `SELECT id, payload FROM inbox ORDER BY id` | the query a receive runs |
| `accept` | receive | optional | the statement run once a row's cycle accepted it |
| `column` | both | `binary` | whether the payload column holds bytes or text |
| `encoding` | both | `utf-8` | the Unicode form of a text column's Stream |
| `timeout` | both | optional | how long a server stopping mid-answer is waited on |

## Not built yet

- Oracle's own TTC bodies: its function codes and capability negotiation. A real Oracle listener refuses this client, and an Oracle client refuses this far end (open problem 308).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
