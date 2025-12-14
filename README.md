# FitPlanHub

📌 Project Overview

FitPlanHub is a full-stack Django web application where trainers can publish fitness plans and users can browse, follow trainers, and subscribe to plans.
The project focuses on role-based access, subscriptions, and personalized feeds, similar to real-world fitness platforms.

This project was built as part of a technical task to demonstrate backend logic, database relationships, authentication, and frontend integration using Django templates.

✅ Features Implemented
Feature	Description
Role-based users	Separate flows for Users and Trainers
Fitness plans	Trainers create plans with price and duration
Subscriptions	Users subscribe to plans to unlock full content
Google Pay links	Payment is simulated using Google Pay URLs
Follow trainers	Users can follow/unfollow trainers
Personalized feed	Users see plans from followed trainers
Access control	Non-subscribers see only preview content
Trainer dashboard	Trainers can view and manage their plans
Responsive UI	Works on desktop and mobile
🛠 Tech Stack
Backend   : Django 6.0
Frontend  : HTML, CSS, Django Templates
Database  : SQLite3
Auth      : Django Authentication (Custom User Model)

🔄 Application Flow
1. Home page → View all fitness plans
2. User signup/login → Follow trainers
3. Feed → Plans from followed trainers
4. Plan detail → Preview → Subscribe → Full access
5. Trainer login → Dashboard → View own plans

🚀 Getting Started
Prerequisites

Python 3.8+

Git (optional)

1️⃣ Clone & Setup
git clone https://github.com/YOUR_USERNAME/fit-plan-hub.git
cd fit-plan-hub
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

pip install django==6.0.*

2️⃣ Database Setup
python manage.py makemigrations
python manage.py migrate

3️⃣ Create Sample Data (Optional)
python manage.py shell

from django.contrib.auth import get_user_model
from plans.models import Plan

User = get_user_model()

trainer = User.objects.create_user(
    username='trainer1',
    email='trainer1@example.com',
    password='pass123',
    is_trainer=True
)

Plan.objects.create(
    trainer=trainer,
    title='30 Day Abs Challenge',
    description='30 days of structured workouts and diet guidance.',
    price=999,
    preview_description='Build visible abs in 30 days',
    google_payment_link='https://pay.google.com/about/'
)

exit()

4️⃣ Run Server
python manage.py runserver


Open:

http://127.0.0.1:8000/

🔐 Test Accounts
Role	Username	Password
Trainer	trainer1	pass123
User	Create manually	Any
📁 Project Structure
fit-plan-hub/
├── accounts/        # Custom user & authentication
├── plans/           # Plans, subscriptions, follow system
├── templates/       # HTML templates
├── fitplanhub/      # Settings & URLs
├── db.sqlite3
└── manage.py

🔗 Important URLs
URL	Purpose
/	All fitness plans
/accounts/login/	Login
/accounts/signup/	User signup
/feed/	Personalized feed
/plan/<id>/	Plan details
/trainer/<id>/	Trainer profile
🧠 Database Design
User (is_trainer)
 ├── creates → Plan
 ├── follows → Trainer
 └── subscribes → Plan

Main Models

User – Custom user with trainer flag

Plan – Fitness plans

Subscription – User-plan relationship

Follow – User-to-trainer relationship

🔒 Access Control Logic
is_subscribed = Subscription.objects.filter(
    user=request.user,
    plan=plan
).exists()


Only subscribed users can see full plan details.

💳 Payment Simulation
<a href="{{ plan.google_payment_link }}">Buy with Google Pay</a>


(No real payment gateway used)

📱 UI Features

Clean card-based layout

Responsive design

Simple navigation

Mobile-friendly views
