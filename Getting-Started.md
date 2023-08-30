1. Clone this repository: https://github.com/nathanrobertbaldwin/devquest.git

2. Create a .env file and insert the following environmental variables:

`SECRET_KEY=xxxx`
`DATABASE_URL=xxxx`
`SCHEMA=xxxx`

3. Create a .flaskenv file and insert the following environmental variables:

`FLASK_APP=app`

4. From the root directory, and run the following command in the terminal: 

`pipenv install -r requirements.txt`

5. Still in the root directory, run the following commands in the terminal:

`pipenv shell`
`flask db init`
`flask db migrate`
`flask db upgrade`
`flask db seed all`
`flask run`

6. CD into the /react-app directory, and run the following command in the terminal: 

`npm install`
`npm start`
