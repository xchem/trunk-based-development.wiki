Logging information, text typically sent to a log file as opposed the text given to the user via `stdout`, should always contain a timestamp - it's an important feature that allows developers not only to know what's happening (or happened) but also _when_ it happened. All too-often we also forget that a lot of software operates in the cloud and on remote machines (and that the Earth is actually not flat), and **timezones** play an important role correlating events in one system with those in another. Consequently we also advise you to not only add timestamp to your logs, but also a timezone. That way events in two systems, in different timezones can be easily inspected to determine their relationships.

An event occurs at 10:30AM in Madrid, Spain. What timestamp do you expect to find on an event at the same time in Boston, Massachusetts?

All tools that are used to debug events should include a timezone-aware timestamp when logging all events.

## Timezones in python logging
Python's [logging facility] is extremely powerful and flexible and provides [formatters] that are used to format logged text by allowing you to add numerous contextual items.

As an example, the Fragalysis Stack's backend django logging formatter has the following definition, which adds the `%z` timezone property to the line's date format field: -

```python
"formatters": {
  "simple": {
    "format": "%(asctime)s %(name)s.%(funcName)s():%(lineno)s %(levelname)s # %(message)s",
    "datefmt": "%Y-%m-%dT%H:%M:%S%z",
  }
},
```

This results in log-lines like this, with the timezone (**UTC** in this case) rendered as `+0000`: -

```
2026-02-13T17:49:38+0000 viewer.views.create():2998 INFO # Hello, world!
```

Python's [Logging HOWTO] article provides all the information you need to start using the framework.

---

[formatters]: https://docs.python.org/3/library/logging.html#formatter-objects
[logging facility]: https://docs.python.org/3/library/logging.html
[logging howto]: https://docs.python.org/3/howto/logging.html
