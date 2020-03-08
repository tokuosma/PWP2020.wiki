# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must design the RESTful API.The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand REST principles</li>
<li>Understand connectedness and/or hypermedia</li>
<li>Design a small API</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

<strong>The recommended step-by-step process &nbsp;is:</strong>
<ol>
<li><strong>Identify all the resources</strong>&nbsp;to be exposed by the Web API. To that end, students should make an abstraction of the concepts defined in section 1. Be aware that a one-to-one mapping between the resources and the concepts defined in section 1 is not usually the best option. Sometimes it is better to pack several concepts in the same resource.</li>
<li><strong>Establish the resource hierarchy and assign a URI to each resource.</strong></li>
<li>Establish relations and possible actions among resources.&nbsp;<strong>Create the state diagram of your API.</strong></li>
<li><strong>Expose</strong>&nbsp;each one of the resources&nbsp;<strong>to the uniform interface</strong>.</li>
<li><strong>Design the resource representation using adequate format. </strong><br />
<ol>
<li>Define the media type and its extension (if any)</li>
<li>Define the profiles (if you are using an hypermedia format). Try to reuse existing profiles as much as possible. For instance, utilize schemas defined in <a href="http://schema.org/docs/schemas.html">schemas.org</a>.
<li>Do not forget to include the format of the requests. If you are using hypermedia format and the media type does not define the format of the requests, they must be defined in the profile. Otherwise, the request formats must be defined in the documentation.</li>
<ul>
</ul>
</li></ol></li>
<li><strong>Define protocol attributes</strong>: headers, possible response codes ... must be clearly specified both for requests and responses.</li>
<li>Define the&nbsp;<strong>error conditions</strong>. When errors are triggered?
<ul>
<li>Define the format of each HTTP error response, including message body, status code and headers.&nbsp;</li>
<li>It is recommended to use a hypermedia type for the response. <a href="http://soabits.blogspot.no/2013/05/error-handling-considerations-and-best.html">This blog post</a> contains some good recommendations.</li></ul></li></ol>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API design

## Resources and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<ol>
<li>Fill the table below with a description of the API resources</li>
<li>Include a state diagram of your application, in which each resource is a state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image</li>
</ol>


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 2.5 points after completing this section.

<ul>
	<li>Resource table with URLs and short descriptions is provided: <strong>0.5</strong></li>
	<li>State diagram with transitions exists (see below): <strong>0.5</strong></li>
	<li>State diagram follows relationships from DL1: <strong>0.5</strong></li>
	<li>State diagram is correct, states make sense, transitions are clear and all possible transitions documented: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---
### State diagram

[[https://github.com/tokuosma/PWP2020/blob/master/docs/img/Resources.png|alt=climatecook_resources]]

### Resources table

| Resource | url | Description |
|:-------------------: |:------------:|:--------------------:|
| RecipeCollection | /api/recipes | Collection of all available recipes. New recipes can be added to the collection|
| Recipe | /api/recipes/{recipe_id} | Represents a single recipe that can be viewed, updated or deleted. Also lists all ingredients of the recipe as separate items.|
| RecipeCategoryCollection | /api/recipe-categories/ | Get existing recipe categories or add new categories|
| RecipeCategory | /api/recipe-categories/{recipe_category_id} | Represents a single recipe category. |
| RecipeCategoryRecipes | /api/recipe-categories/{recipe_category_id}/recipes | A collection of recipes within a specific category. New recipes can also be added to the category|
| Ingredient | /api/recipes/{recipe_id}/ingredients/{ingredient_id} | Represents a single ingredient that can be viewed, updated or deleted|
| FoodItemCollection | /api/food-items | A collection of all available food items. New food items can be added to the collection|
| FoodItem | /api/food-items/{food_item_id} | Represents a single food item that can be viewed, edited or deleted. All the equivalents related to the food item are also returned as separate items|
| FoodItemEquivalent | api/food-items/{food_item_id}/equivalents/{food_item_equivalent_id} | Represents a single food item equivalent that can be viewed, edited or deleted.|
| FoodItemsWithEquivalents | api/food-item-equivalents/ | A collection of all food items listed together with their equivalents. Items cannot be added to this collection directly.|
| FoodItemCategoryCollection | api/food-item-categories/ | A collection of all available food item categories. New catergories can be added to the collection|
| FoodItemCategory | api/food-item-categories/{food_item_category_id} | Represents a single food item category that can be viewed, edited or deleted.|
| FoodtemCategoryFoodItems | api/food-item-categories/{food_item_category_id}/food_items | A collection of food items belonging to a specific category. New food items can be added directly to the category.|

## Uniform interface

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Fill the following table with a description of how your resources are exposed to the uniform interface (GET, PUT/PATCH, POST and DELETE methods). You must describe the action executed in each request.  For example, a GET request to the URL /messages/{message_id} "gets the body and the title of a specific message".

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1 point)</strong>
</summary>

<bloquote>
You can get a maximum of 1 points after completing this section.
<ul>
<li>The uniform interface shows all possible requests and actions are described for each: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

___

| Resource | GET | POST | PUT | DELETE|
|:-------: |:---:|:----:|:---:|:-----:|
| RecipeCollection | Get all recipes | Add new recipe |  | |
| Recipe | Get a single recipe | Add new ingredient to recipe | Update recipe | Delete recipe|
| RecipeCategoryCollection | Get all recipe categories | Add new recipe category |  | |
| RecipeCategory | Get a single recipe category |  | Update a recipe category | Delete a recipe category|
| RecipeCategoryRecipes | Get all category recipes | Add new recipe to the category |  | |
| Ingredient | Get a single ingredient |  | Edit an ingredient | Delete an ingredient|
| FoodItemCollection | Get all food items | Add new food item |  | |
| FoodItem | Get a single food item (and its equivalents) | Add new food item equivalent | Edit a food item | Delete a food item|
| FoodItemEquivalent | Get a single equivalent |  | Edit equivalent | Delete equivalent|
| FoodItemsWithEquivalents | Get all food item - equivalent pairs listed as separate items |  |  | |
| FoodItemCategoryCollection | Get all food item categories | Add new food item category |  | |
| FoodItemCategory | Get a single food item category |  | Edit category | Delete category|
| FoodtemCategoryFoodItems | Get all food items within a specific category | Add new food item to a specific category |  | 

## API design

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 2 and 3 (e.g. Apiary) to document the API. Follow the format specified in that exercise also.
You can take the <a href="https://developer.paypal.com/docs/api/">Paypal REST API</a> or <a href="http://docs.tvflix.apiary.io/">TVflix service REST API</a> (created by previous year students) as a model. 


For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including. 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li></ul>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 13.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 13.5 points in this section:
<ul>
<li> You are using a hypermedia API: <strong>3.0</strong></li>
<li>Each request has the correct media type: <strong>0.5</strong></li>
<li>The media type is used according to its specification: <strong>1.5</strong></li>
<li>Link relations are described (either in the profile for hypermedia types, or in the resource documentation for the CRUD approach): <strong>1.0</strong>
	<ul>
		<li>Do not forget you can use link relations from <a href="http://www.iana.org/assignments/link-relations/link-relations.xhtml">http://www.iana.org/assignments/link-relations/link-relations.xhtml</a></li>
	</ul>
</li>
<li>Attributes are clearly explained ( either in the profile - for hypermedia types - or in the resource documentation - for the CRUD approach -): <strong>1.0</strong></li>
<li>Examples are provided for each request: <strong>0.5</strong></li>
<li>Examples provided for each request do not contain errors: <strong>0.5</strong></li>
<li>Examples are provided for each response: <strong>1.0</strong></li>
<li>Examples provided for each response do not contain errors: <strong>1.0</strong></li>
<li>Examples includes error responses <strong>0.25</strong></li>
<li>Examples provided in error responses do not contain errors <strong>0.25</strong></li>
<li>Examples have correct headers: <strong>0.5</strong></li>
<li>Profiles are linked in each response (only for hypermedia APIs, CRUD implementation receive 0 points in this section): <strong>0.5</strong></li>
<li>Examples use correct status codes: <strong>1.0</strong></li>
<li>Design is coherent: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



The API Blueprint is stored in the project repository: 
[API Blueprint]( https://github.com/tokuosma/PWP2020/blob/master/apiary.apib )



## REST conformance

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in the four principles: <strong>Addressability, Uniform interface, Connectedness, Statlessness</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points in this section:
<ul>
	<li>The justification is clear and coherent, and shows an understanding of REST principles: <strong>2.0</strong></li>
	<li>The Api is addressable (no errors regarding addressability): <strong>1.0</strong></li>
	<li>The Api uses correctly the uniform interface: <strong>1.0</strong></li>
	<li>The Api does not hold state in the server: <strong>0.5</strong></li>
	<li>The different resources of the API are connected, that is there are not isolated resources: <strong>2.0</strong>
		<ul>
			<li>isolated resource is a resource that either is not linked to from anywhere, or doesn't contain links itself</li>
		</ul>
	</li>
	<li>Protocol semantics are clearly provided either by the response or by the profile (If you are using a CRUD API you won't get points in this section): <strong>1.5</strong>
</ul>

</bloquote>

</details>

---



**Uniform**: Only HTTP methods used are GET, PUT and DELETE. Each of these methods is used as expected, with PUT being used in place of POST.

**Addressability**: All resources are divided into tables in the database, with each resource in a table having a unique id. This ensures that each resource can be uniquely identified and addressed through the appropriate URI.

**Statelessness**: No client-side data storing is used in this API, and all HTTP requests work in isolation with no connection to each other. This ensures the statelessness of the system.

**Connectedness**: All resources are reachable (and identifiable) from anywhere in the API. This can easily be seen from the API state diagram, which shows all the connections between the resources. No part of the API is isolated from any other part.



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Api design and documentation| Toni Kuosmanen | 8h | 
|Api design and documentation|Janne Eskola|9.5h| 
|||| 
|||| 
