# The Eras Tour Analytics Dashboard

## 🎯 Project Objective

The main goal of this project was to analyze Taylor Swift's *The Eras Tour* by focusing on:
* Concert locations and ticket sales,
* Setlist composition and distribution,
* Analysis of the songs' audio features,
* A comparison against Taylor Swift's previous concert tours.

---

## 📊 Data Sources

The data used in this project was collected from the following sources:
* https://www.kaggle.com/datasets/yukawithdata/taylor-swift-the-eras-tour-official-setlist-data
* https://www.kaggle.com/datasets/tymonbot/taylor-swift-eras-toure
* https://en.wikipedia.org/wiki/Reputation_Stadium_Tour#Records
* https://touringdata.wordpress.com/2023/11/19/taylor-swift-1989-tour/
* https://en.wikipedia.org/wiki/Speak_Now_World_Tour
* https://en.wikipedia.org/wiki/The_Red_Tour
* https://time.com/7199590/taylor-swift-eras-tour-final-numbers/

---
## 📂 Datasets Overview

The application is powered by two main internal datasets, created by processing and merging various external sources. They are stored locally in the repository:

* `ts_df.csv` - Tour & Spatial Data
* `setlist.csv` - Audio Features Data

---

## 📅 Introduction

Upon launching the application, users are greeted with a welcome screen that introduces the project's concept. 

<img src="1.png" align="center" width="600"/>

The top navigation bar features three main tabs:
* Concert Tour Map
* Setlist
* Tour Analysis

---

## 🌍 Tour Map

This section features an interactive map displaying the sequence of the concerts. It allows users to explore the host cities, track the number of tickets sold for each event, and see the exact dates of the shows.

<img src="2.png" align="center" width="600"/>

---

## 🎵 Song Distribution in the Setlist

This section presents a waffle chart illustrating the songs performed by Taylor Swift during specific concerts. It highlights which "Eras" (albums) were favored, showing the proportion of tracks played from each album on any given tour date.

<img src="3.png" align="center" width="600"/>

---

## 🎶 Setlist Audio Features

Every song from the main setlist was analyzed based on specific audio features, including: energy, danceability, valence (positivity), acousticness, speechiness, tempo, loudness, and track duration. Users can also toggle a trend line for each analyzed feature to observe patterns throughout the concert.

<img src="4.png" align="center" width="600"/>

---

## 💰️ Tour Comparison

This tab compares *The Eras Tour* with Taylor Swift's previous tours: *Reputation*, *Speak Now*, *1989*, and *The Red Tour*. The analyzed metrics include total ticket sales, overall revenue, and the total number of shows. The visualization clearly demonstrates how *The Eras Tour* breaks records and stands out across all categories.

<img src="5.png" align="center" width="600"/>


## Authors
Barbara Jankowska, Gerard Mańkowski, Krystian Kaliś

## Repository Structure
* **`app.R`**: This is the core file of the repository. It contains the entire Shiny application, including both the User Interface (UI) layout and the Server-side logic responsible for reactive data processing and rendering.