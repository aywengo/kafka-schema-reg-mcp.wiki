# Kafka Schema Registry MCP Server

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