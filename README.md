# Testing and deploying a Shiny for Python app to Posit Connect with GitHub Actions

A worked example of programmatic deployment: GitHub Actions runs the app's Playwright tests, and only deploys to [Posit Connect](https://docs.posit.co/connect/) if they pass. Pull requests get a draft preview on Connect before anything reaches the live content.

There is an [R version of this example](https://github.com/leesahanders/r-shiny-app-demo-cicd-github-actions) using Shiny for R and shinytest2.

## The app

`app.py` is a small [Shiny Express](https://shiny.posit.co/blog/posts/shiny-express/) app: a slider, and text that doubles its value. It is deliberately trivial, so the interesting part is the pipeline around it.

Run it locally with [uv](https://docs.astral.sh/uv/):

```bash
uv run shiny run --reload app.py
```

## What the pipeline does

`.github/workflows/test-and-deploy.yaml` runs on every push to `main` and every pull request:

1. Installs uv and syncs the locked dependencies with `uv sync --locked`.
2. Installs a Chromium browser for Playwright.
3. Runs the test suite with `pytest`.
4. Deploys to Connect with [`posit-dev/connect-actions`](https://github.com/posit-dev/connect-actions).

On a pull request, step 4 deploys a **draft** and comments the preview link on the PR, so you can click through the running app before merging. `.github/workflows/cleanup-previews.yaml` deletes those draft bundles when the PR closes.

The tests gate the deploy. That is the whole point of the example: if `pytest` fails, the deploy step never runs.

## Setup

### 1. Deploy the content once by hand

These actions update existing content; they will not create it. Deploy the app once with `uv run rsconnect deploy shiny .`, from the Positron or VS Code Publisher extension, then note the content GUID from its URL on Connect.

### 2. Configure the repository

Add two repository secrets under **Settings → Secrets and variables → Actions → Secrets**:

| Name | Value |
|---|---|
| `CONNECT_SERVER` | Your Connect URL, for example `https://connect.example.com` |
| `CONNECT_API_KEY` | A Connect API key with at least publisher privileges |

Then set `content-guid` directly in `.github/workflows/test-and-deploy.yaml`. The GUID is not a secret, since it appears in the content's URL on Connect, and keeping it in the workflow makes it obvious what this pipeline deploys to.

> Never put the API key in a workflow file, a variable, or this README. Secrets are masked in logs; variables and committed files are not. If a key does end up committed, revoke it on Connect. Editing the file afterwards does not help, because it stays in git history and in every clone.

### 3. Dependencies

`pyproject.toml` declares the app's dependencies and `uv.lock` pins them. The Connect actions read `uv.lock` directly, so there is no `manifest.json` or `requirements.txt` to keep in sync.

To add a package:

```bash
uv add somepackage          # runtime dependency
uv add --dev somepackage    # test-only dependency
```

Commit the updated `uv.lock`.

## What your Connect version gets you

These actions work against a broad range of Connect versions and adapt to what the server supports. Check yours under **Help → About**, or at `/__ping__` on the server.

| Feature | Minimum Connect version | If your server is older |
|---|---|---|
| Deploy with an API key | broadly supported | — |
| Draft PR previews | 2025.07.0 | Deploy fails fast; set `draft: false` to deploy directly |
| Git provenance metadata (commit, author, branch, PR) | 2025.12.0 | Silently skipped, the deploy still succeeds |
| Trusted Publishing (OIDC, no API key) | 2026.07.0, plus an Enhanced or Advanced license | Login fails with a clear error; use `connect-api-key` instead |

This example uses an API key, because the Connect server it was built against is on 2026.06.1, one release short of Trusted Publishing. Draft previews and git metadata both work there, which are the two features you actually see in the pull request.

### Switching to trusted publishing

If you are on 2026.07.0 or newer with an Enhanced or Advanced license, you can drop the API key entirely. The job requests a short-lived OIDC token from GitHub, and Connect exchanges it for a credential scoped to this one content item.

Add `id-token: write` to the job permissions, remove the `connect-api-key` input from both workflows, and authorize this repository under the content's **Source → Trusted Publishing** settings on Connect. See the [trusted publishing docs](https://docs.posit.co/connect/user/trusted-publishing/).

## If your app has heavy dependencies

The deploy action uploads the bundle, then makes a single request to the deployed content to confirm it starts. Connect cold-starts the process to answer that request. If Connect is still building the Python environment, that request fails and the workflow goes red even though the upload succeeded and the app will come up fine a minute later.

Connect caches environments keyed on the dependency set, which you can see in the build log:

```
Creating environment: 6qnw6JqZoB_feUlNMg4PUA
Committing environment 6qnw6JqZoB_...  to 6qnw6JqZoB_feUlNMg4PUA
```

So the slow build happens once per unique set of dependencies, not on every deploy. The failure mode is the **first deploy after a dependency change**, not heavy apps in general. This example installs about a dozen packages and builds in seconds. An app pulling scipy, torch or a geospatial stack can take minutes the first time.

Options, roughly in order of preference:

1. **Keep dependencies honest.** The single biggest win here was deleting a `requirements.txt` that pulled in `pyright`, `black`, `pytest` and `playwright` as *runtime* dependencies. Connect was installing the test tooling on every environment build. Declare test-only packages in a dev group so they never reach the bundle.
2. **Deploy once by hand after a dependency change.** This warms the environment cache, and the following CI deploy reuses it.
3. **Use a prebuilt image.** On off-host execution, `rsconnect-args: -I your-image` targets an image that already contains the packages, so there is no environment to build.
4. **Have an administrator manage the environment.** `rsconnect-args: --disable-env-management-py` tells Connect not to install anything; the packages must already be present in the right Python environment on the server.
5. **Skip verification.** `rsconnect-args: --no-verify` makes the workflow stop checking that the app started. Understand the cost before reaching for it: `--no-verify` also *activates the new bundle immediately instead of verifying it first*, so a broken app goes live and the pipeline still reports success. That removes the last gate in a pipeline whose whole purpose is gating.

Raising a timeout does not help, and there is no input for it. The verification is one request that Connect answers with an error, not a client-side timeout waiting to be extended.

## Writing tests

Shiny for Python's end-to-end testing uses Playwright. Scaffold a new test with:

```bash
uv run shiny add test
```

pytest looks for files starting with `test_`. The existing test drives the slider and asserts the rendered output:

```python
from playwright.sync_api import Page
from shiny.playwright import controller
from shiny.pytest import create_app_fixture
from shiny.run import ShinyAppProc

app = create_app_fixture("../app.py")

def test_app(page: Page, app: ShinyAppProc):
    page.goto(app.url)
    txt = controller.OutputText(page, "txt")
    slider = controller.InputSlider(page, "n")
    slider.set("55")
    txt.expect_value("n*2 is 110")
```

Run them locally:

```bash
uv sync
uv run playwright install chromium
uv run pytest
```

See the [end-to-end testing docs](https://shiny.posit.co/py/docs/end-to-end-testing.html).

## Finding a content GUID

The GUID is in the content's URL on Connect, and in the `.posit/publish/deployments/*.toml` file the Publisher extension writes. To look it up from the API, keep the key in an environment variable rather than typing it into a script:

```bash
export CONNECT_API_KEY=...        # not committed, not echoed
export CONNECT_SERVER=https://connect.example.com

curl --silent --show-error --fail \
  -H "Authorization: Key ${CONNECT_API_KEY}" \
  "${CONNECT_SERVER}/__api__/v1/content?name=python-shiny-app-demo-cicd-github-actions" \
  | jq -r '.[0].guid'
```

## Using a Package Manager repository

To resolve packages from [Posit Package Manager](https://docs.posit.co/rspm/) instead of PyPI, point uv at it:

```toml
[[tool.uv.index]]
url = "https://packagemanager.posit.co/pypi/latest/simple"
default = true
```

For configuring pip globally instead, see [Configure a PyPI repository](https://docs.posit.co/resources/install-python/#optional-configure-a-pypi-repository).

## Resources

- [Posit Connect user guide: Shiny for Python](https://docs.posit.co/connect/user/shiny-python/)
- [posit-dev/connect-actions](https://github.com/posit-dev/connect-actions)
- [Shiny for Python end-to-end testing](https://shiny.posit.co/py/docs/end-to-end-testing.html)
- [uv documentation](https://docs.astral.sh/uv/)
