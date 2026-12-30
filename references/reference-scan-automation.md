# Bulk reference scan and FigJam image placement

How to get 50+ reference screens onto the board as real images without flooding the chat. Learned on the TyrSDK offerwall.

## Sources, in this order
1. **Mobbin** (`search_screens`, `search_flows`). Each result has an `image_url` like `https://mobbin.com/api/mcp/short/<id>`. Fetch it with curl to get a 1000 px image. Do not judge from the thumbnail that comes back in chat, it misleads (earlier misreads: a missing submit button, a 2 day wait, price vs earning).
2. **Lazyweb** (`lazyweb_research_screens`, platform `mobile`, 10 to 12 per query). Results carry `path` and `vision_description`. The image is at `https://zlfyzdmohcskkucuunmk.supabase.co/storage/v1/object/public/<path>` (URL-encode the path). Run 3 to 4 queries per question, dedupe by `screenshotId`. Results are noisy, so shortlist by the description, then look at the picture before writing a note. A scripted client that reuses the stored OAuth token keeps big results out of the chat.
3. **Web research** (`web_search`, then fetch the page and list `<img>` URLs). Case studies of the exact product type (here: Freecash, AdGem, Mychips offerwalls) are the best source for real designs plus numbers. Cite the page under each image. Crop very tall images to the top 2600 px and say "cropped".

## Reading before writing notes
- Build contact sheets of 4 screens at about 460 px wide, with the app name drawn on each tile, and read 4 at a time with vision. Ask for literal text, counts and where the reward sits.
- Notes follow Observed / Measured / Inferred. Observed is literal copy and layout. Measured is a count or a number on screen. Inferred is what it means for this brief. If text is unreadable, write "unreadable", never guess.
- Drop screens that do not answer a question (lifestyle, banking, onboarding) even if the search returned them.

## Putting images in FigJam (works headless)
1. `use_figma` creates the section, a bold label, an empty rectangle named by key, and the note text under it. Group by question, one row per group, wrap at the section width, compute every height from the real text heights, and set the section height from the last row. Return a key to node id map.
2. `upload_assets` with `count`, `nodeIds` (same order) and `scaleMode: FILL` returns single-use upload URLs. POST the raw PNG bytes to each URL with `Content-Type: image/png`. The image lands as a fill on the rectangle. Up to 60 per call.
3. Stack sections below the last one with a 100 px gap, read the previous section's height, never guess.
4. Screenshot each new section and check that every card shows a picture (not a grey box), nothing overlaps, nothing is cut.

Both tools can be driven from a Python script that speaks MCP over HTTP with the token Hermes already stored, so the notes and files never pass through the chat. Keep the manifest (file, label, note per image) in the project folder so a re-run or an edit is cheap.

## Wireframes by script
Twenty wireframes (5 concepts x 4 pages) are cheaper to keep consistent as one small library of drawing helpers (rect, text, pill, amount, header, pinned bar) plus one builder function per page that takes the concept number. Greyscale, brand-free, real sample copy. Rebuild a frame by name when a fix is needed instead of nudging shapes. After each batch, screenshot the frames, put the five concepts of one page side by side and check for wrapped titles, collisions and a missing pinned bar. Long titles wrap silently at a fixed text width, so size the text for the longest sample string. Mark the 800 line outside the frame, thin and light, so it does not look like a divider.
