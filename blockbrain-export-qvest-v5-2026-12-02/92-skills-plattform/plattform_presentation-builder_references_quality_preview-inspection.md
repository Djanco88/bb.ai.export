# Preview inspection

Look at each preview yourself: call the `read_file` tool on a PNG path that `render-pptx.mjs` printed, and it shows you the image. Several previews may be read in one response. Do not open PNGs with `fetch()` or any other function; the only exception is the image-analysis fallback below.

Inspect every preview you read against this checklist:

- text containment and overlap;
- slide-edge and footer collisions;
- legibility and contrast;
- alignment and spacing;
- connectors or image crops;
- composition and hierarchy.

Note only defects that are actually visible in the image, with their location and evidence, in at most four concise bullets per slide. Do not report a hypothetical risk, future display or print concern, or personal stylistic preference as a defect. If you find no actionable visible defect, say so and name the riskiest region plus what you checked there. Then classify the slide as described in [Visual review](visual-review.md#classify-each-slide).

## Budget

- Read at most 20 previews per response, re-reads included. Count the in-scope slides and plan the iterations and re-reads within that budget.
- Read previews in batches of up to ten, and classify each batch once, as [Visual review](visual-review.md#classify-each-slide) says before reading the next.
- Each preview you read stays in the conversation. Read only in-scope previews that are not already accepted, and never re-read an unchanged preview except for the one focused re-read under Retry below.
- Once you have read 20 previews, stop reading previews for the rest of the response; a new render does not reset the budget. The preview-inspection budget is then exhausted: handle the slides that remain as [Visual review](visual-review.md#classify-each-slide) says, and saving follows [Save and delivery](save-and-delivery.md).

## Retry

- If a read fails, retry it once for that preview alone.
- For another unverifiable result, such as a suspicious region you cannot resolve, or when you dispute your own finding as the dispute rule in [Visual review](visual-review.md#classify-each-slide) says, re-read that preview once and examine only that region, without assuming the conclusion. That re-read counts toward the 20 reads.

## When read_file does not show the image

If `read_file` returns text instead of the image for a preview, for example because the image is over 2 MB, inspect that preview with image analysis: in the `run_typescript` tool, call `tools.uploads.analyze_image({ path, question })` with that path and this exact `question`, and read the `analysis` field of its result. Define `async function main()` and return the result; never call `main()` yourself.

```text
Act as a neutral slide reviewer. Report observations, not a PASS/FAIL verdict, using at most four concise bullets.

Report only defects that are actually visible in this image, with their location and evidence. Check text containment and overlap, slide-edge and footer collisions, legibility and contrast, alignment and spacing, connectors or image crops, and composition and hierarchy.

Do not report a hypothetical risk, future display or print concern, or personal stylistic preference as a defect. If you find no actionable visible defect, say so and name the riskiest region plus what you checked there in one bullet.
```

`tools.uploads.analyze_image` allows 20 vision calls per response, including retries. If it is unavailable or reports that its limit is reached, do not loop: preview inspection is unavailable for that slide, so keep it `unverifiable` as [Visual review](visual-review.md#classify-each-slide) says; saving then follows [Save and delivery](save-and-delivery.md). For another unverifiable result, retry once, for that slide alone, with a narrower neutral question about the unresolved region. Never ask the vision model leading yes/no questions or tell it the desired conclusion.
