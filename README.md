# Elements of AI Project - COOKKPILOT
Final project for the Building AI course named "COOKPILOT"

## Summary
Cookpilot is a tool thought for the student who cant afford the melt of time, money and cooking. Integrated in a mobile plateform. The idea is to give to this AI assistant a picture of the food you have in your closet, fridge or even on your table after shopping, and he will compute these picture to give you a clear list of the ingredients that you currently have, and what meal can you prepare knowing that.  

## Background
* Problem : A lot of student struggle to cook for themselves, trought lack of time, idea or money, knowing they can end their journey really late, leading to unhealthy situation.
* Scope : This is a daily problem for millions of student across the world, and can be extend to more people suffering particular disease ...
* Motivation : As a student myself, i am constantly facing this problem of ending my day late, and finding my self unable to know what to cook, not knowing what exact ingredient do i own or what to do with them, leading to a mandatory visit to the supermarket or even the tentation to order food.
* Why it matters : Help students to better manage how they organize their meals could result to a gain of time, money and reduce their mental load, while making cooking more enjoyable for them.
  
## Data sources and AI methods

### Data
* We need a dataset of labeled food images to train a model to recognize them. These kind of dataset is really easy to find, and contains a lot of data.
* A database of recipes (ingredients, quantities, tags) and nutritional metadata to provide the user recipes he can actually make.
* * You can find here a list of dataset that can be useful to serve this method : https://www.kaggle.com/datasets/kmader/food41 / https://open.datumo.com/en/?page_id=5976 / https://www.kaggle.com/datasets/thedevastator/better-recipes-for-a-better-life / https://www.kaggle.com/datasets/wilmerarltstrmberg/recipe-dataset-over-2m

### Method
* 1 - In order to extract and detect ingredients from the user picture, a Convolution Neural Network as we saw in the course, could help serving this objective. 


## How is it used?

The idea behind the app is for the user to give a picture of what ingredients he owns to the AI model. It can be a pricture of the inside of his closet, his fridge or even a filled shopping bag. 4
Then, the AI model is going to compute the image and present all the ingredients under the form of a ingredients list. 
Finally, it is going to compute this list to dress a list of recipe the user can make with the ingredients he has, whith complementary information like the difficulty, the quality(not healthy or healthy), or the budget the recipe demand.  

You can find below a picture of a preview of the application for a better understanding of its purpose : 
(https://upload.wikimedia.org/wikipedia/commons/5/5e/Sleeping_cat_on_her_back.jpg)


## Challenges

What does your project _not_ solve? Which limitations and ethical considerations should be taken into account when deploying a solution like this?

## What next?

* Skills in mobile developpement is needed in order to dev the application.
* Skills in apllication design is also needed to design the app.
* A communication campaign could be setup to retreive several students opinion about this project. 

## Acknowledgments

* list here the sources of inspiration 
* do not use code, images, data etc. from others without permission
* when you have permission to use other people's materials, always mention the original creator and the open source / Creative Commons licence they've used
  <br>For example: [Sleeping Cat on Her Back by Umberto Salvagnin](https://commons.wikimedia.org/wiki/File:Sleeping_cat_on_her_back.jpg#filelinks) / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
* etc
