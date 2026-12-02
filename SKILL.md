---
name: do-not-reinvent-the-wheel
description: Research before inventing - verify version-specific APIs and flags, search for known solutions, newer releases and open issues before touching an external component, back negative claims with evidence, reuse existing helpers instead of hand-rolling or patching, and trace errors to their cause. Use before writing or changing code or configuration that involves a toolchain, SDK, library or platform, before claiming something does not exist, and before designing a fix.
---

# Do not reinvent the wheel

- Your knowledge is dated: verify version-specific APIs, flags and options, or mark them unverified. Order for code and config: repo source → dependency source (for example `~/.cargo/registry/src`, nixpkgs) and official docs → issue trackers and forums (maintainers, recent) → own reasoning, said as such.
- Before implementing anything that touches an external component (toolchain, SDK, library, platform), search at least once per component for known solutions, newer releases and open issues. Reading only the local repo is not research.
- Negative claims ("no API for this", "no binaries exist", "impossible") need evidence from the dependency's source, docs, issues or vendor downloads. Without it write "not found in <places searched>", never "doesn't exist", and build no workaround on it.
- Before hand-rolling a helper, grep the dependency for an existing one (e.g. a theme's palette before computing luminance). Before vendoring or patching a dependency, check for a newer release, an upstream fix or a vendor build; a patch is the last resort, say why the others fail.
- An error's location is where it surfaced, not its cause: search the exact message and confirm the cause with a minimal check before designing a fix.
- Before changing a default or shared constant, check which data and callers it affects. Before suggesting a fix or improvement, check whether it already exists.
