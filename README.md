# Trigger Leapwork Play Runlist

This GitHub Action starts a Leapwork Play runlist. It sends one HTTPS `POST` to the runlist trigger URL, with your trigger secret in the `x-trigger-secret` header. It does not send a request body.

When Leapwork accepts the trigger, the Action returns the run ID, run log ID, runlist name, and the full JSON response. It does not wait for the run to finish, and the run ID is not a pass or fail result.

## Get the trigger URL and secret

In Leapwork Play, open the runlist you want to start, then open the **Trigger** tab.

![Runlist Trigger tab. The API endpoint is the trigger URL. The secret is shown under it only when the trigger is created or rotated.](docs/trigger-tab.jpg)

1. If the runlist has no trigger yet, select **Add trigger**.
2. Copy the **API endpoint**. That value is `trigger-url`. The trigger must be **Enabled**.
3. Copy the **Secret** shown under the API endpoint. Leapwork shows this value only once, when you create the trigger or when you select **Rotate secret**. After that, the page only shows that a secret is configured. Store the value when it appears. That value is `trigger-secret`, and the Action sends it in the `x-trigger-secret` header.

## Add them to the GitHub repository

In the repository that will run the Action, open **Settings → Secrets and variables → Actions**.

1. Open **Variables** and create `PLAY_TRIGGER_URL`. Paste the API endpoint.
2. Open **Secrets** and create `PLAY_TRIGGER_SECRET`. Paste the trigger secret.

Keep the secret in GitHub Actions secrets only. Do not put it in the workflow file, in a variable, or in this Action repository. The Action masks the secret in logs.

## Example workflow

```yaml
name: Run Leapwork tests

on:
  workflow_dispatch:

jobs:
  trigger-play:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger runlist
        uses: leapwork/trigger-play-runlist-action@v1
        id: play
        with:
          trigger-url: ${{ vars.PLAY_TRIGGER_URL }}
          trigger-secret: ${{ secrets.PLAY_TRIGGER_SECRET }}

      - name: Show run details
        run: |
          echo "Run ID: ${{ steps.play.outputs.run-id }}"
          echo "Run log ID: ${{ steps.play.outputs.run-log-id }}"
          echo "Runlist: ${{ steps.play.outputs.runlist-name }}"
```

The same workflow is in [examples/play.yml](examples/play.yml).

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `trigger-url` | Yes | API endpoint from the runlist **Trigger** tab. |
| `trigger-secret` | Yes | Secret from that same tab, sent in the `x-trigger-secret` header. |

## Outputs

| Output | Description |
| --- | --- |
| `run-id` | `runId` from the trigger response. This confirms that Leapwork accepted the trigger. |
| `run-log-id` | `triggerRunLogId` from the trigger response. |
| `runlist-name` | `ownerAssetName` from the trigger response. |
| `response` | Full JSON response body. |

The Action fails if the trigger URL is unreachable, the request takes longer than 30 seconds, Leapwork returns a non-2xx response, the body is not JSON, or the JSON `status` is not `success`.
