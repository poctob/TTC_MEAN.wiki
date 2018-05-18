1. Create new folder under your git root and name it "Lesson4".

2. Install express in new folder.

3. Add tasks.js route and tasks.jade view. Modify app.js to use tasks route.

4. Add new folder named "app" to the application root. Move "routes" and "views" into new folder. Edit app.js to use this path.

2. Install Nodemon
   * `npm install -g nodemon`
   * `nodemon`
  You no longer have to start/stop node application to see your changes, Nodemon will do it for you.

2. Install Bootstrap
   * `npm install jquery popper.js bootstrap`

3. Use Bootstrap
  * Add static file path to app.js:
    * `app.use(express.static(__dirname + '/node_modules/bootstrap/dist'));`
    * `app.use(express.static(__dirname + '/node_modules/jquery/dist'));`
  * Add references to layout.jade:
    * `link(rel='stylesheet', href='/css/bootstrap.min.css')`
    * `script(src='javascripts/jquery.min.js')`
    * `script(src='javascripts/js/bootstrap.min.js')`
  * Add some bootstrap styles to index.jade:
    * `span.badge.badge-secondary Welcome to #{title}`
  * Explore getboostrap.com, add more styles to other pages.

4. Install MongoDB
   * Follow instructions here https://docs.mongodb.com/tutorials/install-mongodb-on-amazon/ to add Mongo repository
   * `sudo yum update`
   * `sudo yum install mongodb-org`
   * `sudo service mongod start`
   * `mongo`
   * Verify that connection is successful. Type `exit` to terminate.

5. Install Mongoose:
   * From the root of your application run `npm install --save mongoose`

6. Add Mongoose to the application:
   * Add new folder named "models" to your project.
   * Add new file named "db.js" to "models" folder. => See example
   * Edit app.js to use DB class and initiate the connection.
   * Add new model named "tasks.js" to "models" folder => See example
   * Add new folder named "controllers" to your project.
   * Add new file named "tasksController.js" to "controllers" folder. => See example
   * Modify "tasks.js" to use "tasksController.js" => see example
   * Modify tasksController.js to provide CRUD functionality => see example
