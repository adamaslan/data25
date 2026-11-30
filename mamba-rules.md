# Mamba Package Manager Rules for Claude Code

Claude should follow these conventions and best practices when working with mamba environments and configurations.

## Mamba-First Philosophy

**Mamba is the primary package manager for this project. Conda should only be used when mamba cannot accomplish the task.**

### Why Mamba?

- **Significantly faster** - Uses parallel dependency resolution and efficient C++ implementation (2-5x faster than conda for complex environments)
- **Fully compatible** - Drop-in replacement for all conda packages and commands
- **Better for reproducibility** - Normalizes dependency specs consistently
- **Industry standard** - Now the default choice for conda-forge and scientific computing workflows

### Rule: Always Default to Mamba

When working on dependency management, environment creation, or package installation:
1. Use `mamba` command first
2. Only use `conda` if mamba cannot accomplish the task (this is rare)
3. The single exception is `conda config` - use this only for configuration changes

## Environment Management

### Choosing Your Mamba Distribution

**Prefer micromamba** for new projects and CI/CD pipelines:
- Statically linked standalone executable
- Faster startup time
- No dependencies required
- Perfect for Docker, CI/CD, and containerized environments
- Use: `micromamba` instead of `mamba` in all commands

Use full `mamba` if you need:
- Integration with conda/anaconda tools
- Specific advanced features not in micromamba

### Creating Environments

- **Install all packages in a single command** when creating a new environment to maximize stability and minimize build time:
  ```bash
  mamba create -n myenv python=3.11 package1 package2 package3
  ```
  Never install packages one at a time after environment creation.

- **Specify Python version explicitly** when creating environments to avoid version conflicts:
  ```bash
  mamba create -n myenv python=3.11 -c conda-forge
  ```

- **Use explicit paths with `-p` flag** when storing environments in shared or non-default locations:
  ```bash
  mamba create -p /path/to/env python=3.11
  ```

- **Prefer conda-forge channel** (`-c conda-forge`) as the default package source unless specific packages require other channels.

### Environment Activation

- Always activate environments using `mamba activate`:
  ```bash
  mamba activate myenv
  ```

- `source activate myenv` is deprecated - use `mamba activate` instead.

- Never run pip outside of a mamba environment. This can cause package conflicts and installation failures.

## Package Installation and Management

### Installation Best Practices

- **Always verify changes before proceeding** - review what will be installed, modified, or removed before confirming installation.

- **Avoid overspecified dependencies** - when installing packages with complex dependency files, consider removing version constraints on non-critical dependencies to improve compatibility.

- **Never use pip unless absolutely necessary** - mamba has access to virtually all packages through conda-forge. Only use pip inside a mamba environment as a final resort if a package is genuinely unavailable in mamba channels. This should be rare.

- **Use conda-lock for reproducibility** across multiple platforms:
  ```bash
  conda-lock -f environment.yml --lockfile conda-lock.yml
  ```
  This creates multi-platform lock files with checksums for exact reproducibility.

### Dependency Resolution

- Use `mamba repoquery` for efficient package queries:
  ```bash
  mamba repoquery search package_name
  mamba repoquery depends package_name
  mamba repoquery whoneeds package_name
  mamba repoquery search --tree package_name
  ```

## Environment Files

### environment.yml Structure

Create environment files with this structure:
```yaml
name: project_name
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.11
  - numpy
  - pandas
  - scipy
  - pip
  - pip:
    - package-only-on-pypi
```

### Lock Files

- Use `conda-lock.yml` files for reproducible builds:
  ```bash
  micromamba create -n myenv -f conda-lock.yml
  ```
  Lock files include platform-specific pinned versions and checksums.

- Lock files should be committed to version control alongside `environment.yml`.

- Regenerate lock files when updating `environment.yml`:
  ```bash
  conda-lock -f environment.yml --lockfile conda-lock.yml
  ```

## Performance Optimization

### Parallel Installation

- Mamba uses parallel processing by default - this is already optimized.

- Leverage mamba's speed advantages over conda for complex dependency resolution.

### Caching

- Cache downloaded packages to speed up environment creation:
  ```bash
  mamba clean --all  # Only run when necessary to free space
  ```

- Cache entire conda environments if they will be reused frequently.

## Mamba as Default - Never Use Conda Directly

### Always Use Mamba

- **Always use `mamba` commands instead of `conda`** whenever possible. Mamba is the preferred package manager.

- Replace all `conda` commands with `mamba` equivalents:
  - `conda create` → `mamba create`
  - `conda install` → `mamba install`
  - `conda update` → `mamba update`
  - `conda remove` → `mamba remove`
  - `conda list` → `mamba list`
  - `conda info` → `mamba info`
  - `conda search` → `mamba search` or `mamba repoquery search`

### Exception: conda config

- The **only exception** is `conda config` - this command is not provided by mamba.
- For configuration tasks, use: `conda config --add channels conda-forge`
- This is the only time the `conda` binary should be used.

### Known Differences (Minor)

- Mamba normalizes MatchSpec strings to their simplest form, while conda uses more verbose forms. This difference is purely cosmetic and functionally identical.

- Use `mamba env export` instead of `conda env export` for consistent normalized output.

### Migration from Conda

- If a project was previously set up with conda, migrate all commands to mamba immediately.

- Mamba is fully compatible with all conda packages and environments - simply start using mamba commands going forward.

## Channel Management

### Default Channels

- Prefer conda-forge for most packages (community-maintained, up-to-date, cross-platform).

- Use bioconda for bioinformatics packages.

- Use defaults for widely available packages only when conda-forge lacks them.

### Adding Custom Channels

Use the `-c` flag to specify additional channels:
```bash
mamba install -c bioconda -c conda-forge package_name
```

## Development Workflow

### Project Setup

- Create one `environment.yml` per project in the repository root.

- Generate a `conda-lock.yml` (or `conda-lock-*.yml` for multiple platforms) and commit both files.

- Include environment file setup instructions in the project's README.

### Updating Environments

- Update a single package to the latest compatible version:
  ```bash
  conda-lock lock --lockfile conda-lock.yml --update package_name
  ```

- Always test updated environments before deploying.

### Team Collaboration

- All team members should use the same lock file for identical reproducible environments.

- Update lock files in the repository when dependencies change.

- Document any Python packages installed via pip in the environment.yml file.

## Docker and Containerization

### Base Images

- Use `condaforge/mambaforge` as the base image for Docker builds:
  ```dockerfile
  FROM condaforge/mambaforge:latest
  ```
  This provides mamba pre-installed and is faster than installing mamba separately.

- Use `mambaforge` for production images to leverage mamba's speed.

### Docker Best Practices

- Install all packages in a single RUN command to minimize layers and maximize efficiency.

- Use `mamba clean --all` after installation to reduce image size:
  ```dockerfile
  RUN mamba install -c conda-forge packages && \
      mamba clean --all -f -y && \
      fix-permissions /opt/conda
  ```

## Troubleshooting

### Common Issues

- **Environment activation fails in batch jobs**: Deactivate your environment (`mamba deactivate`) before submitting SLURM/batch jobs, or submit from a terminal outside the environment.

- **Package installation errors**: These may be harmless file permission errors in shared systems. Verify the package installed correctly before troubleshooting further.

- **Slow dependency solving**: This is rare with mamba, but ensure you're using the latest version of mamba/micromamba.

### Verification Commands

- Check mamba version:
  ```bash
  mamba --version
  ```

- List all environments:
  ```bash
  mamba info --envs
  ```

- Verify environment contents:
  ```bash
  mamba list -n myenv
  ```

## Performance Comparisons

- Mamba is significantly faster than conda for dependency resolution (parallel solving using libsolv).

- For large multi-package installations, mamba typically completes 2-5x faster than conda.

- Use micromamba (statically linked version) for CI/CD pipelines and containerized environments for maximum speed.

## Security and Maintenance

### Regular Updates

- Scenarios requiring regular updates (especially security patches):
  - Actively maintained projects should update lock files monthly.
  - Security-critical packages should be updated immediately when patches are released.

### Dependency Validation

- Use `mamba repoquery` to understand package dependency trees before installation:
  ```bash
  mamba repoquery tree package_name
  ```

- Verify package compatibility before installation in production environments.

## Reference

- **Official Documentation**: https://mamba.readthedocs.io/
- **Conda-forge**: https://conda-forge.org/
- **Micromamba**: https://micromamba.snakepit.net/
- **Conda-lock**: https://conda.github.io/conda-lock/