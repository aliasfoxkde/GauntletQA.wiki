# Repository and Security

AStack uses protected branches, pull requests, automated quality gates and CodeQL. The checked-in `config/Safeguards.json` records the repository's branch-protection intent; current host settings and documented exceptions are in [`docs/REPOSITORY_SETUP.md`](https://github.com/aliasfoxkde/AStack/blob/3172e3f5d6a91047d8537f23ac24ab1b4263ddb5/docs/REPOSITORY_SETUP.md).

## Report a vulnerability

Do not publish sensitive exploit details in a public issue. Follow the private reporting instructions in [SECURITY.md](https://github.com/aliasfoxkde/AStack/blob/3172e3f5d6a91047d8537f23ac24ab1b4263ddb5/.github/SECURITY.md). Include affected commit/version, impact, reproduction, and a safe mitigation if known.

## Supply chain and adapter trust

Third-party skill text is executable guidance and must be reviewed as an input. Require immutable revision, source reference, review date, declared tools, and deviations before loading. Store credentials outside the skill catalog. Limit scans and adapters to the permissions they need; a router never grants permissions or waives required checks.
