# Guides

This section provides general guidance for adding code and documenting it consistently.

## How to add a new API
1. Create your module under `src/` (e.g., `src/face/detect.ts`).
2. Export public functions/classes that you intend users to call.
3. Add JSDoc or docstrings above each export including parameters and return types.
4. Update `docs/api/` with a new page for your module.
5. Include runnable examples and edge cases.

## Documentation style guide
- Be concise and precise; document the “why” and the contract.
- Prefer examples that can be copied and run.
- Include error handling examples.
- Note performance characteristics or complexity if relevant.
- Keep breaking changes noted in a `CHANGELOG.md`.

## Example documentation stub
```md
# Module: face/detect

## Function: detectFaces(image: ImageInput): Promise<FaceBox[]>
- Summary: Detect faces and return bounding boxes.
- Parameters:
  - `image` (ImageInput): File path, URL, or buffer.
- Returns: `Promise<FaceBox[]>` — Array of bounding boxes.
- Throws: `ImageLoadError`, `ModelLoadError`.
- Example:
```ts
const boxes = await detectFaces("/images/example.jpg")
boxes.forEach(box => draw(box))
```
```
