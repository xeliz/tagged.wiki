# Tagged wiki
## Deploy
### Apache (mod_wsgi)
- install Apache;
- install mod_wsgi
- - build from sources, run `pip install mod_wsgi`, or
- - download from [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/#mod_wsgi) and install with `pip install file.whl`. Apache version, Python version, and architecture must 100% match;
- edit httpd.conf to load mod_wsgi.pyd and to find wsgi.py (<u>**clarification needed**</u>);
- wsgi.py should look like this:
```Python
from tagged import app as application
```
### Also, uwsgi can be used
