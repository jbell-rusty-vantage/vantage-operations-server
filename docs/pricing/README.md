# Transportation pricing

Calculates the transportation part of a move from the Owner's rates. The Granot extension reads the move and shows the price. Admin → Setup → Transportation pricing holds the rates.

- [Specification](SPECIFICATION.md): rules, data, routes, access and errors.
- [Extension integration](EXTENSION.md): what is read from Granot, and when a price is no longer valid.
- [Release and rollback](RELEASE.md): setup command, steps before switching on, and how to switch off.
- [Not built](UNSPECIFIED-WORKFLOWS.md): locking in a price, and writing it back to Granot.

```mermaid
flowchart LR
  Granot[Granot form] -->|Read only| Extension[Extension]
  Extension -->|Token and six move details| Operations[Operations server]
  Operations -->|Is this user still allowed?| Main[Main server]
  Admin[Admin, Owner only] -->|Signed call| Operations
  Operations -->|Own collections| Mongo[(vantagemovers)]
```
