## Read 5
### Heroku
Unlike Github Pages that can only host entirely front end pages like we were working with in 201, Heroku can handle both the front and back end. This allows us for more power in development. Getting a site on Heroku is actually about as complicated as Gethub:
1. Create a Repo
2. Add the necessary files (Index for front end/server for back end)
3. link the repo to a new project in Heroku
4. Set Heroku to deploy automatically from the master Github branch
There you go now you have a working site on Heroku.

#### Some notes about severs using express:
* Remember to include a app.listen. The server won't run till you do.
* Don't console log the request. you will rarely need all that information. Get the request.query.
* There are 4 (A 5th was added now) installs you need:
  1. `npm init -y`
  2. `npm install -S dotenv`
  3. `npm install -S cors`
  4. `npm install -S express`
  5. `npm install -S superagent`
     * Note 2-5 can be installed by entering `npm install -S dotenv cors express superagent` as one line.
* using `*` in `app.get` is a useful catch all for 404 pages.