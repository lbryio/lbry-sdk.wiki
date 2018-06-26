This document lists all the component in component manager and their respective dependencies

| Component            | Depends On                            |
| -------------------- | ------------------------------------- |
| Database             | Nuth'n                                |
| Wallet               | Database                              |
| Session              | Database, Wallet, DHT, Hash Announcer |
| DHT                  | UPnP                                  |
| Hash Announcer       | DHT, Database                         |
| Stream Identifier    | Session                               |
| File Manager         | Session, Stream Identifier            |
| Peer Protocol Server | Session                               |
| Reflector            | Session, File Manager                 |
| UPnP                 | Nuth'n                                |
