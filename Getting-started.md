The easiest and fastest way to run Egemond is to download the latest [release](https://github.com/egemond/egemond/releases). Extract the downloaded release into a new directory.

## Requirements
- [Node.js](https://nodejs.org/en/download/)
- [MongoDB](https://www.mongodb.com/try/download/community)

## Configuration
You can use the following configuration to start using Egemond. Create a `.env` file in the directory with Egemond with the following contents and replace `{MongoDB connection string}`, `{JWT secret}` and `{Master password}` placeholders with their respective values.

```
DB_CONNECTION_STRING="{MongoDB connection string}"
JWT_SECRET="{JWT secret}"
ENABLE_SIGNUP="true"
MASTER_PASSWORD="{Master password}"
```

- `DB_CONNECTION_STRING`: The connection string for MongoDB database (required)
- `JWT_SECRET`: A secret string used to sign JWT tokens that are used for authentication (required)
- `ENABLE_SIGNUP`: Whether or not to allow signing up (required for creating a user account)
- `MASTER_PASSWORD`: A password that must be entered when signing up (required if signing up is enabled)

## Run
Start Egemond by running
```
npm install
npm start
```

Egemond should be accessible on [http://localhost:3000](http://localhost:3000). To create your user account, go to [http://localhost:3000/signup](http://localhost:3000/signup). Enter your email, desired password and master password that you have set in the configuration. Then, select the currency you would like to use. After that you are all set to start using Egemond.