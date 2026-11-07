# Season rule documents

Each season has its own optional **Rulebook URL** and **Racing Etiquette URL**. Archived season pages keep that season's links. General community links are separate.

1. Open **All seasons**, edit the season and choose **Rule documents**.
2. Enter one or both absolute HTTPS URLs. Published Google documents and public PDFs work as links. Leave either field blank to omit it.
3. **Save** stores the links with the season details. Invalid URLs produce an error beside the field and keep the submitted form values.
4. Use **Generate Site** and inspect the generated snapshot. Explicitly publish the selected snapshot through the existing publication workflow.

Saving does not publish the website, send a Discord message or import the documents. The public season navigation opens configured documents in a new tab. Missing links produce no empty navigation entries.

A stored URL does not freeze a document's contents. For a completed season, keep the linked version unchanged or use a stable published copy/PDF. Do not point historical seasons at a document that will later be rewritten for a new season.

Database migration V40 adds nullable URL columns. Backup schema 18 preserves both links; older archives with missing links restore without adopting another season's values.
