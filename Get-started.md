Get started (Run from source code)
===

> We support [docker deployment](https://github.com/hackmdio/docker-hackmd) and [Heroku Deployment](Heroku-Deployment).

1. Download a release and unzip or clone into a directory
2. Enter the directory and type `bin/setup`, which will install npm dependencies and create configs. The setup script is written in Bash, you would need bash as a prerequisite.
3. Setup the configs, see [Configuration Files and Application Settings](Configuration-Files-and-Application-Settings)
4. Setup [environment variables](Environment-Variables) which will overwrite the configs
5. Build front-end bundle by `npm run build` (use `npm run dev` if you are in development)
6. Run the server as you like (node, forever, pm2)