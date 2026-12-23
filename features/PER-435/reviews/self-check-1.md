## Notes for the gate

- The story file is named `01-ads-service.md` but covers the whole research ticket. This is cosmetic, since the pipeline names spec files after proposed tickets.
- The story says "`repo-tree` was not provided" and "Track: Quick", while the plan says the track is complex and the repo trees were available. This does not affect the HLD.
- Under AC-3 the HLD ends with the open-questions section, but follow-up tickets (§9) come between the recommendation and the questions. The recommendation is not the last section. The AC wording ("ends with one recommendation… and lists the open questions") is still satisfied.
- Several details are marked "verify in `<path>`" because files were cut off in the provided context: `chooseAd` fallback, `templates/product.html`, `validator/validator.go`, and whether `catalog` reloads or its health depends on a store. A person should confirm these before building.

VERDICT: PASS
