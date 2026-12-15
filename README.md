# Nordaux for Gemini CLI

[![M8ven Score](https://m8ven.ai/badge/mcp/manbirnatt-nordaux-gemini-extension-4f4kss?v=3c8db0af56f6404d5cb04893cd0417d4)](https://m8ven.ai/mcp/manbirnatt-nordaux-gemini-extension-4f4kss?s=readme)

Canadian mortgage rates and calculators inside [Gemini CLI](https://github.com/google-gemini/gemini-cli),
from [nordaux.com](https://nordaux.com).

The extension connects Gemini CLI to the Nordaux MCP server at
`https://nordaux.com/mcp`: today's published Canadian mortgage rates and 31
calculators that follow Canadian rules (semi-annual compounding, CMHC insurance,
the OSFI stress test, and land transfer tax for every province). It is free,
read-only and needs no account or API key.

## Install

```bash
gemini extensions install https://github.com/manbirnatt/nordaux-gemini-extension
```

Then start `gemini` and run `/mcp list` to see the tools.

## Things to ask

- What are the lowest 5-year fixed mortgage rates in Canada today?
- What would my payment be on a $750,000 home in Vancouver with 10% down at 4.09% over 25 years?
- How much land transfer tax would a first-time buyer pay on a $900,000 condo in Toronto?
- My mortgage renews with $420,000 left. How much does my payment go up from 2.1% to 4.3%?

## More

- Documentation: https://nordaux.com/ai-connector.html
- Privacy: https://nordaux.com/privacy.html#ai-connector
- Support: hello@nordaux.com

Results are estimates for information only, not financial, legal or tax advice,
and not a rate offer. Rates are published lender rates shown by lender type, on
approved credit and subject to change.
