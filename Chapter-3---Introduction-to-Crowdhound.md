## Initial Responsive Page

<http://localhost:8080/tutorials/1.0.1-newspaper.html>

We'll start with a simple responsive design page that does not use CrowdHound and gradually add functionality during this tutorial. This page is intended to simulate the page of a newspaper.

The source code for this and other examples can be found at `/Development/projects/crowdhound-examples/crowdhound-examples/tutorials`.

Take a look at the HTML code to get a basic understanding, so you'll recognise what is _not_ CrowdHound later.

## Adding CrowdHound code

<http://localhost:8080/tutorials/1.0.1-newspaper.html>

Here we add a simple comments section at the bottom of the previous page.

First we define a place where the comments will be displayed:  

	<!-- This is where the Crowd Hound comments will be placed. -->
	<div class="row">
		<div class="col-md-12 bg-grey">
			<h3>Comments</h3>
			<div id="thread" class="curia-thread">Please wait...</div>
		</div>
	</div>

Then we place code to load the comments below the body tag.
	
	<!-- Crowdhound-related Javascript -->
	<script src="http://crowdhound-examples:4521/libs/mustache-2.1.3/mustache.min.js"></script>
	<script src="http://crowdhound-examples:4521/js/curia-0.1.2.js"></script>
	<script>
	
	    // Initialize Crowdhound
	    CrowdHound.init({
	        apiVersion: '2.0',
	        serverUrl: 'http://crowdhound-examples:4521',
	        tenantId: 'examples',
	        debug: false,
	        themes: {
	            "my-theme": {
	                // templates
	                "wrapper": 		'/templates/comments/wrapper',
	                "commentList_0": 	'/templates/comments/commentList',
	                "comment_1": 		'/templates/comments/comment',
	                "*_0": 			'/templates/basic/hidden',
	                // extra variables passed to the templates
	                "options": 	{ flat: true, textonly: true, readonly: true },
	            },
	        }
	    });

	    // Display the comments for this tutorial
	    var elementId = 1000; // hard-coded test thread for tutorial 1
	    var domSelector = '#thread';
	    var theme = 'my-theme';
		
	    CrowdHound.load(elementId, domSelector, theme);

	</script>

This code initializes CrowdHound, then loads a hierarchy of elements (preloaded with elementId 1000) and displays them on the page at the DOM element we created above.

We define one or more themes that describe how different element types should be displayed. This is done my defining Mustache templates. We can define our own templates, but in this case we are using default templates provided by CrowdHound itself.

#### About Elements

#### About Templates


## Anchors

<http://localhost:8080/tutorials/1.0.2a-anchor.html>


## Adding and editing comments

<http://localhost:8080/tutorials/1.0.3-live.html>

You probably noticed - the previous examples did not allow comments to be added. In this example we allow the user to enter simple text comments.


## Dynamic Anchors

<http://localhost:8080/tutorials/1.0.2b-dynamic-anchor.html?productId=123>  
<http://localhost:8080/tutorials/1.0.2b-dynamic-anchor.html?productId=456>  

(Phil - should this come after the live pages?)


## Nested Comments

<http://localhost:8080/tutorials/1.0.4-nested.html>

The previous examples allowed comments to be added to the page, but did not allow people to reply to those comments. In this example we allow a full hierarchy of comments, with comments nested under other comments.


## HTML

<http://localhost:8080/tutorials/1.0.5-html.html>

In this example we allow comments to be displayed as HTML. Unfortunately they must also be entered as HTML, but we'll fix this later.


## Froala

<http://localhost:8080/tutorials/1.0.6-froala.html>

Froala is a great web based HTML editor, that will allow us to add simple HTML editing to the previous example.

NOTE: Froala requires a license to be added to a website.


## Markdown

<http://localhost:8080/tutorials/1.0.7-markdown.html>

[Markdown](https://en.wikipedia.org/wiki/Markdown) is a simple notation used to quickly create documentation. For example Github uses it when you create a wiki page. The syntax is explained at [Wikipedia](https://en.wikipedia.org/wiki/Markdown) and also [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


## Ckedit

NOT YET

___Next: [[Chapter 4 - A bit of theory]]___  
___Next: [[Chapter 5 - Adding a Comments Section to a Page]]___  