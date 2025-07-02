# Submodules Guide

This guide covers Git submodule management for the SenseVoiceSmall-RKNN2-API project, including setup, maintenance, and troubleshooting.

## 🔗 Submodules Overview

### What are Submodules?

Git submodules allow you to include external repositories as subdirectories within your main repository. In this project, we use submodules to include the original SenseVoiceSmall-RKNN2 model repository.

### Project Submodules

```
SenseVoiceSmall-RKNN2-API/
├── submodules/
│   └── SenseVoiceSmall-RKNN2/    # Original model repository
│       ├── sensevoice_rknn.py    # Main model interface
│       ├── convert_rknn.py       # Model conversion utilities
│       ├── *.rknn                # RKNN model files
│       └── README.md             # Model documentation
```

## 🚀 Initial Setup

### Cloning with Submodules

```bash
# Clone repository with submodules (recommended)
git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Verify submodules are initialized
git submodule status
```

### Cloning without Submodules

```bash
# Clone without submodules
git clone https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git
cd SenseVoiceSmall-RKNN2-API

# Initialize submodules after cloning
git submodule init
git submodule update
```

### Manual Submodule Setup

```bash
# Add submodule
git submodule add https://github.com/original-repo/SenseVoiceSmall-RKNN2.git submodules/SenseVoiceSmall-RKNN2

# Commit the submodule addition
git add .gitmodules submodules/
git commit -m "Add SenseVoiceSmall-RKNN2 submodule"
```

## 🔧 Submodule Management

### Checking Submodule Status

```bash
# Check submodule status
git submodule status

# Expected output:
# 1234567890abcdef submodules/SenseVoiceSmall-RKNN2 (v1.0.0)
```

### Updating Submodules

```bash
# Update all submodules to latest commits
git submodule update --remote

# Update specific submodule
git submodule update --remote submodules/SenseVoiceSmall-RKNN2

# Update to specific commit
cd submodules/SenseVoiceSmall-RKNN2
git checkout <commit-hash>
cd ../..
git add submodules/SenseVoiceSmall-RKNN2
git commit -m "Update SenseVoiceSmall-RKNN2 submodule to <commit-hash>"
```

### Working with Submodules

```bash
# Enter submodule directory
cd submodules/SenseVoiceSmall-RKNN2

# Check submodule git status
git status

# Make changes in submodule
# ... edit files ...

# Commit changes in submodule
git add .
git commit -m "Update model interface"

# Push changes to submodule repository
git push origin main

# Return to main repository
cd ../..

# Update main repository to use new submodule commit
git add submodules/SenseVoiceSmall-RKNN2
git commit -m "Update submodule to latest changes"
```

## 📋 Submodule Configuration

### .gitmodules File

```ini
[submodule "submodules/SenseVoiceSmall-RKNN2"]
    path = submodules/SenseVoiceSmall-RKNN2
    url = https://github.com/original-repo/SenseVoiceSmall-RKNN2.git
    branch = main
    active = true
```

### Configuration Options

**path** - Local path where submodule will be cloned
**url** - Remote repository URL
**branch** - Default branch to track
**active** - Whether submodule is active

### Advanced Configuration

```ini
[submodule "submodules/SenseVoiceSmall-RKNN2"]
    path = submodules/SenseVoiceSmall-RKNN2
    url = https://github.com/original-repo/SenseVoiceSmall-RKNN2.git
    branch = main
    active = true
    ignore = dirty
    update = rebase
```

**ignore** - How to handle dirty working directory
**update** - Update strategy (checkout, rebase, merge, none)

## 🔄 Submodule Workflows

### Development Workflow

```bash
# 1. Start development
git checkout -b feature/new-feature

# 2. Update submodule if needed
git submodule update --remote submodules/SenseVoiceSmall-RKNN2

# 3. Make changes in main repository
# ... edit files ...

# 4. Make changes in submodule if needed
cd submodules/SenseVoiceSmall-RKNN2
git checkout -b feature/submodule-changes
# ... make changes ...
git add .
git commit -m "Update model interface"
git push origin feature/submodule-changes
cd ../..

# 5. Update main repository to use submodule changes
git add submodules/SenseVoiceSmall-RKNN2
git commit -m "Update submodule with new features"

# 6. Push changes
git push origin feature/new-feature
```

### Release Workflow

```bash
# 1. Create release branch
git checkout -b release/v1.2.0

# 2. Update submodule to stable version
cd submodules/SenseVoiceSmall-RKNN2
git checkout v1.2.0
cd ../..

# 3. Update main repository
git add submodules/SenseVoiceSmall-RKNN2
git commit -m "Update submodule to v1.2.0"

# 4. Create release
git tag v1.2.0
git push origin v1.2.0
```

### Maintenance Workflow

```bash
# 1. Check for submodule updates
git submodule update --remote

# 2. Review changes
git diff submodules/SenseVoiceSmall-RKNN2

# 3. Test with new submodule version
python3 -m pytest tests/

# 4. Update if tests pass
git add submodules/SenseVoiceSmall-RKNN2
git commit -m "Update submodule to latest version"

# 5. Push changes
git push origin main
```

## 🛠️ Submodule Commands Reference

### Basic Commands

```bash
# Initialize submodules
git submodule init

# Update submodules
git submodule update

# Update to latest commits
git submodule update --remote

# Status of submodules
git submodule status

# Summary of submodule changes
git submodule summary
```

### Advanced Commands

```bash
# Deinitialize submodule
git submodule deinit submodules/SenseVoiceSmall-RKNN2

# Remove submodule completely
git rm submodules/SenseVoiceSmall-RKNN2
git commit -m "Remove SenseVoiceSmall-RKNN2 submodule"

# Sync submodule with remote
git submodule sync

# Foreach command (run command in each submodule)
git submodule foreach 'git checkout main && git pull'
```

### Submodule Branch Management

```bash
# Set submodule to track specific branch
git config -f .gitmodules submodule.submodules/SenseVoiceSmall-RKNN2.branch main

# Update submodule to track branch
git submodule update --remote --merge

# Rebase submodule changes
git submodule update --remote --rebase
```

## 🔍 Submodule Troubleshooting

### Common Issues

**1. Submodule not initialized:**
```bash
# Error: Submodule 'submodules/SenseVoiceSmall-RKNN2' not initialized
git submodule init
git submodule update
```

**2. Submodule is in detached HEAD state:**
```bash
# Check current state
cd submodules/SenseVoiceSmall-RKNN2
git status

# Switch to main branch
git checkout main
git pull origin main
```

**3. Submodule has uncommitted changes:**
```bash
# Check for changes
cd submodules/SenseVoiceSmall-RKNN2
git status

# Commit or stash changes
git add .
git commit -m "Update submodule changes"
# OR
git stash
```

**4. Submodule URL changed:**
```bash
# Update submodule URL
git config -f .gitmodules submodule.submodules/SenseVoiceSmall-RKNN2.url https://new-url.git
git submodule sync
git submodule update --remote
```

### Recovery Procedures

**Reset submodule to tracked commit:**
```bash
# Reset submodule to tracked commit
git submodule update --init --recursive

# Force reset if needed
cd submodules/SenseVoiceSmall-RKNN2
git reset --hard HEAD
cd ../..
```

**Reinitialize submodule:**
```bash
# Remove and re-add submodule
git submodule deinit submodules/SenseVoiceSmall-RKNN2
git rm submodules/SenseVoiceSmall-RKNN2
git commit -m "Remove submodule"

git submodule add https://github.com/original-repo/SenseVoiceSmall-RKNN2.git submodules/SenseVoiceSmall-RKNN2
git commit -m "Re-add submodule"
```

## 📊 Submodule Best Practices

### 1. Always Use --recursive

```bash
# When cloning
git clone --recursive <repository-url>

# When updating
git submodule update --init --recursive
```

### 2. Commit Submodule Changes

```bash
# Always commit submodule changes in main repository
git add submodules/SenseVoiceSmall-RKNN2
git commit -m "Update submodule to latest version"
```

### 3. Use Specific Commits

```bash
# Pin submodule to specific commit for stability
cd submodules/SenseVoiceSmall-RKNN2
git checkout <specific-commit-hash>
cd ../..
git add submodules/SenseVoiceSmall-RKNN2
git commit -m "Pin submodule to specific commit"
```

### 4. Document Submodule Dependencies

```markdown
# Submodule Dependencies

## SenseVoiceSmall-RKNN2
- **URL**: https://github.com/original-repo/SenseVoiceSmall-RKNN2.git
- **Branch**: main
- **Purpose**: Core speech recognition models
- **Version**: v1.0.0
- **Last Updated**: 2024-01-15
```

### 5. Test After Updates

```bash
# Always test after submodule updates
git submodule update --remote
python3 -m pytest tests/
python3 -m pytest tests/test_integration.py
```

## 🔧 CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
      with:
        submodules: recursive  # Important!
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.12'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install -r requirements-dev.txt
    
    - name: Run tests
      run: |
        python3 -m pytest tests/ -v
```

### Docker Integration

```dockerfile
# Dockerfile
FROM arm64v8/python:3.12-slim

# Clone with submodules
RUN git clone --recursive https://github.com/your-username/SenseVoiceSmall-RKNN2-API.git /opt/sensevoice

WORKDIR /opt/sensevoice

# Install dependencies
RUN pip install -r requirements.txt

# Verify submodules
RUN git submodule status

# ... rest of Dockerfile
```

## 📋 Submodule Checklist

### Setup Checklist

- [ ] Repository cloned with `--recursive` flag
- [ ] Submodules initialized and updated
- [ ] `.gitmodules` file exists and is correct
- [ ] Submodule status shows clean state
- [ ] Tests pass with submodule code

### Maintenance Checklist

- [ ] Regular submodule updates scheduled
- [ ] Submodule changes tested before committing
- [ ] Submodule commits are meaningful
- [ ] Main repository tracks submodule changes
- [ ] Documentation updated for submodule changes

### Release Checklist

- [ ] Submodule pinned to stable version
- [ ] Submodule changes committed to main repository
- [ ] Tests pass with pinned submodule version
- [ ] Release notes include submodule updates
- [ ] Submodule version documented

## 🔗 Related Documentation

- [Project Structure](Project-Structure.md) - Overall project organization
- [Development Guide](Development-Guide.md) - Development workflow
- [Testing Guide](testing.md) - Testing with submodules
- [Deployment Guide](Deployment.md) - Deployment with submodules
- [Troubleshooting](Troubleshooting.md) - Submodule troubleshooting 