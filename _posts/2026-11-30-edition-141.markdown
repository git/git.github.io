---
title: Git Rev News Edition 141 (November 30th, 2026)
layout: default
date: 2026-11-30 12:06:51 +0100
author: chriscool
categories: [news]
navbar: false
---

## Git Rev News: Edition 141 (November 30th, 2026)

Welcome to the 141st edition of [Git Rev News](https://git.github.io/rev_news/rev_news/),
a digest of all things Git. For our goals, the archives, the way we work, and how to contribute or to
subscribe, see [the Git Rev News page](https://git.github.io/rev_news/rev_news/) on [git.github.io](https://git.github.io).

This edition covers what happened during the months of October and November 2026.

## Discussions

<!---
### General
-->

### Reviews

+ [[PATCH] blame: default to ignoring revisions in .git-blame-ignore-revs](https://lore.kernel.org/git/pull.2224.git.1789169384240.gitgitgadget@gmail.com)

Ravi Mistry sent a patch via
[GitGitGadget](https://gitgitgadget.github.io/) to teach `git blame`
and `git annotate` to automatically respect a `.git-blame-ignore-revs`
file at the root of the working tree in non-bare repositories. The
motivation was to eliminate a common mismatch between web hosting
platforms which automatically ignore bulk formatting or refactoring
commits listed in `.git-blame-ignore-revs`, and local `git blame` runs
which don't ignore them unless each user manually configured
`blame.ignoreRevsFile` in every clone.

In the initial patch, Ravi anchored the lookup to
`repo_get_work_tree()` and used `lstat()` so that symbolic links,
directories, FIFOs, and sockets would be skipped safely. He also
updated `build_ignorelist()` to start parsing only after the last
empty string entry, ensuring that setting `blame.ignoreRevsFile=""` or
passing `--ignore-revs-file ""` or `--no-ignore-revs-file` cleanly
bypasses even a corrupted default file without opening it.

#### Background and Context

When `git blame --ignore-revs-file` and the `blame.ignoreRevsFile`
configuration variable were
[introduced in 2019](https://lore.kernel.org/git/20190515214503.77162-1-brho@google.com/),
Git deliberately avoided loading any default file. At the time, the
feature was new, so avoiding unexpected I/O and attribution shifts
took priority. Over the following years, however, committing a
`.git-blame-ignore-revs` file at the repository root became a de facto
standard adopted by GitHub, GitLab, Gerrit, and large projects such as
Chromium and LLVM.

Ravi's submission restarted a
[stalled earlier attempt](https://lore.kernel.org/git/pull.1809.v2.git.1728707867.gitgitgadget@gmail.com/)
by Abhijeetsingh Meena, crediting Abhijeetsingh along with reviewers
Kristoffer Haugsbakk, Phillip Wood, and Eric Sunshine for earlier feedback
on rationale, override semantics, documentation, and test organization.

#### Threat Model, Hardening, and Reading from `HEAD`

After Ravi sent a gentle ping, Junio Hamano, the Git maintainer, replied
with two major points. First, Junio noted a mismatch in Ravi's rationale.
Reading from the working tree would diverge from hosting sites whenever an
untracked file or uncommitted local edits existed, whereas always reading
the `HEAD:.git-blame-ignore-revs` blob would match forges in both bare and
non-bare repositories and avoid `lstat()` checks. Second, Junio warned that
auto-loading an upstream-controlled file introduces a new threat vector.
Before this change, `blame.ignoreRevsFile` came only from trusted
configuration, so somebody had to "audit the parser for these files ...
and ensure that the implementation is truly secure."

Ravi agreed with reading from `HEAD` and replied to Junio after auditing
`oidset.c` and `peel_to_commit_oid()` in `builtin/blame.c`. He identified
two places to tighten: rejecting lines with embedded NUL bytes via
`memchr()`, and passing `OBJECT_INFO_SKIP_FETCH_OBJECT` and
`OBJECT_INFO_QUICK` in `peel_to_commit_oid()` while peeling tags step by
step so missing objects cannot trigger lazy promisor fetches in partial
clones. Junio clarified he had hoped security-minded reviewers would also
inspect the parser, and encouraged Ravi to post a new version to attract
their eyes.

Ravi then sent
[version 2](https://lore.kernel.org/git/pull.2224.v2.git.1791493644.gitgitgadget@gmail.com)
as a two-patch series renamed to
"blame: ignore revs in HEAD:.git-blame-ignore-revs by default". Patch 1
hardened `oidset_parse_file_carefully()` and `peel_to_commit_oid()`, using
`odb_read_object_info_extended()` and verifying each peeled tag target's
declared type. Patch 2 loaded `HEAD:.git-blame-ignore-revs` via
`get_oid_with_context()`, verified `S_ISREG()` to skip committed symlinks
or directories, parsed the blob in memory with a new
`oidset_parse_buffer_carefully()` helper sharing `parse_oidset_line()`, and
switched `git_blame_config()` from `string_list_insert()` to
`string_list_append()` to preserve ordering.

Reviewing patch 1 of version 2, Junio doubted that embedded NUL bytes
had security implications, though, since malformed lines already call
`die()`, rejecting them might be fine. But he welcomed the
partial-clone and shallow protection in `peel_to_commit_oid()`. Ravi
replied that the NUL check was for consistency with rejecting other
trailing garbage.

On patch 2 of version 2, Junio questioned the `Helped-by:` trailers
carried over from the earlier thread, asked why `parse_oidset_line()`
was not extracted in patch 1, and noticed that
`parse_default_ignore_revs_blob()` referenced `the_repository` even
though `sb->repo` was already available. Eric replied to Junio that
his input from the old thread had been only minor style fixups, while
Ravi explained what each reviewer had contributed (Phillip on the
rationale when `--ignore-revs-file` was introduced, Kristoffer on the
override model and `--no-ignore-revs-file`, and Eric on docs and
the `t8013` test script). Ravi sent
[version 3](https://lore.kernel.org/git/pull.2224.v3.git.1791757294.gitgitgadget@gmail.com)
switching `parse_default_ignore_revs_blob()` to use `sb->repo`, and
Junio proposed marking the topic ready for `next` unless objections
appeared.

#### Size Limits and Working-Tree Ergonomics

Phillip quickly replied to both version 3 and Junio's message with two key
concerns. First, he noted that "it seems strange to me to ignore
uncommitted changes in a non-bare repository", pointing out that Git does
not do so for `.gitattributes` and that it is inconvenient if users must
explicitly pass the file to test local edits. He also wondered about
capping the blob size as Git does for `.gitattributes`, noting that
`struct oidset` uses 32-bit counters in `khash`.

Ravi replied to Phillip that `peel_to_commit_oid()` drops unknown OIDs
before `oidset_insert()`, bounding the set to local commits, but
offered to add a size cap similar to `ATTR_MAX_FILE_SIZE`. Junio
replied to Phillip that capping the untrusted file size was "a
sensible thing to worry about", and added that consulting the
checked-out copy, or even an untracked file before its first
commit, did feel more intuitive.

Ravi sent
[version 4](https://lore.kernel.org/git/pull.2224.v4.git.1791832644.gitgitgadget@gmail.com),
which capped the default blob at `IGNORE_REVS_MAX_FILE_SIZE` (100 MB,
matching `ATTR_MAX_FILE_SIZE`) via `odb_read_object_info()` before calling
`odb_read_object()`, skipping oversized blobs with a warning. He kept
reading from `HEAD` for now and asked whether to switch to the working tree
in this series. Junio replied that reading the working tree in non-bare
repositories was more ergonomic unless a stronger justification existed
beyond matching forges.

Agreeing, Ravi sent
[version 5](https://lore.kernel.org/git/pull.2224.v5.git.1791902175.gitgitgadget@gmail.com),
renaming the series to
"blame: ignore revs in .git-blame-ignore-revs by default". Following the
`.mailmap` model in `read_mailmap()`, patch 2 now reads
`.git-blame-ignore-revs` from the working tree root in non-bare
repositories (using `open_nofollow()`, `S_ISREG()`, and the 100 MB limit)
and falls back to `HEAD:.git-blame-ignore-revs` in bare repositories.

Junio praised the ergonomic justification in version 5, suggested replacing
"config option" with "configuration variable" in the docs, and spotted a
misleading detail in `cmd_blame()` and `build_ignorelist()`. The default
item stored `".git-blame-ignore-revs"` with `.util = &sb`, yet neither the
string nor the scoreboard pointer was actually used. Ravi addressed this in
[version 6](https://lore.kernel.org/git/pull.2224.v6.git.1791922928.gitgitgadget@gmail.com),
passing `i->string` to `parse_default_ignore_revs()` for both working-tree
and `HEAD:<path>` lookups, setting `.util = (void *)1` with a comment, and
fixing the documentation terminology. Junio called the revised design
"very cleanly done" and marked it ready for `next`. Phillip replied that
aside from a minor note about `lstat()` before `open_nofollow()`, he was
happy to see version 6 merged.

#### Conclusion

A long-standing ecosystem gap was closed cleanly while strengthening
Git's defenses against untrusted repository content. Both `git blame`
and `git annotate` now honor `.git-blame-ignore-revs` out of the box,
respecting local working-tree edits so developers can test changes
before committing, and falling back to `HEAD:.git-blame-ignore-revs`
in bare repositories. The feature also enforces a 100 MB safety limit,
avoids lazy promisor fetches in partial clones, and still lets users
opt out cleanly via `--no-ignore-revs-file` or
`blame.ignoreRevsFile=""`.

The two-patch series (`rm/blame-default-ignore-revs`) was merged into
`master` in October 2026, and is part of the upcoming Git 2.98.0
release.

<!---
### Support
-->

## Developer Spotlight: Tian Yuchen

_Editor’s note: This edition features a retrospective interview with a
contributor who worked on Git through a mentoring program. We hope
the reflections shared by the GSoC contributor will provide an
insightful perspective that benefits the community. As always, we
welcome your thoughts and feedback!_

* **Who are you and what do you do?**

  My name is Tian Yuchen, and I am currently an undergraduate student
  at [Nanyang Technological University](https://www.ntu.edu.sg/) in
  Singapore, majoring in
  [Electrical and Electronic Engineering](https://www.ntu.edu.sg/eee).

  I'm the kind of person who fits the stereotype of an "EE student who
  taught himself computer science" — in other words, I like tinkering
  with Linux, low-level programming, and C. Lately, I've been exploring
  [Golang](https://go.dev/).

  This summer I contributed code to Git as part of the
  [Google Summer of Code](https://summerofcode.withgoogle.com/)
  program, and I really enjoyed it!

* **How did you initially become interested in contributing to Git,
  and what motivated you to choose it as your GSoC project?**

  I don't think anyone would say it's not cool to help develop a tool
  that everyone uses, right? Considering Git's status in the
  open-source community, it's like when your friend is drinking a
  Coke, and you walk up to him and say, "Hey man, you know what, I
  invented Coke..."

  Jokes aside, Git was developed through the collective efforts of
  many people, and its success is the result of everyone's hard work.
  What I've contributed doesn't really amount to much for the
  community. On the other hand, it probably means more to me
  personally. I'd heard for a long time that the Git community has a
  rigorous code review process, so naturally I wanted to take on the
  challenge and hone my skills.

  My project is
  "[Refactor in order to eliminate Git's global state](https://summerofcode.withgoogle.com/programs/2026/projects/Lx1PmL4k)".
  Earlier this year, when I was browsing the
  [idea list](https://git.github.io/SoC-2026-Ideas/), I felt this would
  be a great way to practice my fundamental skills...

* **How do you feel your contribution has impacted the Git community
  or the broader open source ecosystem?**

  I've actually been quietly following the mailing list all along and
  keeping an eye on the work being done on my project... When I saw
  [this](https://lore.kernel.org/git/at9HOXZhVcl53CGX@pks.im/), it
  would be a lie to say I wasn't discouraged.

  But I soon realized that with architectural adjustments like this,
  there are always dead ends and what I did wasn't meaningless. At the
  very least, I demonstrated through my actions that a certain
  refactoring path wasn't worth the effort at that moment, which will
  undoubtedly benefit future developers.

* **Is there any aspect of Git that you now see differently after
  having contributed to it?**

  I used to think Git was just a small tool with a very limited set of
  features, but as I've explored it further, I've discovered a lot of
  amazing advanced features. It's really cool.

* **How do you balance your contributions with other responsibilities
  like work or school?**

  Actually, GSoC happens to coincide perfectly with my summer
  vacation, so there's really nothing to balance...?

  However, there have still been some very personal matters that have
  thrown off my rhythm, which I'd rather not mention here. All in all,
  I think things were going pretty well.

* **What was your biggest takeaway or learning from GSoC that you now
  apply regularly in your work?**

  It's definitely
  [`git rebase -i`](https://git-scm.com/docs/git-rebase#_interactive_mode).
  I hardly ever used this feature before, but now I'm blown away by
  how powerful it is. (Of course, if you really want to compare, it's
  definitely not as intuitive as
  [LazyGit](https://github.com/jesseduffield/lazygit), but it wins out
  in terms of handiness and simplicity.)

* **What was the biggest challenge you faced during your contributions
  to Git, and how did you overcome it?**

  Time difference. I'm not the type of person who likes to drag things
  out. Having to wait until the next morning to see a reply (or
  possibly not seeing one at all) is really frustrating for me.
  However, I later learned to work on multiple tasks simultaneously,
  which helped a lot. Thanks, Christian!

* **Have you thought about mentoring new GSoC / Outreachy students?**

  Maybe. Maybe I can help out just a little bit. :P

* **If you could get a team of expert developers to work full time on
  something in Git for a full year, what would it be?**

  I'd like to continue cleaning up the global state and working on
  libification-related tasks. In that case, I should join Patrick's
  team... though I still need to work on my technical skills!

* **What is your favorite Git-related tool/library, outside of Git
  itself?**

  This is a little script I wrote myself. Just enter a link, and it
  pulls the discussion thread into Thunderbird and periodically
  deletes local emails that haven't been updated in two weeks. It's
  very simple, but I use it all the time!

* **What is your toolbox for interacting with the mailing list and for
  development of Git?**

  [Thunderbird](https://www.thunderbird.net/) +
  [Vim](https://www.vim.org/), that's all! The only Git-related
  plugins in Vim are LazyGit
  and [vim-gitgutter](https://github.com/airblade/vim-gitgutter), but
  I don't think either of them is particularly useful...

* **What is your advice for people who want to start Git development?
  Where and how should they start?**

  Don't just focus on yourself! Pay more attention to what others are
  doing and what those who came before you have already done! It's
  unwise to repeat the same mistakes on a given topic. Yes, I'm the
  one who made the same mistake again, and I've learned a valuable
  lesson from it!

* **Would you recommend other students or contributors to participate
  in the GSoC, Outreachy or other mentoring programs, working on Git?
  Why? Do you have advice for them?**

  Absolutely. For anyone looking to improve their skills, the growth
  GSoC provides is truly meteoric. When I'm working on my personal
  projects, I find myself instinctively reviewing my own code from the
  perspective of a reviewer in the Git community; my grasp of
  architecture has also improved significantly. It's definitely worth
  it!


## Other News

__Events__
+ The [2026 Gerrit User Summit](https://gus26.gerritforge.com/)
  took place on November 9-10 at the Google offices in Sunnyvale, California, USA,
  together with the JJ Mini Summit co-hosted with the Jujutsu community.
  You can watch [the Gerrit talks](https://www.youtube.com/playlist?list=PLW9C5Maa_e8A)
  and [the JJ talks](https://www.youtube.com/playlist?list=PLKi2Y2MaJjBw) on YouTube.
  The [schedule](https://gus26.gerritforge.com/schedule.html),
  [talks](https://gus26.gerritforge.com/talks.html) and
  [speakers](https://gus26.gerritforge.com/speakers.html) pages
  remain available for reference.<br>
  The major announcements were:
    + [Cloud-JJ native storage backend for JJ](https://youtube.com/playlist?list=PLKi2Y2MaJjBw&si=YjQkpSUn2g-UkdmK)
    + [New Apache-Cassandra pluggable object database backend for JGit](https://youtu.be/72b2L6rbgmM?si=ulYGZ9VcB-jZ0vkQ)
    + [Agentic Development with Gerrit](https://youtu.be/NKE8ysG_lNg?si=Bc6esZEML9xW3OFe)
    + [Creating a brand-new Gerrit UI at HRT](https://youtu.be/Rj-jyTkLYVw?si=6hXIO1XlqdT_Gc8R)


__Various__
+ [Codeberg.org domain suspension on 2026-11-18: investigations and post-mortems](https://codeberg.org/Codeberg/changelog/issues/7#issuecomment-28100157)
  by Otto (@fnetX) as a comment on issue #7 in Codeberg/changelog repository.
+ [Git security vulnerabilities announced](https://blog.github.com/open-source/git/git-security-vulnerabilities-announced-7/)
  by Elijah Newren (@newren) on GitHub Blog.
  The fixes are included in Git 2.56.1,
  with backports to Git 2.55.1, 2.54.1, 2.53.1, 2.52.1, 2.51.3, and 2.50.2.
+ [Git considers voting to determine its LLM policy](https://lwn.net/Articles/1104195/)
  by Jonathan Corbet on LWN\.net.
+ [Claude Code's “Don't Ask Again” File Exposes Passwords and Keys in 1,122 Public Copies on GitHub](https://thehackernews.com/2026/11/claude-codes-dont-ask-again-file.html?m=1)
  by Swati Khandelwal on The Hackers News.


__Light reading__
+ [The Contributor Pledge: A public commitment to respect maintainers' time and attention](https://nesbitt.io/2026/11/30/the-contributor-pledge.html)
  by Andrew Nesbitt on his blog;<br>
  [How to Respectfully Contribute to Open Source](https://dev.to/opensourcepledge/how-to-respectfully-contribute-to-open-source-cbh)
  by Vlad Miricioiu for Open Source Pledge on DEV\.to;<br>
  these posts led to [The Contributor Pledge](https://contributorpledge.com/) site.
+ [We tested the top Google answer for 29 developer errors](https://codeprofs.com/research/top-fix-test/)
  by Code Profs Staff on Code Profs.
  Eight of the errors are Git errors, tested on Git 2.43:
  [detached HEAD](https://codeprofs.com/git/detached-head/),
  [non-fast-forward](https://codeprofs.com/git/push-rejected-non-fast-forward/),
  [refusing to merge unrelated histories](https://codeprofs.com/git/refusing-to-merge-unrelated-histories/),
  [remote origin already exists](https://codeprofs.com/git/remote-origin-already-exists/),
  [refspec does not match](https://codeprofs.com/git/src-refspec-does-not-match/),
  [merge conflict](https://codeprofs.com/git/merge-conflict/),
  [rebase conflict](https://codeprofs.com/git/rebase-conflict/),
  [not a git repository](https://codeprofs.com/git/not-a-git-repository/).
  Four of those top answers worked as written and three needed a change:
  two assume `master` where a new repository may use `main` (or the reverse)
  and the `git mergetool` answer needs a merge tool configured first.
  The top answer for "push rejected (non-fast-forward)" didn't fix the error,
  because it rebases the branch onto itself instead of onto `origin/<branch>`.
    + See also [thefuck](https://github.com/nvbn/thefuck),
      a command line application which corrects your previous console command
     (for example Git command) if you made an error (like typos in command name),
     and it didn’t do what you wanted; the tool was first mentioned
     in [Git Rev News Edition #101](https://git.github.io/rev_news/2023/07/31/edition-101/).
+ [Git Recover Lost Commits: 12 Fixes for Common Mistakes](https://devtoolhub.com/git-recover-lost-commits/)
  by Amaresh Pelleti on DevToolHub.
  Twelve common Git mistakes, each fixed and verified on Git 2.56.0 in
  throwaway repositories: `reflog` after `reset --hard`, deleted
  branches, detached-HEAD commits, `ORIG_HEAD` after a merge or rebase,
  dropped stashes, and `git fsck --lost-found` for staged work.
  It lists what was not tested.
+ [Run Spindle CI in your Namespace workspace](https://tangled.org/blog/namespace-engine/)
  by Anirudh on Tangled Blog, continues series of articles about CI for Tangled
  ([Tangled](https://tangled.org/) is a social-enabled Git collaboration platform
  built on top of AT Protocol / ATProto, which was first mentioned
  in [Git Rev News Edition #125](https://git.github.io/rev_news/2025/07/31/edition-125/)):
    + [Run your own CI]() by oppi.li on Tangled Blog,
      mentioned in [Git Rev News Edition #138](https://git.github.io/rev_news/2026/08/31/edition-138/).
    + [Tangled CI runs on microVMs](https://blog.tangled.org/spindle-microvm/) by ptr.pet on Tangled blog,
      mentioned in [Git Rev News Edition #136](https://git.github.io/rev_news/2026/06/30/edition-136/).
    + [introducing spindle](https://blog.tangled.sh/ci) by Anirudh & Akshay on Tangled blog,
      mentioned in [Git Rev News Edition #126](https://git.github.io/rev_news/2025/08/31/edition-126/).
+ [TODOs JJ Style](https://bwc9876.dev/blog/jj_todo/) by Ben C on Bwc9876\.dev,
  where he uses empty changes all starting from a "TODO base" for TODO entries,
  with changes descriptions providing the task (with a trick to make them private).
    + [Jujutsu (`jj`)](https://jj-vcs.github.io/) is a Git-compatible version control system written in Rust,
      which was first mentioned in [Git Rev News Edition #85](https://git.github.io/rev_news/2022/03/31/edition-85/),
      and most recently in [Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/).
+ [Announcing `jj-musubi`: live sync for Jujutsu](https://www.serpentine.com/posts/2026/announcing-jj-musubi/)
  by Bryan O'Sullivan on teideal glic deisbhéalach blog.
+ [Two Dimensional Version Control](https://www.redblobgames.com/blog/2026-09-27-jujutsu-experience/)
  from Red Blob Games’s Blog.  Uses Jujutsu, but the
  [project in question](https://github.com/redblobgames/2634-roguelikedev)
  also offers export to Git.
+ [Inside GitHub’s new Git storage architecture](https://blog.github.com/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/)
  by Karthik Raman (@kraman-msft-eng) and Brian Celenza (@bcelenza) on GitHub Blog.
+ [Accelerating development for massive Git repositories](https://developers.googleblog.com/en/accelerating-development-for-massive-git-repositories/)
  by The Android ABFS Team on Google for Developers blog:
  compare [The Story of Scalar](https://blog.github.com/open-source/git/the-story-of-scalar/)
  by Derick Stolee from [Git Rev News Edition #92](https://git.github.io/rev_news/2022/10/26/edition-92/).
+ [Aspen: scaling agentic commits beyond what Git was built for](https://folsom.ai/blog/aspen#)
  by By The Folsom AI team, about [Aspen](https://github.com/reason-machines/aspen).
  Compare:
    + [Scaling Git at OpenAI](https://openai.com/index/scaling-git-at-openai/)
      about _Pando_, OpenAI’s Git backend.
    + [Git at any scale](https://cursor.com/blog/git-at-any-scale)
      about _[Origin](https://cursor.com/origin)_ by Cursor, which was mentioned
      in [Git Rev News Edition #138](https://git.github.io/rev_news/2026/08/31/edition-138/),
    + [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control)
      about _Scion_, their in-house version control system,
      which was mentioned in the [previous edition](https://git.github.io/rev_news/2026/10/31/edition-140/)
      (together with posts calling for Scion being inspired by Mononoke,
      which is a server build for Meta's [Sapling](https://sapling-scm.com/)),
    + [A Git Forge Without a Center](https://entire.com/blog/a-git-forge-without-a-center),
      about _[Entire](https://entire.io/)_,
      also mentioned in the previous edition.
    + [Everyone is doing Git on S3 wrong](https://enroute.sh/blog/everyone-is-doing-git-on-s3-wrong),
      about _[Enroute](https://enroute.sh/)_,
      also mentioned in the previous edition.<br>
      [Scaling horizontally: how we moved beyond Multi-Raft](https://enroute.sh/blog/scaling-horizontally-how-we-moved-beyond-multi-raft),
      also about _Enroute_.
+ [From Minutes to Seconds: How GHS Optimizes Large-Scale Git Performance](https://gitenterprise.me/2026/03/26/from-minutes-to-seconds-how-ghs-optimizes-large-scale-git-performance/)
 and
  [30,000 Merges a Day Isn’t the End of Git: Scaling Version Control Without Reinventing the Wheel](https://gitenterprise.me/2026/11/16/30000-merges-a-day-isnt-the-end-of-git-scaling-version-control-without-reinventing-the-wheel/)
  by Daniele Sassoli on GerritForge Blog,
  about _[GHS (Git-at-High-Speed)](https://www.gerritforge.com/ghs.html)_.
+ [Scion – Is Git's End Near?](https://elszczepano.substack.com/p/scion-is-gits-end-near)
  by Dominik Szczepaniak (@elszczepano) on his blog.
+ [Entire's Trail vs the pull request: what the agent-first git forge changes and where it sits next to GitHub](https://stackness.dev/blog/entire-git-forge-trail-vs-pull-request-what-changes-and-what-stays)
  by Sergei Gordeichuk on Stackness.
  [Entire](https://entire.io/), which is a Git forge for agent-human collaboration,
  was first mentioned in [Git Rev News Edition #132](https://git.github.io/rev_news/2026/02/28/edition-132/)
  (a note about launching Entire),
  and then the [previous edition](https://git.github.io/rev_news/2026/10/31/edition-140/)
  mentioned [A Git Forge Without a Center](https://entire.com/blog/a-git-forge-without-a-center) by Georg Friedrich, about launching Entire.
+ [The session page and the commit page: AI blame from both sides](https://getorigin.io/blog/session-page-commit-page-ai-blame)
  by Artem Dolobanko on Origin blog.
+ [git blame, but for conversations](https://www.staycaffeinated.com/2026/11/09/git-blame-for-conversations)
  by Mike on ☕ Stay Caffeinated;
  mentions his experimental [loch](https://github.com/ness-dev/loch) tool (currently Claude Code only).
+ [Agents need an undo button](https://zydra.sh/articles/agents-need-an-undo-button/)
  by Hasan Madi on Zydra blog.
+ [Source Control From Hell](https://frantic.im/git/):
  a bit of pre version control history by Alex Kotliarskyi.
+ [Why Google didn't use Git](https://michael.bacarella.com/2026/11/09/why-google-didnt-use-git/)
  by Michael Bacarella: a story from his time on Google's source tools team
  about why Google's monorepo never moved to Git.
+ [Optimizing reference deletions in Git](https://nayak.im/posts/optimizing-reference-deletion/)
  for repositories that use files backend (rather than [reftable backend](https://about.gitlab.com/blog/whats-new-in-git-2-45-0/#reftables-a-new-backend-for-storing-references)).
  Written by Karthik Nayak on his blog
  (works at GitLab on the [Git team](https://handbook.gitlab.com/handbook/engineering/infrastructure-platforms/tenant-scale/git/)).
+ [How to Rename a Git Branch (Local and Remote)](https://markodenic.com/git-rename-branch/)
  by Marko Denic on his blog.
+ [Footguns in git CRLF conversions of text files](https://bef.no/gitcrlf/)
  by Bjørn Erling Fløtten on his blog.
  The TL;DR is that you should, among other things,
  always do `git add --renormalize` whenever you change settings like
  `core.autocrlf` or anything in the `.gitattributes` file.
+ [Abusing Git Trailers for Faster CI/CD](https://jonathannen.com/abusing-git-trailers/)
  by Jon Williams on his blog;
  the idea is to mention which CI/CD steps were ran locally in the commit message.
+ [Stacked diffs with Maiao](https://entropicthoughts.com/stacked-diffs-with-maiao)
  by kqr on Entropic Thoughts.
    + The [community fork of Maiao](https://github.com/runetes/maiao) was first mentiond
      in [Git Rev News Edition #138](https://git.github.io/rev_news/2026/08/31/edition-138/),
      and [Maiao](https://github.com/adevinta/maiao) in [Edition #132](https://git.github.io/rev_news/2026/02/28/edition-132/).
    + Stacked diffs were mentioned multiple times,
      first in [Git Rev News Edition #44](https://git.github.io/rev_news/2018/10/24/edition-44/),
      and multiple times since.
+ [Migrating from GitHub to Codeberg](https://yorickpeterse.com/articles/migrating-from-github-to-codeberg/)
  by Yorick Peterse on his blog.
+ [GitHub Actually Fixed SHA Pinning. I Wasn’t Expecting That.](https://www.vaines.org/posts/2026-11-03-github-actually-fixed-sha-pinning/)
  by Aiden Vaines on his blog.
+ [Lock your GitHub Actions](https://hugovk.dev/blog/2026/lock-github-actions/),
  a recommendation by Hugo van Kemenade on his blog.
+ [PR Screenshots Don't Eat Your GitHub Repo's 10 GB](https://samwize.com/2026/11/13/github-pr-attachments-dont-count-toward-repo-storage/)
  by Junda Ong (@samwize) on his blog.
+ [Git commit based reproducible builds with Maven](https://blog.melnib.one/2026/11/01/git-commit-based-reproducible-builds-with-maven/)
  by Elric on Elric rambles.
+ [Phases: Git for container filesystems, or, what I built after leaving CNCF buildpacks.io](https://goteleport.com/blog/phases-git-for-container-filesystems/)
  by Stephen Levine on Teleport blog.
+ [Anatomy of a Git pre-commit Hook](https://georgestocker.com/2019/10/31/anatomy-of-a-git-pre-commit-hook/)
  by George Stocker on his blog (2019).


__Newsletters__
+ [This Week in Source Control: 4 November 2026](https://nesbitt.io/2026/11/04/this-week-in-source-control.html)
  by Andrew Nesbitt.
+ [This Week in Source Control: 11 November 2026](https://nesbitt.io/2026/11/11/this-week-in-source-control.html)
  by Andrew Nesbitt.
+ [This Week in Source Control: 18 November 2026](https://nesbitt.io/2026/11/18/this-week-in-source-control.html)
  by Andrew Nesbitt.
+ [This Week in Source Control: 25 November 2026](https://nesbitt.io/2026/11/25/this-week-in-source-control.html)
  by Andrew Nesbitt.


<!---
__Easy watching__
-->


__Git tools and sites__
+ [Gitmoap](https://gitmoap.com/) is an EU-hosted platform (software forge)
  for hosting code, doing code reviews, tracking work, and shipping to production.
  Gitmoap is a proof of concept, built and run by one person.
  It’s free while it’s a beta, and it comes without guarantees:
  no uptime commitment, no certifications (and no source code).<br>
  See also [Gitmoap, GitHub and GitLab, side by side.](https://gitmoap.com/#compare).
+ [BugStage](https://bugstage.dev/) is a Git web server and discussions board
  for single-maintainers.  Note that BugStage is a side-project of its author,
  there are no "Pull requests", no CI/CD support out of the box, and currently
  no exposed Git hooks.  It is still very experimental and many things may change or break.
  It is [self-hosted](https://ganigeorgiev.com/bugstage/bugstage).
  Written in Go, distributed as a single prebuilt executable, under MIT license.
+ [tsgit](https://github.com/kevindurb/tsgit) is a git forge for your [tailnet](https://tailscale.com/docs/concepts/tailnet).
  No accounts, no public write, no TLS setup.
  Every peer that reaches tsgit is already authenticated by Tailscale;
  tsgit uses that identity to decide who can read and write,
  so it never runs its own login system.
  Written in Go, no license provided.
+ [yumak](https://git.klbr.net/ptr.pet/yumak) (_ball of yarn_ in Turkish)
  is a [Tangled](https://tangled.org/) knot with no daemon on the read path.
  yumak only runs when something changes, compiling your git repos and atproto records
  into immutable files that nginx serves straight from disk.  Self-hosted.
  Written in Rust, under AGPL-3.0 license.
    + [Tangled](https://tangled.org/) is a decentralized code hosting and collaboration platform
      built on top of AT Protocol / ATProto (that underpins BlueSky), which was first mentioned
      in [Git Rev News Edition #125](https://git.github.io/rev_news/2025/07/31/edition-125/).
+ [git-cow](https://github.com/gabrielkoerich/git-cow)
  ([docs](https://docs.rs/git-cow/)) is a tool to manage worktrees
  that share files through copy-on-write clones (APFS, XFS, btrfs).
  `git-cow` keeps one extra checkout of each repository
  and makes every new worktree a Copy-on-Write (CoW) clone of it.
  Written in Rust, under MIT license.
    + Compare [Parhel](https://github.com/myrk-kale/parhel),
      a small Git extension in Rust that creates worktrees using copy-on-write (CoW).
      It was mentioned in [Git Rev News Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/).
    + Compare [Riftri](https://riftri.dev/) - Lightweight Git workspaces for parallel development,
      using native copy-on-write backends, also written in Rust.
      It was mentioned in [Git Rev News Edition #139](https://git.github.io/rev_news/2026/09/30/edition-139/).
    + Compare [Copy-on-write git worktrees](https://commaok.xyz/post/git-cow-worktrees/) by Josh Bleecher Snyder,
      about creating `git-cow-worktree`, a drop-in replacement for `git worktree add`
      that uses copy-on-write for the worktrees.  Written in Go.
      It was mentioned in [Git Rev News Edition #135](https://git.github.io/rev_news/2026/05/31/edition-135/).
    + See also [Zit](https://getzit.org/), a Git extension
      for many developers and coding agents changing one repository at the same time,
      with copy-on-write workspaces instead of worktrees,
      changes checked against what landed meanwhile, and each change's reason kept.
    + But please note that [Git worktrees are not an isolation boundary for coding agents](https://fletch.sh/blog/git-worktrees-vs-clones-for-ai-agents/),
      as written by by Alex Chaplinsky on Fletch Blog, mentioned in [Git Rev News Edition #138](https://git.github.io/rev_news/2026/08/31/edition-138/)
:      and that [Worktrees do not remove the collision. They move it to merge time.](https://foremerge.com/blog/worktrees-move-the-collision-to-merge-time/),
      as said by Nick Woodhead on Foremerge Blog, mentioned in [Git Rev News Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/).
    + Compare [Worktrunk](https://worktrunk.dev/), a CLI for Git worktree management,
      with copy-on-write build caches, mentioned in [Git Rev News Edition #136](https://git.github.io/rev_news/2026/06/30/edition-136/).
+ [Clove](https://clove.fast/) - Copy-on-write git worktrees with dependencies already installed.
  Supports macOS and Linux.
  Mentions [Grove](https://github.com/chrisbanes/grove),
  [Rift](https://github.com/anomalyco/rift), and
  [worktrunk](https://github.com/max-sixty/worktrunk) as inspirations.
  Written in Rust and TypeScript, under MIT license.
+ [Gitfold](https://github.com/pkukielka/gitfold): Mount every branch and every commit
  of your git repository as a folder. No checkout, no copying, ready in about a second.
  Built for coding agents and code review on big monorepos.
  Give every agent its own branch and every reviewer any revision, side by side,
  without `git worktree add` copying gigabytes for each one.
  _Linux only_ (FUSE (kernel 5.1+), no root), requires `git` installed.
  Written in Rust, dual licensed under Apache 2.0 and MIT license, at your option.
+ [Pararepo](https://github.com/porcelaintech/pararepo/blob/main/README.en.md)
  gives each native coding agent a separate Git worktree to develop and verify a task.
  The dashboard tracks repositories, tasks, and shared results.
  The agent delivers the result in the conversation where you requested it.
  Changes enter the shared baseline after Pararepo verifies their source and checks.
  See [screenshot of the tool in action](https://raw.githubusercontent.com/porcelaintech/pararepo-releases/dc458ddf10b642b5cec042c54980878423be468d/media/v0.2.0/Pararepo-lineage-en.png).
  Written in TypeScript for Node\.js, under MIT license.
+ [Gnomon](https://www.bitsinfra.com/gnomon) ([docs](https://gnomon.bitsinfra.com/))
  is a PostgreSQL extension that gives your database branches, history, merges and undo.
  Intended to give each AI agent its own branch of your real database,
  as nothing more than a connection string.
  Every branch comes with a diff: each row and field it changed, before and after.
  Gnomon runs inside the Postgres you already have:
  one extension, no copies, no second database.
  Written mainly in PL/pgSQL, under PostgreSQL License.
    + Compare [https://www.infoq.com/news/2023/11/DoltgreSQL-git-for-data-postgres/](https://www.dolthub.com/blog/2023-11-01-announcing-doltgresql/)
      and [Git-for-Data, Version-Controlled Database Dolt Gets PostgreSQL-Flavor](https://www.infoq.com/news/2023/11/DoltgreSQL-git-for-data-postgres/),
      both mentioned in [Git Rev News Edition #105](https://git.github.io/rev_news/2023/11/30/edition-105/);<br>
      [Dolt](https://github.com/dolthub/dolt), a version-controlled database,
      was first mentioned in [Git Rev News Edition #62](https://git.github.io/rev_news/2020/04/23/edition-62/).
    + Contrast [Git in Postgres](https://nesbitt.io/2026/02/26/git-in-postgres.html) by Andrew Nesbitt,
      mentioned in [Git Rev News Edition #132](https://git.github.io/rev_news/2026/02/28/edition-132/)
      (which is about using SQL database as Git backend).
+ [Model Identification hook for Git Commits](https://github.com/orsenthil/git-hook-model-identification)
  is a Git hook enforcing AI model self-identification in commit messages.
  Humans skip the check with `GIT_HUMAN_COMMIT=1 git commit ...`.
  Written as bash shell script, under Apache 2.0 license.
+ [KeepPlain](https://keepplain.com/) is a plugin for Claude Code, Codex, Cursor and 14 more coding agents.
  It keeps your sessions from every agent as private drafts.
  The next session finds what you already solved, follows the corrections you already made,
  and shows which conversation wrote a line, offering
  [git blame for agent sessions](https://keepplain.com/blame).
  Free for personal use.  Written in JavaScript, under MIT license.
+ [Git Krill](https://jean-roland.github.io/git-krill/) is a lean desktop git client
  for Linux, Windows and macOS, with a clean interface, power features included,
  from interactive rebase to pull requests.  Runs already installed `git` under the hood.
  Written in Rust and TypeScript using the [Tauri](https://v2.tauri.app/) application framework.
  Under MIT license.
+ [Mergeon](https://github.com/Spilveru/mergeon) is a fast, GPU-accelerated desktop Git client
  written in Rust with [GPUI](https://www.gpui.rs/).
  It offers fast, native, keyboard-friendly Git workflows inspired by Fork.
  Supports Linux, Windows, and macOS.  Under GPL-3.0 license.
+ [GerGit](https://github.com/IcaruzSoftware/GerGit) is a fast, native Git client for Linux:
  commit graph, line-by-line staging, side-by-side diff, interactive rebase,
  conflict resolver and GitHub/GitLab integration. Inspired by Fork.
  Written in C#, under GPL-3.0 license.
+ [Git Good (gg)](https://100allora.it/gg/) is a fast, native desktop app for Git.
  Browse 100,000 commits without a stutter, stage single lines,
  tidy a branch with an interactive rebase, and undo any rewrite from Recovery.
  It is in _early release_ stage.  Written in Rust, under Apache 2.0 license.
+ [Ziggity](https://ziggity.dev/) is a fast terminal UI for Git, written in Zig.
  It allows you to keep your whole Git workflow in one responsive terminal window:
  stage lines, commit, branch, rebase, inspect history,
  and review live diffs without waiting on slow operations.
  Under MIT license.<br>
  Read also [Ziggity is a Helpful Tool for Power Users Who Still Use Git Manually]()
  by Sreenath on It's FOSS.
+ [EVC](https://github.com/nihalduri/evc) is a wrapper for Git
  that exposes easier syntax for the most typical workflows,
  automatically taking care of Git specifics like committing, staging, rebasing, squashing, etc.
  Written in Bash, under Apache 2.0 license.
    + Compare with [Gitless](http://gitless.com/) (result of [a scientific article](http://neverworkintheory.org/2016/09/30/rethinking-git.html)),
      first mentioned in [Git Rev News Edition #20](https://git.github.io/rev_news/2016/10/19/edition-20/),
      not actively developed.
    + Compare with [EasyGit (eg)](https://github.com/dfabulich/easygit),
      mentioned in passing in [Edition #104](https://git.github.io/rev_news/2023/10/31/edition-104/),
      which also seems not to be actively developed.
+ [GitVantage](https://github.com/rocketraman/gitvantage/): Desktop dashboard that
  keeps every git repository you care about on one screen — so nothing you're working
  on quietly drifts out of sync, goes stale, or sits with uncommitted work you forgot
  about. Think about it like a continous "git status" over everything.
  Written in Kotlin with [Compose Multiplatform Desktop](https://kotlinlang.org/compose-multiplatform/)
  and the [Nucleus](https://nucleusframework.dev/) framework, under GPL-3.0 license.
+ [OmniDiff](https://github.com/ivankovic/omnidiff): Fast, robust, accurate content-aware diffing.
  Supports code in 26 languages, images, fonts, PDFs, archives, and more.
  [See it in the browser](https://ivankovic.github.io/omnidiff/showcase/).
  Written in Rust, under AGPL-3.0 license, with an option for commercial license.
    + Compare with [Difftastic](https://difftastic.wilfred.me.uk/),
      a structural diff tool that understands syntax which supports over 30 programming languages,
      which was first mentioned in [Git Rev News Edition #86](https://git.github.io/rev_news/2022/04/30/edition-86/),
      and most recently in [Edition #134](https://git.github.io/rev_news/2026/04/30/edition-134/).
    + Compare with [DiffLens](https://www.difflens.com/)
      (proprietary GitHub app and VS Code extension),
      which provides language-aware semantic diffs for GitHub Pull Requests,
      adding them as a comment to the pull request.
      It was mentioned in [Git Rev News Edition #117](https://git.github.io/rev_news/2024/11/30/edition-117/).
    + Compare with [diffsitter](https://github.com/afnanenayet/diffsitter),
      which uses [tree-sitter](https://tree-sitter.github.io/tree-sitter)
      to create semantically meaningful diffs that ignore formatting differences like spacing.
      It was mentioned in [Git Rev News Edition #77](https://git.github.io/rev_news/2021/07/31/edition-77/),
      and is still marked as _work in progress_.
    + Compare with [Graphtage](https://blog.trailofbits.com/2020/08/28/graphtage/),
      which is a command line utility and underlying library
      for semantically comparing and merging tree-like structures
      such as JSON, JSON5, XML, HTML, YAML, and TOML files.
      It was mentioned in [Git Rev News Edition #67](https://git.github.io/rev_news/2020/09/24/edition-67/).
+ [git-loom](https://narnaud.github.io/git-loom/) weaves your feature branches
  into a single integration branch, so you can work on all of them at once — committing,
  amending, splitting and reordering — without ever switching branches.
  It is inspired by [Jujutsu](https://jj-vcs.dev/) and [GitButler](https://gitbutler.com/).
  Written in Rust, under MIT license.
+ [enmetu](https://codefloe.com/fluado/enmetu) is a auto-commit tool that
  commits and syncs a git working tree automatically.
  You can run it inside a repository: it commits after you stop editing,
  rebases onto the upstream, pushes, and pulls new commits.
  It tries to avoid problems with [other auto-commit tools](https://codefloe.com/fluado/enmetu/src/branch/main/docs/comparison.md).
  Written in TypeScript, under MIT license.
+ [Editorconfig-Checker](https://editorconfig-checker.github.io/) is a tool
  A tool to verify that your files are in harmony with your [.editorconfig](https://editorconfig.org/).
  Written in Go, under MIT license.
    + [EditorConfig](https://editorconfig.org/), which is a file format and a collection of editor's plugins,
      and which helps maintain consistent coding styles for multiple developers
      working on the same project across various editors and IDEs,
      was mentioned in passing in [Git Rev News Edition #44](https://git.github.io/rev_news/2018/10/24/edition-44/).
+ [Clockoli](https://clockoli.com/) is a free, open-source time tracker
  with GitHub as the backend. Track time spent on GitHub issues, pull requests,
  or on any website with a browser extension (currently only Chrome extension
  is in the Chrome Web Store, the Firefox & Safari extenssions are in preview:
  can be manual installed from a Clockoli's GitHub release).
  You can keep personal work in your own repo,
  or track together with your team in a shared one.
  Written in JavaScript, under GPL-3.0 license.
    + Compare [Timeglass](https://github.com/timeglass/glass),
      a tool providing automated time tracking for Git repositories,
      which uses hooks and file monitoring.  Written in Go, under MPL-2.0 license.
      _Deprecated._  It was mentioned in [Git Rev News Edition #4](https://git.github.io/rev_news/2015/06/03/edition-4/).
    + Compare [Git Time Metric (GTM)](https://github.com/git-time-metric/gtm):
      Simple, seamless, lightweight time tracking for Git.  Consists of
      a plugin for your favorite editor and the `gtm` command line utility.
      The time metrics are stored locally with the git repository
      as git notes, and can be pushed to the remote repository.
      Written in Go, under MIT license.  _Not actively developed._
      It was mentioned in [Git Rev News Edition #18](https://git.github.io/rev_news/2016/08/17/edition-18/).
+ [klog](https://klog.jotaen.net/) is is a plain-text file format
  and a command line tool for time tracking.
  You can store `*.klg` files in a git repository.
  Written in Go, under MIT license.
+ [gh-pull](https://github.com/shiqicao/gh-pull) is a GitHub CLI extension
  for reviewers working across repositories. Its local browser dashboard
  draws lines between pull requests whose branches depend on each other,
  so a reviewer can find the base of a stack before reading the next diff.
  A failed CI badge links directly to the failing job.
  You can [watch the demo](https://youtu.be/4LBga5H5Wwk) on YouTube.
  Written in JavaScript, under MIT license.
+ [jj in 3D](https://brajeshwar.com/misc/jj/#1):
  a browser-based visual and interactive way to learn
  [Jujutsu](https://jj-vcs.github.io/) version control, one command at a time.
  Created by Brajeshwar.  Made with AI, so the picture and its notes may not be accurate.<br>
  Similar interactive tutorials, but for Git, include:
    + [FluxGit Git School](https://fluxgit.com/learn/),
      [Git-ing Over It](https://git-ing-over-it.vercel.app/), and
      [Gitualize](https://gitualize.com/), all mentioned in
      [Git Rev News Edition #140](https://git.github.io/rev_news/2026/10/31/edition-140/).
    + [LearnGit.io](https://learngit.io/), first mentioned in
      [Git Rev News Edition #108](https://git.github.io/rev_news/2024/02/29/edition-108/).
    + [Learn Git Branching](https://learngitbranching.js.org/), first mentioned in
      [Git Rev News Edition #30](https://git.github.io/rev_news/2017/08/16/edition-30/).
+ [Jujutsu Primer](https://ethanlowman.com/posts/jj-primer/) by Ethan Lowman,
  is a brief(ish) introduction to the [Jujutsu (`jj`)](https://docs.jj-vcs.dev/latest/)
  version control system (VCS) for someone familiar with Git.


## Releases

+ Git [2.56.1 and friends](https://lore.kernel.org/git/xmqqh5hosgw5.fsf@gitster.g/)
+ Git for Windows [v2.56.1(1)](https://github.com/git-for-windows/git/releases/tag/v2.56.1.windows.1)
+ gitoxide [0.62.0](https://github.com/GitoxideLabs/gitoxide/releases/tag/v0.62.0)
+ Grit [0.5.33](https://github.com/gitbutlerapp/grit/releases/tag/v0.5.33),
[0.5.32](https://github.com/gitbutlerapp/grit/releases/tag/v0.5.32),
[0.5.31](https://github.com/gitbutlerapp/grit/releases/tag/v0.5.31),
[0.5.30](https://github.com/gitbutlerapp/grit/releases/tag/v0.5.30),
[0.5.29](https://github.com/gitbutlerapp/grit/releases/tag/v0.5.29),
[0.5.28](https://github.com/gitbutlerapp/grit/releases/tag/v0.5.28),
[0.5.27](https://github.com/gitbutlerapp/grit/releases/tag/v0.5.27)
+ JGit [7.8.1](https://github.com/eclipse-jgit/jgit/releases/tag/v7.8.1.202611041320-r)
+ Gerrit Code Review [3.12.12](https://www.gerritcodereview.com/3.12.html#31212),
[3.13.11](https://www.gerritcodereview.com/3.13.html#31311),
[3.14.6](https://www.gerritcodereview.com/3.14.html#3146),
[3.15.0-rc5](https://www.gerritcodereview.com/3.15.html#3150),
[3.15.0](https://www.gerritcodereview.com/3.15.html#3150)
+ GitHub Enterprise [3.22.6](https://docs.github.com/enterprise-server@3.22/admin/release-notes#3.22.6),
[3.21.11](https://docs.github.com/enterprise-server@3.21/admin/release-notes#3.21.11),
[3.20.13](https://docs.github.com/enterprise-server@3.20/admin/release-notes#3.20.13),
[3.19.17](https://docs.github.com/enterprise-server@3.19/admin/release-notes#3.19.17),
[3.23.0](https://docs.github.com/enterprise-server@3.23/admin/release-notes#3.23.0),
[3.22.5](https://docs.github.com/enterprise-server@3.22/admin/release-notes#3.22.5),
[3.21.10](https://docs.github.com/enterprise-server@3.21/admin/release-notes#3.21.10),
[3.20.12](https://docs.github.com/enterprise-server@3.20/admin/release-notes#3.20.12),
[3.19.16](https://docs.github.com/enterprise-server@3.19/admin/release-notes#3.19.16),
[3.22.4](https://docs.github.com/enterprise-server@3.22/admin/release-notes#3.22.4),
[3.21.9](https://docs.github.com/enterprise-server@3.21/admin/release-notes#3.21.9),
[3.20.11](https://docs.github.com/enterprise-server@3.20/admin/release-notes#3.20.11),
[3.19.15](https://docs.github.com/enterprise-server@3.19/admin/release-notes#3.19.15),
[3.22.3](https://docs.github.com/enterprise-server@3.22/admin/release-notes#3.22.3),
[3.21.8](https://docs.github.com/enterprise-server@3.21/admin/release-notes#3.21.8),
[3.20.10](https://docs.github.com/enterprise-server@3.20/admin/release-notes#3.20.10),
[3.19.14](https://docs.github.com/enterprise-server@3.19/admin/release-notes#3.19.14)
+ GitLab [19.6](https://docs.gitlab.com/releases/19/gitlab-19-6-released/),
[19.6.2, 19.5.9, 19.4.11, 19.3.10, 19.2.11, 19.1.11, 19.0.12, 18.11.15](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-2-released/),
[19.6.1, 19.5.8, 19.4.10](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-1-released/),
[19.5.6, 19.4.8, 19.3.9](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-5-6-released/),
[19.5.5, 19.4.7](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-5-5-released/),
[19.5.4, 19.4.6, 19.3.8](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-5-4-released/)
+ Gitea [28.4.0](https://github.com/go-gitea/gitea/releases/tag/v28.4.0),
[28.3.0](https://github.com/go-gitea/gitea/releases/tag/v28.3.0)
+ GitKraken [12.7.0](https://help.gitkraken.com/gitkraken-desktop/current/),
[12.6.2](https://help.gitkraken.com/gitkraken-desktop/current/),
[12.6.0](https://help.gitkraken.com/gitkraken-desktop/current/)
+ GitHub Desktop [3.7.1](https://desktop.github.com/release-notes/),
[3.7.0](https://desktop.github.com/release-notes/),
[3.6.11](https://desktop.github.com/release-notes/)
+ lazygit [0.66.3](https://github.com/jesseduffield/lazygit/releases/tag/v0.66.3)
+ Garden [2.8.0](https://github.com/garden-rs/garden/releases/tag/v2.8.0)
+ Git Cola [4.20.1](https://github.com/git-cola/git-cola/releases/tag/v4.20.1),
[4.20.0](https://github.com/git-cola/git-cola/releases/tag/v4.20.0)
+ GitButler [0.23.5](https://github.com/gitbutlerapp/gitbutler/releases/tag/release/0.23.5),
[0.23.4](https://github.com/gitbutlerapp/gitbutler/releases/tag/release/0.23.4)
+ Sublime Merge [Build 2136](https://www.sublimemerge.com/download)
+ delta [0.23.0](https://github.com/dandavison/delta/releases/tag/0.23.0),
[0.22.0](https://github.com/dandavison/delta/releases/tag/0.22.0),
[0.21.2](https://github.com/dandavison/delta/releases/tag/0.21.2),
[0.21.1](https://github.com/dandavison/delta/releases/tag/0.21.1),
[0.21.0](https://github.com/dandavison/delta/releases/tag/0.21.0)
+ Kinetic Merge [1.26.0](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.26.0),
[1.25.4](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.25.4),
[1.25.3](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.25.3),
[1.25.2](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.25.2),
[1.25.1](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.25.1),
[1.25.0](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.25.0),
[1.24.2](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.24.2),
[1.24.1](https://github.com/sageserpent-open/kineticMerge/releases/tag/v1.24.1)
+ git-cl [1.9.1](https://github.com/BHFock/git-cl/releases/tag/1.9.1),
[1.9.0](https://github.com/BHFock/git-cl/releases/tag/1.9.0),
[1.8.0](https://github.com/BHFock/git-cl/releases/tag/1.8.0),
[1.7.6](https://github.com/BHFock/git-cl/releases/tag/1.7.6),
[1.7.5](https://github.com/BHFock/git-cl/releases/tag/1.7.5),
[1.7.4](https://github.com/BHFock/git-cl/releases/tag/1.7.4),
[1.7.3](https://github.com/BHFock/git-cl/releases/tag/1.7.3),
[1.7.2](https://github.com/BHFock/git-cl/releases/tag/1.7.2),
[1.7.1](https://github.com/BHFock/git-cl/releases/tag/1.7.1),
[1.7.0](https://github.com/BHFock/git-cl/releases/tag/1.7.0),
[1.6.7](https://github.com/BHFock/git-cl/releases/tag/1.6.7),
[1.6.6](https://github.com/BHFock/git-cl/releases/tag/1.6.6),
[1.6.5](https://github.com/BHFock/git-cl/releases/tag/1.6.5),
[1.6.4](https://github.com/BHFock/git-cl/releases/tag/1.6.4),
[1.6.3](https://github.com/BHFock/git-cl/releases/tag/1.6.3),
[1.6.2](https://github.com/BHFock/git-cl/releases/tag/1.6.2),
[1.6.1](https://github.com/BHFock/git-cl/releases/tag/1.6.1),
[1.6.0](https://github.com/BHFock/git-cl/releases/tag/1.6.0),
[1.5.0](https://github.com/BHFock/git-cl/releases/tag/1.5.0),
[1.4.3](https://github.com/BHFock/git-cl/releases/tag/1.4.3),
[1.4.2](https://github.com/BHFock/git-cl/releases/tag/1.4.2),
[1.4.1](https://github.com/BHFock/git-cl/releases/tag/1.4.1),
[1.4.0](https://github.com/BHFock/git-cl/releases/tag/1.4.0),
[1.3.0](https://github.com/BHFock/git-cl/releases/tag/1.3.0),
[1.2.0](https://github.com/BHFock/git-cl/releases/tag/1.2.0)
+ GitHub CLI [2.106.0](https://github.com/cli/cli/releases/tag/v2.106.0),
[2.105.0](https://github.com/cli/cli/releases/tag/v2.105.0),
[2.104.0](https://github.com/cli/cli/releases/tag/v2.104.0)
+ GitLab CLI [1.133.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.133.0),
[1.132.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.132.0),
[1.131.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.131.0),
[1.130.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.130.0),
[1.129.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.129.0),
[1.128.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.128.0),
[1.127.0](https://gitlab.com/gitlab-org/cli/-/tags/v1.127.0)
+ git-bug [0.12.0](https://github.com/git-bug/git-bug/releases/tag/v0.12.0)

## Credits

This edition of Git Rev News was curated by
Christian Couder &lt;<christian.couder@gmail.com>&gt;,
Jakub Narębski &lt;<jnareb@gmail.com>&gt;,
Markus Jansen &lt;<mja@jansen-preisler.de>&gt; and
Kaartic Sivaraam &lt;<kaartic.sivaraam@gmail.com>&gt;
with help from XXX.
