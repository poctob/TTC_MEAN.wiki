## Lesson 4 Review
1. Create new folder under your git root and name it "Lesson4Review".

2. Install express in new folder.

3. Install Bootstrap

3. Add books.js route and books.jade view. Modify app.js to use books route.

4. Install Mongoose:
   * From the root of your application run `npm install --save mongoose`

6. Add Mongoose to the application:
   * Add new folder named "models" to your project.
   * Add new file named "db.js" to "models" folder. => Use one from Lesson 4
   * Edit app.js to use DB class and initiate the connection.
   * Add new model named "books.js" to "models" 
   * Add new folder named "controllers" to your project.
   * Add new file named "booksController.js" to "controllers" folder.
   * Modify "books.js" to use "booksController.js"
   * Modify booksController.js to provide CRUD functionality

## Lesson 5, Angular Installation

1. Create new folder under your git root and name it "Lesson5".

2. Navigate to the new folder using the command line terminal.

3. Switch Node version to 10:
  * `nvm use 10`

4. Install Angular CLI:
  * `npm install -g @angular/cli`

5. Create new Angular app named "heroes":
  * `ng new heroes`

6. Install bootstrap:
  * Change directory to heroes using command line terminal
  * `npm install jquery popper.js bootstrap --save`
  * Edit src/styles.css , add the following line `@import "~bootstrap/dist/css/bootstrap.css";`
  * Edit angular.json, find scripts array, add these two lines:

`"./node_modules/jquery/dist/jquery.min.js",`

`"./node_modules/bootstrap/dist/js/bootstrap.min.js"`

7. Build and run your application:
  * `ng serve --host $IP --port 8082 --public-host $C9_HOSTNAME --disable-host-check`

8. Preview your application, use port 8082 to see the results.

9. Click on the "Tour of Heroes" link and start the tutorial.
