# Vault Maintenance and Delivery

Blog Brain is the durable editorial record for MyBlogs. Keep the working guides and index in English, preserve original-language evidence, and use the language of the user’s prompt for reader-facing outputs unless explicitly overridden, as defined in [[Guides/Language and Communication]].

## Change the vault

1. Read the repository instructions and check the working tree and staged changes. Identify file owners before editing. Preserve notes from other chats and assign unique files for parallel research.
2. Put verified findings in `Research/`. Record the author or organization, source URL, specific finding, access date, limitations and where the finding applies. Keep claims, assumptions and open questions distinct. Retain useful original links in English counterparts.
3. Update the relevant guide and link the note from the [[Research/Research Index]]. Keep article work in `Articles/`, stable templates in `Templates/`, and Studio observations in `Studio/`. See the [[Studio/Studio Article Schema]] for the evidence boundaries and [[Guides/AgenticOS Integration]] for the local setup.
4. Add an entry to [[Guides/Maintenance Log]] each round with the changed notes, verification, deferred work and next step. Keep Studio test metadata to field names, public paths and the minimum record identifiers needed for schema evidence.

Before committing a moved or new note, follow [[Guides/Obsidian Navigation|the graph and link review]] and check the affected source relationships.

## Research in Google Chrome

Use Google Chrome for web research and direct source verification. Include this requirement in every research chat brief. If Chrome access is unavailable, report the limitation and mark affected findings as awaiting Chrome verification. Record the source URL and observation date in the research note.

## Review and deliver

At the end of completed research rounds, automatically commit the reviewed task-specific changes under `blog-brain/` and normally push to the repository's configured upstream. Review both tracked and new files, every staged path and the staged content. Exclude secrets, tickets, runtime configuration, unrelated edits, generated local workspace state, and unrelated media. Leave pre-existing staged work alone.

Check local links and reread added source URLs. Verify the configured remote and branch before publishing Git changes. If the remote has independent history or rejects the push, preserve it, investigate, and record the actual result. Never force push. After a successful push, compare the local commit with the advertised upstream branch tip. Record pending next steps without starting Studio or AgenticOS workflow operations.
