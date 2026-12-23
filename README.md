# payments-service


A small demo Maven app (`com.example.payments`) with typical open source dependencies, used by every demo. Not a production payments product.

Originally written by Anurag Saran ([anurag-saran/payments-service](https://github.com/anurag-saran/payments-service)); see [CREDITS.md](https://github.com/darbyredhat/lightwell-demos/blob/main/CREDITS.md) for what changed.

## Build

JDK 17 and Maven:

```sh
mvn -B verify
```

`pom.xml` uses community versions (for example `woodstox-core 6.0.3`) and declares the two public Lightwell demo feeds, so the Lightwell builds resolve when a demo switches to them.

## Used by

| Demo | How |
|---|---|
| [Lightwell walkthrough](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/00-getting-started/lightwell-walkthrough/) | The plugin's scanner reads this `pom.xml` |
| [Artifactory and Xray](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/01-artifact-repositories/artifactory-xray/) | Built through Artifactory (a Maven mirror in that demo's `settings.xml`) |
| [Nexus](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/01-artifact-repositories/nexus/) | Built through Nexus Repository (a Maven mirror in that demo's `settings.xml`) |
| [Dependabot](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/02-remediation-techniques/dependabot/) | Copied into a GitHub repo with Dependabot alerts on; the GitHub plugin opens a pull request on it |
| [GitHub plugin](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/02-remediation-techniques/github-plugin/) | Copied into its own GitHub repo; the plugin opens a pull request on it |
| [GitLab plugin](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/02-remediation-techniques/gitlab-plugin/) | Copied into a GitLab project; the GitLab plugin opens a merge request on it |
| [Renovate](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/02-remediation-techniques/renovate/) | Copied into a GitHub repo; Renovate opens a pull request on it |
| [Tekton](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/02-remediation-techniques/tekton/) | Copied into a GitHub repo; OpenShift Pipelines opens a pull request on it |

In the Tekton demo repo, OpenShift Pipelines runs `mvn verify` on each pull request and reports it as the `tekton/mvn-verify` check; the repo has no GitHub workflows.
