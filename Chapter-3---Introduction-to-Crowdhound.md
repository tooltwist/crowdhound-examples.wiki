### A Responsive Page

<http://localhost:8080/tutorials/1.0.1-newspaper.html>

We'll start with a simple responsive design page that does not use CrowdHound and gradually add functionality during this tutorial. This page is intended to simulate the page of a newspaper.

The source code for this and other examples can be found at `/Development/projects/crowdhound-examples/crowdhound-examples/tutorials`.

Take a look at the HTML code to get a basic understanding, so you'll recognise what is _not_ CrowdHound later.

### Initial CrowdHound code

<http://localhost:8080/tutorials/1.0.1-newspaper.html>

Here we add a simple comments section at the bottom of the previous page.

1. A place to for the comments to be displayed:  

	<!-- This is where the Crowd Hound comments will be placed. -->
	<div class="row">
		<div class="col-md-12 bg-grey">
			<h3>Comments</h3>
			<div id="thread" class="curia-thread">Please wait...</div>
		</div>
	</div>

The code to load the comments is then placed down below the body tag.
	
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

This initializes CrowdHound, then loads a hierarchy of elements preloaded with id 1000, and displays them on the page at the DOM element we created above.

We define one or more themes that describe how different element types should be displayed. This is done my defining Mustache templates. We can define our own templates, but in this case we are using default templates provided by CrowdHound itself.