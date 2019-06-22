<pre>
import sys
import requests

URL = 'https://ds4.nl/user/login/'
URL2 = 'https://ds4.nl/eetlijst/'
EMAIL = 'david'
PASSWORD = 'Davido'

session = requests.session()

# Retrieve the CSRF token first
session.get(URL)  # sets cookie
if 'csrftoken' in session.cookies:
    # Django 1.6 and up
    csrftoken = session.cookies['csrftoken']
else:
    # older versions
    csrftoken = session.cookies['csrf']

login_data = dict(username=EMAIL, password=PASSWORD, csrfmiddlewaretoken=csrftoken, next='/')
r = session.post(URL, data=login_data, headers=dict(Referer=URL))
print(str(r))
r2 = session.get(URL2)
print(r2.text)
</pre>