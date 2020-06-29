# Styling

No decision had yet been made regarding the design. I did want to have something nice for the first demo so I decided to style the application like my first sketch for now. Because the design was most likely to change ( over time ), I decided to make use of CSS custom properties. In a seperate "themes" folder I made the `light.css` file; with all the themeable properties like colors. This also meant we could easily add a dark - or other - themes.

```css
:root {
  --primary-color: white;
  --secondary-color: rgb(23, 41, 82);
  --background-color: rgb(3, 15, 41);

  /* ... */
}
```

If custom properties are being used you can - must - add fallbacks for when custom properties aren't supported. These fallbacks must go before the custom property. If you add the fallback after the custom property it will override. So:

```css
section {
  background: #aabbcc; /* fallback */
  background: var(--primary-color);
}
```

To add a dark mode you can simply add a mediaquery. This becomes active if a user prefers a dark color scheme.

```css
@media (prefers-color-scheme: dark) {
  :root {
    /* ... */
  }
}
```

## Before styling

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6a9d8b6e-cdc3-4965-8d6d-a5d175b057a7/Schermafbeelding_2020-05-25_om_16.46.57.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081204Z&X-Amz-Expires=86400&X-Amz-Signature=f8af361afa35a2ec7824f0261c38f0d68b0637cb4dbec543dff9c6b020f0dbfc&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-25_om_16.46.57.png%22">

## Collapsible menu

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/fb57d024-7558-43dd-8350-e564252792c3/Schermafbeelding_2020-05-26_om_15.04.18.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081228Z&X-Amz-Expires=86400&X-Amz-Signature=073cf7e2ee8bdd062748e378c06edba11fada1b89c522736c4a2ba2298027604&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-26_om_15.04.18.png%22">

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f1bd90fb-6460-4d41-975a-3c2da798de44/Schermafbeelding_2020-05-26_om_15.04.25.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081245Z&X-Amz-Expires=86400&X-Amz-Signature=a8b53a72820a8336fef843d12e38e8d20710e18cc3b6ac0a0e90a1e9e710e241&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-26_om_15.04.25.png%22">

## Search results

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d954aa8f-58bc-4cdb-92d1-ea4a82a81e8b/Schermafbeelding_2020-05-26_om_15.04.37.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T081257Z&X-Amz-Expires=86400&X-Amz-Signature=cdfff94074bee784b25c7666d7c82452cc424286e88013a264d7966232d6baa9&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-05-26_om_15.04.37.png%22">
