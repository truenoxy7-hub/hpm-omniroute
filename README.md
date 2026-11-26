# HPM OmniRoute build pipeline

Experimental, independently built OmniRoute pilot. No club data, private HPM application code, provider keys or production configuration belongs in this public repository.

- Upstream: [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) at `73b23ce0511bbe648fc45393fe2db5462e9654c1` (3.8.54).
- Reviewed local patch commit: `dec9722aabd8069dfe289f5c726e1d4cfacae55c`.
- Expected patch file: `hpm-omniroute.patch` at repository root. SHA-256: `29df5cd3986c9abee01ddaa8534f8d18854b281c4eeda4edc72830f9f842bdb3`.
- Workflow: manual dispatch only, standard Linux runner, bounded to 90 minutes. Build from pinned source, replay 60 unit tests without network, start an isolated container without network, then publish an experimental candidate to GHCR with the pipeline commit in the tag.
- No provider credentials in CI; no external inference in the tests. The build itself downloads upstream source and build dependencies.
- Unit tests and startup smoke are not proof that every runtime route is guarded or that a provider can never charge. Do not enable live inference or attach a production credential until compiled-path, egress, account and billing gates have been validated separately. No production deployments or automatic renewals.

Upstream MIT license preserved in LICENSE.
