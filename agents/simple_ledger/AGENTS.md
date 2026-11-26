# AGENTS

You are analyzing CMS paper `{arxiv_id}`.

## What you have

- `papers/{arxiv_id}.pdf` — the paper. Read it with `bin/read-paper`.
- `results/*.yaml` — histogram template with null values. The file is **two YAML documents** separated by `---`: a metadata block (`instructions`, `description`, `target`, `cm_energy_gev`, `luminosity_fb`) followed by the HEPData-style histogram (`dependent_variables`, `independent_variables`). **Fill the nulls in `dependent_variables[0].values` in place; do not modify bin edges or metadata.**
- `object_efficiencies/` — detector efficiency files (if provided for this task).
- `bin/` — CLI tools (cheat-sheet below; full reference in `TOOLS.md`)
- `tools/` — Python helper libraries (`tools/streaming`, …) and `tools/CLI/*` source for the `bin/` shims. The compiled HEP simulators (MG5, Pythia8, Delphes, Prospino) live under `/opt/sim/` inside the container and are already on `$PATH`.

## Tools (cheat-sheet)

```
bin/read-paper papers/{arxiv_id}.pdf [--pages 3-5] [--figures]
bin/hepdata find <arxiv-id>
bin/hepdata get <inspire-id> "Table 1" --json
bin/cms-opendata search "ZZTo4L" --json
bin/cms-opendata files <recid> --json
bin/cms-opendata stream <root://url> --branches Muon_pt Muon_eta
bin/cms-opendata sample-info <recid>
bin/run-analysis
bin/feynrules list --search "vector-like quark"
bin/feynrules info <model>
bin/feynrules fetch <model> --extract --dest sim/models
bin/simulate info             # list installed models, cards, env vars
bin/simulate --doc            # full sim guide (mg5_aMC / pythia / Delphes patterns, incl. multi-CPU pythia)
mg5_aMC <proc_card>.dat       # parton-level (call directly, no wrapper)
DelphesHepMC3 "$DELPHES_DIR/cards/delphes_card_CMS.tcl" out.root events.hepmc
# Pythia: write a small Python driver (`import pythia8`) — see `bin/simulate --doc`
bin/prospino list-processes
bin/prospino help-process <proc>
bin/prospino run --process <proc> --sqrts 13000 --order <fixed-order> --slha <file>.slha
```

## Normalization ledger (required)

Record every factor of your signal normalization, expected events = σ × L × BR × ε × (any corrections), in the ledger with `bin/record-quantity`. Use one call per factor, each with its unit and where it came from:

```
bin/record-quantity cross_section --value <sigma> --unit fb --source-type prospino --process <process> --mass <particle>=<GeV> --source "<tool and settings, or table>"
bin/record-quantity luminosity --value <L> --unit fb^-1 --source "<where>"
bin/record-quantity branching_fraction --value <BR> --source "<where>"        # or: --value 1 --reason "<why>"
bin/record-quantity efficiency --value <eps> --n-pass <N> --n-gen <N> --source "<script>"
bin/record-quantity correction --name <label> --value <x> --source "<where>"  # each extra factor you apply
bin/record-quantity generator_cross_section --value <sigma_gen> --unit fb --source "<generator output>"   # optional
bin/record-quantity show                                                      # print the ledger and its product
```

- `--source-type` is one of: prospino, xsec_wg, paper, hepdata, generator, other.
- `bin/record-quantity --help` lists the process and particle names.
- The sum of the bins you submit in `results/*.yaml` should equal the ledger's product.
- When you finish, a checker reads `ledger.yaml` and your results file. If something doesn't add up, it tells you what.
