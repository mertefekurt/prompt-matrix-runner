# prompt-matrix-runner

Expands a prompt template into every combination of its variables and checks each result.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/prompt-matrix-runner.git
cd prompt-matrix-runner
python -m pip install .
```

## Example

```bash
prompt-matrix-runner examples/matrix.json --preview
```

```text
[ok] variant 1: Classify refund request for a trial customer.
[ok] variant 2: Classify refund request for a enterprise customer.
[ok] variant 3: Classify service outage for a trial customer.
[ok] variant 4: Classify service outage for a enterprise customer.
```

## Details

- The manifest contains a `template`, its `variables`, and optional `expect` rules for required or forbidden text.
- `--json` prints every variant with its values and errors.
- It only builds and checks prompts. It does not send them to a model.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
