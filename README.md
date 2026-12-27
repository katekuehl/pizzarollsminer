# Pizza Rolls Miner

A 2016 experiment to find everywhere in the US that sells pizza rolls.

## Status

Unfinished, and it can't work any more. The script asked General Mills' online product finder which stores near a ZIP code had pizza rolls in stock. It got as far as sending requests, but never pulled the stores out of the replies. That product finder has since been taken down.

The code is kept as an early Python project, not as something to run.

## The idea

1. Go through a list of US ZIP codes.
2. Ask the product finder for up to 50 stores within 20 miles of each one.
3. Read the store names and addresses from the page that comes back.

Steps 1 and 2 were partly written. Step 3 wasn't started, apart from a basic HTML parser that prints every tag it finds.

## Code

Everything is in `init.py` (Python 3 and [Requests](https://requests.readthedocs.io)):

- `set_data(zip)`: the form fields for one ZIP code search
- `MyHTMLParser`: prints the tags and text in the reply

## License

The [MIT license](LICENSE) covers only the code Kate Kuehl wrote. It doesn't cover things that belong to others:

- General Mills' names, products and trademarks, including its pizza rolls
- The form data in `init.py` that was copied from General Mills' product finder
- Any maps, store lists or ZIP code data used with this code

This project isn't connected to or endorsed by General Mills.
