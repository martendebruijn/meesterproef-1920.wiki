# Genres

## Introduction

When I started working on the filters section I used four placeholder filters for every filter. In reality is this number not four. There are for example a lot of genres.

## genres.json

We've made a json file with a lot of genres.

```json
{

    "blues"
    "classical",
    "new-age",
    "opera",
    "piano"
    ...
}
```

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ed48d4e5-d5d9-4b46-bded-89140142d316/Schermafbeelding_2020-06-11_om_13.26.03.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T083004Z&X-Amz-Expires=86400&X-Amz-Signature=1cc2e1a3b6374a98a3a8472df0832b0b4455b616eaa68f19098680acd256aa96&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-06-11_om_13.26.03.png%22">

As you can see is this not the best way to display the genres. I had the idea to categorize the genres. That way you have smaller menus. FE: Genre -> Rock -> Hard-rock.

```json
{
  "blues": [
    "blues"
  ],
  "classical": [
    "classical",
    "new-age",
    "opera",
    "piano"
  ],
    ...
}
```

Click here to see it in action -> [![](http://img.youtube.com/vi/5b7LuSjHapk/0.jpg)](http://www.youtube.com/watch?v=5b7LuSjHapk)

Due to time limitations I've choosen to make it an `<input type="text">` element with a data-list. That way a user can search for a genre.
