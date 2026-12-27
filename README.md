# EvalForge Action

Run [EvalForge](https://github.com/sriram613/evalforge) suites in GitHub Actions. EvalForge gives you unit tests for AI agents: plain-English rules, graded by a judge model with evidence, in CI. The step fails when a scenario fails, so a worse prompt or model can't merge.

```yaml
- uses: actions/checkout@v4
- uses: sriram613/evalforge-action@v1
  with:
    suite: evals/support.yaml
  env:
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}   # whatever your suite's ci: block needs
```

GitHub runners have no GPU and no Ollama, so give the suite a `ci:` block that uses a hosted provider (OpenAI, Anthropic, Bedrock, Azure, …), an OpenAI-compatible server you host, or HTTP/command agents and judges. See [Local on your laptop, hosted in CI](https://github.com/sriram613/evalforge/blob/main/docs/guide.md#local-on-your-laptop-hosted-in-ci).

## Inputs

| Input | Default | What it does |
|---|---|---|
| `suite` | required | Path to the suite YAML file |
| `version` | `latest` | EvalForge version, like `0.2.0`. Pin it for reproducible runs |
| `target` | automatic | `local` or `ci`; automatic picks `ci` on GitHub Actions |
| `args` | | Extra `evalforge run` arguments, like `-v -j 4` |

## Output

`report`: path to the HTML report. Keep it as an artifact so you can read every answer and quote:

```yaml
- uses: sriram613/evalforge-action@v1
  id: evals
  with: { suite: evals/support.yaml }
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: evalforge-report, path: "${{ steps.evals.outputs.report }}" }
```

Runs on Linux (x64, ARM64), macOS (Apple Silicon, Intel) and Windows x64 runners. The binary comes from EvalForge's GitHub releases and is checked against its published SHA-256 before it runs.

## License

MIT or Apache-2.0, at your option.
