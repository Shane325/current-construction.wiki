Here are the deplyment steps for www.currentcon.com

Make a change to the code base on your local machine.

Add, commit and push your local changes up to the master branch:

```
git add -A
git commit -m
git push origin master
```

SSH into the web server

```
ssh username@165.227.221.58
```

Once logged into the web server, cd into the correct directory and perform a git pull

```
cd current-construction/
sudo git pull origin master
```

After latest changes have been pulled down onto the web server, run the following docker command to restart the docker containers with the latest code.

```
sudo docker-compose up -d --no-deps --build nodejs
```

Latest changes will be reflected on the website in about 2-3 minutes.