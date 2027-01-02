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
part of either side of the merge, or of the merge base. It was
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
  and submitted a [follow-up contribution](https://lore.kernel.org/git/pull.2352.v2.git.1797014251.gitgitgadget@gmail.com/)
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
  ([link for those not subscribed to LWN.net](https://lwn.net/SubscriberLink/1113183/c9e242b2d7a591a6/)).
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
+ The new [gitsecurityboundary(7)](https://git-scm.com/docs/gitsecurityboundary) manpage
  lists what Git protects you against and what's left to you.
  That makes it easier to tell whether a problem you found
  is really a security vulnerability in Git.
  Mentioned in [What's new in Git 2.98.0?](https://about.gitlab.com/blog/whats-new-in-git-2-98-0/).
    + This new documentation might have been inspired by the tales like
      [I got targeted](https://frankwiles.com/posts/i-got-targeted/) by Frank Wiles,
      mentioned in [Git Rev News Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/);
      see also [Making git hooks visible](https://nedbatchelder.com/blog/202610/making_git_hooks_visible)
      and [Making git hooks visible in fish shell](https://git.github.io/rev_news/2026/10/31/edition-140/)
      mentioned there too.
+ [Pushin becomes first Git forge to support post-quantum Git over SSH](https://pushin.eu/blog/2026-12-04-post-quantum-ssh)
  on Pushin\.eu blog.
  [Pushin.eu](https://pushin.eu/) is a Git hosting site
  advocating that it is hosted in Europe, under EU law;
  currently in invite-only beta.
  First mentioned in [Git Rev News Edition #139](https://git.github.io/rev_news/2026/09/30/edition-139/),
  then in [#140](https://git.github.io/rev_news/2026/10/31/edition-140/).
+ [GitLab.com now supports post-quantum SSH keys](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/)
  by Stan Hu on GitHub Blog.
    + For a context, you can read, for example
      [NSA Urging Rapid Transition to Post-Quantum Cryptography](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
      and [New Cryptanalytic Results Against ECC](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html) by Bruce Schneier,
      [Some thoughts about Anthropic’s new cryptanalysis results](https://blog.cryptographyengineering.com/2026/07/29/some-notes-about-anthropics-new-results/) by Matthew Green,
      [Goldilocks and Elliptic Curve Cryptography](https://www.johndcook.com/blog/2026/12/06/ed448/) by John D. Cook.
+ [Post-quantum SSH keys are now supported in Tangled](https://tangled.org/blog/pq-ssh-keys/)
  by Anirudh on Tangled blog.
+ [Private repositories on Tangled are now in alpha](https://tangled.org/blog/private-alpha/)
  by Akshay on Tangled Blog.
+ [GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)
  by Swati Khandelwal on The Hacker News.


__Light reading__

+ [Beyond the Git bottleneck: scaling Git on any server](https://www.source.dev/journal/beyond-the-git-bottleneck)
  by downloading only what’s needed upfront and fetching the rest on demand,
  using the SourceFS virtual filesystem by source\.dev.
  Note: not publicly available.
+ [What we learned from scaling Git to 40 million repos in 3 months](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/)
  by Dina Kozlov, Zebulon Piasecki, and Dhruvil Moradiya
  on Cloudflare Blog.
    + You can find links to more articles about scaling Git
      in the [previous edition](https://git.github.io/rev_news/2026/11/30/edition-141/):
      by the Android ABFS Team on Google,
      by the Folsom AI about _Aspen_,
      by OpenAI about _Pando_,
      by Cursor about _Origin_,
      by Antropic about _Scion_ (and about it's inspiration: _Mononoke_),
      about _Entire_,
      about _Enroute_,
      by Daniele Sassoli on GerritForge Blog about _GHS (Git-at-High-Speed)_.
+ [Counterexamples in Git Workflows, Part I](https://merge-base.com/articles/counterexamples-1)
  on [Merge Base](https://merge-base.com/) Git forge blog.
+ [I Found a 10-Year-Old Race Condition in Git](https://manthanguptaa.com/posts/10_year_old_git_race_condition/)
  by Manthan Gupta on his blog.
  The problem was with the interference between `git push` and background maintenance
  started by an earlier push, as a time-of-check to time-of-use (TOCTOU) race.
  It was not worth caring about at human push rates (subsequent push succeeds) in 2013.
  [Sent to git mailing list](https://lore.kernel.org/git/20261216074056.95818-1-manthangupta109@gmail.com/),
  work in progress.
+ [Tips for git e-mail patch workflows in meli](https://meli-email.org/posts/2026-12-28-Patch-workflow.html)
  by epilys, written for version 0.9.0 of [meli](https://meli-email.org/)
  (a configurable and extensible terminal e-mail client).
    + See also articles about the [b4 tool](https://github.com/mricon/b4):
      [Introducing b4 and patch attestation](https://people.kernel.org/monsieuricon/introducing-b4-and-patch-attestation) from [Git Rev News Edition #61](https://git.github.io/rev_news/2020/03/25/edition-61/),
      [Sending a kernel patch with b4 (part 1)](https://people.kernel.org/monsieuricon/sending-a-kernel-patch-with-b4-part-1) in [Edition #95](https://git.github.io/rev_news/2023/01/31/edition-95/),
      [Development tools: Sashiko, b4 review, and API specification](https://lwn.net/Articles/1063303/) in [Edition #131](https://git.github.io/rev_news/2026/01/31/edition-131/).
    + See also [lore+lei: part 1, getting started](https://people.kernel.org/monsieuricon/lore-lei-part-1-getting-started),
      mentioned in passing in [Git Rev News Edtion #105](https://git.github.io/rev_news/2023/11/30/edition-105/).
+ [Per Task Git Worktrees or a Fixed Pool of Clones for Parallel Coding Agents](https://rex.mindmeld360.com/blog/per-task-git-worktrees-or-a-fixed-pool-of-clones)
  by Tomer Ben David on RexIDE blog.
    + See also [Git worktrees are not an isolation boundary for coding agents](https://fletch.sh/blog/git-worktrees-vs-clones-for-ai-agents/)
      (mentioned in [Git Rev News Edition #138](https://git.github.io/rev_news/2026/08/31/edition-138/)), and
      [Worktrees do not remove the collision. They move it to merge time.](https://foremerge.com/blog/worktrees-move-the-collision-to-merge-time/)
      (mentioned in [Git Rev News Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/)).
+ [Ensuring Git formats files before they're committed, without pre-commit hooks](https://www.jvt.me/posts/2026/12/24/git-format/),
  but with `filter` attribute in `.gitattributes` and in Git configuration file.
  Written by Jamie Tanna on his blog.
+ [Moving away from ssh keys for git](https://iamkonstantin.eu/blog/moving-away-from-ssh-keys-for-git/)
  (for security, when using AI agents that can make use of them)
  by Konstantin.
+ [Post-Quantum GitHub SSH](https://bauer.codes/post/2026/12/post-quantum-github-ssh/)
  by Paul Bauer on bauer\.codes.
+ [What broke when I enabled PQC (Post-Quantum Cryptography) for Git and SSH](https://nordlenord.github.io/my-shared-notes/),
  a note by nordlenord.
+ [A purely functional version control system](https://fzakaria.com/2026/12/14/a-purely-functional-version-control-system):
  an idea by Farid Zakaria.
    + Compare and contrast [Darcs](https://darcs.net/) and [Pijul](https://pijul.org/)
      version control systems based on theory of patches.
+ [I'm Leaving GitHub, Personally](https://matthewsanabria.com/posts/leaving-github-personally/)
  by Matthew Sanabria on his blog.
  The post mentions
  [Ghostty leaving GitHub](https://mitchellh.com/writing/ghostty-leaving-github) (in [Git Rev News Edition #134](https://git.github.io/rev_news/2026/04/30/edition-134/)) and
  [The Missing GitHub Status Page](https://mrshu.github.io/github-statuses/) (in [Git Rev News Edition #132](https://git.github.io/rev_news/2026/02/28/edition-132/)).
  The author is moving to [Tangled](https://tangled.org/), a federated code forge
  built on AT Protocol / ATProto (which also powers the [BlueSky](https://bsky.app/) microblogging federated social media service),
  which was first mentioned in [Git Rev News Edition #125](https://git.github.io/rev_news/2025/07/31/edition-125/),
  and most recently in [Edition #141](https://git.github.io/rev_news/2026/11/30/edition-141/).
+ [Publishing Git repos with a static site generator](https://alexwlchan.net/2026/static-git/)
  by Alex Chan on her blog, licensed under CC-BY-4.0.
  Inspired by [Stagit](https://codemadness.org/stagit.html),
  a static Git page generator written by Hiltjo Posthuma,
  mentioned in [Git Rev News Edition #30](https://git.github.io/rev_news/2017/08/16/edition-30/).
  Mentions self-hosting a Git forge or Git browser like Gitea or Gitweb,
  or [BugStage](https://bugstage.dev/) (mentioned in [Git Rev News Edition #141](https://git.github.io/rev_news/2026/11/30/edition-141/))
  as one of possible alternatives.
+ [Semantic Versioning is Dead: Long live Monotonic Versioning.](https://mike.daless.io/posts/2026/12/semantic-versioning-is-dead.html)
  by Mike Dalessio on his blog.
    + [Semantic Versioning Specification (SemVer)](https://semver.org/)
      was first mentioned in [Git Rev News Edition #94](https://git.github.io/rev_news/2022/12/31/edition-94/).
+ [Adventures in hipsterland: trying out JJ](https://rmpr.xyz/Adventures-in-hipsterland-trying-out-JJ/)
  by Paul Mairo on his blog.
    + [Jujutsu (`jj`)](https://jj-vcs.github.io/jj/), a Git-compatible version control system,
      written in Rust, which was first mentioned in
      [Git Rev News Edition #85](https://git.github.io/rev_news/2022/03/31/edition-85/).
+ [Changing a Gitlab CI job image based on a previous job](https://www.mikestreety.co.uk/blog/changing-a-gitlab-ci-job-image-based-on-a-previous-job/)
  by Mike Street on his blog.
  The idea is to re-use installed local version of Playwright from previous job,
  instead of downloading the new version and the relevant browsers.
+ [Cutter: GitHub Actions Workflows for Trunk-Based Development](https://kerrick.blog/articles/2026/cutter-github-actions-workflows-for-trunk-based-development/)
  by Kerrick Long on his blog.
+ [Sweeping Weekly for Slow GitHub Actions CI](https://code.dblock.org/2026/12/25/sweeping-weekly-for-slow-github-actions-ci.html)
  (with AI agent) by Daniel Doubrovkine on dB.
+ [Nopilot: Disabling Nonconsensual Code Reviews from GitHub Copilot](https://soatok.blog/2027/01/01/nopilot-disabling-nonconsensual-code-reviews-from-github-copilot/)
  by Soatok on Dhole Moments.
+ [A Quarter of All Broken GitHub Sponsors Money is Mine: A timeline of shouting into the void: GitHub's customer (dis)service](https://excomdotdev.substack.com/p/a-quarter-of-all-broken-github-sponsors)
  by Joe on his Substack blog.


<!---
__Easy watching__
-->

__Newsletters__

+ [This Week in Source Control:  2 December 2026](https://nesbitt.io/2026/12/02/this-week-in-source-control.html) by Andrew Nesbitt.
+ [This Week in Source Control:  9 December 2026](https://nesbitt.io/2026/12/09/this-week-in-source-control.html) by Andrew Nesbitt.
+ [This Week in Source Control: 16 December 2026](https://nesbitt.io/2026/12/16/this-week-in-source-control.html) by Andrew Nesbitt.
+ [This Week in Source Control: 23 December 2026](https://nesbitt.io/2026/12/23/this-week-in-source-control.html) by Andrew Nesbitt.
+ [This Week in Source Control: 30 December 2026](https://nesbitt.io/2026/12/30/this-week-in-source-control.html) by Andrew Nesbitt.


__Git tools and sites__

+ [Git undo helper](https://shellstreak.com/tools/git-undo) from shellstreak
  is a service that lets you pick what went wrong
  (e.g., committed to the wrong branch, staged the wrong file, deleted a branch,
  lost commits after `git reset --hard`, etc.: 26 situations in all)
  and shows the commands that fix it, each one explained,
  with a practice repository in the browser to try them on first.
  The in-browser repository uses isomorphic-git; every situation's commands
  are also run against real Git when the site is built, and the results are
  compared ([how it is checked](https://shellstreak.com/about/how-we-check)).
  Free, no account needed.
    + Compare the [Oh Shit, Git!?!](http://ohshitgit.com/) / [Dangit, Git!?!](https://dangitgit.com/)
      website by Katie Sylor-Miller,
      first mentioned in [Git Rev News Edition #19](https://git.github.io/rev_news/2016/09/14/edition-19/),
      and [GIT.WTF!?!](https://git.wtf/) website,
      mentioned in [Git Rev News Edition #126](https://git.github.io/rev_news/2025/08/31/edition-126/).
    + See also [thefuck](https://github.com/nvbn/thefuck), a command line application
      which corrects your previous console command (for example Git command)
      if you made an error (like typos in command name), and it _didn't_ do what you wanted;
      the tool was first mentioned in [Git Rev News Edition #101](https://git.github.io/rev_news/2023/07/31/edition-101/).
      There exist similar but Git-specific tools, like [git-oops](https://github.com/jvns/git-oops)
      (mentioned in [Git Rev News Edition #106](https://git.github.io/rev_news/2023/12/31/edition-106/)),
      though less mature.
+ [deployhut.site](https://deployhut.site/) is a service to generate
  ready-made deploy configs for [sourcehut pages](https://srht.site/)
  You can pick your static site generator (HTML, Astro, Hugo, Jekyll, MkDocs, Pelican, etc.)
  and get a manifest that publishes your site to sourcehut pages with every push.
    +  Sourcehut, or [sr.ht](https://sr.ht/), is a software forge which was first mentioned
       in [Git Rev News Edition #46](https://git.github.io/rev_news/2018/12/19/edition-46/#other-news).
+ [Gitilla](https://gitilla.github.io/) is a desktop Git client
  for people who live in the commit graph.
  Stage individual lines, bisect regressions in isolated worktrees,
  resolve merge conflicts side by side, automate multi-branch promotions,
  and watch GitHub, GitLab, Forgejo & Gitea pipelines,
  using fast, native desktop app built with the [Tauri 2](https://v2.tauri.app/) framework and Rust.
  Under Apache 2.0 license.
+ [Gitunia](https://gitunia.github.io/) is a keyboard-first terminal Git client:
  a real commit graph, first-class branches and worktrees, vim-style modal navigation.
  The mouse is optional but fully functional.
  Written in C#, uses Terminal.Gui .NET UI toolkit,
  needs Git 2.43 or newer on your `PATH`, under MIT license.
+ [GitVolt](https://gitvolt.com/) is a fast, native, keyboard-friendly desktop Git client
  with a commit graph at its heart, inspired by [GitKraken](https://www.gitkraken.com/).
  It's built with a Rust core (using [gitoxide](https://github.com/GitoxideLabs/gitoxide)
  for most reads and the `git` CLI for writes), and a native UI drawn with [GPUI](https://www.gpui.rs/), Zed's UI framework.
  Under MIT license.
+ [lazygitGo](https://github.com/FleetingEcho/lazygitGo) is
  a lightning-fast, feature-rich native client for Git and Jujutsu (`jj`).
  You get the commit graph, line-by-line staging, conflict resolution next to the diff
  and pull request review, with a code editor and terminal in the same window.
  It also opens repositories on an SSH host, in a Docker or Podman container, or inside WSL.
  [LazyGit](https://github.com/jesseduffield/lazygit) handles many of the core Git operations.
  Written in Go, under MIT license.
    + [lazygit](https://github.com/jesseduffield/lazygit) is simple [windowed] terminal UI for git commands, written in Go,
      first mentioned in [Git Rev News Edition #42](https://git.github.io/rev_news/2018/08/22/edition-42/);
      you can find links to other articles about this tool in [Edition #61](https://git.github.io/rev_news/2020/03/25/edition-61/)
      [#81](https://git.github.io/rev_news/2021/11/29/edition-81/), and
      [#102](https://git.github.io/rev_news/2023/08/31/edition-102/).
+ [GitFlow](https://bestolk.github.io/GitFlow-Release/)
  is a local-first Git & GitHub client for Android
  built with Kotlin, Jetpack Compose and [JGit](https://github.com/eclipse-jgit/jgit).
  Under Apache 2.0 license.
+ [askgit](https://github.com/patrickdevivo/askgit) is a CLI
  for querying git history and file contents with SQL.
  It uses DuckDB to execute queries against the streaming output of native git commands.
  Point it at any checkout or bare repo and run a query and see results.
  Written in Rust, under MIT license.
    + You can find links to other tools for querying Git with SQL, like
      [Gitbase](https://github.com/src-d/gitbase),
      [MergeStat](https://github.com/mergestat/mergestat), and
      [Gitana](https://livablesoftware.com/gitana-sql-git-repository-inspector/),
      in [Git Rev News Edition #82](https://git.github.io/rev_news/2021/12/30/edition-82/).
+ [staged-rs](https://github.com/afonsojramos/staged-rs) is a fast, zero-C Rust engine
  and CLI for running tasks on Git staged files.  Requires Git 2.32.0 or later on `PATH`.
  Faster than [lint-staged](https://github.com/lint-staged/lint-staged).
  Under MIT license.
+ [Branchweft](https://github.com/metraflaxtech-png/branchweft)
  is a local Git CLI that shows which files changed since you last reviewed a pull request,
  even after a rebase, allowing to review only what changed.
  See the [tool overview](https://metraflaxtech-png.github.io/branchweft/overview.html)
  and try the [live interactive demo](https://metraflaxtech-png.github.io/branchweft/review.html).
  Written in Python, requires Git to be installed, under MIT license.
+ [Kanko](https://github.com/AfonsoPaiva/kanko) is a fast, 100% local Rust Git hook for active human code review.
  It can block leaks of secrets and filter by risk & AST;
  it provides two verification modes: interactive pre-commit review
  (TUI or [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=paiva01.kanko-git))
  or direct commit message validation.  Under MIT license.
+ [Axiomlet](https://github.com/dranzer98/axiomlet) is
  an open-source, local-first, deterministic engineering policy checker.
  Your team writes explicit rules in `.axiomlet.yml`;
  Axiomlet evaluates them against a Git change set and reports clear, structured findings.
  It answers whether the patch satisfies configured companions and policies
  (tests, migrations, docs, architecture, protected paths).
  Written in TypeScript, under MIT license.
+ [ghq](https://github.com/x-motemen/ghq) is a tool to manage remote repository clones.
  Written in Go, under MIT license.
  See also [ghq: a home for git clones](https://perrotta.dev/2026/12/ghq-a-home-for-git-clones/)
  by Thiago Perrotta on their blog.
+ [Meta](https://github.com/gitkb/meta) is a tool
  to make multi-repo architectures feel like [monorepos](https://monorepo.tools/#what-is-a-monorepo),
  but without the downsides of monorepos.
  Keep your repositories independent (their own git history, CI, ownership boundaries),
  but operate on them as a cohesive unit.
    + Contrast [Josh](https://josh-project.dev/) (Just One Single History),
      a tool that combines the advantages of monorepos with those of multirepos
      in a different way: by leveraging a blazingly fast, incremental,
      and reversible implementation of Git history filtering.
      It was first mentioned in [Git Rev News Edition #129](https://git.github.io/rev_news/2025/11/30/edition-129/).
+ [dotenc](https://dotenc.org/) is a tool that provides
  Git-native encrypted environments powered by your SSH keys.
  It allows you to keep your environments next to your code:
  encrypted in Git repository, and unlocked with your SSH key.
  Written in TypeScript, under MIT license.
+ [nyne](https://github.com/Lokaltog/nyne)
  is a <abbr title="Filesystem in Userspace">FUSE</abbr> overlay
  exposing decomposed source symbols, LSP intelligence, and git history as virtual files.
  Designed for LLM agents, useful for anyone.
  For example, to get every version of a function, as readable files,
  you can use `ls lib.rs@/symbols/process_data@/git/history/`.
  Written in Rust, under MIT license.
+ [DifflyWiki](https://github.com/IPv6/DifflyWiki) is a tiny, git-diff-friendly single-file wiki.
  Inspired by [Teddy Wiki Lite](https://github.com/crystal-world-project/crystal-world)
  and [TiddlyWiki](https://github.com/TiddlyWiki/TiddlyWiki5).
  Written in Python (and HTML), under MIT license.
+ [Roomkey](https://github.com/rehearsal-labs/roomkey) is an open-source command-line tool
  for running coding agents (or other tasks) side by side on the same project.
  Each task gets its own folder and Git branch,
  so two agents can edit the same file without overwriting each other's changes.
  Written in Rust, under Apache 2.0 license.
+ [Worktree-Compose](https://www.worktree-compose.com/) (WTC)
  is a zero-config Docker Compose
  for git worktrees and parallel AI agents:
  separate ports, database and `.env` per worktree.
  Written in TypeScript, under MIT license.
    + See also lists of different worktree management tools,
      many with CoW (Copy-on-Write) cache
      (like [Riftri](https://riftri.dev/) or [Clove](https://clove.fast/))
      in [Git Rev News Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/)
      and [#141](https://git.github.io/rev_news/2026/11/30/edition-141/).
+ [ctxblame](https://github.com/kekeandzeyu/ctxblame) is "git blame"
  for LLM agent decisions: replay one recorded LLM request
  with pieces of context removed and report which chunk caused the decision.
  Works with any model: the evidence comes from replays,
  not from the model's own explanation.
  Written in Python, under MIT license.
    + See also [git blame, but for conversations](https://www.staycaffeinated.com/2026/11/09/git-blame-for-conversations)
      about experimental Claude-only [loch](https://github.com/ness-dev/loch) tool,
      mentioned in [previous edition](https://git.github.io/rev_news/2026/11/30/edition-141/).
+ [Pull Request Inbox for Bitbucket](https://plugins.jetbrains.com/plugin/34993-pull-request-inbox-for-bitbucket)
  and [Azure DevOps Pull Requests](https://plugins.jetbrains.com/plugin/34843-azure-devops-pull-requests)
  are two JetBrains IDE plugins that list the pull requests waiting for your review
  and show their diffs and discussions inside the IDE.
  They support Bitbucket Cloud and Data Center (beta), and Azure DevOps Services and Server 2019 or later.
  Closed source; reading is free, while approving, commenting and merging need a paid license.
+ [Git.GP](https://www.git.gp/) is an online game
  where you race in a track built from your GitHub commits heatmap.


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
with help from Siddharth Shrimali, Luca Milanesio,
Lesstep, Emir Smajic and Štěpán Němec.
