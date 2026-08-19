# Contributing to Awesome Scientific Figures

Thank you for your interest in contributing! This project welcomes improvements to existing skills and new skill files.

## How to Contribute

### Reporting Issues

- Open a GitHub issue for bugs, typos, or unclear instructions
- Include the file name and section where you found the issue
- Provide a suggested fix if possible

### Adding a New Skill

1. Fork the repository
2. Create a new `.md` file following the existing format
3. Include all required sections (see template below)
4. Submit a pull request

### Skill File Template

Every skill file must include these sections:

```markdown
# {number}-{中文名}-{English Name}

> One-line description

## When to Use | 适用场景

## Code Templates | 代码模板
### Python — {library}
### R — ggplot2 / {library}

## Style Specifications | 样式规范

## Common Pitfalls | 常见错误

## 中文版本 | Chinese Summary
```

### Requirements

- **Bilingual**: All content must have English sections and a Chinese summary at the end
- **150+ lines**: Each skill file must be comprehensive
- **Code templates**: Must include working Python and R code
- **Publication quality**: All examples must follow journal best practices
- **Colorblind-safe**: Use Wong palette or equivalent throughout

### Code Style

- Python: Follow PEP 8
- R: Use tidyverse style guide
- Use consistent variable naming across examples
- Include comments explaining key parameters

### File Naming Convention

All files use bilingual names:

```
{number}-{中文名}-{English-name}.md
```

Examples:
- `01-折线图-line-charts.md`
- `02-柱状图-bar-charts.md`
- `01-期刊规范-journal-specs.md`

### Commit Messages

- Use clear, descriptive commit messages
- Prefix with category: `feat:`, `fix:`, `docs:`, `style:`
- Example: `docs: add violin plot common pitfalls section`

## Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

## Questions?

Open an issue or start a discussion. We're happy to help!
