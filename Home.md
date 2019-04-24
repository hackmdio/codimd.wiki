You can find all documentation here:
- [CodiMD Documentation](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-documentation)

Or follow below table of contents:

Deployment
---
If you want to spin up an instance and start using immediately, refer to below guides.
If you want to contribute to the project, start with [manual deployment].

- [Docker Deployment](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-docker-deployment)
- [Heroku One Click Deployment](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-heroku-deployment)
- [Kubernetes Helm Deployment](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-kubernetes-deployment)

Configuration
---
You can configure CodiMD either with the [config file](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-config-json-file) `.config.json` or with
[environment variables](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-config-environment-variable).

Environment variables overwrites `.config.json` , which overwrites default settings in `./lib/config/default.js`.

See the detailed config precedence here: [`.lib/config/index.js#37`](https://github.com/hackmdio/codimd/blob/develop/lib/config/index.js#L37).

- ### Overview
    - [Configuring CodiMD with `config.json`](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-config-json-file)
    - [Configuring CodiMD with Environment Variables](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-config-environment-variable)

- ### Authentication
    - #### Single Sign-On
        - [Active Directory (LDAP)](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-auth-active-directory)
        - [SAML](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-auth-saml)
        - [SAML - OneLogin as example](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-auth-saml-onelogin)

    - #### OAuth
        - [OAuth - GitHub](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-oauth-github)
        - [OAuth - GitLab](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-oauth-gitlab)
        - [OAuth - Mattermost](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-oauth-mattermost)
        - [OAuth - Nextcloud](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-oauth-nextcloud)
        - [OAuth - Twitter](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-oauth-twitter)
        - [OAuth - Callback URLs](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-oauth-callback-urls)

- ### Image Storage
    - [Store Image on S3](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-image-storage-S3)
    - [Store Image on Minio](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-image-storage-minio)

- ### Other Customization
    - [Customize Pre-load Terms of Use or Privacy Policy](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-preload-notes)

Upgrading and Migration
---
- [Upgrading CodiMD](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-upgrade)
- [CodiMD Migrations and Version Changes](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-migration-and-changes)
- [Etherpad-lite Migration Guide](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-migration-etherpad)

Developer Guides
---
- [CodiMD Manual Deployment](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-manual-deployment)
- [Project Structure](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-project-structure)
- [Webpack](https://hackmd.io/c/codimd-documentation/%2Fs%2Fcodimd-webpack)
- [Public CodiMD instances](https://github.com/hackmdio/codimd/wiki/CodiMD-Instances)