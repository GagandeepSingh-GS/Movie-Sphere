MOVIE SPHERE 🎬

A Python and Streamlit-Based Movie Search and Recommendation System.

---

📑 Table of Contents

1. "Project Overview" (#-project-overview)
2. "Project Preview" (#-project-preview)
3. "Key Features" (#-key-features)
4. "Technologies and Libraries" (#-technologies-and-libraries)
5. "Project Structure" (#-project-structure)
6. "Installation and Setup" (#-installation-and-setup)
7. "How to Use" (#-how-to-use)
8. "Project Objectives" (#-project-objectives)
9. "Future Enhancements" (#-future-enhancements)
10. "Limitations" (#-limitations)
11. "Conclusion" (#-conclusion)
12. "Author" (#-author)
13. "Project Purpose" (#-project-purpose)

---

📌 Project Overview

Movie Sphere is an interactive movie discovery web application developed using Python and Streamlit. It allows users to search for movies, explore popular movie franchises, browse movies by genre, and discover similar movies through a recommendation system.

Movie information, including posters, ratings, cast, directors, genres, and plot summaries, is retrieved using the OMDb API. The movie dataset is managed using Pandas, while scikit-learn supports similarity-based movie recommendations.

The application features a modern dark-blue cinematic interface designed to provide a simple, interactive, and user-friendly movie discovery experience.

---

🖼️ Project Preview

1. Movie Search and Recommendations

Explore movie details and discover similar movies through the recommendation system.

![Movie Project image 1](https://github.com/GagandeepSingh-GS/Movie-Sphere/blob/main/Movie%20Project%20image%201.png?raw=true)

![Movie Project image 3](https://github.com/GagandeepSingh-GS/Movie-Sphere/blob/main/Movie%20Project%20image%203.png?raw=true)




2. Franchise-Based Exploration

Browse popular movie franchises and explore their collections with movie posters, release years, and ratings.

![Movie Project image 4](https://github.com/GagandeepSingh-GS/Movie-Sphere/blob/main/Movie%20Project%20image%204.png?raw=true)

![Movie Project image 2](https://github.com/GagandeepSingh-GS/Movie-Sphere/blob/main/Movie%20Project%20image%202.png?raw=true)



3. Genre-Based Exploration and Movie Collection

Explore movies by genre and browse the available movie collection directly through the application interface.

"Genre-Based Exploration and Movie Collection" (https://github.com/GagandeepSingh-GS/Movie-Sphere/blob/main/Movie%20Project%20image%203.png)

---

✨ Key Features

1. Movie Search

Search for any movie by entering its title and explore its details, including:

- Movie poster
- Release year
- IMDb rating
- Cast
- Director
- Genre
- Story and plot summary

2. Franchise-Based Exploration

Select a popular movie franchise from the dropdown menu, such as Baahubali, and explore its movie collection with posters, titles, release years, and ratings.

3. Movie-Based Recommendations

Select a movie you like and click the Recommend Movies button to discover other movies with similar characteristics.

4. Genre-Based Exploration

Choose one or more available genres, such as Action, Adventure, Animation, Children, or Comedy, to explore movies matching your interests.

5. Movie Collection

Use the Show / Hide Movie Collection button to display or hide the complete movie collection.

6. Modern User Interface

The application provides a clean, dark-themed cinematic interface with interactive dropdowns, buttons, and movie poster cards for a smooth browsing experience.

---

🛠️ Technologies and Libraries

Technology| Purpose
Python| Main programming language used for application development
Streamlit| Interactive web application interface
Pandas| Loading, processing, and managing movie datasets
scikit-learn| Implementing similarity-based movie recommendations
OMDb API| Fetching movie posters, ratings, cast, and other details
Requests| Sending HTTP requests to the OMDb API

---

📁 Project Structure


Movie-Sphere/

│

├── app.py                  # Main Streamlit application

│

├── data/                   # Movie dataset

│

├── utils/                  # Helper modules for movie API operations

│

└── README.md               # Project documentation

File and Folder Description

File / Folder| Description
"app.py"| Main application containing the interface and core functionality
"data/"| Contains the movie dataset used for recommendations and exploration
"utils/"| Contains helper modules for retrieving movie information through the OMDb API
"README.md"| Provides project documentation and setup instructions

---

🚀 Installation and Setup

Prerequisites

Make sure the following are installed on your system:

- Python 3.8 or higher
- Git
- A valid OMDb API key

Step 1: Clone the Repository

git clone https://github.com/GagandeepSingh-GS/Movie-Sphere.git

Step 2: Navigate to the Project Directory

cd Movie-Sphere

Step 3: Install Required Libraries

pip install streamlit pandas scikit-learn requests

Step 4: Configure the OMDb API Key

Obtain a free API key from the OMDb website and add it to the appropriate API configuration file inside the "utils/" directory.

Step 5: Run the Application

streamlit run app.py

The application will start locally and open in your default browser.

If it does not open automatically, visit:

http://localhost:8501

Optional: Create a Virtual Environment

python -m venv venv

Activate the environment:

Windows:

venv\Scripts\activate

macOS / Linux:

source venv/bin/activate

---

🧭 How to Use

1. Search for Movies: Enter a movie title, such as RRR, to view its details.
2. Explore Franchises: Select a franchise from the dropdown menu to browse its movie collection.
3. Get Recommendations: Choose a movie and click Recommend Movies to discover similar titles.
4. Explore by Genre: Select your preferred genre or genres to browse matching movies.
5. View Movie Collection: Use the Show / Hide Movie Collection button to display or hide the complete collection.

---

🎯 Project Objectives

- Develop an interactive movie search and recommendation application using Python and Streamlit.
- Retrieve and display movie information, including posters, ratings, cast, directors, genres, and plot summaries.
- Enable users to explore movies through franchise-based and genre-based categories.
- Implement a similarity-based movie recommendation system.
- Gain practical experience in data processing and management using Pandas.
- Apply machine learning concepts using scikit-learn.
- Integrate a real-world API to retrieve movie information.
- Design a clean, interactive, and user-friendly web application.

---

🔮 Future Enhancements

- Integrate movie trailers directly into the application.
- Introduce user authentication, watchlists, and favourite movies.
- Allow users to submit movie ratings and reviews.
- Add advanced filters based on release year, IMDb rating, language, and director.
- Improve recommendations using movie ratings, cast, and plot similarity.
- Implement API caching to improve loading speed and reduce unnecessary requests.
- Deploy the application using Streamlit Community Cloud.

---

⚠️ Limitations

- Movie information depends on the OMDb API, which requires an active internet connection and a valid API key.
- Free API keys are subject to daily request limits.
- Some movies may have missing posters, ratings, or other information.
- Recommendations depend on the available dataset and do not consider individual user preferences or viewing history.
- Franchise collections are limited to the franchises included in the application.

---

📝 Conclusion

Movie Sphere demonstrates how Python, Streamlit, Pandas, scikit-learn, and the OMDb API can be combined to develop an interactive movie discovery and recommendation platform.

The application provides multiple ways to explore movies, including movie search, franchise-based exploration, genre-based browsing, and similarity-based recommendations.

Developing this project provided practical experience in Python programming, API integration, data management, recommendation logic, and interactive web application development.

---

👨‍💻 Author

Gagandeep Singh

B.Tech Computer Science Engineering
Data Science and Machine Learning

---

🎓 Project Purpose

Movie Sphere was developed for educational purposes as a practical implementation of Python programming, API integration, data handling, recommendation systems, and web application development.

---

Movie Sphere – Discover. Explore. Enjoy.

If you find this project useful, consider giving the repository a star!
