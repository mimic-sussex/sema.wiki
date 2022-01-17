# Getting set up for development with Sema

If you want to contribute and/or run Sema locally you are in the right place. If you have any trouble with these instructions, please follow the [contributing guidelines](https://github.com/mimic-sussex/sema/blob/master/CONTRIBUTING.md) and open an issue.

## Dependencies

Sema requires the following dependencies to be installed:

 - [Chrome browser](https://www.google.com/chrome/) or any Chromium-based browser (e.g. Brave, Microsoft Edge, Opera)
 - [Node.js](https://nodejs.org/en/download/) active LTS version (currently v14.4.0). To switch between node versions, you can use [nvm](https://github.com/nvm-sh/nvm).
 - [NPM cli](https://docs.npmjs.com/cli/npm) OR [Yarn](https://yarnpkg.com/en/)

## Connecting to a Supabase backend

 In order to run, Sema must connect with an api key to a [Supabase backend](https://supabase.com).
 - You can either install supabase locally by following [these instructions](https://supabase.com/docs/guides/local-development), or connect to a [free hosted project](https://app.supabase.io/).

Once you have set up a project either locally or online you need to copy your api keys into a .env file in the root directory of your sema folder.

```
SUPABASE_URL="https://YOUR PROJECT URL.supabase.co"
SUPABASE_ANON_"KEY=YOUR SUPABASE ANON KEY"
```

### Replicating the database
The next step is to replicate the database structure that we use for storing playgrounds, profiles etc. We provide an SQL script for this [***this will be coming soon***](). Run this using the supabase dashboard by creating a new sql query.

## How to build and run the Sema playground on your machine

If you decide to use `npm` to build sema, you can follow this list of commands:

```sh
$ cd sema
$ npm install
$ npm run build
$ npm run dev
```

Once you have sema running as a node application, you can load it on your browser on the following ports
- npm run dev, go to [http://localhost:5000](http://localhost:5000) on your browser


## Troubleshooting

```
Uncaught Error: supabaseUrl is required.
```

- This error means that you are missing a correct api key in your .env file. Follow the instructions above on [how to set up a supabase backend](#connecting-to-a-supabase-backend) to get this set up.
