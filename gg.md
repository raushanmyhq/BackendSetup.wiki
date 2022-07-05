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
* Node index.js (your server is up and running)
  * If there is a problem of dbpath not found - create a directory /db/data
* Install following VS Code plugins <br>
   <img src="https://user-images.githubusercontent.com/76965791/104437943-6bbe3080-55b5-11eb-89e0-ded6eead7e5c.png" width="450" height="300" />
* Install robo3t
* Add database in robo3t - http://localhost: 12345
* Import database:
   * Set node environment - **NODE_ENV=development ./standalone/prod_db_sync.js**
   * enter development
   * enter the names of database tables you want to fetch <br>
      ***Ensure that mongodb is active*** - (sudo systemctl status mongodb)
