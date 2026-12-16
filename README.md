# Docs That Test
Every command and code snippet in your docs is automatically run in a clean container on each change. If a documented step no longer works, the pipeline fails and shows exactly which page is broken. It's executable documentation, and almost nobody has built it well.

> This is still a work in progress as this is part of MLOPs Learning. 

## Idea breakdown

* **Phase-1** - a command-line tool that extracts code blocks from Markdown files, runs them, and reports PASS/FAIL for each.
* **Phase-2** - a GitLab CI pipeline that runs on every docs change, fails when a snippet breaks, and names the exact page and line.
* **Phase-3** - store results over time and send an email listing newly broken snippets.
* **Phase-4** - run tests as parallel Kubernetes jobs on a local cluster.

```
This tool is currently in its Phase-1
```
