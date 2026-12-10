# record-anchor

An append-only log. Each line of `log.tsv` gives a UTC time, a step label, a commit id from another repository, and the sha256 of one file at that commit.

Lines are only ever added, one commit per line. The `main` branch refuses force pushes and deletion, so the order and content of past lines cannot be changed afterwards.

The log holds no data and no code.
