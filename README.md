# Webman Design Skills

> Agent Skills for Webman framework development with DDD architecture and PER Coding Style.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue.svg)](https://agentskills.io)

---

## 📚 Overview

This repository provides Agent Skills for building Webman framework applications following:

- **DDD Architecture** - Domain-Driven Design with clear layer separation
- **Dependency Rules** - Strict dependency direction enforcement
- **Naming Conventions** - Consistent lowercase directories and PascalCase classes
- **PER Coding Style** - Modern PHP coding standards

---

## 🚀 Installation

### Using npx (Recommended)

```bash
npx skills add your-github/webman-design-skills
```

### Using Claude Code Marketplace

```bash
/plugin marketplace add your-github/webman-design-skills
/plugin install webman-best-practices@webman-design-skills
```

---

## 📦 Available Skills

### webman-best-practices

**Description**: MUST be used for Webman framework projects. Covers DDD architecture, dependency rules, naming conventions, and PER Coding Style.

**When to use**:
- Building new Webman applications
- Refactoring existing Webman code
- Working with domain-driven design
- Implementing service layer patterns

**Coverage**:
- ✅ Architecture & Dependencies (15+ rules)
- ✅ Naming Conventions (10+ rules)
- ✅ Code Style (10+ rules)
- ✅ Domain Patterns (10+ rules)

---

## 📖 Documentation

For complete architecture documentation and system examples, see:
👉 [Webman Design Guide](https://github.com/your-github/webman-design-guide)

The guide includes:
- Complete directory structure specifications
- 10 system examples (E-commerce, CMS, SaaS, etc.)
- Tool integration guides (Pint, PHPStan, Rector, Pest)
- Lightweight architecture for small projects

---

## 🎯 Usage

### Automatic Activation

Skills are automatically activated when working with Webman projects. The AI will apply these rules when:
- Creating new controllers, services, or domain entities
- Refactoring existing code
- Reviewing code structure

### Explicit Activation

For best results, prefix your prompt:

```
use webman-best-practices skill

Create an Order entity with status management
```

---

## 🛠️ Development

See [AGENTS.md](./AGENTS.md) for guidelines on contributing new rules and reference files.

### Quick Start

1. Clone the repository
2. Add new reference file in `skills/webman-best-practices/references/`
3. Update `SKILL.md` with new entry
4. Follow the reference file template in AGENTS.md

---

## 📄 License

MIT License - see [LICENSE](./LICENSE) file for details.

---

## 🔗 Related Resources

- [Webman Official Documentation](https://www.workerman.net/doc/webman/)
- [PER Coding Style](https://www.php-fig.org/per/coding-style/)
- [PHP The Right Way](https://phptherightway.com/)
- [Agent Skills Specification](https://agentskills.io/specification)

---

**Version**: 1.0.0
**Last Updated**: 2026-02-03
