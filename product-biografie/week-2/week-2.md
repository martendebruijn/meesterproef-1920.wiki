# Week 2

## Introduction

In week 2 we were experimenting with the Spotify API. Because there wasn't made a decission concerning the design of the application I made my first sketch (the one from the debrief) in code. This week I also did some research about music and moods. I've also written some code to assign moods and find recommondations based on other songs.

## Experimenting with the Spotify API

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6a9d8b6e-cdc3-4965-8d6d-a5d175b057a7/Schermafbeelding_2020-05-25_om_16.46.57.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081204Z&X-Amz-Expires=86400&X-Amz-Signature=f8af361afa35a2ec7824f0261c38f0d68b0637cb4dbec543dff9c6b020f0dbfc&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-25_om_16.46.57.png%22">

## Collapsable menu

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/fb57d024-7558-43dd-8350-e564252792c3/Schermafbeelding_2020-05-26_om_15.04.18.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081228Z&X-Amz-Expires=86400&X-Amz-Signature=073cf7e2ee8bdd062748e378c06edba11fada1b89c522736c4a2ba2298027604&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-26_om_15.04.18.png%22">

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f1bd90fb-6460-4d41-975a-3c2da798de44/Schermafbeelding_2020-05-26_om_15.04.25.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081245Z&X-Amz-Expires=86400&X-Amz-Signature=a8b53a72820a8336fef843d12e38e8d20710e18cc3b6ac0a0e90a1e9e710e241&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-26_om_15.04.25.png%22">

## Search results and recommondations

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d954aa8f-58bc-4cdb-92d1-ea4a82a81e8b/Schermafbeelding_2020-05-26_om_15.04.37.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081257Z&X-Amz-Expires=86400&X-Amz-Signature=cdfff94074bee784b25c7666d7c82452cc424286e88013a264d7966232d6baa9&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-26_om_15.04.37.png%22">

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a5247433-4047-4635-b9c8-a088fa00328a/Schermafbeelding_2020-05-29_om_13.52.01.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081311Z&X-Amz-Expires=86400&X-Amz-Signature=28f02dbcee74d1c8e0f52e5388233bd1a2f27b71036b96d668a3f44309eec3cd&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-29_om_13.52.01.png%22">

# mood assignments

# Introduction

The application has got a feature to filter based on the moods of a track. The Spotify API doesn't provide an mood endpoint. Because of this we made a little algorithm to detect moods in tracks. This is also the base for the recommended tracks.

# How it works

Below is an short explanation how we assign moods to tracks. If you want to know more about the way it works, you can find a detailed description here.

[https://www.notion.so/Moods-bio-b35a1f407f604a868fe0f7078ee299bd](https://www.notion.so/Moods-bio-b35a1f407f604a868fe0f7078ee299bd)

When a user searches we get the search results from the Spotify API. With the Spotify API we request the audio features. From these audio features we use `energy`, `valence` and `danceability`. These endpoints are on a scale from `0.0`to `1.0`. We divided this scale in to five sections with steps of `1/6`. Based on a tracks energy, valence and danceability value it decides which mood the track probably got.

There are three functions to calculate the mood. One for energy, one for valence and one for danceability. These functions are more or less the same so we show just one. `n` is the value that we get back from the Spotify API. Based on this number the function returns the certainty of the moods in percentage of ten.

```jsx
function energy(n) {
  if (n < 1 / 6) {
    const min = 0,
      max = 1 / 6;
    return {
      relaxingCalm: 10,
      dark: 8,
      sadTense: 6,
      happy: 4,
      energetic: 2,
      values: {
        min: 0,
        max: max.toFixed(2),
      },
    };
  } else if (n < 1 / 3) {
    const min = 1 / 6,
      max = 1 / 3;
    return {
      dark: 10,
      relaxingCalm: 8,
      sadTense: 6,
      happy: 4,
      energetic: 2,
      values: {
        min: min.toFixed(2),
        max: max.toFixed(2),
      },
    };
  } else if (n < 2 / 3) {
    const min = 1 / 3,
      max = 2 / 3;
    return {
      sadTense: 10,
      dark: 8,
      happy: 6,
      relaxingCalm: 4,
      energetic: 2,
      values: {
        min: min.toFixed(2),
        max: max.toFixed(2),
      },
    };
  } else if (n < 5 / 6) {
    const min = 2 / 3,
      max = 5 / 6;
    return {
      happy: 10,
      energetic: 8,
      sadTense: 6,
      dark: 4,
      relaxingCalm: 2,
      values: {
        min: min.toFixed(2),
        max: max.toFixed(2),
      },
    };
  } else {
    const min = 5 / 6,
      max = 1;
    return {
      energetic: 10,
      happy: 8,
      sadTense: 6,
      dark: 4,
      relaxingCalm: 2,
      values: {
        min: min.toFixed(2),
        max: 1,
      },
    };
  }
}
```

After this is done the code below will calculate the total percentage of all moods.

```jsx
const moods = ['relaxingCalm', 'dark', 'sadTense', 'happy', 'energetic'];

function sumMood(song, mood) {
  const _energy = energy(song.energy),
    _valence = valence(song.valence),
    _danceability = danceability(song.danceability);
  return _energy[mood] + _valence[mood] + _danceability[mood];
}

function moodScore(song) {
  let total = {};
  moods.forEach(function (mood) {
    total[mood] = sumMood(song, mood);
  });
  return total;
}
```

The mood with the highest percentage is the mood we want. The code below gets the highest percentage. If there is more than one highest mood it will return `No mood detected...`.

```jsx
function getMood(song) {
  const total = moodScore(song);
  const highest = Object.keys(total).filter((x) => {
    return total[x] == Math.max.apply(null, Object.values(total));
  });
  highest.length > 1 ? 'No mood detected...' : highest;
}
```

At last we add the mood to the song and return the song with the mood.

```jsx
function getValues(song) {
  const _energy = energy(song.energy),
    _valence = valence(song.valence),
    _danceability = danceability(song.danceability);
  return {
    energyValues: _energy.values,
    valenceValues: _valence.values,
    danceabilityValues: _danceability.values,
  };
}
function addMood(song) {
  const mood = getMood(song);
  song['mood'] = mood;
  song['values'] = getValues(song);
  return song;
}
```

# moods

The application has got a feature to filter based on the moods of a track. The Spotify API doesn't provide an mood endpoint. Because of this we made a little algorithm to detect moods in tracks. This is also the base for the recommended tracks.

**Note:** we _aren't_ mathematicians or audiophiles. The code below isn't scientifically substantiated and isn't always correct.

After doing some quick research I came across a table of moods classified in accordance to audio features and the circumplex model of emotion made by JA Russell.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4bb48531-402b-49ba-9272-4d6837806aa1/moods-classified-in-accordance-to-audio-features.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4bb48531-402b-49ba-9272-4d6837806aa1/moods-classified-in-accordance-to-audio-features.png)

Source: 1

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1f5ef243-aa05-498a-8935-70a0fd334436/Schermafbeelding_2020-05-27_om_14.08.34.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1f5ef243-aa05-498a-8935-70a0fd334436/Schermafbeelding_2020-05-27_om_14.08.34.png)

Source: 2

Based on these figures I made a table containing five moods: sad/tense, happy, energetic, relaxing/calm and dark/depression. Next I gave these moods an ( approximated ) placement on a scale from `very low` to `very high`. This range consist of five different placements:

- Very low
- Low
- Medium
- High
- Very High

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6db57933-111f-4cac-8bbd-28bf6c064986/Schermafbeelding_2020-06-17_om_15.36.10.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6db57933-111f-4cac-8bbd-28bf6c064986/Schermafbeelding_2020-06-17_om_15.36.10.png)

With the Spotify API we can get audio features for a track. We can get the endpoints: `energy`, `valence` and `danceability`. These three endpoints give us a number on a scale between `0.0` and `1.0`. We have five different placements in our own scale ( very low - very high ). If we divide `1.0` by `5` we get steps of `1/6`. If we set our own scale in steps of `1/6` also, we get this:

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/79f9a786-da03-4dad-b5d5-c19fab9d1e98/Schermafbeelding_2020-06-17_om_15.44.13.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/79f9a786-da03-4dad-b5d5-c19fab9d1e98/Schermafbeelding_2020-06-17_om_15.44.13.png)

With these steps of `1/6` we can give each mood a ranking by audio feature.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/da13f291-d39e-4f41-b882-663f6f7fb90c/Schermafbeelding_2020-06-17_om_15.49.47.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/da13f291-d39e-4f41-b882-663f6f7fb90c/Schermafbeelding_2020-06-17_om_15.49.47.png)

Ie the audio features for a track are:

```jsx
{
	"danceability" : 0.735,
  "energy" : 0.578,
  "valence" : 0.624
}
```

This would mean, according to the table:

`Danceability`: `2/3 - 5/6`

`Energy`: `1/3 - 2/3`

`Valence`: `1/3 - 2/3`

Which means:

`Danceability`:

1. happy `100%`
2. energetic `80%`
3. relaxing/calm `60%`
4. sad/tense `40%`
5. dark `20%`

`Energy`:

1. sad/tense `100%`
2. dark `80%`
3. happy `60%`
4. relaxing/calm `40%`
5. energetic `20%`

`Valence`:

1. relaxing/calm `100%`
2. sad/tense `80%`
3. energetic `60%`
4. dark `40%`
5. happy `20%`

If we sum all these percentage up we get:

`Total`:

1. sad/tense `220%`
2. relaxing/calm `200%`
3. happy `180%`
4. energetic `160%`
5. dark `140%`

This would mean that the track is probably a **sad/tense** track.

These calculations are being done in `mood-filter.js`. To not make the code more complex we've added a line of code that returns "No mood detected..." if there are more than one moods that have the highest percentage ( inside the function `getMood` ).

```jsx
highest.length > 1 ? 'No mood detected...' : highest;
```

---

### Sources

1. **An Efficient Classification Algorithm for Music Mood Detection in Western and Hindi Music Using Audio Feature Extraction** by Aathreya S. Bhat, V. S. Amith, D. Murali Mohan - Published in 2014
2. **Novel audio features for music emotion recognition** - article in IEEE Transactions on Affective Computing by Renato Panda, Rui Pedro Paiva, Ricardo Malheiro from the University of Coimbra - Published in March 2018
