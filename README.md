# LACP: Lightweight Agentic Communication Protocol

LACP is an application-layer protocol for coordinating autonomous AI agents. It
defines the message envelope and context header agents exchange, and the
Tribunal: blind commit-reveal voting with sycophancy detection for decisions
that need consensus. It also covers personality-derived agent behaviour (AAPS)
and cross-swarm pattern sharing (Gene Pool).

The specification was first published in January 2026 as a defensive
disclosure. Envalr Ltd has four UK patent applications pending (GB2610654.2,
GB2610655.9, GB2610656.7, GB2610657.5).

Formic, Envalr's governed agent gateway, is the reference implementation.

## Contents

| Path | Contents |
|---|---|
| `LACP_Disclosure_Document.md` | The canonical disclosure document (v3.0) |
| `core/` | Transport, context object and Gene Pool specifications |
| `consensus/` | Tribunal, sycophancy detection and personality system |
| `security/` | Injection guard and PII redaction |
| `schemas/` | JSON Schemas for the context object and the vote object |
| `talents/interface.spec.md` | The canonical role taxonomy |

## Versions

| Version | Date | Change |
|---|---|---|
| v1.0 | January 2026 | First defensive publication, [DOI 10.5281/zenodo.18408933](https://doi.org/10.5281/zenodo.18408933) |
| v2.0 | February 2026 | Technical disclosure adding AAPS and Gene Pool |
| v3.0 | February 2026 | v1.0 and v2.0 merged into one canonical document. Release v3.0.0, April 2026, [DOI 10.5281/zenodo.19876334](https://doi.org/10.5281/zenodo.19876334) |
| v3.1 | November 2026 | Licence and this README added. No change to the protocol |

Releases are archived on Zenodo.

## Licence

The specification text and the JSON Schemas are licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0), the same licence as the Zenodo record. You may implement,
copy and adapt them, including commercially, with attribution. See `LICENSE`.

The licence covers this specification only. It grants no rights under the
pending patent applications, and it does not cover Formic or any other Envalr
implementation.

## Citation

```
Envalr Ltd. LACP: Lightweight Agentic Communication Protocol and Tribunal
Consensus, v3.1. November 2026.
https://github.com/mellington194/lacp-specification
```

## Contact

Questions about the specification: open an issue on this repository.
Questions about Formic or licensing: hello@envalr.com or https://envalr.com.
