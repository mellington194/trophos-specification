# Naming and compatibility

Trophos is the current public name of the protocol previously published as
LACP (Lightweight Agentic Communication Protocol). Documentation v3.2, dated
27 November 2026, records this naming change. It introduces no protocol changes.

| Surface | Treatment |
|---|---|
| Repository and current citation | Use Trophos; include "formerly LACP" for continuity |
| Existing technical documents | LACP refers to the same protocol; original terminology is retained |
| JSON fields and headers | Retain `lacp_version`, `lacp_versions_supported`, `lacp_version_preferred` and `x-lacp-ver` |
| Protocol values | Retain existing `LACP/…` values, including the schema constant `LACP/1.2` |
| JSON Schemas | Unchanged, including titles and descriptions |
| Historical disclosure | Retain `LACP_Disclosure_Document.md`, its content and original publication dates; add a naming notice |
| Earlier releases and DOI records | Cite their original LACP titles, versions and identifiers |
| Licence | CC BY 4.0 terms and the existing patent exclusion remain unchanged |

Documentation versions do not set wire-protocol versions. This rename does not
resolve differences between version examples in the historical disclosure and
individual schemas. Implementations must follow the applicable schema and
negotiate supported versions as before.

Do not replace identifiers in messages solely to match the new public name.
Any future identifier migration needs a separate compatibility specification.

The current repository is
https://github.com/mellington194/trophos-specification.
The previous repository address was
https://github.com/mellington194/lacp-specification.
Existing links should be updated to the current address when their sources are
next maintained. Historical citations remain valid as historical citations.
