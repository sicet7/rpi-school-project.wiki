> Use the Sidebar to navigate to other pages.

## Running the project

#### Prerequisites
To run this project to will need the following:
```
docker
docker-compose
php
composer
```

#### Run the project
```shell script
# Clone the project
git clone git@github.com:sicet7/rpi-school-project.git

# Go into the repo
cd rpi-school-project

# Go into the php src
cd src

# Install composer requirements
composer install

# Go back to the repo root directory.
cd ..

# Run the project with docker-compose
docker-compose up -d
```

When the project is running, then if it is the first time you are
running the project then you will need to go into the PHP docker container
and run the migrations, this can be done with the following commands:
```shell script
# Getting inside the container
docker exec -it <docker-container-name> sh

# Get to the right directory in the container
cd /var/www/html

# Running the migrations (this requires interaction)
php bin/vendor/doctrine-migrations migrate
```