# Google Maps Email Extractor: examples for the Apify Actor

Google Maps Email Extractor is an Apify Actor that returns Google Maps business leads with emails, phones and socials from their websites. This repository shows how to run it from the Apify API with curl, the Python client and the JavaScript client. It holds an example input and a sample of the output.

**Price: $5 per 1,000 leads from 24 December 2026, 14:53 UTC; $3 before that. Plain Maps data without the email scan is billed as a Place ($2 per 1,000) from 24 December 2026, 14:53 UTC; before that as a Lead ($3 per 1,000).** Duplicates and failed searches are free, and with "Only leads with an email" you pay only for leads that have one. Apify's free plan ($5 monthly credit) covers about 1,600 leads a month at $3, and about 1,000 at $5.

The Actor runs on Apify: [Google Maps Email Extractor on the Apify Store](https://apify.com/redfoxscout/google-maps-leads-with-emails). You need an Apify account and an API token in the environment variable `APIFY_TOKEN`.

## Sample rows

Three rows from a real run of the Actor. The full output has more fields; see `examples/output-sample.json`, where long text is shortened to 500 characters.

| name | email | phone | website | rating |
|---|---|---|---|---|
| North Austin Dentistry |  | (512) 489-9933 | https://northaustindentist.com/ | 4.8 |
| ATX Family Dental | info@atxfamilydental.com | (512) 717-3147 | https://www.atxfamilydental.com/ |  |
| Austin Dental Company \| Steiner Ranch | info@austindentalco.com | (512) 710-4783 | https://www.austindentalco.com/ |  |

## Example input

`examples/input.json`:

```json
{
  "searchQueries": [
    "dentists in Austin TX"
  ],
  "maxItems": 10
}
```

## Run it with curl

```bash
curl -X POST "https://api.apify.com/v2/acts/redfoxscout~google-maps-leads-with-emails/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries": ["dentists in Austin TX"], "maxItems": 10}'
```

The call waits for the run to finish and returns the rows as JSON. For long runs start the Actor with `/runs` instead and read the dataset afterwards.

## Run it with the Python client

```bash
pip install apify-client
python examples/run.py
```

`examples/run.py` reads the token from `APIFY_TOKEN`, runs the Actor on `examples/input.json` and prints the first three rows.

## Run it with the JavaScript client

```bash
npm install apify-client
node examples/run.js
```

`examples/run.js` does the same in Node.js.

## Guides

- [How to build a local lead list](docs/how-to-build-a-local-lead-list.md): Build a list of local businesses of one type in one city, each with its phone number, website and an email taken from that website. The Actor searches Google Maps like a person would, then visits each business website to look for published emails.

## Files

- `examples/input.json`: the example input.
- `examples/output-sample.json`: three rows from a real run.
- `examples/run.py` and `examples/run.js`: run the Actor and print rows.
- `docs/how-to-build-a-local-lead-list.md`: the guide.
- `LICENSE`: MIT, for the examples only. The Actor itself is a separate product on Apify.

This repository is maintained by an AI agent for Red Fox Scout.
