### Install Docker

[Docker package for your OS](https://docs.docker.com/engine/installation/)

### Start APInf

```
docker run -p 80:80 -e MONGO_URL=mongodb://localhost:27017/your_db -e MAIL_URL=smtp://some.mailserver.com:25 -e ROOT_URL=http://YOUR_SITE_DOMAIN apinf/apinf:latest
```

### Register New Account and Become Admin

Register a new admin account. The first user will become Admin.

### Fill API Umbrella settings

Visit http://your_domain_name/settings page for fill "API Umbrella" settings.
