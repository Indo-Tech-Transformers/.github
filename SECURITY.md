# Security policy

## Reporting a vulnerability

**Do not open a public issue for a security problem.**

Email **ittldigitalization@indo-tech.com** with the subject `SECURITY: <repository>` and include:

- what you found and where (repository, file, URL or screen)
- steps to reproduce it
- the impact you expect

We acknowledge reports within **2 working days** and aim to fix confirmed issues within
**30 days**, sooner for critical issues.

## Supported versions

Only the version on each repository's `main` branch (what runs in production) receives security fixes.

## Our practices

- Repositories are private, and access is granted per team on a least-privilege basis.
- Secrets live in environment files or the hosting platform's secret store, never in Git.
- Dependencies are kept up to date and checked for known vulnerabilities.
