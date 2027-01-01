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

### General

+ [Outreachy selection results](https://lore.kernel.org/git/404de366-7e2f-4fe1-837c-03ad9302bba5@gmail.com/)

The Git project has selected two contributors for Outreachy:

- Okhuomon Ajayi will work on "Reduce Git's global state to enable
  Git's libification", co-mentored by Usman Akinyemi and Kaartic
  Sivaraam.
- Cynthia Uche will work on "Improve how command arguments and options
  are scanned and parsed", co-mentored by Christian Couder and
  Siddharth Asthana.

Congratulations to both, and many thanks to all the other contributors
who applied for this round!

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

## Developer Spotlight: Siddharth Shrimali

_Editor’s note: This edition features a retrospective interview with a
contributor who worked on Git through a mentoring program. We hope
the reflections shared by the GSoC contributor will provide an
insightful perspective that benefits the community. As always, we
welcome your thoughts and feedback!_

* **Who are you and what do you do?**

  My name is Siddharth Shrimali, and I’m currently an undergraduate
  Computer Science student at [Walchand College of Engineering, Sangli](https://www.walchandsangli.ac.in/),
  India. I love building systems from scratch and find it fascinating
  to understand how things work under the hood, which is probably why
  most of my programming is in C. I also have experience with Java
  and have recently been exploring Rust.

  I started contributing to open source in 2025, initially with small
  fixes, and eventually found my way into Git itself.

* **How did you initially become interested in contributing to Git,
  and what motivated you to choose it as your GSoC project?**

  A lot of my interest in Linux and open source developed through
  my college's tech club, [Walchand Linux Users' Group (WLUG)](https://wcewlug.org/).

  I had been using Git for quite a while when one day I decided to
  start fiddling around with it. I came across `git rebase -i`,
  which fascinated me at the time. I remember thinking,
  "This is interesting! I wonder how this actually works underneath..."
  That curiosity eventually led me to explore Git's source code
  and, later, start contributing to it.

  As for GSoC, I honestly didn't even know about the program initially.
  One of my friends, [Bhargav](https://www.linkedin.com/in/bhargav-joshi-24747bj/), who was contributing to the Linux
  kernel, introduced me to it.

  I chose the project **["Improve Disk Space Recovery for Partial Clones"](https://summerofcode.withgoogle.com/programs/2026/projects/hs14IFAn)**.
  I enjoy working with storage management, so it felt like a great
  opportunity to explore something I genuinely found interesting.

  I didn't start contributing with the sole intention of getting into
  GSoC. I wanted to keep contributing regardless of the outcome, and
  getting selected was a very pleasant surprise :)

* **How do you feel your contribution has impacted the Git community
  or the broader open source ecosystem?**

  To summarise, my project addresses an issue with partial clones,
  where files that Git downloads lazily can accumulate over time
  and gradually take up a significant amount of disk space. I
  implemented a new [`git repack --drop-filtered`](https://git-scm.com/docs/git-repack#Documentation/git-repack.txt---drop-filtered)
  option, along with a `dry-run` mode, which allows users to
  remove eligible locally downloaded blobs while retaining
  the ability to fetch them again when needed.

  I usually go through the Git mailing list every couple of days to
  keep up with what's happening in the project. And I was actually
  happy when I saw people reporting bugs in my feature : )

  Now, I know that bugs aren't exactly something you're supposed to
  celebrate, but, it meant that people had started using the feature,
  trying it out, and finding things that I might not have caught
  during development! Of course, I would rather have no bugs at all,
  but seeing people actually use your work is a pretty great feeling.

  More recently, another Git contributor built on top of this work
  and submitted a [follow-up contribution](https://www.linkedin.com/in/bhargav-joshi-24747bj/)
  introducing additional functionality. It's really nice to see
  something you worked on being picked up and improved by someone else :)

* **Is there any aspect of Git that you now see differently after
  having contributed to it?**

  Absolutely! Before contributing, I knew how to use Git, but I had
  very little understanding of what actually happened internally when
  I ran its commands.

  After spending months reading its source code, I've realised just
  how much goes on behind seemingly simple commands and developed a much
  greater appreciation for the existing codebase. Even something like
  `git add` involves several layers of object handling, index updates,
  safety checks, and a lot of interesting engineering decisions behind it : )

  Glad to be a part of it! :-)

* **How do you balance your contributions with other responsibilities
  like work or school?**

  During the community bonding period, my semester examinations took up
  quite a bit of time. My GSoC mentors were very understanding and
  encouraged me to prioritise my exams at that point, so thanks [Christian](https://www.linkedin.com/in/christian-couder-569a731/)
  and [Siddharth](https://www.linkedin.com/in/edith007/) :-)

  Apart from that, I didn't face any major issues with my university. They
  granted me leave to work on the project, which was really supportive of
  them.

* **Can you share how GSoC helped enhance your technical and
  non-technical skills (like communication, project management,
  etc.)?**

  Technically, the biggest improvement was probably my ability to
  navigate and understand a large existing codebase. Before this, most
  of my programming experience involved writing smaller projects.
  Working on Git taught me how to understand existing abstractions,
  trace execution across different files, and make changes while
  respecting the existing architecture and backward compatibility.

  On the non-technical side, the Git mailing list was a completely
  new experience for me. Learning to prepare patches, send revisions,
  respond to reviews, and communicate technical decisions was a
  significant learning experience.

  I also started writing blogs to document my GSoC journey. This was
  my first time consistently writing technical blogs. Trying to explain
  complicated Git internals in a way that someone unfamiliar with them
  could understand helped me improve how I communicate technical concepts.
  Might as well check it out: [Here](https://siddharth.shrimali.info/#posts) ;)

  I also got the opportunity to attend [Git Merge 2026](https://git-merge.com/)
  in Portugal after GSoC. Thanks to the Git community! Getting to
  interact with people from the Git community and others beyond
  mailing-list discussions was a wonderful experience!

* **What was your biggest takeaway or learning from GSoC that
  you now apply regularly in your work?**

  One thing that has really stuck with me is to read the code before
  writing the code. This might sound fairly obvious, but I think it's
  something that's easy to forget when you're about to start writing
  a solution. I learned this very early during the coding period.
  My initial approach involved implementing a custom object enumerator
  for the project. 

  I spent quite some time writing it, only to realise that Git already
  had existing machinery that could be reused. I had to discard a
  considerable amount of code and rethink my approach. At that time,
  it was a little frustrating, especially after spending so much time
  writing it. But looking back, it was one of the most valuable lessons
  from the entire project.

  Sometimes the best code you write is the code you realise you don't
  need to write :-)

* **What was the biggest challenge you faced during your contributions
  to Git, and how did you overcome it?**

  I think the biggest challenge was understanding the existing
  architecture well enough to make changes safely. The project sounds
  relatively straightforward at first: identify large blobs that have
  been downloaded locally and remove them to reclaim disk space. But
  the difficult part is making absolutely sure that deleting an object
  doesn't result in permanent data loss.

  There were several occasions when my initial assumptions turned out
  to be wrong. One example was discovering that `git repack` handles
  promisor objects through a separate path, which meant my initial
  enumeration approach wasn't even looking at the objects I actually
  needed to process. There were also smaller debugging issues that
  sometimes took hours to understand. I remember spending quite some
  time investigating an issue that eventually turned out to be a
  misunderstanding of how one of the existing command-line options
  worked.

  What helped me most was reading existing implementations, going
  through previous commits, and discussing design decisions with my
  mentors and understanding the implications of a change before
  implementing it.

* **Have you thought about mentoring new GSoC / Outreachy students?**

  Absolutely!! I would love to give back to the community and help
  new contributors navigate the initial hurdles I faced and maybe
  also learn something new!

  I think explaining something to another person is a great way to
  improve your own understanding of it. So it's a win-win! :-)

* **If you could get a team of expert developers to work full time on
  something in Git for a full year, what would it be?**

  I would probably dedicate that time to improving Git's partial clone
  support and repository maintenance.

  Having spent an entire summer working on partial clones, I suppose
  I'm a little biased now! :) Jokes apart, I feel there's still a lot
  of room for improvement in this area.

* **If you could remove something from Git without worrying about
  backwards compatibility, what would it be?**

  I would probably remove some of the limitations around rewriting
  history and introduce something inspired by [Mercurial](https://www.mercurial-scm.org/)'s
  [Changeset Evolution](https://mercurial-scm.org/doc/evolution/).

  When rewriting history in Git, for example by amending or rebasing
  commits, the rewritten commits receive new commit IDs. Although Git
  provides mechanisms such as reflogs for local recovery or patch-IDs
  to compare rewritten series, it doesn't natively maintain an explicit,
  shared predecessor-to-successor relationship in the commit graph
  itself.

  As far as I am aware, Mercurial addresses this through obsolescence
  markers, which mark changesets as obsolete and record their successors.
  Preserving these explicit relationships can make managing frequently
  revised patch series easier.

* **What upcoming features or changes in Git are you particularly
  excited about?**

  I am particularly interested in following Git's ongoing work towards
  SHA-256 object format support and how widely these repositories are
  supported as the work progresses. I am also curious to see how hosting
  platforms and other tools in the ecosystem adapt to it. ;-)

* **What is your toolbox for interacting with the mailing list and for
  development of Git?**

  My development setup is fairly simple: I use Vim and Git (of course)
  constantly, switching between a standalone terminal and [Zed](https://zed.dev/)
  as needed.

  I also use GitLab to maintain my development branches and keep track
  of reviews and revisions. Nothing too fancy :)

* **What is your advice for people who want to start Git development?
  Where and how should they start?**

  I would say, start by exploring the codebase and picking something
  that genuinely interests you. Read the existing code, follow the
  discussions on the mailing list, and don't hesitate to ask questions.
  There's a lot to learn from other contributors and the community,
  especially through code reviews.

  And don't worry about getting everything right the first time.
  Be open to feedback, keep experimenting, and most importantly, enjoy
  the process :-)

* **Would you recommend other students or contributors to participate
  in the GSoC, Outreachy or other mentoring programs, working on
  Git? Why? Do you have advice for them?**

  Absolutely! I would recommend it, but my advice would be to be
  genuinely interested in the project rather than focusing solely on
  getting selected. I started contributing to Git without even knowing
  about GSoC, and I think learning from experienced developers and
  becoming part of the community are just as valuable as getting
  selected. :)

  All the best!


## Other News

__Various__

+ [What's new in Git 2.98.0?](https://about.gitlab.com/blog/whats-new-in-git-2-98-0/)
  by Kaartic Sivaraam on GitLab Blog.
  Covers headline changes for Git 3.0
  (SHA-256 as default hash for **new** repositories,
  reftable as the default reference storage format,
  `main` as the default branch name,
  Rust as a required build dependency),
  storage layer becoming pluggable (though currently only with the `files` backend),
  a [new tutorial](https://git-scm.com/docs/gittutorial) and a [guide to merge conflicts](https://git-scm.com/docs/gitmergeconflicts),
  [`git blame`](https://git-scm.com/docs/git-blame) using `.git-blame-ignore-revs` as the default for `blame.ignoreRevsFile`,
  [`includeIf`](https://git-scm.com/docs/git-config#_includes) learning to match the machine's hostname with [`hostname:`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-hostname),
  adding `@{p}` as shorthand for `@{push}`,
  [`git history`](https://git-scm.com/docs/git-history) picking up `squash` command,
  and more.
+ [Highlights from Git 2.98](https://blog.github.com/open-source/git/highlights-from-git-2-98/)
  by Elijah Newren (@newren) on GitHub Blog.
  Covers `incremental` mode for [`transfer.connectivityCheck`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-transferconnectivityCheck) setting for faster pushes into large repositories,
  `git status` now suggesting `git merge --continue`,
  nanosecond timestamps without recompiling with the new [`core.useNanosec`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coreuseNanosec) setting,
  [`hook.<event>.enabled`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-hookfriendly-nameenabled) set to `false` now disabling not only hook in question defined in configuration, but now also when it is a traditional script in your hooks directory,
  the new [`--show-object-format`](https://git-scm.com/docs/git-ls-remote#Documentation/git-ls-remote.txt---show-object-format) option for `git ls-remote`,
  and more.
+ [Git 2.98 Released In Closing In On Git 3.0](https://www.phoronix.com/news/Git-2.98-Released),
  a short note by Michael Larabel on Phoronix.
+ [Git prepares for its 3.0 release](https://lwn.net/Articles/1113183/)
  by Daroc Alden on LWN\.net
  ([link for not those not subscribed to LWN.net](https://lwn.net/SubscriberLink/1113183/c9e242b2d7a591a6/).
  Covers mainly the SHA-256 transition.
+ Google and the Gerrit community have shared plans to adopt SHA-256
  in JGit and Gerrit in 2027. Neither supports it yet, while [Git 3.0](https://git-scm.com/docs/BreakingChanges#_git_3_0)
  is set to make it the default for new repositories. See the
  GerritMeets talks
  [SHA-256 in JGit: Why, What, and When](https://www.youtube.com/watch?v=F5ET0oSBiko)
  by Xing Huang of Google, and
  [SHA-256 is coming to Gerrit](https://www.youtube.com/watch?v=njRmuMqTM-I)
  by Luca Milanesio of GerritForge.
+ [SHA-256 Git repositories are now in public preview](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/)
  on GitHub Blog.
    + See also [GitLab now supports SHA256 repositories](https://about.gitlab.com/blog/gitlab-now-supports-sha256-repositories/),
      mentioned in [Git Rev News Edition #114](https://git.github.io/rev_news/2024/08/31/edition-114/).
    + Contrast [Git 3.0's upcoming SHA-256 default will be a costly mistake](https://blog.gitbutler.com/git-3-sha-256),
      mentioned in [Git Rev News Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/).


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
