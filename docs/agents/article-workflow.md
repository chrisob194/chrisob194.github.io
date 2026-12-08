# Article Workflow

How an Article goes from idea to publication. Articles are co-written by the author and the agent, and are worked on the way code is: issue, branch, verification, review, merge. Article, Draft, Claim and Source are used exactly as defined in `GLOSSARY.md`.

| Phase | What happens | Skill |
|---|---|---|
| Idea | An issue states the thesis, audience and key Claims | `grill-with-docs` / `to-spec` |
| Work | One branch and one PR; the Draft lives in `_drafts/<slug>.md`, only on that branch | none (co-writing) |
| Verify | Every Claim gets a Source in `docs/research/<slug>.md` | `research` |
| Review | Spec and Standards review of the PR | `code-review` |
| Release | The last commit moves the Draft to `_posts/`; merging publishes | `pr` |
| Distribute | Sharing the Article on LinkedIn, by hand | none |

## 1. Idea

Each Article starts from a GitHub issue stating:

- its thesis: what the Article argues or shows;
- its audience: who it is for;
- its key Claims: the checkable statements it rests on.

## 2. Work

- One branch and one PR per Article.
- The Draft is `_drafts/<slug>.md`, and exists **only on that branch**. A Draft is never merged to `main` on its own: it reaches `main` only as a published Article (see Release).
- Preview it with `bundle exec jekyll serve --drafts`.

## 3. Verify

Verification **gates the merge**: the PR is not merged until every Claim in the Draft has a Source recorded in `docs/research/<slug>.md`.

A Source is one of:

- a primary source: official documentation, source code, a specification, release notes;
- a reproduction the author ran, recorded with its version and output.

Secondary write-ups are not Sources.

A Claim that can't be sourced is either:

- rephrased as the author's own experience, so it is no longer a Claim; or
- removed.

The author enforces this in review; there is no CI check.

### Research note format

`docs/research/<slug>.md` has one section per Claim:

```md
## <the Claim, quoted or paraphrased>
- Source: <link, or "reproduced">
- Evidence: <exact quote from the source, or version + command + output>
- Checked: YYYY-MM-DD
```

`docs/` is excluded from the Jekyll build, so research notes are kept in the repo without being published.

## 4. Review

Run `code-review` on the PR:

- **Spec** axis: does the Article deliver what its issue promised (thesis, audience, key Claims)?
- **Standards** axis: does it follow the Article style guide, `docs/writing-style.md`?

## 5. Release

The PR's last commit publishes the Draft, dated with the publication date:

```sh
git mv _drafts/<slug>.md _posts/YYYY-MM-DD-<slug>.md
```

Merging the PR publishes the Article.

## 6. Distribute

The author shares the published Article on LinkedIn by hand, outside the repo.
