# Design

## Introduction

This week we primarly focused on the design and the user experience of the application.

### We started the week with:

<img src="https://user-images.githubusercontent.com/47485018/85269043-a0cb3000-b477-11ea-9428-dfb103524c75.png">
<img src="https://user-images.githubusercontent.com/47485018/85277085-1dafd700-b483-11ea-8047-7d798aa8f4c8.png">

### Later in the week:

<img src="https://user-images.githubusercontent.com/47485018/85277223-5354c000-b483-11ea-8043-ef5613d36c7e.png">
<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f6b509af-83ff-4770-9879-99c35f5baba9/Schermafbeelding_2020-06-08_om_21.06.11.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T082624Z&X-Amz-Expires=86400&X-Amz-Signature=2bcf053171fad40f6e2e710dc262ae92e7d6ce85558b7952f28b6c7f2feab29b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-06-08_om_21.06.11.png%22">

### Input range

I've discovered that _one does not simply style a range input..._
Next to the fact that this input type is different on every browser, is the support for hash marks and labels not great. To quote the [MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/range):

> [...] and to date none _(browsers)_ support all of the features HTML defines for range controls.

Some have no support at all, some have only the hash marks, and some have only the labels.

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/70a9af54-7ed5-443e-b3b5-bcc2456d8789/Schermafbeelding_2020-06-09_om_11.16.35.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T082637Z&X-Amz-Expires=86400&X-Amz-Signature=c3c5a603c2be9d761ba0c99edcecc395f844fe572d98a911d91d4b01c378605d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-06-09_om_11.16.35.png%22">

### :focus-within

Personally I thought that the CSS selector `:focus-within` was perfect for the `<details>`. In theory we could give the user feedback in which filter group he has focus. However, it didn't work as aspected.

Click here to see why -> [![](http://img.youtube.com/vi/esQ1-8J5qDM/0.jpg)](https://www.youtube.com/watch?v=esQ1-8J5qDM)

### End result

Below the end result. (Later I replaced the range inputs to a circular range)
<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ec77ba02-61d3-4c80-bd79-2ac5b2434ea9/Schermafbeelding_2020-06-09_om_13.20.58.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200629%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200629T082652Z&X-Amz-Expires=86400&X-Amz-Signature=e16ec38b585cd7a38e2bbef8d71cb1e9f0b1f8fc7e8045f4d024e7a02b590667&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Schermafbeelding_2020-06-09_om_13.20.58.png%22">
