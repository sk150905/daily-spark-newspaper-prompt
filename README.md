# daily-spark-newspaper-prompt

# The Daily Spark

*Know More. Think Better. Stay Ahead.* A daily news magazine that opens like a book: a photo cover, then pages that turn.

- `index.html`: the page itself (design, page turning, quiz)
- `editions/index.json`: the list of editions, newest first
- `editions/YYYY-MM-DD.html`: the stories for one day
- `images/YYYY-MM-DD/`: that day's photos

To read it locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

The stories are written by AI from search extracts, with source links under each one, so check the source before relying on anything important. Photos come from Wikimedia Commons; each caption gives the photographer and licence.
