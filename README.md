# fossilprompt

**Prompts with checkout history. Rerun a fixture against an older layer.**

Stores prompt layers in a local git repository and checks an older layer back out so a fixture can run against it.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_fossilprompt.py
```

## API

`init_layers`, `commit_layer`, `checkout_layer`, `run_fixture`

## License

MIT
