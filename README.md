# Habit Tracking with Pixela

This is a Python script that tracks my cycling habit using the Pixela API. Pixela draws a GitHub-style graph where each day I log gets a colored square — seeing the squares fill up is good motivation.

The script shows how the API works step by step: creating a user, creating a graph, posting a pixel for today with `datetime`, and then updating or deleting a pixel with PUT and DELETE requests. Most steps are commented out, so I uncomment the one I need. This was my first time using HTTP methods beyond GET and POST.

## How to run it

You need Python and a Pixela account:

```
pip install requests
python main.py
```

Set your own `USERNAME` and `TOKEN` values first. Keep your real token private and do not commit it to GitHub.

Fuad Tafese — github.com/fuad-tafese-dev
