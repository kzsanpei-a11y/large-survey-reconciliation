# Reconcile a Large Survey Before Delivery

## Freeze the counting rules

- Define each status label and each inclusion rule in writing before you count any row.

- Record whether a row counts as newly verified, inherited from an earlier edition, conditional, or unverified, and use that record for every later total.

- Ask the user to resolve an ambiguous label before delivery when the definition changes a total or a list membership.

## Reconcile every count and list

- Count the rows in the body of each file and compare that count with every summary total for the same file.

- Reconcile each prefecture or section file against the national summary and against the prior edition before you present a combined total.

- Stop and resolve any mismatch between a summary, a body, a section file, and an official master list before delivery, and name the source you treated as correct.

- Check the input list against the official master list for missing, duplicate, merged, and defunct entries, and record any entry that falls outside the survey scope.

## Separate inherited results from new verification

- Keep newly verified rows, inherited rows, and rows that still need re-verification in separate counts and separate list membership.

- Mark a row as verified only when this round confirmed it, and keep an inherited row marked as inherited even when it appears in a confirmed list.

- List a partially verified row in both the confirmed list and the re-verification list, and state exactly which field still needs checking.

## Verify delegated work and direct sources

- Read every delegated report in full before you report its results, and confirm that no report is still unread or only partly recovered.

- Treat a search snippet, an index excerpt, or a collapsed document column as unconfirmed, and check the direct original before you change a status.

- Keep an example table entry as unverified when the example wording does not establish the benefit, and do not read absence from an example as absence of the benefit.

- Flag any result that rests on a snippet, an excerpt, or a prior value instead of a direct check, and keep it out of the confirmed count until the direct check is done.

## Reconcile divergent batch rules before merging

- List each batch rule variant separately before you merge any batches.

- Count the rows affected by each variant and keep those rows out of the confirmed totals until the user chooses one rule.

- Ask the user to decide the single rule for the affected rows and record that decision with the batch names it covers.

- Apply the chosen rule to every affected row and recheck the merged totals after the change.

- Keep a row marked as undecided when the user has not yet chosen a rule and do not count it as confirmed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Deliver a short open mismatch list with the main delivery when a mismatch cannot be resolved without a user decision, and keep those rows out of the confirmed totals.

- Split a very large delivery into section deliveries, and reconcile each section before you merge it into the national total.
