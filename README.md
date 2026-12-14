# AlgoCatalyst’s default pull request form

This repository holds the form you see when you propose a change on GitHub. It’s for people writing or reviewing a pull request. A pull request, or PR, lets others check a change before it goes into the main version of a project.

**There’s no app to run here.** To work on a product, open [that product’s repository](https://github.com/orgs/AlgoCatalyst/repositories).

## How to use the form

1. In the repository where you made your change, open **Pull requests** and choose **New pull request**. Select your branch.
2. In **Summary of changes**, say what someone will notice and why you changed it.
3. In **Verification**, tell the reviewer exactly what to try, what should happen and what you couldn’t test.
4. In **Risk and rollout**, say whether merging publishes anything and how to undo the change if it fails.

[Read the form](PULL_REQUEST_TEMPLATE.md) · [How GitHub chooses the default](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#about-default-community-health-files)

**This repository is public.** Leave private tickets, internal links and product details out of branch names, commit messages, titles and descriptions. In a private project, follow that project’s ticket instructions.

<details>
<summary>Changing the default form</summary>

Open the `.github` repository folder in your editor. Open `PULL_REQUEST_TEMPLATE.md` at the top level. A project with its own template uses that template instead.

Keep the two hidden summary comments around the summary heading. Existing tools use those comments to find the summary. Keep test and risk notes outside them.

Preview a public example and a private example before merging. Make sure each gives a reviewer enough information to repeat the test. Use invented details for both examples. The form itself can’t run tests or approve a change.

[Google’s guide to describing changes](https://google.github.io/eng-practices/review/developer/cl-descriptions.html#body-is-informative)

</details>
