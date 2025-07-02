# Quick Start Guide

Get up and running with Kafka Schema Registry MCP Server in **3 minutes**! This guide will have you managing schemas through Claude Desktop using natural language commands.

---

## ⏱️ 3-Minute Setup

### **Prerequisites**
- Docker installed and running
- Claude Desktop application
- Access to a Kafka Schema Registry (or use our test environment)

> **💡 Don't have a Schema Registry?** Our Docker Compose setup includes one for testing!

---

## 🐳 **Step 1: Run the MCP Server**

### **Option A: Stable Docker Image (Recommended)**
```bash
# Pull the latest stable version
docker pull aywengo/kafka-schema-reg-mcp:stable

# Run with your Schema Registry
docker run -d \
  --name kafka-schema-mcp \
  -p 38000:8000 \
  -e SCHEMA_REGISTRY_URL=http://localhost:8081 \
  aywengo/kafka-schema-reg-mcp:stable
```

### **Option B: Complete Test Environment**
```bash
# Clone the repository
git clone https://github.com/aywengo/kafka-schema-reg-mcp
cd kafka-schema-reg-mcp

# Start everything (includes Schema Registry + MCP Server)
docker-compose up -d

# Verify services are running
docker-compose ps
```

### **Option C: Multi-Registry Setup**
```bash
# For development + production registries
docker run -d \
  --name kafka-schema-mcp-multi \
  -p 38000:8000 \
  -e SCHEMA_REGISTRY_NAME_1=development \
  -e SCHEMA_REGISTRY_URL_1=http://dev-registry:8081 \
  -e SCHEMA_REGISTRY_NAME_2=production \
  -e SCHEMA_REGISTRY_URL_2=http://prod-registry:8081 \
  -e READONLY_2=true \
  aywengo/kafka-schema-reg-mcp:stable
```

---

## ⚙️ **Step 2: Configure Claude Desktop**

### **Quick Configuration (Copy & Paste)**

Choose the configuration that matches your setup:

#### **Standard Setup (Single Registry)**
```bash
# macOS
curl -o ~/Library/Application\ Support/Claude/claude_desktop_config.json \
  https://raw.githubusercontent.com/aywengo/kafka-schema-reg-mcp/main/config-examples/claude_desktop_stable_config.json

# Linux
curl -o ~/.config/claude-desktop/config.json \
  https://raw.githubusercontent.com/aywengo/kafka-schema-reg-mcp/main/config-examples/claude_desktop_stable_config.json
```

#### **Multi-Registry Setup**
```bash
# Download multi-registry configuration
curl -o ~/Library/Application\ Support/Claude/claude_desktop_config.json \
  https://raw.githubusercontent.com/aywengo/kafka-schema-reg-mcp/main/config-examples/claude_desktop_multi_registry_docker.json
```

#### **Manual Configuration**
If you prefer to configure manually, add this to your Claude Desktop config:

```json
{
  "mcpServers": {
    "kafka-schema-registry": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "--network", "host",
        "-e", "SCHEMA_REGISTRY_URL=http://localhost:8081",
        "aywengo/kafka-schema-reg-mcp:stable"
      ]
    }
  }
}
```

---

## 🎯 **Step 3: Start Claude Desktop**

1. **Restart Claude Desktop** completely (quit and reopen)
2. **Wait for MCP connection** (you'll see a brief loading indicator)
3. **Verify connection** with your first command

---

## 🧪 **Step 4: Test Your Setup**

### **Basic Connectivity Test**
```
Human: "Test connection to the schema registry"
```
**Expected Response:** Connection status and registry information

### **List Available Contexts**
```
Human: "List all schema contexts"
```
**Expected Response:** Array of context names (might be empty for new registries)

### **Create Your First Context**
```
Human: "Create a development context"
```
**Expected Response:** Success confirmation

### **Register Your First Schema**
```
Human: "Register a user schema in development context with fields for id (integer), name (string), and email (string)"
```
**Expected Response:** Schema ID and registration confirmation

### **Verify the Schema**
```
Human: "Show me the user schema from development context"
```
**Expected Response:** Complete schema definition with metadata

---

## ✅ **Verification Checklist**

- [ ] Docker container is running (`docker ps` shows `kafka-schema-mcp`)
- [ ] Claude Desktop shows MCP connection
- [ ] Basic commands return expected responses
- [ ] Can create contexts and register schemas
- [ ] No error messages in Claude Desktop

---

## 🚀 **Next Steps**

Now that you have a working setup, explore these capabilities:

### **📖 Learn the Basics**
- **[[User Guide & Use Cases](https://claude.ai/chat/User-Guide-and-Use-Cases)](User-Guide-and-Use-Cases)** - Real-world scenarios
- **[[MCP Tools Reference](https://claude.ai/chat/MCP-Tools-Reference)](MCP-Tools-Reference)** - Complete tool documentation
- **[[Natural Language Examples](https://claude.ai/chat/Natural-Language-Examples)](Natural-Language-Examples)** - More command examples

### **🔧 Advanced Configuration**
- **[[Configuration Guide](https://claude.ai/chat/Configuration-Guide)](Configuration-Guide)** - Multi-registry and security setup
- **[[Authentication & Security](https://claude.ai/chat/Authentication-and-Security)](Authentication-and-Security)** - OAuth 2.1 configuration
- **[[Production Best Practices](https://claude.ai/chat/Production-Best-Practices)](Production-Best-Practices)** - Production deployment

### **💼 Enterprise Features**
- **[[Multi-Registry Management](https://claude.ai/chat/Multi-Registry-Management)](Multi-Registry-Management)** - Manage multiple environments
- **[[Schema Export & Migration](https://claude.ai/chat/Schema-Export-and-Migration)](Schema-Export-and-Migration)** - Backup and migration tools
- **[[Interactive Operations](https://claude.ai/chat/Interactive-Operations)](Interactive-Operations)** - Smart migration features

---

## 🛠️ **Troubleshooting**

### **Common Issues & Solutions**

#### **🔴 Claude Desktop doesn't show MCP connection**
```bash
# Check Docker container is running
docker ps | grep kafka-schema-mcp

# Check container logs
docker logs kafka-schema-mcp

# Verify Claude Desktop config location
# macOS: ~/Library/Application Support/Claude/claude_desktop_config.json
# Linux: ~/.config/claude-desktop/config.json
```

#### **🔴 "Connection refused" errors**
```bash
# Check Schema Registry is accessible
curl http://localhost:8081/subjects

# Verify network connectivity
docker run --rm --network host aywengo/kafka-schema-reg-mcp:stable python -c "
import requests
try:
    r = requests.get('http://localhost:8081')
    print(f'Registry accessible: {r.status_code}')
except Exception as e:
    print(f'Registry not accessible: {e}')
"
```

#### **🔴 "Permission denied" or authentication errors**
```bash
# Add authentication if your registry requires it
docker run -d \
  --name kafka-schema-mcp \
  -p 38000:8000 \
  -e SCHEMA_REGISTRY_URL=http://localhost:8081 \
  -e SCHEMA_REGISTRY_USER=your-username \
  -e SCHEMA_REGISTRY_PASSWORD=your-password \
  aywengo/kafka-schema-reg-mcp:stable
```

#### **🔴 Claude Desktop shows MCP errors**
1. **Restart Claude Desktop** completely
2. **Check configuration syntax** (JSON must be valid)
3. **Verify Docker image** is running and accessible
4. **Check logs** in Claude Desktop developer console

### **🆘 Still Having Issues?**

1. **Check our troubleshooting guide**: [[Monitoring & Troubleshooting](https://claude.ai/chat/Monitoring-and-Troubleshooting)](Monitoring-and-Troubleshooting)
2. **Review configuration examples**: [[Configuration Examples](https://claude.ai/chat/Configuration-Examples)](Configuration-Examples)
3. **Search existing issues**: [[GitHub Issues](https://github.com/aywengo/kafka-schema-reg-mcp/issues)](https://github.com/aywengo/kafka-schema-reg-mcp/issues)
4. **Create a new issue** with your configuration and error logs

---

## 📋 **Environment Variables Reference**

### **Basic Configuration**
```bash
SCHEMA_REGISTRY_URL=http://localhost:8081          # Required: Registry URL
SCHEMA_REGISTRY_USER=username                       # Optional: Basic auth username  
SCHEMA_REGISTRY_PASSWORD=password                   # Optional: Basic auth password
READONLY=false                                      # Optional: Read-only mode
```

### **Multi-Registry Configuration**
```bash
# Registry 1 (Development)
SCHEMA_REGISTRY_NAME_1=development
SCHEMA_REGISTRY_URL_1=http://dev-registry:8081
READONLY_1=false

# Registry 2 (Production)  
SCHEMA_REGISTRY_NAME_2=production
SCHEMA_REGISTRY_URL_2=http://prod-registry:8081
READONLY_2=true                                     # Read-only protection
```

### **Security Configuration**
```bash
ENABLE_AUTH=true                                    # Enable OAuth 2.1
AUTH_ISSUER_URL=https://your-oauth-provider.com     # OAuth issuer
AUTH_AUDIENCE=your-client-id                        # OAuth audience
```

---

## 🎓 **Quick Command Reference**

Once your setup is working, try these commands in Claude Desktop:

### **Context Management**
```
"List all schema contexts"
"Create a staging context"
"Delete the test context"
```

### **Schema Operations**
```
"Register a user schema with id, name, email fields"
"Show me the latest version of the user schema"
"Check if adding an age field is backward compatible"
```

### **Multi-Registry Operations**
```
"Compare development and production registries"
"Migrate user-events from staging to production"
"Show me statistics for all registries"
```

### **Export Operations**
```
"Export all schemas from production context"
"Export the user schema as Avro IDL for documentation"
"Create a backup of the entire registry"
```

---

## 🔗 **Related Pages**

- **[[Configuration Guide](https://claude.ai/chat/Configuration-Guide)](Configuration-Guide)** - Detailed configuration options
- **[[User Guide & Use Cases](https://claude.ai/chat/User-Guide-and-Use-Cases)](User-Guide-and-Use-Cases)** - Real-world usage scenarios  
- **[[MCP Tools Reference](https://claude.ai/chat/MCP-Tools-Reference)](MCP-Tools-Reference)** - Complete tool documentation
- **[[Troubleshooting](https://claude.ai/chat/Monitoring-and-Troubleshooting)](Monitoring-and-Troubleshooting)** - Detailed troubleshooting guide

---

**⏱️ Setup Time: ~3 minutes** | **✅ Difficulty: Beginner** | **🎯 Next: [[User Guide](https://claude.ai/chat/User-Guide-and-Use-Cases)](User-Guide-and-Use-Cases)**