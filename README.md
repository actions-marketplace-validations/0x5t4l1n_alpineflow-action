# AlpineFlow Landscape (GitHub Action)

Generates an animated SVG alpine landscape for your profile README. Source and artwork: https://github.com/0x5t4l1n/alpineflow

```yaml
name: Update landscape
on:
  workflow_dispatch:
  schedule: [{cron: "0 3 * * *"}]
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: 0x5t4l1n/alpineflow-action@v1
        with:
          seed: 42
      - run: |
          git config user.name github-actions[bot]
          git config user.email 41898282+github-actions[bot]@users.noreply.github.com
          git add assets && (git diff --cached --quiet || git commit -m "Update landscape" && git push)
```

Then embed `<img src="./assets/alpineflow.svg" width="100%"/>`. Inputs: `output`, `width`, `height`, `seed`, `forest`, `mountains`, `snow`, `wildlife`, `animation`.
