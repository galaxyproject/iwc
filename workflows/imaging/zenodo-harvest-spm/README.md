# Zenodo harvest for SPM data

Turns openly licensed scanning probe microscopy (SPM) datasets on [Zenodo](https://zenodo.org) into
[NeXus](https://www.nexusformat.org) files and [NOMAD](https://nomad-lab.eu) project zips that link back
to the Zenodo DOI.

The workflow is started by the `zenodo_harvest` Action of
[nomad-eosc-galaxy-actions](https://github.com/FAIRmat-NFDI/nomad-eosc-galaxy-actions), which decides
what to harvest and creates the NOMAD projects from the outputs. The workflow itself writes nothing to NOMAD.

## Steps

1. **Download**: downloads the files of the work list from Zenodo, checks their MD5 and unzips archives safely.
2. **ELN files**: the ELN rules and LLM instructions of pynxtools-spm (once per run).
3. **Raw file header**: reads the header of each raw file.
4. **Technique detection**: an LLM ([LLM Hub](https://github.com/bgruening/galaxytools/tree/master/tools/llm_hub)) names the technique; only answers with a quote found in the dataset are kept.
5. **ELN**: builds the ELN from rules, then lets the LLM fill empty fields, again only with quoted values.
6. **Convert**: converts each raw file to NeXus with [pynxtools-spm](https://github.com/FAIRmat-NFDI/pynxtools-spm).
7. **Report**: lists the result of every file and packs one NOMAD project zip per Zenodo record.

Steps 3 to 6 run once per raw file. A failed job of one file does not stop the run: the file is reported as failed.

## Inputs

| Input | Content |
|---|---|
| `work list` | `work_list.json`: the Zenodo records and files to process |
| `prefetched files` (optional) | Files already in Galaxy, used instead of downloading; element identifier = Zenodo file name |
| `use llm` (default `true`) | Let the LLM fill empty ELN fields. With `false`, only the rules are used |
| `llm model` | LLM Hub multimodal model |
| `eln rules`, `eln instructions` (optional) | Replace pynxtools-spm's `eln_rules.yaml` and `eln_instructions.md` |

## Main outputs

| Output | Content |
|---|---|
| `manifest` | Every archive and file, with its role and what happened to it |
| `results` | Conversion status per raw file |
| `projects` | One NOMAD project zip per Zenodo record |
| `logs`, `summary` | A log per record and an HTML summary |

The tests run with `use llm: false`, so they need no LLM server.
