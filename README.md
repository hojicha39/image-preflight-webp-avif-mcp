# Image & Ad Creative Safe-Zone, DPI Pre-Flight QC & WebP/AVIF Optimizer MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hojicha39-image-preflight-webp-avif-mcp-b9d4c42e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hojicha39-image-preflight-webp-avif-mcp-b9d4c42e)

Deterministic hosted MCP server powered by `sharp` (`libvips`) for image & ad creative pre-flight QC (Adobe Stock 4K, Shutterstock 4MP, Amazon 2000px, Instagram/TikTok Reels Safe-Zone, YouTube Thumbnail, 300 DPI Print, Core Web Vitals), WebP/AVIF/JPEG compression with byte-savings metrics, and annotated safe-zone preview overlays.

- **Hosted Streamable HTTP MCP (tokenless `initialize` & `tools/list`):** `https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/image-preflight`
- **Direct Apify MCP:** `https://mcp.apify.com/?tools=alpery/image-preflight-webp-avif-mcp`
- **Apify Store:** https://apify.com/alpery/image-preflight-webp-avif-mcp
- **Docs & Live Page:** https://hojicha39.github.io/image-preflight-webp-avif-mcp/
- **OpenAPI 3.1 REST Spec:** https://alpery-mcp-gateway.hojicha39.workers.dev/openapi.json

## Quick MCP Client Config

```json
{
  "mcpServers": {
    "image-preflight-webp-avif-mcp": {
      "url": "https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/image-preflight",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```
