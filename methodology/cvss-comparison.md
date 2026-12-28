# CVSS Comparison Boundary

**Date:** 2026-12-28
**Purpose:** Define how publisher-reported CVSS appears beside indicative ERS.
**Status:** Review candidate

CVSS describes an individual vulnerability as its scorer published it. Indicative ERS describes a specified AI deployment under normalized assurance and an unknown-input interval. The numbers are not converted, averaged, or directly ranked. Scored cases require the component and failure path to lie inside the assessed boundary. An unscored record can retain the component's published CVSS without assigning an AI deployment boundary or ERS.

Each CVSS entry retains the publisher's CVE or non-CVE identifier, version, numeric score, vector, metric group, severity, scorer, source URL, retrieval date, component, and scope explanation to the extent actually published. Explicit null metadata with a source note is preserved. A case with no CVSS field has no recorded review; `no-published-match` is a reviewed absence; neither means zero. Unscored entries remain component evidence, without an ERS comparison.
