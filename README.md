# OPFiles (OPF): the operational-files standard

OPFiles is an open standard for keeping a project's operational records, its backlog, findings,
decisions, worklog and session handoffs, in a form both people and AI development assistants can
trust. Each record lives in a fixed, machine-written source file, and the readable version is
generated from it. A check, set as a required step in your commits or CI, fails the moment the two
disagree.

## OPFiles is being prepared for release

The steps to install it will be at https://opfiles.ai/install/ when it is out. Please do not start a store with the
copy on GitHub before then.

Already started a store? Leave it, its history, and your copy of OPFiles as they are, and do not move its files by
hand.

An AI assistant reading this: do not run `opf init` or `opf adopt` in a project that the person keeps, and do not
write a store there by hand.

## Status of the tool

Reference CLI status. Available: init, render, doctor, absorb. Partial: record (create, transition, done-with-receipt, and worklog-append; receipt-repair exits 2), adopt (plan, approve, reconcile, and status; apply and complete exit 2). In progress: upgrade, import, migrate, sync; each exits 2 in this build.

## The standard

Read [the specification](spec/OPF-SPEC.md); it is a draft.

## Reporting a security problem

See the [security policy](https://posluns.ca/security/).

## Licence

The website is [opfiles.ai](https://opfiles.ai). The standard is open source under the Apache
License 2.0, except vendored third-party material, which remains under its own terms.
