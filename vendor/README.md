# vendor

`anthropic-sdk.mjs` is Anthropic's official JavaScript SDK (`@anthropic-ai/sdk` 1.25.0), unmodified and bundled into one
file so the app needs no build step. The Food tab loads it the first time you scan.

To update it, save this as `entry.mjs`:

```js
export { default as Anthropic, AuthenticationError, PermissionDeniedError, RateLimitError, BadRequestError, APIConnectionError, APIConnectionTimeoutError, APIUserAbortError, APIError } from "@anthropic-ai/sdk";
export { jsonSchemaOutputFormat } from "@anthropic-ai/sdk/helpers/json-schema";
```

Then run:

```bash
npm i @anthropic-ai/sdk esbuild
npx esbuild entry.mjs --bundle --minify --format=esm --platform=browser --target=es2022 --legal-comments=eof --outfile=anthropic-sdk.mjs
```

Licences: `ANTHROPIC-LICENSE.txt`.
