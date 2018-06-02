## Continue working on Tour of Heroes tutorial until completion

## Getting Express to serve your Angular application
1. Create a new folder named heroesapi under Lesson5 directory. Your new folder structure should look like this now:
```
Lesson5      
 │
 └─── heroes   <--- this is where your angular app lives.
 │
 └─── heroesapi <---- this is your new folder
```
2. Using the command line, navigate into heroes folder.
2. Run `ng build` command.
3. Verify that you have `dist` folder now. Your folder structure should look like this now:
```
Lesson5      
 │
 └─── heroes 
       │  
       └─── dist
      ...    │
             └─── heroes
 │
 └─── heroesapi
```
3. Using the command line, navigate into heroesapi folder.
3. Install Express and Mongoose in that folder.
4. Verify that Express can run and is accessible via browser.
5. Edit app.js and remove all router references in require and app.use blocks.
6. Edit app.js, change `app.use(express.static(...))` to point to `heroes/dist/heroes` directory. Remember that `..` will take you up one level in your folder structure. See https://nodejs.org/docs/latest/api/path.html#path_path_join_paths for details, or check out `Lesson7` folder in the develop branch of this repository.
7. Navigate into `heroesapi` folder and start express server. When your preview the page, you should now see your angular application.

## Add database models
1. Create a new folder name `models` under `heroesapi` folder.
2. Create `db.js` model with the database connect and disconnect functionalities.
3. Create `heroes.js` model to store heroes information. 
3. Modify `app.js` to use db model and establish a database connection on start up.
4. Your folder structure will be as follows:
```
Lesson5      
 │
 └─── heroes   
 │
 └─── heroesapi 
       │
       └─── models
            │ 
            └─── db.js
                 heroes.js
  ...
```
## Add api controller
1. Create a new folder name `controllers` under `heroesapi` folder.
2. Add a new file named `heroesController.js` into `controllers` folder.
3. Modify the controller to perform the following the following operations (we will go over each one in details in class, or use an example from Lesson5 folder of this repository:
  * Create
  * Retrieve
  * Update
  * Delete
  * Search
  * Find by Id
4. Your folder structure will be as follows:
```
Lesson5      
 │
 └─── heroes   
 │
 └─── heroesapi 
       │
       └─── controllers
            │ 
            └─── heroesController.js
  ...
```
## Add a route to serve api requests
1. Add `api.js` file under `routes` folder.
2. Modify the file to serve the following routes (note different verbs used in route definitions):
```
router.get('/', controller.retrieve);
router.get('/search', controller.search);
router.get('/:_id', controller.find);
router.post('/', controller.create);
router.put('/', controller.update);
router.delete('/:_id', controller.delete);
```
3. Modify `app.js` to use `api` router for all requests to `/api` URL.


## Add a catch-all route to use angular front end routing
1. Edit app.js and add the following code after all other routes:
```
app.all('/*', function(req, res, next) {
    // Just send the index.html for other files to support HTML5Mode
    res.sendFile('index.html', { root: '../heroes/dist/heroes' });
});
```
2. Verify that your angular routing works by navigating to `<your app url>/dashboard`.

## Change Angular app to use api routes instead of in memory server
1. Modify `app.module.ts` and remove imports for `HttpClientInMemoryWebApiModule` and `InMemoryDataService`.
2. Modify `hero.service.ts` to specify new URL for api requests `private heroesUrl = '/api';`
3. Since the Id field changed from numeric to string on the api model, review all components and service files and change the data type for that field to be a string.
4. Test your application, verify that Angular app communicates with the api service.

## Styling and user experience
1. If not already done, add bootstrap to your Angular application.
2. Modify your UI to use bootstrap for styling.
3. Modify your UI to use bootstrap components for improved user experience.


