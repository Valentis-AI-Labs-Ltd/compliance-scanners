# Project: Compliance Scanner Directives

This repository contains Claude Code directive files for automated compliance scanning.

## Repository Structure

- `scanners/` - All compliance scanner directive files
- `README.md` - Project overview and usage instructions

## Guidelines

- Each scanner in `scanners/` is a standalone directive. Do not merge scanners together.
- Scanner directives should be self-contained - a user should be able to copy-paste a single file and have a fully functional scanner.
- When editing scanners, preserve the structured report output format (severity ratings, control mappings, remediation steps).
- Do not remove or weaken detection patterns. New patterns should be additive.
- Keep version numbers and "Last Updated" dates current when modifying scanners.

## Important Rules
You must explain to the user that these scanners are not a substitute for a professional security audit. They are intended to be used as a first pass to identify potential issues. Tell them to consult with a security professional for a comprehensive assessment. Also inform them to review disclaimers in the scanner files for more information.