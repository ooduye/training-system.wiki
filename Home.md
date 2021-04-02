Welcome to the training-system wiki!

Here are the steps to get started.
1. Pull the repository
2. Run `composer install`
3. Create a database and set up the .env file, if existing database dump exist, just import
4. If no database dump, run `php artisan migrate` then `php artisan passport:install`
5. Create a super user using this command `php artisan create-user:board`. It defaults to 
Email: `a@a.com`
Username: `boarduser`
Password: `boarduser123`
6. Test the api by access the root api route: `/api/v1/`
7. Test the landing web page on the browser.
