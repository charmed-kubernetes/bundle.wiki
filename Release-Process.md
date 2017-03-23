# How to Release the Canonical Distribution of Kubernetes

## Prerelease

- [ ] Determine release date
- [ ] Prepare documentation PRs upstream **(Where? How?)**
- [ ] Generate changelogs and credits **(Where? How?)**
- [ ] Generate release notes **(Where? How?)**
- [ ] Regression Tests **(How do I run these?)**
- [ ] Green Grid of Testing Goodness aka. all tests pass **(Where do I check this?)**

## Release

**TODO: All of these steps need to show actual commands to run.**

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

- [ ] Post changelog/announcement on insights.ubuntu.com **(We do this? How?)**
- [ ] Announce EOL of older versions if appropriate **(Where?)**
- [ ] Announce on appropriate SIG/upstream mailing lists **(List the actual MLs, or where to find the list.)**
- [ ] Ping James Donner for social media announcements
- [ ] Post on /r/kubernetes and other tech-related sites **(List the others.)**