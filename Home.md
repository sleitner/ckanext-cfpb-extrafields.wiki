# CKAN in debug mode 
```
vagrant ssh 
. /usr/lib/ckan/default/bin/activate
# change config.ini to have debug = true
paster serve /etc/ckan/default/config.ini
cp /usr/lib/ckan/default/src/ckan/ckan/public/base/css/main.css /usr/lib/ckan/default/src/ckan/ckan/public/base/css/main.debug.css
# Navigate to the localhost at the paster port (localhost:5000) 
# Click the debug XX button at the bottom and a list of templates 
# and available variables will appear. Avoid using c.* variables
# when possible.
```
# API reference

* Get all dataset names: http://127.0.0.1:8080/api/3/action/package_list

* Get public datasets and their related packages: http://127.0.0.1:8080/api/3/action/package_search

* Extract records from data dictionary: http://127.0.0.1:8080/api/3/action/datastore_search?resource_id=09487ca6-3859-4787-95ad-e8b6cd52fab6&filters={"record_title":"datadict"}

# Interacting with the Datastore

Basic interactions are templated in code at https://github.com/sleitner/ckan-opdata. Note that the ```dsapi.py``` script is tightly coupled to ckanext-cfpb-extrafields/ckanext/cfpb_extrafields/datastore_actions.default_datastore in that ```columns``` must come from that file.

