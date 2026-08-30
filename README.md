# Clink period/punctuation fix actions

Small Clink actions for accidental punctuation hits while typing.

- **Fix Period Spaces**: `word.period.word` → `word period word`; leaves decimals like `3.14` alone.
- **Fix Punctuation Spaces**: same, but also treats `word,word` as an accidental space hit. More aggressive; useful if comma gets hit too, risky if you intentionally write comma-without-space.

## Import

Publish this as a public GitHub repo, let the workflow create the `latest` release, then add `OWNER/REPO` in Clink → **General → Repositories**. Enable under **Tools → Custom Actions**.
