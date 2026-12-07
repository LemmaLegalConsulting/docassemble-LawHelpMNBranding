# docassemble.LawHelpMNBranding

LawHelpMN logo, Bootstrap theme, and favicon assets by Amanda Sauber.

## Use in AssemblyLine interviews

Install this package from https://github.com/LemmaLegalConsulting/docassemble-LawHelpMNBranding on your Docassemble server, then include the theme after AssemblyLine:

```yaml
---
include:
- docassemble.AssemblyLine:assembly_line.yml
- docassemble.LawHelpMNBranding:theme.yml
```

The include sets the Bootstrap theme, `al_logo`, and the LawHelpMN organization title and homepage. Remove interview-level overrides for those values to use the shared defaults. Assets are served from this package; consuming interviews do not need copies.

The include also loads choice-control spacing for Docassemble 1.10.18. The newer pseudo-element icons stay within the reserved label gutter instead of inheriting the theme's larger button padding. Older Labelauty controls retain their existing span-based icons; the rule does not change checkbox/radio semantics or acceptance requirements. The full ForeclosureSalePostponement interview suite and separate midnight/resume tests passed locally on Docassemble 1.10.7 with AssemblyLine 4.9.0 and Docassemble 1.10.18 with AssemblyLine 4.10.0. Shared-theme-only layout checks also passed for checkbox/radio states, desktop/mobile widths, enlarged display, and keyboard use on both runtimes. Other runtime combinations still need verification.

Favicon files are available for server configuration; the include does not change server-wide favicon settings.

## Remotes

`origin`: https://github.com/LemmaLegalConsulting/docassemble-LawHelpMNBranding

`upstream`: https://github.com/AmandaSauber/docassemble-LawHelpMNBranding

## Author

Amanda Sauber, alsauber@mnlegalservices.org
