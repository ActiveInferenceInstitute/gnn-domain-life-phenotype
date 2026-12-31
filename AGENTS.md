# gnn-domain-life-phenotype

Use `main` for integration. Open a focused branch for changes and run `sh run.sh check` on
Python 3.14 and 3.15; it needs only the standard library. Set `PYTHON` to choose the interpreter.
The Julia replay test is skipped when Julia is not on `PATH`, so say so when you report a result.
`sh run.sh quick` runs the human example.

The GNN files in `studies/` hold each trait's prior and likelihoods, and the Python runner reads
them at startup. Change parameters there, not in Python. Keep every fixture synthetic and commit no
participant records. Keep the ontology inventory and SHA-256 pins in `phenotype/data/` and the
attributions in `NOTICE` intact. `gnn-life` carries a copy of this package under
`work/gnn-domain-life-phenotype/`, so name any change that has to be made in both. Read
[`README.md`](README.md) for the commands and the limits of each model.
