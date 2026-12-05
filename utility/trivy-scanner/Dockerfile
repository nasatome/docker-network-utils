# Pinned by digest, not just by tag: a tag can be re-pointed (in March 2026
# malicious Trivy images were published under new tags on Docker Hub). The
# digest is the same on docker.io/aquasec/trivy and ghcr.io/aquasecurity/trivy.
# To update: pick a release that has been out for a few days with no advisory
# against it, compare its digest on both registries, and replace both parts.
FROM aquasec/trivy:0.77.0@sha256:6c905f47039ccead7e05e9c452b9a880e02d5a410d7eb6b70fa71fd9f7f54a36
RUN apk add --no-cache jq curl tzdata
ENTRYPOINT []
