# Development

Roboprop is a Django Application, with the client using [tailwind](https://tailwindcss.com/) and [Flowbite](https://flowbite.com/) for styling. 

* Start a dev server with `python manage.py runserver` and go to localhost:8000 in the browser.
* `npx tailwindcss -i ./static/src/input.css -o ./static/src/output.css --watch` to see style changes in the browser while you work