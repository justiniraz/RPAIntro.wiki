## How to run:

Install dependencies / node modules \
Start json-server: While in /src -- "node server-json --watch dummydata.json" \
Serve Angular project: -- "ng serve -o" 
## Release Date - 12/21/2018

## Version Information - 


| Version   |
|---|
| <a href="#1.03">1.03</a><br/> |
| <a href="#1.02">1.02</a><br/> |
| <a href="#1.01">1.01</a><br/> |
| <a href="#1.0">1.0</a><br/> |

<a id="1.03"></a>
## 12-28-2018, Version 1.03 (Current), @Justin Irazabal
### Notable Changes

* **landing page updated**:
  - added a feature which allows the user to view all currently registered users
* **header updated**:
  - updated header to only show "Dashboard" link if a user is logged in



<a id="1.02"></a>
## 12-27-2018, Version 1.02, @Justin Irazabal
### Notable Changes

* **login authentication**:
  - added the ability to create a session with log in / log out and register new users using HttpInterceptor
* **updated tests**:
  - enabled the selenium tests to now register and then log in

### Bugs
* **Chrome Test**:
  - Chrome tests (with selenium) still work about 75% of the time while Firefox works 100%

<a id="1.01"></a>
## 12-26-2018, Version 1.01, @Justin Irazabal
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







