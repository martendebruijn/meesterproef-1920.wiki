# Filters

## Introduction

At the end of week 2 Jo and Marcel showed us a design they already had. This really helped with understanding how they saw the application. This design consisted of multiple resizable drawers next to each other.

## Filters

I've primarly focused on the filters. There are a lot of different filters. Because of this I wanted to sort them in groups that would expand when being clicked. I tried to challenge myself; I wanted the filters to work even when there's no JavaScript.

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ce6cdb18-6dea-448c-ad58-c5ba8423ed89/Schermafbeelding_2020-06-02_om_14.24.01.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081711Z&X-Amz-Expires=86400&X-Amz-Signature=1b1c4094ae0992d22cc5be875c5b38c4010376ae4dce7883b6d8124ef1b09856&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-06-02_om_14.24.01.png%22">

## Checkbox hack

At first I used the checkbox hack for opening and closing different groups of filters. But I wasn't too keen about this solution. When you use the checkbox hack for example on "genres". If you click on "genres" it expands and shows all types of genres like pop and hip hop. The problem with this approach is that "genres" is also being send when the `form` is submit.

## Details

To prevent this I used the `<details>` tag. Really easy way to make dropdowns and you can style everything (except for animating the arrow). This however doesn't mean you can't have an animated arrow, but you have do a couple tricks:

1. First you have to hide the default arrow:

```css
summary {
  list-style: none;
}
summary::-webkit-details-marker {
  display: none;
}
```

2. Add an icon with animation:

```css
summary > span::after {
  content: 'expand_more';
  transition: all 0.5s ease-in-out;
  display: inline-block;
}
details[open] > summary > span::after {
  transform: rotate(180deg);
}
```

I've used Google Material Icons and entered it into the DOM with the `::after` selector. Didn't have to do this, but I did because at first I wanted to use a different icon when the details is opened.

## Form method GET

I've used the GET method to add the filters to the URL so it can be saved when a user reloads or goes to a different page.

Click to see it in action -> [![](http://img.youtube.com/vi/uy_01w0yDA0/0.jpg)](http://www.youtube.com/watch?v=uy_01w0yDA0)

## Automaticly opening and closing

When the user doesn't have JavaScript the searchbar on top of the filters is not being displayed. When the user does have JavaScript the searchbar is being shown. Here he can search for filters and the details will automaticly open or close or go away based on the search.

Click to see it in action -> [![](http://img.youtube.com/vi/2Qp4FfFtf7Y/0.jpg)](http://www.youtube.com/watch?v=2Qp4FfFtf7Y)

### How it works

First it removes the display none class from the search element.

```jsx
filterSearch.classList.remove('d-none');
```

Next it adds all the filters to an array with it's name, it's main filter (subfilter: jazz, mainfilter: genre) and the element itself.

```jsx
const checkboxes = filtersForm.querySelectorAll('input[type="checkbox"]');
let allFilters = [];

checkboxes.forEach((item) => {
  const name = item.name,
    mainFilter = item.dataset.mainFilter;
  allFilters.push({ name: name, main: mainFilter, item: item });
});
```

We add a keyup eventlistener to listen when a user types. In the code below it checkes if the search query are the same of a part of the filters and if an group filter (main filter) has to be open or not.

```jsx
filterSearch.addEventListener('keyup', searchForFilter);

function searchForFilter() {
  const val = filterSearch.value.toUpperCase();
  let toOpen = [];
  for (let i = 0, length = allFilters.length; i < length; i++) {
    let _el = allFilters[i];
    let textval = _el.name;
    const detailsIndex = allFilters[i].main,
      isFilterHidden = allFilters[i].item.classList.contains('d-none');
    if (val == '') {
      // search input === empty
      details.forEach(function (item) {
        const _checkboxes = item.querySelectorAll('input[type="checkbox"]'),
          _labels = item.querySelectorAll('label');
        if (item.getAttribute('open')) {
          item.removeAttribute('open');
        }
        _checkboxes.forEach((item) => display(item));
        _labels.forEach((item) => display(item));
      });
    } else if (textval.toUpperCase().indexOf(val) > -1) {
      // search input !== checkbox value
      if (!toOpen.includes(detailsIndex)) {
        toOpen.push(detailsIndex);
      }
      if (isFilterHidden) {
        toggleFilter(i);
      }
    } else {
      // search input === checkbox value
      if (!isFilterHidden) {
        toggleFilter(i);
      }
    }
  }
  for (let z = 0, length = 12; z < length; z++) {
    if (toOpen.length !== 0) {
      toOpen.includes(`${z}`) ? openDetails(z) : closeDetails(z);
    } else {
      details.forEach((item) => display(item));
    }
  }
}
```

#### Helpers

```jsx
// opens a <details>
function openDetails(i) {
  details[i].setAttribute('open', true);
  if (details[i].classList.contains('d-none')) {
    details[i].classList.toggle('d-none');
  }
}
// closes a <details>
function closeDetails(i) {
  details[i].removeAttribute('open');
  if (!details[i].classList.contains('d-none')) {
    details[i].classList.toggle('d-none');
  }
}
// checks if a <details> is open or not
function checkDetails(i) {
  const check = details[i].getAttribute('open');
  return check ? true : false;
}
// toggle display none
function display(item) {
  if (item.classList.contains('d-none')) {
    item.classList.toggle('d-none');
  }
}
// toggle display none all filters and all labels
function toggleFilter(i) {
  allFilters[i].item.classList.toggle('d-none');
  labels[i].classList.toggle('d-none');
}
```

## Ringo can't live without JS

Some time later I realised that the Ringo app isn't really usable when there is no JavaScript. Because of this realisation I decided to move on from getting it to work without JavaScript and started using JavaScript. The final product consist of simple `<input type="text">` with a `data-list`. Because of limited time and the fact that the Spotify API didn't have endpoints for a lot of these filters they work as a searchquery.
