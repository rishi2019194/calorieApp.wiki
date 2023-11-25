
# Installation and setup
Simplified the cumbersome installation process and database seeding process to have one-shot static data loading.

# Bug fixes
## Dynamic date
Initial version didn't allow users to add dates manually on the 'Enter calories' and 'Burnout' pages, the web application automatically took system date. During our testing, we found this to be the root cause for faulty graphs generated. We fixed this to take the date from the user manually, which now fixes bugs and opens avenue for 'updating' the database during the user session.

## Graph 

## Email

# Chatbot
The initial chatbot was hardcoded, i.e, it gave answers from a limited pre-defined knowledge base and didn't have answers to questions beyond this. We replace this with a full-fledged intelligent chatbot powered by OpenAI which impersonates as a Fitness coach, nutritionist and customer support for solving the users immediate problems. Moreover, our chatbot supports 95 languages from around the world.

# BMI analysis and Insights

# Enrolment page

# Code refactoring & test suite
The test suite in the previous version had all tests commented and faulty code coverage badge. We performed a complete overhaul of this test suite to have a genuine 98% coverage (pass and fail) on the modularised parts on the code and delta added by us. We also fixed the code coverage badge to reflect the correct the numbers.

# Documentation
Migrated documentation from readme file to Wiki with more enhanced depth and easier to understand flow.