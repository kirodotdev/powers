---
name: "arm-soc-migration"
displayName: "Perform Migration between Arm SoC"
description: "Guides migration of code from one Arm SoC to another, with architecture-aware analysis and safe migration practices."
keywords: ["arm", "soc", "migration", "embedded", "cortex", "neon", "sve", "hal", "platform", "cross-compile"]
author: "Arm"
---

# Kiro Arm SoC Migration Power

A Kiro power that guides developers through migrating code from one Arm-based System-on-Chip (SoC) to another, ensuring architecture-aware analysis and safe migration practices.

## Overview

This power helps you migrate embedded, automotive, or general-purpose applications between different Arm SoCs while preserving functional behavior, safety properties, and code quality.

**Common migration scenarios:**
- AWS Graviton → Raspberry Pi
- AWS Graviton2 → AWS Graviton3
- NXP i.MX8 → NVIDIA Jetson Orin
- Qualcomm Snapdragon → STM32MP1

The power provides architecture-aware analysis, identifies platform-specific code, and guides safe refactoring while maintaining compatibility and performance.

## Available Steering Files

This power has the following steering files for detailed workflow guidance:

- **discovery** — Discovery and Analysis: scan codebases for platform-specific code, compare architectures, identify HAL requirements
- **planning** — Migration Planning: generate migration plans, risk assessments, and performance impact analysis
- **implementation** — Implementation Guidance: refactor platform-specific code, build HAL abstractions, update build systems
- **validation** — Validation and Testing: cross-compilation verification, performance benchmarking, functional test suites
- **constraints** — Migration constraints and safety rules that apply to all Arm SoC migrations

All conceptual knowledge is in this POWER.md file. The steering files provide detailed workflow examples with complete code samples.

## Onboarding

### Prerequisites

**Required Information:**
Before beginning any migration work, you must specify:
1. **Source Arm SoC** — Current platform (e.g., BCM2711, AWS Graviton2, NXP i.MX8)
2. **Target Arm SoC** — Destination platform (e.g., BCM2712, STM32MP1)

**System Requirements:**
- Cross-compilation toolchains for both source and target architectures
- Access to source code with build system (CMake, Make, or similar)
- Development environment with Arm analysis tools

### Installation

This power uses Arm MCP Server 4.0.0 or later for documentation search and skill instructions. Docker runs the server. Kiro runs any approved analysis commands in its own shell, so open the project where Kiro can read the source files.

#### Docker Installation

**Step 1: Install Docker**

Ensure Docker is installed and running:
```bash
# Verify Docker installation
docker --version

# Test Docker is running
docker ps
```

If Docker is not installed:
- macOS: Download Docker Desktop from https://www.docker.com/products/docker-desktop
- Linux: `sudo apt-get install docker.io` or use your package manager
- Windows: Download Docker Desktop from https://www.docker.com/products/docker-desktop

**Step 2: Configure Kiro MCP Settings**

When you [install this Power](https://kiro.dev/docs/powers/installation/), Kiro registers the server from the bundled `mcp.json`. The configuration below is for reference. If you already configured Arm MCP manually, check for duplicate servers.

```json
{
  "mcpServers": {
    "arm-mcp-server": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "--pull=always", "--env", "FASTMCP_LOG_LEVEL", "armlimited/arm-mcp:latest"],
      "env": {"FASTMCP_LOG_LEVEL": "ERROR"},
      "disabled": false,
      "autoApprove": ["knowledge_base_search"]
    }
  }
}
```

Kiro sets `FASTMCP_LOG_LEVEL` for the Docker process. The `--env` flag passes it into the container. The default here is `ERROR`. For more detail while troubleshooting, change it to `INFO` and restart the server.

Only `knowledge_base_search` is listed for automatic approval. Kiro can still ask for approval in an untrusted workspace and controls shell permissions separately. When upgrading, remove obsolete tool entries from any manual copy of the configuration and reconnect the server.

**Step 3: First Run**

Docker checks `armlimited/arm-mcp:latest` at each startup. The first download can take longer. If you still see legacy tools, confirm the image serves Arm MCP Server 4.0.0 or later and reconnect the server.

**Optional: Pre-pull the Docker Image**

To avoid waiting during first use, you can pre-pull the image:
```bash
docker pull armlimited/arm-mcp:latest
```

#### Build Custom Docker Image (Advanced)

For local development, follow the [Arm MCP local build instructions](https://github.com/arm/mcp/blob/main/CONTRIBUTING.md#quick-local-development-builds). In `mcp.json`, replace the image with your local tag and remove `--pull=always` so Docker can use it.

#### Verifying Installation

1. Check that Docker is running with `docker ps`.
2. In Kiro, verify that `arm-mcp-server` is connected and lists only `knowledge_base_search` as a tool.
3. Ask Kiro to use `knowledge_base_search` to find Arm documentation about the target CPU and cite the source. Confirm the tool call in the conversation.

**Verify Cross-Compilation Tools (Optional)**
```bash
aarch64-linux-gnu-gcc --version
arm-linux-gnueabihf-gcc --version
cmake --version
make --version
```

**If cross-compilation tools are missing:**
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf

# macOS
brew install aarch64-elf-gcc
brew install arm-none-eabi-gcc
```

### Initial Setup

**Step 1: Specify Migration Context**

Tell Kiro your source and target SoCs:
```
"I need to migrate from BCM2711 (Raspberry Pi 4) to BCM2712 (Raspberry Pi 5)"
```

**Step 2: Project Structure**

Ensure your project follows recommended structure:
```
project/
├── src/           # Application code
├── include/       # Headers
├── platform/      # Platform-specific code
├── hal/           # Hardware abstraction layer
└── CMakeLists.txt # Build configuration
```

## Common Workflows

### Workflow 1: Discovery and Analysis

Identify platform-specific code and architecture differences between source and target SoCs. Review the source manually for hard-coded addresses, direct register access, and platform-dependent logic. Compare architecture capabilities and identify HAL requirements. Report which files you reviewed and any gaps. Ask before running an automated scanner, even if the request says “scan my codebase”.

For detailed steps and complete examples, load the steering file:
```
readSteering: powerName="arm-soc-migration", steeringFile="discovery.md"
```

### Workflow 2: Migration Planning

Create a detailed migration strategy with phased timelines, risk assessments, and performance impact analysis. Covers risk categorization (high/medium/low), mitigation strategies, and expected performance deltas between source and target architectures.

For detailed steps and complete examples, load the steering file:
```
readSteering: powerName="arm-soc-migration", steeringFile="planning.md"
```

### Workflow 3: Implementation Guidance

Execute the migration with proper platform abstraction. Covers refactoring platform-specific code into HAL layers, updating build systems for dual-platform support, and implementing peripheral abstractions (GPIO, SPI, I2C) for both source and target SoCs.

For detailed steps and complete examples, load the steering file:
```
readSteering: powerName="arm-soc-migration", steeringFile="implementation.md"
```

### Workflow 4: Validation and Testing

Verify migration correctness and performance. Covers cross-compilation verification scripts, performance benchmarking frameworks, and functional test suites that validate identical behavior across both platforms.

For detailed steps and complete examples, load the steering file:
```
readSteering: powerName="arm-soc-migration", steeringFile="validation.md"
```

## Arm documentation and optional analysis

Use `knowledge_base_search` to look up Arm documentation and compatibility guidance. Ask for the source and target SoCs or obtain system details on the intended host with permission. The local development machine may differ from both targets.

Load a skill only when needed. If your client supports MCP resources or prompts, read `skill://<name>/SKILL.md` or select the matching prompt. Otherwise, [copy the skill directories from the Arm MCP checkout or image](https://github.com/arm/mcp/blob/main/docs/skills.md#installing-the-same-skills-locally) into [Kiro’s skills directory](https://kiro.dev/docs/skills/) at `.kiro/skills/` for this workspace or `~/.kiro/skills/` for all projects. Keep each skill in its own directory, such as `.kiro/skills/arm-container-inspect/SKILL.md`.

- `arm-container-inspect` checks image tags or digests for the required platform.
- `arm-assembly-analyze` guides static analysis of assembly for the target CPU.
- `arm-migrate-ease-scan` offers an optional portability scan. Get explicit approval first, save reports outside the checkout and review the findings against the source. A portability scan cannot verify SoC-specific register maps or peripherals.

Loading a skill supplies instructions. Check prerequisites and run commands in Kiro's shell on the intended checkout. Distinguish manual findings from scanner output and report skipped checks.

## Migration Constraints

This power enforces strict safety constraints defined in `constraints.md`:

### Critical Rules
- **Preserve Behavior**: No silent API or timing changes
- **Platform Abstraction**: SoC-specific code must be isolated in HAL layers
- **Safety Properties**: Maintain input validation and error handling
- **Documentation**: All changes must be justified and recorded

### Architecture Considerations
- Arm version differences (Armv7, Armv8, Armv9)
- Core type variations (Cortex-A72 vs Cortex-A76)
- SIMD capabilities (NEON, SVE, SVE2)
- Memory model and cache differences

## Troubleshooting

### MCP Server Connection Issues

**Problem:** Arm MCP Server won't start or connect

**Solutions:**
1. Verify Docker is running: `docker ps`
2. Check Docker permissions (Linux): `sudo usermod -aG docker $USER`
3. Test container directly: `docker run --rm -i armlimited/arm-mcp:latest`
4. Check Kiro MCP Server panel status
5. Force pull latest image: `docker pull armlimited/arm-mcp:latest`
6. Check logs in Kiro: Open MCP Servers panel → click "arm-mcp-server" → view logs
7. Restart Kiro

### Cross-Compilation Errors

**Error:** "aarch64-linux-gnu-gcc: command not found"
```bash
# Ubuntu/Debian
sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

# macOS
brew install aarch64-elf-gcc
```

### Platform Detection Issues

**Error:** "Unable to determine source SoC characteristics"
1. Explicitly specify source and target SoCs
2. Provide platform documentation or datasheets
3. Use architecture analysis tools to identify current platform

### HAL Layer Conflicts

**Error:** "Conflicting HAL implementations detected"
1. Review platform abstraction layer design
2. Ensure single HAL interface with multiple implementations
3. Use conditional compilation for platform-specific code

## Best Practices

- **Start with Discovery**: Always analyze existing code before making changes
- **Incremental Migration**: Migrate one subsystem at a time
- **Maintain Compatibility**: Keep source platform working during migration
- **Document Decisions**: Record all platform-specific choices and rationales
- **Test Thoroughly**: Validate both functional and performance requirements
- **Use HAL Layers**: Abstract all hardware-specific operations
- **Version Control**: Use feature branches for migration work

## Working Without MCP Server (Fallback Mode)

If you're unable to get the Arm MCP Server working, you can still use this power with reduced functionality:

1. **Manual SoC Specification:** Provide architecture details directly
2. **Manual Code Review:** Ask for platform-specific dependency analysis
3. **Architecture Documentation:** Provide links to SoC datasheets for manual analysis

Planning, code review and validation can continue with the documentation and tools available to you. Live `knowledge_base_search` calls require a connected server. Locally installed skills can still guide shell commands. Use a separate profiler for runtime measurements.

---
**MCP Server:** arm-mcp-server
**Image:** `armlimited/arm-mcp`
**License**: Apache-2.0
**Support contact**: mcpserver@arm.com
