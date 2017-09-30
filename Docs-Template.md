# {ProjectName} Backend

This is the backend api server for {ProjectName}. It uses the following stack:

- Django 1.9
- Django-rest-framework
- uwsgi
- Postgres 9.6
- Nginx
- Swagger-ui
- AWS Elastic Beanstalk
- AWS S3
- AWS SES


## Pre-requisites
- Python 3
- Postgres
- local.env file (ask your PM or the current maintainer)
- AWS credentials file

## Installation
```
git clone https://github.com/repo/project-name
cd project-name
pip install -r requirements.txt
```

If you want to run the tests, install the requirements from src/requirements/test.txt

## Running the Project
Make sure you have a working local.env file and save it inside src/project_name/.

```
python manage.py runserver
```

You can now access the admin interface by logging into http://localhost:8000/admin

You can also browse the API: http://localhost:8000/docs

## Project Structure and Key Files
src/cklauth/ - Auth app.

src/core/ - The meat of the app; where the main logic resides.

src/project_name/ - Config files.

src/fixtures.json - Fixtures for running tests.

src/integration_tests.yaml - Logic for integrations tests (see Testing section).



```
├── Dockerfile
├── README.md
├── docker
│   ├── db
│   └── web
├── docker-compose.yml
├── docs
├── install.sh
├── logs
└── src
    ├── cklauth
    │   ├── urls.py
    │   └── v1
    ├── core
    ├── project_name
    │   ├── settings.py
    │   ├── urls.py
    │   └── wsgi.py
    ├── fixtures.json
    ├── integration_tests.yaml
    ├── manage.py
    ├── media
    ├── requirements
    │   ├── base.txt
    │   ├── local.txt
    │   ├── production.txt
    │   └── test.txt
    ├── requirements.txt
    └── templates
```

## Deployment
The project is hosted on AWS Elastic Beanstalk and contains two environments:

- Staging - An exact reproduction of the production environment.. Use the `staging` branch.
- Production - Only code that has been reviewed and tested goes here. Use the `master` branch.

First, add the credentials to your ~/.aws/credentials file.  Once they are there, the cli tool will be able to pick them up for password-less deployment. Just run this command inside `src/`(always remember: staging -> staging and master -> production).

`eb deploy staging|production`


## Code
There are 3 branches that you need to be aware of:

- devel - All new code is forked and eventually merged into this branch.
- staging - New code goes here before going to production. You don’t need to open pull requests to merge into this branch.
- master - This is the stable/production branch. The only way to update this branch is through PRs from the devel branch.

## Testing
You will need to open two shells in order to run the integrations test. 

### Shell #1

```
cd project_name/src
DATABASE_URL=postgres://username:password@127.0.0.1:5432/project_name_test python manage.py testserver fixtures.json
```

### Shell #2
```
cd project_name/src
resttest.py http://127.0.0.1:8000 integration_tests.yaml
```