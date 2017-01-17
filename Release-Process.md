# How to Release the Canonical Distribution of Kubernetes

## Prerelease

- [ ] Determine release date
- [ ] Prepare documentation PRs upstream
- [ ] Generate changelogs and credits
- [ ] Generate release notes
- [ ] Regression Tests
- [ ] Green Grid of Testing Goodness aka. all tests pass

## Release

- [ ] Create release branch
- [ ] Tag n' Release
- [ ] Push individual charm revisions to the charm store
      - [ ] Check permissions in the charm store in edge
      - [ ] Check permissions in the charm store in stable
- [ ] Push canonical-kubernetes bundle to the charm store
      - [ ] Check permissions in the charm store in edge
      - [ ] Check permissions in the charm store in stable
- [ ] Push kubernetes-core bundle to the charm store
      - [ ] Check permissions in the charm store in edge
      - [ ] Check permissions in the charm store in stable

## Post-release activities

- [ ] Post changelog/announcement on insights.ubuntu.com
- [ ] Announce EOL of older versions if appropriate
- [ ] Announce on appropriate SIG/upstream mailing lists
- [ ] Ping James Donner for social media announcements
- [ ] Post on /r/kubernetes and other tech-related sites