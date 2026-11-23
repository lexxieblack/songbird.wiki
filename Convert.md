> Convert an amount between currencies using European Central Bank reference rates.

- **Category:** 🛠️ Tools
- **Works in:** servers and DMs
- **Rates:** ECB reference rates via the Frankfurter API
- **Autocomplete:** ISO currency codes and names

## Usage

```text
/convert amount:<number> from:<currency> to:<currency>
```

| Option | Type | Required | Description |
|---|---|---|---|
| `amount` | number | yes | The amount to convert (must be greater than zero) |
| `from` | string | yes | Source currency, e.g. `USD` |
| `to` | string | yes | Target currency, e.g. `EUR` |

Both currency fields have autocomplete. Start typing a code or a name (`dollar`, `yen`, `krone`) and pick a match.

## What the result looks like

```text
100 USD = 92.5 EUR
Rate: 1 USD = 0.925 EUR
ECB reference rates as of 2026-01-02
```

The amount uses the currency symbol when one is known. Very small values are shown with up to 8 decimals, so sub-cent conversions do not collapse to zero.

## How it works

- Rates come from the [Frankfurter](https://frankfurter.dev) API, which serves ECB reference rates. Rates are not live-market quotes and are not updated on weekends or holidays.
- Exchange rates are cached for 12 hours and the currency list for 24 hours.
- The displayed date is the ECB reference date returned by the API, which may be the previous business day.
- Amounts must be greater than zero; zero and negative values are rejected.
- Unknown currency codes return an error such as `Unknown currency code: ...`.
- Network or API failures return "Currency conversion failed."

## Examples

- `/convert amount:100 from:USD to:EUR`
- `/convert amount:250 from:GBP to:JPY`
- `/convert amount:500 from:CHF to:NOK`

## Tips

- Use official ISO codes for the most predictable results.
- For historical or precise financial data, use `/wolfram` or a dedicated service.
- ECB rates do not cover every currency or crypto assets.

## Related

- [Wolfram Alpha](https://github.com/lexxieblack/songbird/wiki/Wolfram-Alpha)
- [Quick Chat](https://github.com/lexxieblack/songbird/wiki/Quick-Chat)
