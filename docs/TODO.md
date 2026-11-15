# TODO

## `print()` can't say whether the label actually printed

`src/printJob.ts:printRaster` reads the 32-byte reply to the job stream's early status request and
closes the transport; that reply comes before the printer has fed any tape, so it is not a
completion acknowledgment. `src/printer.ts:createBrotherPrinter`'s `print()` returns only that
`PrinterStatus`, so a consumer can't tell "bytes accepted" from "label finished" from "outcome
unknown" (lbx-editor's "Print sent, status unclear" toast is built on this). The fix is a submission
result plus a completion signal the protocol actually supports, with an explicit unknown outcome,
and never an automatic retry of an ambiguous print. The status reply carries a status type (byte 18)
and phase (bytes 19 to 21) that obwat leaves raw; whether the printer sends later replies that use
them to report completion is untested. Needs a printer to verify against: see `docs/hardware/pt-p710bt.md`. (filed
2026-11-15 from automated review)
