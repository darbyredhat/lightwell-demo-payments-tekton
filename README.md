# payments-service


A small demo Maven app (`com.example.payments`) with typical open source dependencies, used by all four demos. Not a production payments product.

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
| [01 Lightwell walkthrough](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/01-lightwell-walkthrough/) | The plugin's scanner reads this `pom.xml` |
| [02 Artifactory and Xray](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/02-artifactory-xray/) | Built through Artifactory (a Maven mirror in that demo's `settings.xml`) |
| [03 GitHub plugin](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/03-github-plugin/) | Copied into its own GitHub repo; the plugin opens a pull request on it |
| [04 Dependabot](https://github.com/darbyredhat/lightwell-demos/tree/main/demos/04-dependabot/) | Copied into a second GitHub repo with Dependabot alerts on; the plugin opens a pull request on it |

In the Demo 8 repo, OpenShift Pipelines runs `mvn verify` on each pull request and reports it as the `tekton/mvn-verify` check; the repo has no GitHub workflows.
