<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Kafka Schema Registry MCP Server</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><a href="https://mseep.ai/app/2978f264-313d-4181-b592-145879b471b1"><img src="https://mseep.ai/badge.svg" alt="Verified on MseeP"></a><span class="Apple-converted-space"> </span><img src="https://img.shields.io/docker/pulls/aywengo/kafka-schema-reg-mcp" alt="Docker Pulls"><span class="Apple-converted-space"> </span><img src="https://img.shields.io/github/stars/aywengo/kafka-schema-reg-mcp" alt="GitHub Stars"></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">A comprehensive<span class="Apple-converted-space"> </span><strong>Message Control Protocol (MCP) server</strong><span class="Apple-converted-space"> </span>that provides Claude Desktop and other MCP clients with tools for Kafka Schema Registry operations. Features advanced schema context support, multi-registry management, and comprehensive schema export capabilities.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><img src="https://raw.githubusercontent.com/aywengo/kafka-schema-reg-mcp/main/docs/logo_400_mcp_kafka_schema_reg.png" alt="Kafka Schema Registry MCP Logo"></p><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p><strong>🎯 True MCP Implementation</strong>: Uses modern<span class="Apple-converted-space"> </span><strong>FastMCP 2.8.0+ framework</strong><span class="Apple-converted-space"> </span>with full<span class="Apple-converted-space"> </span><strong>MCP 2025-06-18 specification compliance</strong>. Fully compatible with Claude Desktop and other MCP clients using JSON-RPC over stdio.</p></blockquote><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Latest Version:</strong><span class="Apple-converted-space"> </span><a href="https://claude.ai/chat/Version-History">v2.0.2</a><span class="Apple-converted-space"> </span>|<span class="Apple-converted-space"> </span><strong>Docker:</strong><span class="Apple-converted-space"> </span><code>aywengo/kafka-schema-reg-mcp:stable</code></p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🚀 Quick Start</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>New to the project?</strong><span class="Apple-converted-space"> </span>Get up and running in 3 minutes:</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><a href="https://claude.ai/chat/Quick-Start-Guide"><img src="https://img.shields.io/badge/%F0%9F%93%96_Quick_Start-blue?style=for-the-badge" alt="Quick Start"></a><span class="Apple-converted-space"> </span><a href="https://claude.ai/chat/Configuration-Guide"><img src="https://img.shields.io/badge/%E2%9A%99%EF%B8%8F_Configuration-green?style=for-the-badge" alt="Configuration"></a></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash"># 1. Pull the stable Docker image
docker pull aywengo/kafka-schema-reg-mcp:stable

# 2. Configure Claude Desktop (copy ready-to-use config)
cp config-examples/claude_desktop_stable_config.json ~/Library/Application\ Support/Claude/

# 3. Start using with Claude Desktop
"List all schema contexts"
"Register a new user schema with id, name, and email fields"
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📊 Key Features &amp; Stats</h2>
Feature | Details
-- | --
🤖 MCP Tools | 48+ tools for complete schema management via natural language
🏢 Multi-Registry | Support for up to 8 Schema Registry instances simultaneously
🔐 Authentication | OAuth 2.1 with universal provider compatibility
📋 Schema Contexts | Logical grouping for production/staging environment isolation
🔄 Migration | Interactive migration with backup and verification (v2.0.2+)
📊 Export Formats | JSON, Avro IDL, ZIP for backup and documentation
🔒 Production Safety | READONLY mode and per-registry access control
📈 Async Operations | Real-time progress tracking and cancellation

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🆕 What's New in v2.0.2</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>🔒 Security Enhancements</strong></h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>SSL/TLS Security Enhancement</strong>: Explicit SSL certificate verification for all HTTP requests</li><li><strong>Credential Protection</strong>: Complete resolution of credential exposure in logging</li><li><strong>Secure Header Management</strong>: Dynamic credential generation without persistent storage</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>🤖 Interactive Schema Migration</strong></h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Smart Migration</strong>: Interactive<span class="Apple-converted-space"> </span><code>migrate_schema_interactive()</code><span class="Apple-converted-space"> </span>with user preference elicitation</li><li><strong>Automatic Backups</strong>: Pre-migration backup creation with error handling</li><li><strong>Post-Migration Verification</strong>: Comprehensive schema validation and comparison</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>🛡️ Robust Error Handling</strong></h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Enhanced Network Resilience</strong>: Better handling of registry connectivity issues</li><li><strong>Graceful Elicitation Failures</strong>: Clear error messages when user input cannot be collected</li></ul><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p><strong>📖 Full details:</strong><span class="Apple-converted-space"> </span><a href="https://claude.ai/chat/Version-History">Version History</a><span class="Apple-converted-space"> </span>|<span class="Apple-converted-space"> </span><a href="https://github.com/aywengo/kafka-schema-reg-mcp/blob/main/README-v2.0.0-HIGHLIGHTS.md">v2.0.0 Highlights</a></p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🤖 Claude Desktop Integration Examples</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Basic Operations</strong></h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>Human: "List all schema contexts"
Human: "Show me subjects in the production context"
Human: "Register a user schema with id, name, and email fields"
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Advanced Workflows</strong></h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>Human: "Compare development and production registries"
Human: "Migrate user-events schema from staging to production with backup"
Human: "Export all schemas from GDPR context with full metadata"
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Configuration Management</strong></h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>Human: "Set production context to FULL compatibility for maximum safety"
Human: "Switch to read-only mode during maintenance"
Human: "Show configuration differences between dev and prod"
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📈 Project Stats</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>🐳 Docker Hub</strong>:<span class="Apple-converted-space"> </span><a href="https://hub.docker.com/r/aywengo/kafka-schema-reg-mcp"><code>aywengo/kafka-schema-reg-mcp</code></a></li><li><strong>⭐ GitHub</strong>:<span class="Apple-converted-space"> </span><a href="https://github.com/aywengo/kafka-schema-reg-mcp">aywengo/kafka-schema-reg-mcp</a></li><li><strong>📊 Features</strong>: 48+ MCP Tools, 8 Registries, OAuth 2.1, Multi-platform</li><li><strong>🔧 Framework</strong>: FastMCP 2.8.0+ with MCP 2025-06-18 compliance</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🆘 Need Help?</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Quick Support</strong></h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>🐛 Issues</strong>:<span class="Apple-converted-space"> </span><a href="https://github.com/aywengo/kafka-schema-reg-mcp/issues">GitHub Issues</a></li><li><strong>💬 Discussions</strong>:<span class="Apple-converted-space"> </span><a href="https://github.com/aywengo/kafka-schema-reg-mcp/discussions">GitHub Discussions</a></li><li><strong>📖 Documentation</strong>: Browse the navigation above</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Troubleshooting Steps</strong></h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Check<span class="Apple-converted-space"> </span><a href="https://claude.ai/chat/Monitoring-and-Troubleshooting">Monitoring &amp; Troubleshooting</a><span class="Apple-converted-space"> </span>for common issues</li><li>Verify your<span class="Apple-converted-space"> </span><a href="https://claude.ai/chat/Configuration-Guide">Configuration</a><span class="Apple-converted-space"> </span>against examples</li><li>Test with<span class="Apple-converted-space"> </span><a href="https://claude.ai/chat/Quick-Start-Guide">Quick Start Guide</a><span class="Apple-converted-space"> </span>commands</li><li>Review<span class="Apple-converted-space"> </span><a href="https://claude.ai/chat/Version-History">Version History</a><span class="Apple-converted-space"> </span>for breaking changes</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🏷️ Tags</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>mcp</code><span class="Apple-converted-space"> </span><code>kafka</code><span class="Apple-converted-space"> </span><code>schema-registry</code><span class="Apple-converted-space"> </span><code>claude-desktop</code><span class="Apple-converted-space"> </span><code>docker</code><span class="Apple-converted-space"> </span><code>oauth2</code><span class="Apple-converted-space"> </span><code>fastmcp</code><span class="Apple-converted-space"> </span><code>avro</code><span class="Apple-converted-space"> </span><code>json-schema</code><span class="Apple-converted-space"> </span><code>multi-registry</code><span class="Apple-converted-space"> </span><code>migration</code><code>export</code><span class="Apple-converted-space"> </span><code>python</code><span class="Apple-converted-space"> </span><code>kubernetes</code></p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>License:</strong><span class="Apple-converted-space"> </span>MIT |<span class="Apple-converted-space"> </span><strong>Maintainer:</strong><span class="Apple-converted-space"> </span><a href="https://github.com/aywengo">@aywengo</a><span class="Apple-converted-space"> </span>|<span class="Apple-converted-space"> </span><strong>Version:</strong><span class="Apple-converted-space"> </span>v2.0.2</p># Kafka Schema Registry MCP Server

[![Verified on MseeP](https://mseep.ai/badge.svg)](https://mseep.ai/app/2978f264-313d-4181-b592-145879b471b1) ![Docker Pulls](https://img.shields.io/docker/pulls/aywengo/kafka-schema-reg-mcp) ![GitHub Stars](https://img.shields.io/github/stars/aywengo/kafka-schema-reg-mcp)

A comprehensive **Message Control Protocol (MCP) server** that provides Claude Desktop and other MCP clients with tools for Kafka Schema Registry operations. Features advanced schema context support, multi-registry management, and comprehensive schema export capabilities.

![Kafka Schema Registry MCP Logo](https://raw.githubusercontent.com/aywengo/kafka-schema-reg-mcp/main/docs/logo_400_mcp_kafka_schema_reg.png)

> **🎯 True MCP Implementation**: Uses modern **FastMCP 2.8.0+ framework** with full **MCP 2025-06-18 specification compliance**. Fully compatible with Claude Desktop and other MCP clients using JSON-RPC over stdio.

**Latest Version:** [[v2.0.2](https://claude.ai/chat/Version-History)](Version-History) | **Docker:** `aywengo/kafka-schema-reg-mcp:stable`

---

## 🚀 Quick Start

**New to the project?** Get up and running in 3 minutes:

[![Quick Start](https://img.shields.io/badge/📖_Quick_Start-blue?style=for-the-badge)](Quick-Start-Guide) [![Configuration](https://img.shields.io/badge/⚙️_Configuration-green?style=for-the-badge)](Configuration-Guide)

```bash
# 1. Pull the stable Docker image
docker pull aywengo/kafka-schema-reg-mcp:stable

# 2. Configure Claude Desktop (copy ready-to-use config)
cp config-examples/claude_desktop_stable_config.json ~/Library/Application\ Support/Claude/

# 3. Start using with Claude Desktop
"List all schema contexts"
"Register a new user schema with id, name, and email fields"
```

---

## 📊 Key Features & Stats

| Feature | Details |
|---------|---------|
| **🤖 MCP Tools** | **48+ tools** for complete schema management via natural language |
| **🏢 Multi-Registry** | Support for **up to 8** Schema Registry instances simultaneously |
| **🔐 Authentication** | **OAuth 2.1** with universal provider compatibility |
| **📋 Schema Contexts** | Logical grouping for **production/staging** environment isolation |
| **🔄 Migration** | **Interactive migration** with backup and verification (v2.0.2+) |
| **📊 Export Formats** | **JSON, Avro IDL, ZIP** for backup and documentation |
| **🔒 Production Safety** | **READONLY mode** and per-registry access control |
| **📈 Async Operations** | **Real-time progress** tracking and cancellation |

---

## 🗺️ Navigation Guide

### **🏁 Getting Started**
Perfect for first-time users and quick setup:

- **[[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide)** - Get running in 3 minutes with Docker + Claude Desktop
- **[[Installation & Setup](https://claude.ai/chat/Installation-and-Setup)](Installation-and-Setup)** - Comprehensive installation options (Docker, Python, Compose)
- **[[Configuration Guide](https://claude.ai/chat/Configuration-Guide)](Configuration-Guide)** - Single and multi-registry configuration with examples

### **📖 User Documentation**
Everything you need to use the MCP server effectively:

- **[[User Guide & Use Cases](https://claude.ai/chat/User-Guide-and-Use-Cases)](User-Guide-and-Use-Cases)** - Real-world scenarios with Claude Desktop integration
- **[[MCP Tools Reference](https://claude.ai/chat/MCP-Tools-Reference)](MCP-Tools-Reference)** - Complete documentation of all 48+ MCP tools
- **[[Natural Language Examples](https://claude.ai/chat/Natural-Language-Examples)](Natural-Language-Examples)** - Claude Desktop interaction patterns
- **[[Schema Management Workflows](https://claude.ai/chat/Schema-Management-Workflows)](Schema-Management-Workflows)** - End-to-end processes

### **🔧 Advanced Features**
Power user capabilities and enterprise features:

- **[[Multi-Registry Management](https://claude.ai/chat/Multi-Registry-Management)](Multi-Registry-Management)** - Cross-registry operations and comparisons
- **[[Schema Export & Migration](https://claude.ai/chat/Schema-Export-and-Migration)](Schema-Export-and-Migration)** - Comprehensive export and migration tools
- **[[Interactive Operations](https://claude.ai/chat/Interactive-Operations)](Interactive-Operations)** - Smart migration with user elicitation (v2.0.2+)
- **[[Authentication & Security](https://claude.ai/chat/Authentication-and-Security)](Authentication-and-Security)** - OAuth 2.1, security features, production safety

### **🚀 Deployment & Operations**
Production deployment and operational excellence:

- **[[Deployment Guide](https://claude.ai/chat/Deployment-Guide)](Deployment-Guide)** - Docker, Kubernetes, cloud platforms
- **[[IDE Integration](https://claude.ai/chat/IDE-Integration)](IDE-Integration)** - VS Code, Claude Code, Cursor setup
- **[[Monitoring & Troubleshooting](https://claude.ai/chat/Monitoring-and-Troubleshooting)](Monitoring-and-Troubleshooting)** - Health checks, metrics, debugging
- **[[Production Best Practices](https://claude.ai/chat/Production-Best-Practices)](Production-Best-Practices)** - Security, monitoring, maintenance

### **📋 Reference & Support**
Technical references and development resources:

- **[[Configuration Examples](https://claude.ai/chat/Configuration-Examples)](Configuration-Examples)** - Ready-to-use configurations for all scenarios
- **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** - REST API endpoints (legacy reference)
- **[[Version History](https://claude.ai/chat/Version-History)](Version-History)** - Changelog, migration guides, breaking changes
- **[[Contributing & Development](https://claude.ai/chat/Contributing-and-Development)](Contributing-and-Development)** - Development setup and testing

---

## 🎯 Common Tasks

Get quick access to the most frequently needed operations:

| Task | Claude Desktop Command | Documentation |
|------|----------------------|---------------|
| **List Contexts** | `"List all schema contexts"` | [[User Guide](https://claude.ai/chat/User-Guide-and-Use-Cases#context-management)](User-Guide-and-Use-Cases#context-management) |
| **Register Schema** | `"Register a user schema with id, name, email fields"` | [[Quick Start](https://claude.ai/chat/Quick-Start-Guide#register-schema)](Quick-Start-Guide#register-schema) |
| **Check Compatibility** | `"Check if my updated schema is compatible"` | [[Workflows](https://claude.ai/chat/Schema-Management-Workflows#compatibility-checking)](Schema-Management-Workflows#compatibility-checking) |
| **Export Schemas** | `"Export all schemas from production context"` | [[Export Guide](https://claude.ai/chat/Schema-Export-and-Migration#export-options)](Schema-Export-and-Migration#export-options) |
| **Migrate Schemas** | `"Migrate user-events from staging to production"` | [[Migration Tools](https://claude.ai/chat/Schema-Export-and-Migration#migration-tools)](Schema-Export-and-Migration#migration-tools) |
| **Configure Registry** | `"Set production to FULL compatibility mode"` | [[Configuration](https://claude.ai/chat/Configuration-Guide#compatibility-settings)](Configuration-Guide#compatibility-settings) |

---

## 🆕 What's New in v2.0.2

### **🔒 Security Enhancements**
- **SSL/TLS Security Enhancement**: Explicit SSL certificate verification for all HTTP requests
- **Credential Protection**: Complete resolution of credential exposure in logging
- **Secure Header Management**: Dynamic credential generation without persistent storage

### **🤖 Interactive Schema Migration**
- **Smart Migration**: Interactive `migrate_schema_interactive()` with user preference elicitation
- **Automatic Backups**: Pre-migration backup creation with error handling
- **Post-Migration Verification**: Comprehensive schema validation and comparison

### **🛡️ Robust Error Handling**
- **Enhanced Network Resilience**: Better handling of registry connectivity issues
- **Graceful Elicitation Failures**: Clear error messages when user input cannot be collected

> **📖 Full details:** [[Version History](https://claude.ai/chat/Version-History)](Version-History) | [[v2.0.0 Highlights](https://github.com/aywengo/kafka-schema-reg-mcp/blob/main/README-v2.0.0-HIGHLIGHTS.md)](https://github.com/aywengo/kafka-schema-reg-mcp/blob/main/README-v2.0.0-HIGHLIGHTS.md)

---

## 🤖 Claude Desktop Integration Examples

### **Basic Operations**
```
Human: "List all schema contexts"
Human: "Show me subjects in the production context"
Human: "Register a user schema with id, name, and email fields"
```

### **Advanced Workflows**
```
Human: "Compare development and production registries"
Human: "Migrate user-events schema from staging to production with backup"
Human: "Export all schemas from GDPR context with full metadata"
```

### **Configuration Management**
```
Human: "Set production context to FULL compatibility for maximum safety"
Human: "Switch to read-only mode during maintenance"
Human: "Show configuration differences between dev and prod"
```

---

## 📈 Project Stats

- **🐳 Docker Hub**: [`[aywengo/kafka-schema-reg-mcp](https://hub.docker.com/r/aywengo/kafka-schema-reg-mcp)`](https://hub.docker.com/r/[aywengo/kafka-schema-reg-mcp](https://github.com/aywengo/kafka-schema-reg-mcp))
- **⭐ GitHub**: [aywengo/kafka-schema-reg-mcp](https://github.com/aywengo/kafka-schema-reg-mcp)
- **📊 Features**: 48+ MCP Tools, 8 Registries, OAuth 2.1, Multi-platform
- **🔧 Framework**: FastMCP 2.8.0+ with MCP 2025-06-18 compliance

---

## 🆘 Need Help?

### **Quick Support**
- **🐛 Issues**: [[GitHub Issues](https://github.com/aywengo/kafka-schema-reg-mcp/issues)](https://github.com/aywengo/kafka-schema-reg-mcp/issues)
- **💬 Discussions**: [[GitHub Discussions](https://github.com/aywengo/kafka-schema-reg-mcp/discussions)](https://github.com/aywengo/kafka-schema-reg-mcp/discussions)
- **📖 Documentation**: Browse the navigation above

### **Troubleshooting Steps**
1. Check [[Monitoring & Troubleshooting](https://claude.ai/chat/Monitoring-and-Troubleshooting)](Monitoring-and-Troubleshooting) for common issues
2. Verify your [[Configuration](https://claude.ai/chat/Configuration-Guide)](Configuration-Guide) against examples
3. Test with [[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide) commands
4. Review [[Version History](https://claude.ai/chat/Version-History)](Version-History) for breaking changes

---

## 🏷️ Tags
`mcp` `kafka` `schema-registry` `claude-desktop` `docker` `oauth2` `fastmcp` `avro` `json-schema` `multi-registry` `migration` `export` `python` `kubernetes`

---

**License:** MIT | **Maintainer:** [[@aywengo](https://github.com/aywengo)](https://github.com/aywengo) | **Version:** v2.0.2