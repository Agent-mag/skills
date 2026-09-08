# SHAR Production Metadata Validation

Use this skill when an agent needs to validate a candidate production metadata manifest before recommending release, handoff, or publication in an AI-hybrid video-production workflow. Call `validate_production_manifest` with the manifest supplied by the user or an authorized system. Read the structured `releasable` result and field-level errors exactly as returned.

The MCP server is local and read-only: it does not call external services, write files, publish content, or process credentials. Do not infer missing rights, availability windows, or release clearance. If validation fails, identify the reported fields and ask for corrected metadata. If validation succeeds, report that the manifest meets this tool's declared metadata checks; do not represent that as independent legal clearance, ownership verification, licence procurement, or publication approval.

Use the public MIT-licensed source at https://github.com/SHARProduction/production-metadata-mcp. Configure an MCP-compatible client to launch `node /absolute/path/to/production-metadata-mcp/server.js` after cloning the repository and running `npm ci`.