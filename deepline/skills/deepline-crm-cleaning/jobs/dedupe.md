# Find duplicates

**Input:** normalized records, account unit, source namespaces, identity evidence, and matching policy.

1. Find candidate pairs from supported identifiers, names with address context, aliases, and domains. Empty keys provide no evidence.
2. Compare identity evidence.
3. Keep people separate from their employment. Shared inboxes, phones, and employer domains do not prove identity.
4. Preserve email local-part meaning unless a verified domain rule permits normalization.
5. Decide: same entity, distinct entities, related entities, or unresolved.
6. Record supporting evidence and conflicts.
7. Check the whole proposed group. Hold groups with distinct identities, parent-child relationships, or incompatible account units. A chain of similar pairs does not remove a conflict.
8. Propose a canonical record and source-ID mapping.
9. Leave unsupported decisions in review.

**Output:** candidate pairs, decisions, groups, conflicts, mappings, and `dedupe` receipts. Apply the safety rule before any merge.

## Company candidates

Use `score-crm-company-candidates.play.ts` with canonical company records. It compares every pair in at most 1000 records. Exact normalized names and eligible shared domains retrieve review candidates directly. For other names, lexical similarity, shared tokens and generated acronyms retrieve candidates before Jev (`ai_evaluate`, model `typesafe-ai/jev`) judges name variants using supplied country, address and account grain. Unrelated pairs make no model call. No maintained alias or legal-suffix dictionary is required.

The default `name_similarity_threshold`, 0.88, applies to Jev's name-variant probability for retrieval. It does not establish entity identity or authorize merging. Jaro-Winkler scores remain diagnostic observations in the existing pair tuples. All candidates remain unresolved; omitted pairs remain unassessed.

Export `inventory`, `pair_groups`, `identity_judgments`, and `metadata`. Join pair indices to the inventory and decode flags with `metadata.pair_group_schema`. Each identity-judgment group contains `[right_record_index, name_variant_probability, basis]` tuples. Check legal identifiers, addresses, and dated relationships before deciding identity.

## Contact proposals

Compare approved work records by employer and verified work email. Flag possible duplicates for manual review. Do not merge on a shared mailbox or name alone.

**Complete when:** report candidate recall, decision precision and recall, group errors, and unresolved pair and record coverage separately. Accuracy claims need independent labels.
