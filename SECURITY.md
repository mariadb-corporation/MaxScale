# Security Policy

## Status of this repository

The Open Source version of MaxScale in this repository is no longer
supported or maintained. No security fixes are made here, on any
branch, and none will be backported to it.

Vulnerabilities are fixed only in the supported versions of MaxScale,
which are available from MariaDB plc: https://mariadb.com/

If you run MaxScale built from this repository, or an old release that
corresponds to it, assume that it contains known vulnerabilities that
have been fixed in later versions.

## Reporting a vulnerability

Please do not report security problems in public: not as a pull
request, and not in a comment on an existing one.

Send the report to security@mariadb.com. Include:

- the MaxScale version, or the branch and commit, you tested,
- the configuration needed to trigger the problem,
- what an attacker can achieve, and the steps to reproduce it.

## What to expect

We check every report against the supported versions of MaxScale and
reply with the result. If a supported version is affected, the problem
is fixed there and announced in the release notes of the version that
contains the fix. If the problem has already been fixed, we tell you in
which version.

A report that affects only the code in this repository will be
acknowledged, but will not lead to a change here.
