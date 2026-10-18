# Sharing and Embedding

Three ways to take a playground run somewhere else: a share link, an embeddable playground, and a static bytecode snapshot. All three carry their state in the URL; nothing is stored server-side.

## Share links

The playground's **Copy link** encodes the code, the enabled engines and the per-engine flag map as one base64url query parameter:

```
https://jslab.su/playground?s=<base64url( JSON { c: code, e: [engines], f: { v8: [...], sm: [...] } } )>
```

Opening the link restores all three. V8 is always added back to the engine list, and links minted before flags became per-engine — where `f` is a bare array — still open, with the array read as V8's list.

## Embeddable playground

**Copy embed code** produces an iframe pointing at `/embed/playground` with the same `?s=` payload:

```html
<iframe
  src="https://jslab.su/embed/playground?s=…"
  width="100%"
  height="520"
  style="border:0;border-radius:8px"
  title="JSLab playground"
  loading="lazy"
></iframe>
```

The embed is the playground without the site chrome, with a back-link that opens the same state on jslab.su. It is anonymous and can do nothing beyond the same rate-limited `POST /api/run` any visitor can call.

## Bytecode snapshot

For an article that should show one specific output, the share menu offers **Copy output snapshot link** once the active tab has output from a run. It points at `/embed/bytecode?b=<snapshot>`, where the snapshot is the run itself — the code and flags that ran, not later edits in the editor — compressed:

```
{ code, engine, flags, output, stderr?, title? }  →  gzip (CompressionStream)  →  base64url, with a version prefix
```

The page renders the engine's name, the caption when there is one, the highlighted dump with the snapshot code's [[Output Annotations]] applied, `stderr` under it when non-empty, and an "Open in JSLab" link that rebuilds the playground state. The source itself is not shown. A payload that does not decode gets an error state. Compression happens in the browser, and a browser without `CompressionStream` falls back to an uncompressed encoding the page also accepts.

## oEmbed

`GET /embed/oembed` is an [oEmbed](https://oembed.com/) provider, so platforms that support it can turn a pasted JSLab link into the iframe automatically. The bytecode embed page advertises it with a `<link rel="alternate" type="application/json+oembed">` in its `<head>`.

```
GET /embed/oembed?url=https://jslab.su/embed/bytecode?b=…&format=json&maxwidth=800&maxheight=600
```

```json
{
  "version": "1.0",
  "type": "rich",
  "provider_name": "JSLab",
  "provider_url": "https://jslab.su",
  "title": "JSLab bytecode",
  "width": 680,
  "height": 412,
  "html": "<iframe src=\"…\" width=\"680\" height=\"412\" … allow=\"clipboard-write\"></iframe>"
}
```

- Only `/embed/playground` and `/embed/bytecode` on the same host are embeddable. Anything else is `404`; a bytecode URL without its `b` payload is `404` too, so the author sees the failure at paste time; a `format` other than `json` is `501`.
- Width is clamped to 240–1200 (default 680). Height is clamped to 160–900 and, for a bytecode embed, defaults to an estimate from the dump's length — consumers fix the frame height from this answer and cannot renegotiate it later.
- Responses are cacheable for an hour and carry `Access-Control-Allow-Origin: *`.

The endpoint lives under `/embed`, not `/api`, on purpose: the ingress routes `/api` to the gateway, so a frontend route handler there would never be reached.

## Framing headers

Traefik's `jslab-security-headers` middleware sets `X-Frame-Options: DENY` on every response, which would make the iframes above unrenderable everywhere. A separate ingress for `/embed` swaps in `jslab-embed-headers`, which keeps the rest of the headers and replaces `frameDeny` with `Content-Security-Policy: frame-ancestors *`. Embeds get pasted into arbitrary third-party pages, so the embedder cannot be enumerated; that is acceptable only because nothing under `/embed` is authenticated or state-changing. **Do not put authenticated or destructive UI under `/embed`, and do not widen that middleware's route scope.** See [[Deployment]].

Snippets can carry explanations of their own output that travel with every link above; see [[Output Annotations]].
