## How to run:

Install dependencies / node modules \
Start json-server: While in /src -- "node server-json --watch dummydata.json" \
Serve Angular project: -- "ng serve -o" 
## Release Date - 12/21/2018

## Version Information - 


| Version   |
|---|
| <a href="#1.01">1.01</a><br/> |
| <a href="#1.0">1.0</a><br/> |

<a id="1.01"></a>
## 12-26-2018, Version 1.01 (Current), @Justin Irazabal
### Notable Changes

* **csv integration**:
  - added the ability to automate testing via .csv files

<a id="1.0"></a>
## 12-21-2018, Version 1.0 (Initial), @Justin Irazabal
### Notable Changes

* **Basic Project Structure**:
  - added skeleton structure of Angular 7 project
  - added welcome, landing, and dashboard components
  - added routing for all pages
  - added test JSON data
  - created an injectable service to pull JSON as a GET request from server
  - added forms with validators
  - created landing site with login image based on time (:00 - :29 receives Cedrus logo, :30 - :59 receives nyancat)
  - created Material Table using MatTable
  - added sorting (by item number, color, date, description)
  - added filtering (searching)
  - added wildcard routing 
  - created selenium tests wrapped in Mocha for testing
  - created custom Cedrus logo for header using photoshop
  - added header and footer components
  - added model for testdata to be able to display on MatTable







