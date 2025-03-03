# IQGeo Product Versioning and Release Policy

## Overview
This policy applies to IQGeo Platform version 7.2 and later, as well as any products that depend on those versions of the platform.

## Release Infrastructure

### Container Distribution
Our products are distributed as container images that serve as the foundation for project-specific images. These project-specific images are built using the IQGeo Project Template.

### Base Technology
- Base Operating System: Ubuntu
- System Package Management: apt-get package manager
- Application Dependencies:
  - JavaScript packages via NPM
  - Python packages via PIP

## Version Format
Our product follows semantic versioning with the format `MAJOR.MINOR.PATCH`. Starting from version 7.2, we maintain two types of version tags:
- Minor version tags (e.g., `7.2`)
- Patch version tags (e.g., `7.2.4`)

## Release Cadence

### Weekly Updates
All maintained minor version tags and their latest patch versions receive weekly updates that include:
- Operating system package updates
- Security patches to system packages installed via apt-get

These updates are applied while maintaining the same tag. For instance, both `7.2` and `7.2.4` tags receive these weekly system updates.

### Patch Releases
New patch versions (e.g., `7.2.4` → `7.2.5`) are issued:
- At minimum, once per month (when fixes are available)
- More frequently when:
  - Multiple fixes are available
  - High-severity issues need to be addressed

Patch releases include:
- Fixes to the IQGeo codebase
- Security updates for third-party NPM (JavaScript) dependencies
- Security updates for third-party PIP (Python) dependencies

## Tag Behavior

### Minor Version Tags (e.g., `7.2`)
- Automatically track the latest patch version
- Receive weekly system updates
- Example: `7.2` might reference `7.2.4` one week and `7.2.5` the next

### Patch Version Tags (e.g., `7.2.4`)
- Represent specific patch versions
- Receive weekly updates for OS and apt-get installed dependencies only
- Maintain consistent feature set and API compatibility

## Release Examples

### Weekly Update Scenario
```
Week 1:
- 7.2 → references 7.2.4
- 7.2.4 → includes base OS packages from January 1

Week 2:
- 7.2 → references 7.2.4
- 7.2.4 → includes updated OS packages from January 8
```

### Patch Release Scenario
```
Week 1:
- 7.2 → references 7.2.4
- 7.2.4 → current patch version

Week 3 (New patch release):
- 7.2 → automatically updates to reference 7.2.5
- 7.2.4 → remains available but frozen
- 7.2.5 → new patch version
```

## Environment-Specific Best Practices

### Production Environments
- Use specific patch version tags (e.g., `7.2.4`) to ensure consistent behavior
- Schedule regular updates to newer patch versions after testing

### Development Environments
- Use minor version tags (e.g., `7.2`) to automatically receive the latest patches
- Test applications against specific patch versions before promoting to production

## Support Policy
We maintain multiple minor versions simultaneously. Each supported minor version follows the versioning and update policies outlined in this document and the company support period policy, which currently is 24 months past the release date.