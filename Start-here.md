# Welcome to the eestec.mk wiki! 🎉

This open-source repository contains the source code for the web application eestec.mk. If you are a member in EESTEC LC Skopje and you want to contribute to this project, you might be interested in reading about the architecture and how to code your first feature, whether it's on the frontend or on the backend. We assume that you might lack some experience as a student @ FCSE but with the help of this wiki and the all mighty internet your power is limitless. 💻🚀

### First Steps 🛠️

First thing you want to do is to clone the repository. This will create a local copy of the code on your machine so you can test it locally, and write your awesome feature. Go ahead and write:
`git clone https://github.com/eestec-sk/eestec.mk.git` in your terminal, or if you are using a GUI git client you can do it from there. The next step is to install all the dependencies that the applications require in order to run. In this monorepo project we have two applications: the frontend and the backend. Open the cloned project in Visual Studio Code or your favourite editor and read further to find out how to install those dependencies for both of them.

### How to start the frontend: 🖥️

The frontend is created with a meta-framework called NextJS version 14. It is called a meta-framework since it is built on top off another framework called ReactJS. Go ahead and run `cd frontend` in a terminal. This will change your working directory to the frontend folder. Now here you can run `npm install`. This will install all the dependencies that the NextJS application requires. You can view these dependencies by opening the `package.json` file. You should see a section similar to this one:
![image](https://github.com/eestec-sk/eestec.mk/assets/61598148/077860d0-c7f3-47f3-b036-0d3a1ed1f8d3)

Once installed, you are ready to run the frontend. Write `npm run dev` in your terminal and hit enter. A message should show up in your terminal similar to this one below:
![image](https://github.com/eestec-sk/eestec.mk/assets/61598148/caab9a84-bac0-48c6-98bc-93fbdff427aa)

If you having issues with starting up the frontend, chances are you are missing some core developer tools like nodejs or git. Lookup on the internet how to install those tools for your specific operating system. If you are running Windows this should be a simple .exe installer wizard.

### How to start the backend: 🛠️

The backend can be a little bit tricky since it requires a database to connect to. eestec.mk uses PostgreSQL as a database management system. You will need to have it installed on your machine to continue. After installing PostgreSQL, fire up your favourite Database client application (or you can use `psql` via terminal) and create a database named `eestecmk`. Now from Visual Studio Code change your working directory to backend. Run `cd backend`. From here similar to the frontend, you need to run `npm install` to install all the core dependencies required for the backend to run. After this is done, you need to find a file named `.env.example`. Duplicate this file and rename it to just `.env`. If you open the file you will see that there are some variables with no values. This environment variables apart from other things define how you connect to which database. You should have access to these values in bitwarden. If you don't have bitwarden install it on your chrome browser as chrome extension. Once you login to your account copy the .env file contents and paste them in the .env file in the backend folder.
The final step is to run `npm run develop` which will start up your backend client on port 1337 and open up the administration panel in your default browser. Create an administrator account. This account will be used only locally for this project on your machine and will not exist anywhere else.

Once logged in to strapi locally, you should view all the contents of the tables via this admin panel. You can create collections (tables in the database) and change content from here without writing code.

### You are done!

Congratulations! You started up eestec.mk. Now all you need to do is create a new branch originating from `develop` (this is important) that has a prefix `feature/` or `fix/` depending on what you will be coding on and start writing some code!

Here are some example branch names to help you get started:

- `feature/new-page-for-blog`
- `fix/fixed-login-function`

Once you are done coding on your branch, commit your code with a happy message and push it to the repository. Finally you want to create a Pull Request with the name: `[FEATURE | FIX] NAME_OF_FEATURE`. Your code will be reviewed by the other active developers and everything is OK, you should have contributed to eestec.mk!

If you want to find out more about how the frontend, the backend or even the database works you should head to one of the other pages in this wiki!

<hr />
_Note: All other naming of branches or pull requests not following the pattern above will not be reviewed._