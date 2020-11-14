## Server environment
We deployed [aqrn.org](https://aqrn.org) via a DigitalOcean Marketplace 1-Click App (Django Droplet): https://marketplace.digitalocean.com/apps/django

### Software included in the droplet:
* Django 2.2.12
* Nginx 1.17.10
* Certbot 0.40.0
* Gunicorn 20.0.4
* Postgres 12
* Postfix 3.4.10

### Obtaining a Let's Encrypt SSL certificate 
On the server, we ran this command and followed the prompts:
```
sudo certbot --nginx 
```
All **http** requests will be reidrected to use **https**.

## Parallel Testing
We are using a `dev` branch to work on changes locally. When we are ready to push changes to the production environment, we follow this process:

1. Commit and push the changes to the `dev` branch (or branch of choice)
2. Switch to `main` branch
```
git checkout main
```
3. Fetch remote branch changes to ensure local environment is aware of remote `dev` branch changes
``` 
git fetch 
```
Sample output:
```
From https://github.com/aqrn/aqrn.org
   bcb533a..770bfee  dev        -> origin/dev
```
4. Checkout **only** the file(s) that have been modified on the `dev` branch
```
git checkout origin/dev /path/to/modified_file_1 /path/to/modified_file_2 
```
5. Commit to `main` branch (the checked-out modified file(s) will already be staged)
```
git commit -m "message"
```
6. Push to `main`
```
git push
```


## Making changes live
1. SSH into the server 
2. `cd` into the project directory, which is linked with the repo's `main` branch
3. `git pull`
4. Reload Gunicorn so changes are visible
```
PID=$(systemctl show --value -p MainPID gunicorn.service) && kill -HUP $PID
```

## Rollback plan
The droplet has weekly backups enabled. In addition, if unwanted changes are applied, we can reset to the last good commit:
```
git reset --hard <last good commit hash>
```


 