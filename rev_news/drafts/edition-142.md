---
title: Git Rev News Edition 142 (December 31st, 2026)
layout: default
date: 2026-12-31 12:06:51 +0100
author: chriscool
categories: [news]
navbar: false
---

## Git Rev News: Edition 142 (December 31st, 2026)

Welcome to the 142nd edition of [Git Rev News](https://git.github.io/rev_news/rev_news/),
a digest of all things Git. For our goals, the archives, the way we work, and how to contribute or to
subscribe, see [the Git Rev News page](https://git.github.io/rev_news/rev_news/) on [git.github.io](https://git.github.io).

This edition covers what happened during the months of November and December 2026.

## Discussions

<!---
### General
-->

<!---
### Reviews
-->

### Support

+ [[PATCH 0/2] odb/source-loose: fix failing existence checks caused by stale cache](https://lore.kernel.org/git/20261104-pks-odb-loose-stale-cache-v1-0-a00d5cdb5e7d@pks.im)

  Patrick Steinhardt sent a small patch series to fix a bug that
  Patrick Ohly had reported the day before in a
  [bug report](https://lore.kernel.org/git/yrjh1p92qc7w.fsf@pohly-mobl1.fritz.box)
  titled "Lazy fetch in partial clone fails with 'not our ref' since
  5946a564 (odb/source: make read_object_info() pluggable)".

#### The bug report

  Patrick Ohly explained that `git merge` in a blobless partial clone
  had started to fail with errors like:

  ```
  fatal: remote error: upload-pack: not our ref 27b64cc8...
  fatal: could not fetch 3c804b88... from promisor remote
  ```

  This had "completely broken the merging of PRs" in the Kubernetes
  CI, and the project had to revert to Git 2.52.0 to get unblocked.
  The report, which included an analysis made by an AI agent, came
  with simple reproduction steps using the Kubernetes repository on
  GitHub, and with a bisection pointing to commit 5946a564cdd
  (odb/source: make `read_object_info()` function pluggable,
  2026-03-05), which first appeared in Git 2.54.0. That commit was
  part of Patrick Steinhardt's long running effort to make Git's
  object database (ODB) "pluggable", so that different storage
  backends could be used.

#### Some context

  In a partial clone, some objects, for example all the blobs when
  `--filter=blob:none` is used, are not downloaded when cloning.
  Instead they are "lazily" fetched from a so-called "promisor
  remote" when they are needed. To avoid fetching missing objects one
  by one, which would be very slow, some commands first check which
  objects are missing, and then "prefetch" them all in a single batch.

  Loose objects, which are objects stored each in its own file instead
  of in a packfile, live under `.git/objects/XX/` "sharding"
  directories, where `XX` is the first byte of the object ID in
  hexadecimal. To quickly answer the question of whether an object
  exists, Git maintains a "loose object cache". It consists of a
  bitmap that records which sharding directories have already been
  scanned, and of a tree containing the IDs of all the objects found
  in these directories. The cache is lazily populated: when asked
  about an object, Git scans the whole sharding directory it would
  live in, if that hasn't been done already.

  This cache is only used for lookups passing the `OBJECT_INFO_QUICK`
  flag, which tells Git that the caller prefers speed over accuracy
  and is ready to deal with false negatives, that is with Git
  wrongly claiming that an object doesn't exist. For example the
  `OBJECT_INFO_FOR_PREFETCH` flag, used when checking which objects
  need to be prefetched, implies `OBJECT_INFO_QUICK`. Non-QUICK reads
  that fail to find an object are instead retried after re-scanning
  the object database.

#### Analysis of the bug

  Kristofer Karlsson replied to the bug report with an analysis of
  the root cause. He found that the object the server refused was not
  part of either side of the merge, nor of the merge base. It was
  actually the content-merged blob that `git merge` had just written
  as a loose object. As writing a loose object didn't update the
  cache, the cache became stale if the corresponding sharding
  directory had already been scanned, which happened as the merge
  code had performed a QUICK lookup for prefetching. So the checkout
  of the merge result thought the blob was missing and asked the
  server for it. The server rejected the whole batch, and Git died
  on the first object in that batch that was really missing, which
  explained why the two object IDs in the error messages differed.

  Kristofer also noted that the bug was older than commit 5946a564cdd.
  Before that commit, any non-QUICK lookup that failed to find an
  object threw away the whole loose object cache, and such lookups
  happened in practice between writing the merged blob and checking
  out the result, so the stale cache was discarded before anything
  could use it. He said he had a local fix that inserted newly
  written objects into the cache when their sharding directory had
  already been scanned, but wanted to get Patrick Steinhardt's
  thoughts first, as Patrick had been reworking this area of the
  code.

  Patrick Ohly asked why the bug had suddenly started to appear, as
  Kubernetes had been using Git 2.54.0 for several days without
  issues. Patrick Steinhardt replied that it depended on the actual
  object IDs being merged: at least one object involved in the merge
  needed to share its first two hex characters with a newly written
  merged object. He also confirmed he could reproduce the bug, and
  pointed to his patch series.

#### The patch series

  The first patch in Patrick Steinhardt's series was a small
  refactoring extracting the logic that retrieves the bitmap and mask
  for a given object ID into a new `subdir_seen_bitmap()` function.

  The second patch used that new function in a new
  `loose_cache_mark_seen()` function that inserts an object into the
  cache, but only if its sharding directory had already been
  scanned, as otherwise the next read would populate the cache
  anyway. That new function was then called after successfully
  writing a loose object.

  The commit message of the second patch described in detail the
  four steps leading to the failure, from
  `prefetch_for_content_merges()` populating the cache, to
  `prefetch_cache_entries()` reporting the merged blobs as missing
  when checking out the merge result. It also explained why 5946a564cdd
  had intentionally stopped flushing the loose object cache when a
  non-QUICK read failed: such a read doesn't use the cache, so
  flushing it couldn't help that read find the object. The previous
  behavior had worked "only by chance", and just restoring the cache
  flushing wouldn't address the root cause. A new test was also added
  to `t5616-partial-clone.sh`.

#### Reviews

  Kristofer reviewed the series, saying that the fix looked good, and
  that he had verified that the new test failed without it. He noted
  that his own local fix was logically equivalent, "which is a good
  sign, though perhaps that biased my review." Derrick Stolee agreed
  that the fix looked good, and Junio Hamano, the Git maintainer,
  thanked them both.

  Junio also commented on the second patch, explaining why he had
  been briefly puzzled by some code related to SHA-1/SHA-256
  interoperability being present in one of the functions modified by
  the patch but not in the other one, before concluding "Looking very
  good."

  Meanwhile Toon Claes had commented on the first patch, wondering if
  a `uint32_t` cast should be used instead of a `size_t` one, as the
  type of the mask had been changed.

#### Is QUICK a good idea?

  Jeff King, alias Peff, replied to the second patch that, while he
  didn't doubt the described sequence of events, it seemed to point
  to a separate underlying bug. Anybody passing the QUICK flag should
  be prepared to get a false negative and recover reasonably. But in
  this case a false negative led to a fetch for an object that only
  existed locally, and that fetch failed in
  `promisor_remote_get_direct()`. As fetch requests are
  all-or-nothing, one object wrongly considered missing also meant
  that nothing could be prefetched.

  Peff therefore wondered whether `prefetch_cache_entries()`, and any
  other caller using `OBJECT_INFO_FOR_PREFETCH`, should stop using the
  QUICK flag. This would cause some re-scanning of the local pack
  list, which is not that expensive compared to the fetch that
  follows, though some refactoring could be needed to avoid
  re-scanning once per object when prefetching a million objects.

  He argued that Patrick's fix was leaving many similar cases
  unaddressed. An object might fail to be seen because it had been
  moved into a new pack by a concurrent `git repack`, or because it
  had been written as a loose object by another process, for example
  `git hash-object -w` in a script. He described how `git log` in a
  partial clone could racily hit the same problem through
  `diff_queued_diff_prefetch()`. So while Patrick's patch was "fixing
  a real case and not making anything worse", Peff thought it was
  "the tip of the iceberg".

  Peff also suggested reconsidering the change made in 5946a564cdd, as
  a failing non-QUICK read is a good hint that information about the
  object database is stale, and thus a good time to flush the caches.
  In a side note, he mentioned that caches can also cause false
  positives, for example when an object is pruned by a concurrent
  maintenance job, but that this is a more general problem with racy
  pruning in Git.

  Patrick agreed that Peff had a valid point, and said he was "almost
  urged to just drop the QUICK flag altogether", as it was a source of
  bugs, and he wouldn't be surprised if edge cases could be found in
  all its remaining users. He still thought his fix was valuable, as
  it made the cache reflect what the process itself had just done,
  and proposed to move ahead with it while investing more time in
  this problem space later. He disagreed though about flushing the
  caches on every failed non-QUICK read, as sometimes an object is
  really missing and the caller just wants to know about it.

  Junio agreed that the change at least hid this specific failure
  mode, and proposed adding a "NEEDSWORK" comment above the definition
  of `OBJECT_INFO_FOR_PREFETCH` in `odb.h`, saying that the use of
  QUICK should be reconsidered in this context. Patrick found that
  sensible, but wondered if such a comment should rather be applied
  to `OBJECT_INFO_QUICK` itself, as he considered it "way too much of
  a foot gun".

  Peff replied that getting rid of QUICK would require checking
  whether the performance problems it was introduced to address still
  existed. For example 5827a03545 (fetch: use "quick" has_sha1_file
  for tag following, 2016-10-13) had reported a 99% speedup. Although
  pack re-scanning had become much faster since then, Peff measured
  that removing QUICK from that code path still made the
  intentionally pathological `p5550` performance test go from 0.10 to
  1.42 seconds. He also noted that `odb_has_object()` now uses the
  QUICK behavior by default, unless the `ODB_HAS_OBJECT_RECHECK_PACKED`
  flag is passed, which would make users of QUICK annoying to find.

  Patrick replied that he hadn't proposed ripping QUICK out without a
  deeper look, and that the more interesting question was whether
  such code paths behaved correctly in all cases with concurrent
  repository maintenance and promisor remotes, because "if the answer
  is 'no' then that makes the performance win rather moot." He didn't
  plan to look at it right away, but thought it might be worth
  revisiting "in the not-too-distant future".

#### Conclusion

  Thanks to a detailed bug report from Patrick Ohly, a precise
  analysis by Kristofer, and a quick fix by Patrick Steinhardt, a
  regression that broke merges in partial clones, and notably the
  Kubernetes CI, got a fix only a day after being reported. The patch
  series was merged into the 'master' branch without changes (and
  without the suggested comment) and is part of Git 2.98.0, released
  on December 21, 2026. It is also marked to be merged into the
  maintenance track.

  The discussion that followed, mostly between Peff and Patrick, also
  highlighted that the `OBJECT_INFO_QUICK` flag, especially when used
  for prefetching in partial clones, can lead to similar failures in
  other situations, which might lead to further improvements in the
  future.

<!---
## Developer Spotlight:
-->

## Other News

__Various__


__Light reading__

<!---
__Easy watching__
-->

__Git tools and sites__


## Releases

+ Git [2.98.0](https://lore.kernel.org/git/xmqqa4lya7or.fsf@gitster.g/),
[2.98.0-rc2](https://lore.kernel.org/git/xmqq5wwv92uq.fsf@gitster.g/),
[2.98.0-rc1](https://lore.kernel.org/git/xmqq4icp2evd.fsf@gitster.g/)
+ Git for Windows [v2.98.0-rc1(1)](https://github.com/git-for-windows/git/releases/tag/v2.98.0-rc1.windows.1),
[v2.98.0-rc0(1)](https://github.com/git-for-windows/git/releases/tag/v2.98.0-rc0.windows.1)
+ libgit2 [2.0.0](https://github.com/libgit2/libgit2/releases/tag/v2.0.0),
[1.9.8](https://github.com/libgit2/libgit2/releases/tag/v1.9.8)
+ go-git [6.0.0-beta.2](https://github.com/go-git/go-git/releases/tag/v6.0.0-beta.2)
+ JGit [8.0.0](https://github.com/eclipse-jgit/jgit/releases/tag/v8.0.0.202612011533-r)
+ GitHub Enterprise [3.23.0](https://docs.github.com/enterprise-server@3.23/admin/release-notes#3.23.0),
[3.22.8](https://docs.github.com/enterprise-server@3.22/admin/release-notes#3.22.8),
[3.21.13](https://docs.github.com/enterprise-server@3.21/admin/release-notes#3.21.13),
[3.20.15](https://docs.github.com/enterprise-server@3.20/admin/release-notes#3.20.15),
[3.19.19](https://docs.github.com/enterprise-server@3.19/admin/release-notes#3.19.19),
[3.22.7](https://docs.github.com/enterprise-server@3.22/admin/release-notes#3.22.7),
[3.21.12](https://docs.github.com/enterprise-server@3.21/admin/release-notes#3.21.12),
[3.20.14](https://docs.github.com/enterprise-server@3.20/admin/release-notes#3.20.14),
[3.19.18](https://docs.github.com/enterprise-server@3.19/admin/release-notes#3.19.18)
+ GitLab [19.7](https://docs.gitlab.com/releases/19/gitlab-19-7-released/),
[19.6.4, 19.5.11, 19.4.13](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-4-released/),
[19.6.3, 19.5.10, 19.4.12](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-3-released/)
+ Gitea [29.0.0](https://github.com/go-gitea/gitea/releases/tag/v29.0.0),
[28.5.0](https://github.com/go-gitea/gitea/releases/tag/v28.5.0)
+ Bitbucket Data Center [11.0](https://confluence.atlassian.com/bitbucketserver/release-notes-872139866.html)
+ GitKraken [12.8.0](https://help.gitkraken.com/gitkraken-desktop/current/),
[12.7.1](https://help.gitkraken.com/gitkraken-desktop/current/)
+ GitHub Desktop [4.0.1](https://desktop.github.com/release-notes/),
[4.0.0](https://desktop.github.com/release-notes/),
[3.7.2](https://desktop.github.com/release-notes/)
+ lazygit [0.69.0](https://github.com/jesseduffield/lazygit/releases/tag/v0.69.0),
[0.68.0](https://github.com/jesseduffield/lazygit/releases/tag/v0.68.0),
[0.67.0](https://github.com/jesseduffield/lazygit/releases/tag/v0.67.0)
+ Git Cola [4.21.0](https://github.com/git-cola/git-cola/releases/tag/v4.21.0)
+ GitButler [0.23.8](https://github.com/gitbutlerapp/gitbutler/releases/tag/release/0.23.8),
[0.23.7](https://github.com/gitbutlerapp/gitbutler/releases/tag/release/0.23.7)
+ delta [0.26.3](https://github.com/dandavison/delta/releases/tag/0.26.3),
[0.26.2](https://github.com/dandavison/delta/releases/tag/0.26.2),
[0.26.1](https://github.com/dandavison/delta/releases/tag/0.26.1),
[0.26.0](https://github.com/dandavison/delta/releases/tag/0.26.0),
[0.25.0](https://github.com/dandavison/delta/releases/tag/0.25.0),
[0.24.0](https://github.com/dandavison/delta/releases/tag/0.24.0)
+ Kinetic Merge [1.27.0](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.27.0),
[1.26.4](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.26.4),
[1.26.3](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.26.3),
[1.26.2](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.26.2),
[1.26.1](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.26.1)
+ git-credential-oauth [0.19.0](https://github.com/hickford/git-credential-oauth/releases/tag/v0.19.0),
[0.18.2](https://github.com/hickford/git-credential-oauth/releases/tag/v0.18.2),
[0.18.1](https://github.com/hickford/git-credential-oauth/releases/tag/v0.18.1)
+ git-cl [1.10.0](https://github.com/BHFock/git-cl/releases/tag/1.10.0),
[1.9.2](https://github.com/BHFock/git-cl/releases/tag/1.9.2)
+ GitHub CLI [2.108.0](https://github.com/cli/cli/releases/tag/v2.108.0),
[2.107.0](https://github.com/cli/cli/releases/tag/v2.107.0),
[2.106.1](https://github.com/cli/cli/releases/tag/v2.106.1)
+ GitLab CLI [1.141.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.141.0),
[1.140.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.140.0),
[1.139.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.139.0),
[1.138.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.138.0),
[1.137.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.137.0),
[1.136.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.136.0),
[1.135.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.135.0),
[1.134.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.134.0)

## Credits

This edition of Git Rev News was curated by
Christian Couder &lt;<christian.couder@gmail.com>&gt;,
Jakub Narębski &lt;<jnareb@gmail.com>&gt;,
Markus Jansen &lt;<mja@jansen-preisler.de>&gt; and
Kaartic Sivaraam &lt;<kaartic.sivaraam@gmail.com>&gt;
with help from XXX.
