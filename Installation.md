There are multiple ways of running this software

### Virtual environment - ( Recommended )

1. Create a virtual environment ( You might need to install `virtualenv` ) 

  `virtualenv venv`

2. Activate the virtual environment

  `source venv/bin/activate`

2. Install django and requirements

  `venv/bin/python initial_setup.py --venv`

3. Optional: For more fake data run:

  `manage.py load_fake_data --full --reset`

4. Start server

  `venv/bin/python manage.py runserver 0.0.0.0:8000`

### Local setup
1. Install Python. You will need pip installed which is included by default in Python versions 2.7.9

2. Clone the Wasa2il Git project:
`git clone https://gitlab.com/piratar/wasa2il`

3. In a command line, run the script initial_setup.py, which should guide you through the rest of the process.


### Docker compose ( This is a work in progress )
1. Install docker and docker-compose

2. Create a `local_settings.py` from our template `local_settings.py-mysql-docker`

  `cp wasa2il/local_settings.py-mysql-docker wasa2il/local_settings.py`

3. Build it by issuing:   `docker-compose up`

4. Then migrate the database: (you might need to run it **twice**)
 
    `docker-compose run wasaweb python manage.py migrate`

5. You also might need to create a superuser

  `docker-compose run wasaweb python manage.py createsuperuser `

6. If you want some test data to be created for you:

  `docker-compose run wasaweb python manage.py loaddata default_data/dump.json`

  default superuser pirate:pirate

  users u1:asdf & u2:asdf