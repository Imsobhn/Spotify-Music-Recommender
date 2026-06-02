# Spotify Music Recommendation System

A music recommendation system built using Spotify track features and K-Means clustering.

## Dataset

Spotify Tracks Features Dataset

- Total tracks: 1.2 Million+
- Sample used for clustering: 50,000 tracks

## Features Used

- acousticness
- danceability
- energy
- instrumentalness
- liveness
- loudness
- speechiness
- tempo
- valence

## Methodology

1. Data preprocessing
2. Feature scaling using StandardScaler
3. K-Means clustering
4. Cluster evaluation using:
   - Elbow Method
   - Silhouette Score
   - Gap Statistic
   - Stability Analysis (ARI)
5. Music recommendation using cosine similarity inside clusters

## Results

Best number of clusters:

k = 2

Silhouette Score:

0.2687

Cluster Stability (ARI):

0.994

## Example Recommendation

Input Track:

100 Rhyme Books

Recommendations:

- Swervin
- Double Dutch
- Eastside
- For Real
- Body Bag

## Technologies

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib