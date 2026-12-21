# vendor

`anthropic-sdk.mjs` is the official Anthropic TypeScript SDK (`@anthropic-ai/sdk` 1.17.0), bundled into a single browser ES module so the page can ask Claude for feedback when it runs outside Claude. Its license is in `LICENSE-anthropic-sdk` (Apache 2.0).

To rebuild it:

```bash
npm i @anthropic-ai/sdk@1.17.0 esbuild@0.24.2
echo "export { default } from '@anthropic-ai/sdk';" > entry.mjs
npx esbuild entry.mjs --bundle --format=esm --platform=browser --minify --legal-comments=eof --outfile=vendor/anthropic-sdk.mjs
```

If this file can't load, the page falls back to the same version from cdn.jsdelivr.net.
