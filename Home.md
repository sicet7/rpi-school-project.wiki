# Welcome to the rpi-school-project wiki!

Use the Sidebar to navigate to pages.

## Prerequisites
To run this project to will need the following:
```
docker
docker-compose
php
composer
```

## Running the project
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