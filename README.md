# AlgoCatalyst’s default pull request form

This repository holds the form you see when you propose a change on GitHub. It’s for people writing or reviewing a pull request. A pull request, or PR, lets others check a change before it goes into the main version of a project.

**There’s no app to run here.** To work on a product, open [that product’s repository](https://github.com/orgs/AlgoCatalyst/repositories).

## How to use the form

When approved work starts, update the team ticket and verify its owner and status, even if the ticket has no project. Share a [draft pull request](https://docs.github.com/en/pull-requests/reference/pull-requests#draft-pull-requests) as soon as you have a useful change you can safely share. Check [automatic linkbacks](https://linear.app/docs/github#linkbacks) before connecting a private ticket. If privacy is uncertain, keep just the branch name and commit in the private record. Check both records as work changes, including after review and merge.

1. In the repository where you made your change, open **Pull requests** and choose **New pull request**. Select your branch.
2. In **Summary of changes**, say [what changed and why](https://google.github.io/eng-practices/review/developer/cl-descriptions.html#body-is-informative). Mention any code you reused, important decisions and what remains open.
3. In **Verification**, give the steps, tools and results so a reviewer can repeat the test. Include failures and what you couldn’t check.
4. In **Risk and rollout**, say whether merging publishes anything and how to undo the change if it fails.

[Read the form](PULL_REQUEST_TEMPLATE.md) · [How GitHub chooses the default](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#about-default-community-health-files)

**This repository is public.** Leave private tickets, internal links and product details out of branch names, commits, titles, descriptions and hidden comments. In a private repository, follow its ticket instructions.

<details>
<summary>Changing the default form</summary>

Open the `.github` repository folder in your editor. Open `PULL_REQUEST_TEMPLATE.md` at the top level. A project with its own template uses that template instead.

Keep the two hidden summary comments around the summary heading. Existing tools use those comments to find the summary. Keep test and risk notes outside them.

Before merging, preview two examples with invented details and steps a reviewer can repeat. Check the raw public example for private details. In a private example that requires a ticket, check that the reference appears first, outside the summary. The form itself can’t run tests or approve a change.

</details>
