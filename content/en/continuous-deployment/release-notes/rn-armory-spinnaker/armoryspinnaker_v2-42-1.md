---
title: v2.42.1 Armory Continuous Deployment Release (Spinnaker™ v1.42.0)
toc_hide: true
version: <!-- version in 00.00.00 format ex 02.23.01 for sorting, grouping -->
date: 2026-11-30
description: >
  Release notes for Armory Continuous Deployment v2.42.1.
---

<!--
MAKE SURE TO ADD 'LTS' OR 'FEATURE' TO THE TITLE TO INDICATE RELEASE CATEGORY.
FOR EXAMPLE, "Armory Continuous Deployment Release LTS" or "Armory Continuous Deployment Release Feature" so users know release category and support time period
-->

## 2026/11/30 release notes

>Note: If you experience production issues after upgrading Armory Continuous Deployment, roll back to a previous working version and report issues to [http://go.armory.io/support](http://go.armory.io/support).

## Security

Armory scans the codebase as we develop and release software. Contact your Armory account representative for information about CVE scans for this release.

## Breaking changes
<!-- Copy/paste from the previous version if there are recent ones. We can drop breaking changes after 3 minor versions. Add new ones from OSS and Armory. -->

> Breaking changes are kept in this list for 3 minor versions from when the change is introduced. For example, a breaking change introduced in 2.21.0 appears in the list up to and including the 2.24.x releases. It would not appear on 2.25.x release notes.

## Known issues
<!-- Copy/paste known issues from the previous version if they're not fixed. Add new ones from OSS and Armory. If there aren't any issues, state that so readers don't think we forgot to fill out this section. -->

## Highlighted updates

<!--
Each item category (such as UI) under here should be an h3 (###). List the following info that service owners should be able to provide:
- Major changes or new features we want to call out for Armory and OSS. Changes should be grouped under end user understandable sections. For example, instead of Deck, use UI. Instead of Fiat, use Permissions.
- Fixes to any known issues from previous versions that we have in release notes. These can all be grouped under a Fixed issues H3.
-->




###  Spinnaker community contributions

There have also been numerous enhancements, fixes, and features across all of Spinnaker's other services. See the
[Spinnaker v1.42.0](https://www.spinnaker.io/changelogs/1.42.0-changelog/) changelog for details.

## Detailed updates

### Bill Of Materials (BOM)

<details><summary>Expand to see the BOM</summary>
<pre class="highlight">
<code>artifactSources:
  dockerRegistry: docker.io/armory
dependencies:
  redis:
    commit: null
    version: 2:2.8.4-2
services:
  clouddriver:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  deck:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  dinghy:
    commit: 18d8ca386dd06e1b82df2be8523768a7fa7a5e57
    version: 2.42.1
  echo:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  fiat:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  front50:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  gate:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  igor:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  kayenta:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  monitoring-daemon:
    commit: null
    version: 2.26.0
  monitoring-third-party:
    commit: null
    version: 2.26.0
  orca:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  rosco:
    commit: 5401b4a75c25a13ad21f0ef93af59979fef8e585
    version: 2.42.1
  terraformer:
    commit: 16a62864783126d5c7413fb08a97e2ffc2894d31
    version: 2.42.1
timestamp: "2026-11-30 17:00:41"
version: 2.42.1
</code>
</pre>
</details>

### Armory


#### Armory Clouddriver - 2.42.0...2.42.1


#### Armory Deck - 2.42.0...2.42.1


#### Armory Terraformer - 2.42.0...2.42.1


#### Armory Echo - 2.42.0...2.42.1


#### Armory Dinghy - 2.42.0...2.42.1


#### Armory Fiat - 2.42.0...2.42.1


#### Armory Front50 - 2.42.0...2.42.1


#### Armory Gate - 2.42.0...2.42.1


#### Armory Igor - 2.42.0...2.42.1


#### Armory Kayenta - 2.42.0...2.42.1


#### Armory Orca - 2.42.0...2.42.1


#### Armory Rosco - 2.42.0...2.42.1



### Spinnaker


#### Spinnaker Clouddriver - 1.42.0


#### Spinnaker Deck - 1.42.0


#### Spinnaker Terraformer - 1.42.0


#### Spinnaker Echo - 1.42.0


#### Spinnaker Dinghy - 1.42.0


#### Spinnaker Fiat - 1.42.0


#### Spinnaker Front50 - 1.42.0


#### Spinnaker Gate - 1.42.0


#### Spinnaker Igor - 1.42.0


#### Spinnaker Kayenta - 1.42.0


#### Spinnaker Orca - 1.42.0


#### Spinnaker Rosco - 1.42.0


