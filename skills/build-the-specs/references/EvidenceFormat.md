# Evidence format

Read this file before writing the first evidence block for a spec. One block per unit, plus a spec summary at handoff.

```text
Spec:        <spec name>
Unit:        <unit name>
Acceptance:  <the acceptance statement>

Red:         <command> / exit <code> / <failure line>
Green:       <command> / exit <code> / <result line>
Gate:        <exact command> / exit <code> / <exact result line>
First fail:  <file:line of first failure, or n/a>
Commit:      HEAD (staged with this unit) | <subject>
Scope:       <files changed>
Not covered: <what this unit leaves unproven>
```

The evidence block is committed with its unit.

The summary and diff range belong to the handoff report, written after the last commit:

```text
Units:       <complete>/<total> complete, <n> blocked
Diff range:  <first commit>..<last commit>
Checkout:    <branch or tag at handoff>
Platform:    <OS and runtime version>
Elapsed:     <total wall time for the spec>
```
