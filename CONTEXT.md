# Development Environment

This repository defines the tools and configuration intended for repeatable use
across the owner's development computers.

## Language

**Trial-only tool**:
A tool added for evaluation but without an ongoing real-world use.
_Avoid_: Maybe-useful tool, experimental dependency

**Workflow tool**:
A tool that supports a concrete recurring workflow, even when used infrequently.
_Avoid_: Frequently used tool, essential tool

**Compatibility tool**:
A non-primary tool retained because a required integration is unavailable in
the primary tool.
_Avoid_: Backup tool, alternative tool

**Redundant tool**:
A tool whose real use is already covered by an installed system or workflow tool.
_Avoid_: Alternative tool, backup tool

**Retiring tool**:
A tool removed from future provisioning while its existing data or workflow is
still being migrated elsewhere.
_Avoid_: Deleted tool, unused tool

**Agent instructions**:
Repository-owned guidance that keeps agent behavior consistent across development
computers.
_Avoid_: Local agent settings, personal prompt
