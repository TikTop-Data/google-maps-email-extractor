# How to build a local lead list

Build a list of local businesses of one type in one city, with the phone number and website that each listing shows, plus an email when that website publishes one. The Actor searches Google Maps like a person would, then visits each business website to look for published emails.

## When to use it

Use this guide with [Google Maps Email Extractor](https://apify.com/redfoxscout/google-maps-leads-with-emails) when you want to do this job on a schedule or in a script instead of by hand. The repository [README](../README.md) shows how to start the Actor from curl, Python and JavaScript.

## Input

The example input is in [`examples/input.json`](../examples/input.json). These are its fields:

- `searchQueries`: Searches as you would type them in Google Maps, one per line, e.g. dentists in Dubai, or just dentists with a location below. Optional when you give Google Maps URLs or place IDs.
- `maxItems`: Stop each search after this many leads. A normal search ends after about 120 to 250 places; with Cover the whole area use hundreds or thousands.

## Steps

1. Write one business type and one city in `searchQueries`, as you would type it in Google Maps, for example `dentists in Austin TX`.
2. Keep `maxItems` small for the first run and raise it once the rows look right.
3. Leave email search on, so the Actor visits each business website and adds the emails it finds there.
4. Turn on `onlyWithEmail` to keep only businesses where an email was found.
5. Export the dataset as CSV or JSON from the Apify Console, or read it with the API.

## Output

Each row has more fields than these columns; see `examples/output-sample.json` in the repository for a full row. Three rows from a real run:

| name | category | phone | website | email | city |
|---|---|---|---|---|---|
| North Austin Dentistry | Dentist | (512) 489-9933 | https://northaustindentist.com/ |  | Austin, TX |
| ATX Family Dental | Dentist | (512) 717-3147 | https://www.atxfamilydental.com/ | info@atxfamilydental.com | Austin, TX |
| Austin Dental Company \| Steiner Ranch | Dentist | (512) 710-4783 | https://www.austindentalco.com/ | info@austindentalco.com | Austin, TX |

Price: see the Actor page

Actor: [Google Maps Email Extractor on the Apify Store](https://apify.com/redfoxscout/google-maps-leads-with-emails). Back to the [repository README](../README.md).
