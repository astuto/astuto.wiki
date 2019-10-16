First of all, create a file named `.env` in the root directory of Astuto.
Then you have to define the following environment variables in the `.env` file (you can take a look at an example `.env` file [here](https://github.com/riggraz/astuto/blob/master/.env-example)):

* `ENVIRONMENT`="development" | "production" => the environment in which Astuto has to run. If you don't know what it is, use "production".
* `SECRET_KEY_BASE`="secretkey" => copy the 64 random hex from [this website](https://www.grc.com/passwords.htm).
* `POSTGRES_USER`="yourusernamehere" => the username you will use to access the database.
* `POSTGRES_PASSWORD`="yourpasswordhere" => the password you will use to access the database.
* `APP_NAME`="Your App Name" => the name of your app/software/... It will appear in the header and title of the website.
* `SHOW_LOGO`="yes" | "no" => if "yes" then a logo will be shown in the header, if "no" no logo will be shown. To setup your custom logo you have to replace the default one at `app/javascript/images/logo.png` (you may also want to set a custom favicon by replacing the default one at `app/javascript/images/favicon.png`).
* `POSTS_PER_PAGE`=positive_number => number of posts to show per page. Suggested value is 15.
* `EMAIL_CONFIRMATION`="yes" | "no" => whether your user will have to confirm their email addresses or not. Since emails don't work yet in Astuto, set it to "no".