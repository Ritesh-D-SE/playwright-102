# Playwright 102 Assignment

Java browser automation tests using Playwright, TestNG, and LambdaTest (TestMu AI). The tests exercise the TestMu AI Selenium Playground against remote Chrome and Microsoft Edge sessions, locally via the cloud grid or at scale on HyperExecute.

## Test scenarios

- **Simple Form Demo**: enter a message and verify that the page displays it.
- **Drag & Drop Sliders**: move the slider to `95` and verify its displayed value.
- **Input Form Submit**: verify required-field validation, submit the completed form, and check the success message.

The TestNG suite in `testng.xml` runs these scenarios on Chrome with Windows 10 and Microsoft Edge with Windows 11. The two browser configurations run in parallel.

## Requirements

- Java Development Kit (JDK)
- Apache Maven
- A LambdaTest account with Playwright cloud access

The project compiles with Java 8 language compatibility. Tests require an internet connection to reach LambdaTest and `https://www.testmuai.com/selenium-playground/`.

## Configure LambdaTest credentials

Set these environment variables before running the tests. Keep the access key private and do not commit it to the repository.

PowerShell:

```powershell
$env:LT_USERNAME = "your-lambdatest-username"
$env:LT_ACCESS_KEY = "your-lambdatest-access-key"
```

For Bash:

```bash
export LT_USERNAME="your-lambdatest-username"
export LT_ACCESS_KEY="your-lambdatest-access-key"
```

## Run the suite

From the project root, run:

```shell
mvn clean test "-Dsurefire.suiteXmlFiles=testng.xml"
```

The Maven Surefire reports are written to `target/surefire-reports/`. TestNG may also create `test-output/` reports.

## Run on HyperExecute

`hyperexecute.yaml` runs the three scenarios in parallel on two browser/OS combinations (Chrome on Windows 10 and Microsoft Edge on Windows 11) using matrix mode. It uses these HyperExecute features:

- **Secrets**: `LT_USERNAME` and `LT_ACCESS_KEY` are read from the HyperExecute vault with `${{ .secrets.<name> }}`.
- **Environment variables**: `BUILD_NAME` and `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD` are injected through `env:`.
- **Pre steps and dependency caching**: a Maven compile runs first, and `.m2` is cached using a checksum of `pom.xml`.
- **Artifacts**: Surefire and TestNG reports from all tasks are merged into one downloadable bundle.
- **Post steps**: the generated reports are listed after execution.

Setup:

1. Create a HyperExecute project named `playwright-java-assignment` (or change `project.name` in the YAML).
2. In the project's **Secrets** tab, add secrets named `LT_USERNAME` and `LT_ACCESS_KEY`.
3. Download the HyperExecute CLI from `https://downloads.lambdatest.com/hyperexecute/` and run it from the project root:

```powershell
.\hyperexecute.exe --user $env:LT_USERNAME --key $env:LT_ACCESS_KEY --config hyperexecute.yaml --download-artifacts --force-clean-artifacts
```

Downloaded artifacts are written to `artifacts/`. The CLI binary, `.m2/` cache and `artifacts/` are git-ignored.

### GitHub Actions

`.github/workflows/hyperexecute.yml` downloads the CLI and runs the same job on push, pull request, or manual dispatch. Add `LT_USERNAME` and `LT_ACCESS_KEY` as GitHub repository secrets.

## Project layout

```text
src/test/java/com/demo/            TestNG tests and shared LambdaTest setup
testng.xml                         Browser/platform suite for local cloud runs
suites/                            One TestNG suite per HyperExecute matrix entry
hyperexecute.yaml                  HyperExecute job configuration
.github/workflows/hyperexecute.yml GitHub Actions trigger for HyperExecute
pom.xml                            Maven dependencies and build configuration
```
