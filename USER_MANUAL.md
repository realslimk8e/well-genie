# WellGenie User Manual

## 1. Introduction

### Purpose
Welcome to WellGenie, your personal web-based health companion! WellGenie is designed to help you consolidate your scattered wellness data into clear, actionable insights. Our goal is to make health tracking simple, engaging, and secure.

### Target Audience
This application is primarily designed for students and young adults who want to take control of their health and wellness by tracking their diet, exercise, and sleep habits.

### Key Features
*   **Dashboard:** A central place to view your key health metrics at a glance.
*   **Diet, Exercise, and Sleep Tracking:** Dedicated panels to visualize your historical data for each category.
*   **Data Import:** Easily upload your existing health data in CSV format.
*   **Chatbot:** An intelligent chatbot that can answer questions about your health data.
*   **Data Management:** A secure way to manage and delete your data.

## 2. Installation and Setup Instructions

We recommend using Docker for the easiest and most consistent experience.

### Prerequisites
*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

### Installation

1.  **Clone the repository:**

    ```bash

    git clone https://github.com/realslimk8e/well-genie.git

    cd well-genie

    ```



### Configuring the Chatbot (Gemini API Key)

The chatbot feature is powered by Google's Gemini model and requires an API key to function.



1.  **Obtain a Gemini API Key:** You can get a Gemini API key from Google AI Studio.

2.  **Update `docker-compose.yml`:** Open the `docker-compose.yml` file in the root of the project and add the `GEMINI_API_KEY` environment variable to the `backend` service:

    ```yaml

    services:

      backend:

        build:

          context: ./backend/

          dockerfile: Dockerfile

        ports:

          - "8000:80"

        environment:

          - PYTHONUNBUFFERED=1

          - GEMINI_API_KEY=YOUR_API_KEY_HERE # Add your key here

        volumes:

          - sqlite_data:/app/data

        # ... rest of the file

    ```

    Replace `YOUR_API_KEY_HERE` with your actual Gemini API key.



2.  **Build and run the application:**

    ```bash

    docker-compose up --build

    ```
3.  **Access the application:**
    *   **Frontend:** Open your web browser and navigate to `http://localhost:3000`.
    *   **Backend API:** The API is accessible at `http://localhost:8000`.

### Initial Setup
1.  Navigate to `http://localhost:3000` in your web browser.
2.  You will be presented with a login screen.
3.  Use the default credentials to log in:
    *   **Username:** `admin`
    *   **Password:** `123`
4.  After logging in, you will be taken to the main dashboard.

## 3. User Interface Guide

WellGenie's user interface is designed to be intuitive and easy to navigate.

*   **Sidebar/Navigation:** On the left side of the screen (or a tab bar on mobile), you'll find the main navigation links:
    *   **Overview:** The main dashboard with a summary of your health data.
    *   **Diet:** A detailed view of your dietary logs.
    *   **Exercise:** A detailed view of your exercise history.
    *   **Sleep:** A detailed view of your sleep patterns.
    *   **Chat:** Your personal AI health assistant.
    *   **Settings:** Manage your account, import/export data, and other preferences.

*   **Main Content Area:** The central part of the screen displays the content for the selected navigation item. This is where you'll see your dashboards, charts, and the chatbot.

## 4. Core Features Instructions

### Importing Your Data
1.  Navigate to the **Settings** page.
2.  Select the **Data Management** section.
3.  Here you will find the **Import Data** section.
4.  Select the type of data you want to import (Diet, Exercise, or Sleep).
5.  Click "Choose File" and select the appropriate CSV file from your computer.
6.  Click "Upload". Your data will be processed and added to your dashboard.

*Note: Sample CSV files can be found in the `backend/samples/` directory of the project to understand the required format.*

### Using the Chatbot
1.  Navigate to the **Chat** page.
2.  You will see a chat interface.
3.  Type your question about your health data in the input box at the bottom and press Enter.
4.  The chatbot will analyze your data and provide an answer.

**Example questions:**
*   "How many calories did I eat yesterday?"
*   "What was my longest workout last week?"
*   "How much deep sleep did I get on average last month?"

### Viewing Your Data
1.  Select **Diet**, **Exercise**, or **Sleep** from the navigation.
2.  Each section will display a dashboard with charts and statistics related to that category.
3.  You can filter the data by date range to see your progress over time.

### Deleting Your Data
1.  Navigate to the **Settings** page.
2.  Select the **Data Management** section.
3.  Under the **Delete Data** section, click the "Delete All My Data" button.
4.  A confirmation dialog will appear. Confirm that you want to delete your data.

**Warning:** This action is irreversible and will permanently delete all your health data from the application.

## 5. Troubleshooting and FAQs

### Troubleshooting
*   **Application not loading:**
    *   Ensure the Docker containers are running. You can check this by running `docker ps` in your terminal.
    *   Check the logs for the `frontend` and `backend` containers for any errors: `docker-compose logs frontend` and `docker-compose logs backend`.
*   **Data import issues:**
    *   Make sure your CSV file is formatted correctly. Refer to the sample files in the `backend/samples/` directory.
    *   Check for any error messages displayed on the import page.
*   **Login issues:**
    *   Ensure you are using the correct credentials (`admin`/`123`).

### FAQs
*   **Q: Can I change my password?**
    *   A: Currently, the application does not support changing passwords through the user interface.
*   **Q: What format should my data be in for importing?**
    *   A: Your data should be in CSV format. Please refer to the sample files in `backend/samples/` for the exact column structure.
*   **Q: Is my data secure?**
    *   A: Your data is stored locally on your machine within the Docker containers.
