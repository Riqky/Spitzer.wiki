# Classes

Spitzer has many classes to make it run, some of which you can use when creating your own module. Let's go over some of the useful one's.

### Result

```python
from Spitzer.result import result
```

The result class contains a few methods to save the results from your module ready to be exported. The following methods are in `result.py`:

```python
add_pages(host, pages)
add(host, title, text)
```

`add_pages` is to add the found webpages to the list. It expects a string of a ip-address for `host` and a list of found webpages.

`add` adds a found vuln to the list, it expects a string of the host again, a string for the title of the finding and a string for the body of the finding. The body often can just be the raw output from the tool you ran.