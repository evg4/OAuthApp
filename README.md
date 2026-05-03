# OAuth App

## Description

This app was built as part of the Codecademy Full Stack Engineer career path to practise authentication in backend apps. Starting code was provided and I followed instructions to implement the passport session to allow SSO with GitHub.

## How to use

This app is not deployed; it currently all runs in local host. To recreate your own version you'll need to create an OAuth Project within GitHub and then clone the code:

- In your GitHub account, go to Settings > Developer Settings > OAuth Apps.
- Add a new app and generate a client secret. Make a note of the client ID and client secret. Set Homepage URL to "http://localhost:3000" and Authorization callback URL to "http://localhost:3000/auth/github/callback".
- Clone the project and move into the new directory:<br>
  `git clone https://github.com/evg4/OAuthApp.git OAuthProject` <br> `cd OAuthProject`
- Install dependencies:<br> `npm install`
- copy the .env.example file and rename it to .env. Insert your client ID and client Secret as copied from GitHub.
- Go back to the terminal to start the server: <br> `npm run start`
- Visit localhost:3000 in the browser and interact with the webpage.

## Credits

This was completed as part of the Codecademy Full Stack Engineer career path.

## Licence

Please see license document.
