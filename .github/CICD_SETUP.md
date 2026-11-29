# CI/CD Setup Guide

This document explains the CI/CD pipeline for the Simple Saga library using GitHub Actions.

## Overview

The CI/CD pipeline consists of two main workflows:

1. **CI Workflow** (`.github/workflows/ci.yml`) - Runs on every push and pull request
2. **Publish Workflow** (`.github/workflows/publish.yml`) - Runs [release-please](https://github.com/googleapis/release-please) on pushes to `main` and publishes to PyPI when a release is created

## CI Workflow

### Triggers

- Push to `main` or `dev` branches
- Pull requests targeting `main` or `dev` branches

### Jobs

#### 1. Lint
- Runs `ruff check` to check code quality
- Runs `ruff format --check` to verify code formatting
- Uses Python 3.10

#### 2. Type Check
- Runs `ty` for static type checking
- Uses Python 3.10

#### 3. Test
- Runs tests with `pytest` (if tests exist)
- Tests on Python 3.10, 3.11, 3.12, and 3.13
- Uses matrix strategy for parallel execution

#### 4. Build
- Builds the package using uv
- Uploads build artifacts for verification

## Publish Workflow

### Triggers

- Push to `main`

### Jobs

#### 1. Release Please
- Opens or updates a release PR that bumps the version in `pyproject.toml` and `uv.lock` and updates `CHANGELOG.md`, based on [Conventional Commits](https://www.conventionalcommits.org/)
- When the release PR is merged, creates the `vX.Y.Z` tag and GitHub release
- The remaining jobs run only when a release was created

#### 2. Test
- Runs full test suite on all supported Python versions
- Includes linting and type checking
- Must pass before building

#### 3. Build
- Builds distribution packages (wheel and sdist)
- Stores artifacts for publishing

#### 4. Publish to PyPI
- Publishes to PyPI using **Trusted Publishing** (recommended)
- No API tokens required
- Automatic signature verification

## Setup Instructions

### 1. Configure PyPI Trusted Publishing (Recommended)

Trusted Publishing is the most secure way to publish to PyPI. It uses OpenID Connect (OIDC) to authenticate without API tokens.

1. Go to your PyPI account: https://pypi.org/manage/account/
2. Scroll to "Publishing" section
3. Click "Add a new pending publisher"
4. Fill in the form:
   - **PyPI Project Name**: `simple-saga`
   - **Owner**: Your GitHub username or organization
   - **Repository name**: `simple-saga`
   - **Workflow name**: `publish.yml`
   - **Environment name**: `pypi`
5. Click "Add"

**Note**: For first-time publishing, you need to create the project on PyPI first. After the first release, the trusted publisher will handle subsequent releases automatically.

### Alternative: Using API Token

If you prefer using an API token instead of Trusted Publishing:

1. Generate a PyPI API token:
   - Go to https://pypi.org/manage/account/token/
   - Create a token with scope for your project
2. Add it to GitHub Secrets:
   - Go to your repository settings
   - Navigate to "Secrets and variables" > "Actions"
   - Click "New repository secret"
   - Name: `PYPI_API_TOKEN`
   - Value: Your PyPI API token

3. Modify `.github/workflows/publish.yml`:
   ```yaml
   - name: Publish distribution to PyPI
     uses: pypa/gh-action-pypi-publish@release/v1
     with:
       password: ${{ secrets.PYPI_API_TOKEN }}
   ```

### 2. Configure GitHub Environments (Optional but Recommended)

For additional security, configure a GitHub environment:

1. Go to repository "Settings" > "Environments"
2. Click "New environment"
3. Name it `pypi`
4. Add protection rules:
   - Required reviewers (optional)
   - Deployment branches: `main` (the publish job runs on pushes to `main`)
5. Click "Configure environment"

### 3. Allow GitHub Actions to Create Pull Requests

release-please opens the release PR with `GITHUB_TOKEN`:

1. Go to repository "Settings" > "Actions" > "General"
2. Under "Workflow permissions", enable "Allow GitHub Actions to create and approve pull requests"

## Release Process

Releases are automated with release-please. Configuration lives in `release-please-config.json` and the current version in `.release-please-manifest.json`.

1. **Merge changes to `main` using Conventional Commits**
   - `fix:` → patch release
   - `feat:` → minor release
   - `feat!:` / `BREAKING CHANGE:` footer → major release
   - `chore:`, `ci:`, `docs:`, etc. do not trigger a release on their own

2. **Review the release PR**
   - release-please keeps a `chore(main): release X.Y.Z` PR up to date with the next version and changelog

3. **Merge the release PR**
   - release-please tags `vX.Y.Z` and creates the GitHub release
   - The same workflow run tests, builds and publishes to PyPI

4. **Verify Publication**
   - Check PyPI: https://pypi.org/project/simple-saga/
   - Check GitHub Releases: https://github.com/wakita181009/simple-saga/releases

To force a specific version, add a `Release-As: X.Y.Z` footer to a commit on `main`.

## Troubleshooting

### Build Fails on CI

1. **Lint errors**
   ```bash
   # Run locally to fix issues
   uv run ruff check simple_saga --fix
   uv run ruff format simple_saga
   ```

2. **Type check errors**
   ```bash
   # Run locally to identify issues
   uv run ty check simple_saga
   ```

3. **Test failures**
   ```bash
   # Run tests locally
   uv run pytest tests/ -v
   ```

### PyPI Publishing Fails

1. **Trusted Publishing not configured**
   - Verify setup at https://pypi.org/manage/account/publishing/
   - Ensure environment name matches (`pypi`)

2. **Version already exists**
   - PyPI doesn't allow re-uploading same version
   - Release a new version (e.g. push a `fix:` commit or use a `Release-As:` footer)

3. **Package name conflict**
   - Verify package name in `pyproject.toml`
   - Check if name is available on PyPI

### Release PR Is Not Created

1. **Actions cannot create pull requests**
   - Enable "Allow GitHub Actions to create and approve pull requests" (see Setup Instructions)

2. **No releasable commits**
   - Only `feat:`, `fix:` and breaking changes trigger a release PR

## Best Practices

### Version Numbering

Follow [Semantic Versioning](https://semver.org/):
- **MAJOR**: Breaking changes (e.g., `1.0.0` → `2.0.0`)
- **MINOR**: New features (e.g., `1.0.0` → `1.1.0`)
- **PATCH**: Bug fixes (e.g., `1.0.0` → `1.0.1`)

### Pre-release Testing

Before merging a release PR:
1. Run full test suite locally
2. Test installation in clean environment:
   ```bash
   python -m venv test_env
   source test_env/bin/activate
   pip install dist/simple_saga-*.whl
   python -c "from simple_saga import SimpleSaga; print('OK')"
   ```

### Changelog Maintenance

`CHANGELOG.md` is generated by release-please from commit messages. Write clear Conventional Commit subjects instead of editing the changelog by hand.

## Monitoring

### GitHub Actions Dashboard

- View all workflow runs: https://github.com/yourusername/simple-saga/actions
- Set up notifications for failed workflows
- Review logs for debugging

### PyPI Statistics

- Download statistics: https://pypistats.org/packages/simple-saga
- Monitor for issues or unexpected downloads

## Security Considerations

1. **Never commit API tokens** - Use GitHub Secrets or Trusted Publishing
2. **Use environment protection** - Require reviews for production deployments
3. **Pin action versions** - Use specific versions (e.g., `v4` not `@latest`)
4. **Audit dependencies** - Regularly update and audit dependencies
5. **Code signing** - Consider signing releases with GPG

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [uv Documentation](https://docs.astral.sh/uv/)
- [PyPI Trusted Publishers](https://docs.pypi.org/trusted-publishers/)
- [Semantic Versioning](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)

## Support

For issues with CI/CD:
- Check GitHub Actions logs
- Review this documentation
- Open an issue at https://github.com/yourusername/simple-saga/issues