 # Backend Setup
* Install VS Code
* Install nvm (latest)
* Use node using nvm version 12.14.0(v12 lts)
* Install mongodb v3.6.17
  * https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
  * sudo systemctl status mongodb - to check if mongodb is active or not
* Change port for mongodb from default to 12345 
  * https://www.configserverfirewall.com/mongodb/change-mongodb-default-port/
* Install rabbitmq(skip for now)
* Install redis (skip for now)
  * https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-20-04
* Clone repos
  * If there is a problem with npm install in terms of creds, setup ssh key on your github
    * https://www.inmotionhosting.com/support/server/ssh/how-to-add-ssh-keys-to-your-github-account/
* Npm install
  * `npm i` 
* Node index.js (your server is up and running)
  * If there is a problem of dbpath not found - create a directory /db/data
* Install following VS Code plugins <br>
   <img src="https://user-images.githubusercontent.com/76965791/104437943-6bbe3080-55b5-11eb-89e0-ded6eead7e5c.png" width="450" height="300" />
* Install Studio 3T
  * https://studio3t.com/download-studio3t-free
* Connect Studio 3T to the databases
  * https://studio3t.com/knowledge-base/articles/connect-to-mongodb/
  * Connect with **local** database
    * Using Paste Your connection string or URI option
      * **Local databaseURI** = mongodb://localhost:12345/myHQAppDev
  * Connect with **qa** database
    * Using Paste Your connection string or URI option
      * **qa databaseURI** = mongodb://db-qa:myHQ123@128.199.235.132:12345/myHQAppDev
  * Connect with **prod** database
    * While connecting to the prod database you should only choose the Manually configure my connection setting option since we do only 
      have read-only permission
    * Once you select the Manually configure connection setting option a dialog box opens up
      * Under the Server tab put the following things
        * **Connection name**: db-prod
        * **Connection group** : <root level>
        * **Connection Type** : Standalone
        * **Server**: 206.189.32.180
        * **Port**: 12345
      * Now go under the **Authentication** Tab and put the following things
        * **Authentication Mode**: Legacy(SCRMA-SHA-1)
        * **User name**: myhq01
        * **Password**: myhq123
        * **Authentication DB**: myHQApp
      * Once you are done with these, save the connection and now you can be able to connect to the prod database


* Import database:
   * copy amenity, city, locality, priceplan, region, workspace tables (flexiworkspace, dedicatedworkspace, flexiinventory) tables
   * Set node environment - **NODE_ENV=development ./standalone/prod_db_sync.js**
   * enter development
   * enter the names of database tables you want to fetch <br>
      ***Ensure that mongodb is active*** - (sudo systemctl status mongodb)
* Postman Setup
  * Download Postman
    * https://www.postman.com/downloads/
  * Login in to the Postman using the following credentials
    * **Email**: tech@myhq.in
    * **Password**: 1234567890