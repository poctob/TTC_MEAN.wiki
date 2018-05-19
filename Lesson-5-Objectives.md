1. Create new folder under your git root and name it "Lesson4".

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