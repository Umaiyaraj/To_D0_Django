# Django ToDo App

## Setup Instructions

1. Clone the repo
2. Create virtual environment
3. Install requirements
4. Create .env file
5. Run migrations
6. Run server

### Install
pip install -r requirements.txt

### .env format

DB_NAME=to_do
DB_USER=root
DB_PASSWORD=yourpassword
DB_HOST=127.0.0.1
DB_PORT=3306
SECRET_KEY=your_secret_key

### Run
python manage.py migrate
python manage.py runserver
