# Recommondations

# Introduction

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8ccc1f6a-8338-4017-a446-3cc10e4cb58f/Schermafbeelding_2020-06-17_om_17.37.24.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T093701Z&X-Amz-Expires=86400&X-Amz-Signature=61a0ea0ef46b94b2d59f105eacde9e770104cf27a79a2c79b6a1f05a026b3dec&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-06-17_om_17.37.24.png%22">

# How it works

When a user search for something the application does a request for both `tracks` and `artists`. The recommendations are based on some of the audio features the track has. First we have to do another request to get the audio features. Currently the code only supports recommendations based on one track. This is because if we were be doing the recommendations on all the tracks the application would make too many request in a short time period for the Spotify API to handle and it will be prompted with an too many request error.

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a5247433-4047-4635-b9c8-a088fa00328a/Schermafbeelding_2020-05-29_om_13.52.01.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081311Z&X-Amz-Expires=86400&X-Amz-Signature=28f02dbcee74d1c8e0f52e5388233bd1a2f27b71036b96d668a3f44309eec3cd&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-29_om_13.52.01.png%22">

First look of the recommendations section.

### Initial search

```jsx
const searchResults = await getDataFromSpotfy(
  `https://api.spotify.com/v1/search?q=${req.query.query}&type=track%2Cartist&limit=10&offset=0`,
  options
);
const audioIdList = searchResults.tracks.items.map((track) => track.id);
const formattedIdList = audioIdList.toString().replace(/,/g, '%2C');
```

### Request audio features

```jsx
const audioFeatures = await getDataFromSpotfy(
  `https://api.spotify.com/v1/audio-features?ids=${formattedIdList}`,
  options
);
```

### Mood

When we have the audio features we run the songs through the mood assignment code. This will return a mood. Every mood has a `min` and `max` value for the `danceability`, `energy` and `valence` endpoints. Based on these values we can request recommendations by putting them inside the URL: `&min_feature=`, `&max_feature=`

```jsx
const featuresWithMood = audioFeatures.audio_features.map((track) => {
  return moodFilter.addMood(track);
});

const recommended = await getDataFromSpotfy(
  `https://api.spotify.com/v1/recommendations?limit=${10}&market=US&min_energy=${
    featuresWithMood[0].values.energyValues.min
  }&max_energy=${featuresWithMood[0].values.energyValues.max}&min_valence=${
    featuresWithMood[0].values.valenceValues.min
  }&max_valence=${
    featuresWithMood[0].values.valenceValues.max
  }&min_danceability=${
    featuresWithMood[0].values.danceabilityValues.min
  }&max_danceability=${
    featuresWithMood[0].values.danceabilityValues.max
  }&seed_tracks=${featuresWithMood[0].id}`,
  options
);
```

### Render

These recommendations will be rendered on the page.

```jsx
res.render(__dirname + '/view/components/result-list.ejs', {
  trackData: searchResults.tracks.items,
  token: access_token,
  recommendations: recommended.tracks,
});
```
