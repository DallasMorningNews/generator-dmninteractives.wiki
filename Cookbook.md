![](recipe.png)

Welcome to the DMN Interactives Cookbook. Spice up a project with any of the following code blocks:

- [Ad blocks](#ad-blocks)
- [Breakouts](#breakouts)
- [Droplists](#droplist)
- [Fact boxes](#fact-boxes)
- [Graphics](#graphics)
- [Pull quotes](#pull-quotes)
- [Images](#images)
- [Slideshows](#slideshows)
- [Synopsis boxes](#synopsis-boxes)
- [Videos](#videos)

---

### Ad blocks

- Top
```html
</section>
			
	<div id="dfpAdPositionTop" class="ad"> <!-- to remove bottom and top rules, add class "noRule" -->
		<p class="adLabel">Advertisement</p>
		<script type="text/javascript">googletag.display('dfpAdPositionTop');</script>
	</div> 
	<!-- end adBlock -->

<section class="contentWell">
```

- Middle
```html
</section>
			
	<div id="dfpAdPositionMiddle" class="ad"> <!-- to remove bottom and top rules, add class "noRule" -->
		<p class="adLabel">Advertisement</p>
		<script type="text/javascript">googletag.display('dfpAdPositionMiddle');</script>
	</div> 
	<!-- end adBlock -->

<section class="contentWell">
```

- Bottom
```html
</section>
			
	<div id="dfpAdPositionBottom" class="ad"> <!-- to remove bottom and top rules, add class "noRule" -->
		<p class="adLabel">Advertisement</p>
		<script type="text/javascript">googletag.display('dfpAdPositionBottom');</script>
	</div> 
	<!-- end adBlock -->

<section class="contentWell">
```

--- 

### Breakouts

- Two
```html
<div class="twoAcross breakoutModule clearFix">
	<h5>Two Across Header</h5>
	<div class="breakoutBox clearFix">
		<img src="images/defaultImage.jpg" alt="Fill this in">
		<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula. Morbi malesuada semper velit ac hendrerit. Duis in sapien non sem condimentum lobortis. Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula.</p>
	</div>
	<div class="breakoutBox clearFix">
		<img src="images/defaultImage.jpg" alt="Fill this in">
		<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula. Morbi malesuada semper velit ac hendrerit. Duis in sapien non sem condimentum lobortis. Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula.</p>
	</div>					
</div>
<!-- end twoAcross module -->
```

- Three
```html
<div class="threeAcross breakoutModule clearFix">
	<h5>Three across header</h5>
	<div class="breakoutBox clearFix">
		<img src="images/defaultImage.jpg" alt="Fill this in">
		<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at.</p>
	</div>
	<div class="breakoutBox clearFix">
		<img src="images/defaultImage.jpg" alt="Fill this in">
		<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at.</p>
	</div>		
	<div class="breakoutBox clearFix">
		<img src="images/defaultImage.jpg" alt="Fill this in">
		<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. </p>
	</div>					
</div>
<!-- end threeAcross -->
```

- Four
```html
<div class="fourAcross breakoutModule clearFix">
<h5>Four across header</h5>
<div class="breakoutBox clearFix">
	<img src="images/defaultImage.jpg" alt="Fill this in">
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at.</p>
</div>
<div class="breakoutBox clearFix">
	<img src="images/defaultImage.jpg" alt="Fill this in">
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at.</p>
</div>		
<div class="breakoutBox clearFix">
	<img src="images/defaultImage.jpg" alt="Fill this in">
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at.</p>
</div>	
<div class="breakoutBox clearFix">
	<img src="images/defaultImage.jpg" alt="Fill this in">
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. </p>
</div>										
</div>
<!-- end fourAcross module -->
```

---

### Droplist

#####HTML
```html
<!-- TIPS FOR USING A DROP LIST -->

<!-- 
	* Un-comment the call to the font-awesome css file in the head section of index.html for plus, minus, twitter icons to show up
	* Make sure you un-comment the necessary code for drop list block in the customJS.js file. Look for the section labels in all caps
	* Give your dropList a unique id that's relevant to the list content. (ex: fiveThings) This will allow tweets from the list to link back directly to the list 
	* Each dropItem should only have one <p> of dropText
	* If you need more than five items in your dropList, copy the last dropItem <div> as many times as needed. Remember to change the cardinal number
	* If you don't need to attribute this info to a source, remove the source <p> at the end of this code block
	* When using a list, you don't need to include these commented instructions in the index.html file.  
-->

<aside class="dropList inlineBlock" id="fiveThings">

	<h4>X things to know about subject here <i class="fa fa-twitter"></i></h4>

	<div class="dropItem">
		<div class="dropHed clearFix">
			<span class="cardinal">1</span><h5>First thing to know</h5><i class="fa fa-minus"></i>
		</div>
		<p class="dropText expandedText">Quisque laoreet elit vitae turpis aliquet tincidunt. Nulla molestie vitae purus eget dignissim. Quisque blandit nibh lorem, non mollis velit rutrum ac. Pellentesque pharetra mattis luctus.</p>
	</div>

	<div class="dropItem">
		<div class="dropHed clearFix">
			<span class="cardinal">2</span><h5>Second thing to know</h5><i class="fa fa-plus"></i>
		</div>
		<p class="dropText">Quisque laoreet elit vitae turpis aliquet tincidunt. Nulla molestie vitae purus eget dignissim. Quisque blandit nibh lorem, non mollis velit rutrum ac. Pellentesque pharetra mattis luctus.</p>
	</div>

	<div class="dropItem">
		<div class="dropHed clearFix">
			<span class="cardinal">3</span><h5>Third thing to know</h5><i class="fa fa-plus"></i>
		</div>
		<p class="dropText">Quisque laoreet elit vitae turpis aliquet tincidunt. Nulla molestie vitae purus eget dignissim. Quisque blandit nibh lorem, non mollis velit rutrum ac. Pellentesque pharetra mattis luctus.</p>
	</div>

	<div class="dropItem">
		<div class="dropHed clearFix">
			<span class="cardinal">4</span><h5>Fourth thing to know</h5><i class="fa fa-plus"></i>
		</div>
		<p class="dropText">Quisque laoreet elit vitae turpis aliquet tincidunt. Nulla molestie vitae purus eget dignissim. Quisque blandit nibh lorem, non mollis velit rutrum ac. Pellentesque pharetra mattis luctus.</p>
	</div>

	<div class="dropItem">
		<div class="dropHed clearFix">
			<span class="cardinal">5</span><h5>Fifth thing to know</h5><i class="fa fa-plus"></i>
		</div>
		<p class="dropText">Quisque laoreet elit vitae turpis aliquet tincidunt. Nulla molestie vitae purus eget dignissim. Quisque blandit nibh lorem, non mollis velit rutrum ac. Pellentesque pharetra mattis luctus.</p>
	</div>

	<p class="source">SOURCE: Source information goes here (you may be able to delete this element)</p> 

</aside> 
```

#####JS
```javascript

var $dropHead = $('.dropList .dropHed'),
		$dropTweet = $('.dropList .fa-twitter');

	$dropHead.on('click', function(){
		$(this).next(".dropText").slideToggle(200); 
		$(this).find(".fa").toggleClass('fa-plus').toggleClass('fa-minus');
	});

	$dropTweet.on("click", function(){
		var shareID = $(this).closest(".dropList").attr("id"),
			shareURL = "&url="+encodeURIComponent(window.location.href + "#" + shareID),
			shareText = encodeURIComponent($(this).closest(".dropList").find("h4").text()),
			shareLink = "https://twitter.com/intent/tweet?text="+ shareText + shareURL + "&via=dallasnews";
		window.open(shareLink, '_blank');
	});
```

---

### Fact boxes

- Left
```html
<aside class="factBox sideBlock leftBlock">
	<h5>About XXXX</h5>
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula. Morbi malesuada semper velit ac hendrerit. Duis in sapien non sem condimentum lobortis. </p>
	<p>Vestibulum interdum, est vel elementum tincidunt, ante mauris tempus eros, commodo viverra arcu diam euismod erat. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Cras elementum nulla nunc, vitae venenatis magna fringilla nec. </p>
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula. Morbi malesuada semper velit ac hendrerit. Duis in sapien non sem condimentum lobortis. Nunc nec suscipit purus. </p>
	<p>Vestibulum interdum, est vel elementum tincidunt, ante mauris tempus eros, commodo viverra arcu diam euismod erat. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Cras elementum nulla nunc, vitae venenatis magna fringilla nec. </p>
</aside>	
<!-- end left fact box -->	
```

- Right
```html
<aside class="factBox rightBlock sideBlock">
	<h5>About XXXX</h5>
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula. Morbi malesuada semper velit ac hendrerit. Duis in sapien non sem condimentum lobortis. </p>
	<p>Vestibulum interdum, est vel elementum tincidunt, ante mauris tempus eros, commodo viverra arcu diam euismod erat. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Cras elementum nulla nunc, vitae venenatis magna fringilla nec. </p>
	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In dignissim nisl ligula, at elementum ante rutrum at. Mauris quis magna ligula. Morbi malesuada semper velit ac hendrerit. Duis in sapien non sem condimentum lobortis. Nunc nec suscipit purus. </p>
	<p>Vestibulum interdum, est vel elementum tincidunt, ante mauris tempus eros, commodo viverra arcu diam euismod erat. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Cras elementum nulla nunc, vitae venenatis magna fringilla nec. </p>
</aside>		
<!-- end right fact box -->
```

---

### Graphics

- Left
```html
<div class="leftBlock sideBlock graphicBlock">
    <h5>Graphic Headline</h5>
    <p>Graphic lead in text goes here. This can be removed if there isn't any</p>
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="source">Source information</p>
</div>
<!-- end left graphic -->
```

- Right
```html
<div class="rightBlock sideBlock graphicBlock">
	<h5>Graphic Headline</h5>
	<p>Graphic lead in text goes here. This can be removed if there isn't any</p>
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="source">Source information</p>
</div>
<!-- end right graphic -->
```

---

### Images

- Double
```html
<div class="imageBlock wideBlock doubleBlock clearFix">
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="cutline">Proin pharetra massa quis turpis scelerisque, ut pharetra enim semper. Integer congue lacus felis, sit amet accumsan neque suscipit feugiat. Aenean pretium mattis felis, a suscipit neque posuere ac.</p>
</div>
<!-- end double image block -->
```

- Full
```html
</section>
	<div class="fullBlock imageBlock">
		<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
		<p class="cutline">Cutline goes here. You can remove this tag if you don't feel the lead image needs a cutline</p>
	</div>
	<!-- end full image -->
<section class="contentWell">
```

- Inline
```html
<div class="inlineBlock imageBlock">
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="cutline">Cutline goes here. You can remove this tag if you don't feel the lead image needs a cutline</p>
</div>
<!--end inline image -->	
```

- Wide
```html
<div class="wideBlock imageBlock">
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="cutline">Cutline goes here. You can remove this tag if you don't feel the lead image needs a cutline</p>
</div>
<!-- end wide image -->
```

- Left
```html
<div class="leftBlock imageBlock sideBlock">
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="cutline">Cutline goes in this spot here</p>
</div>
<!-- end left image -->
```

- Right
```html
<div class="rightBlock imageBlock sideBlock">
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="cutline">Cutline goes right here.</p>
</div>
<!-- end right image -->
```

---

### Pull quotes

- Full
```html
<div class="pullquote fullBlock">
	<blockquote>A strategy to attract the middle class back to Dallas will be complex, but it is not impossible. After all, many believed that downtown couldn&rsquo;t be restored.</blockquote>
	<p class="attribution">Quote Attribution</p>
</div>
<!-- end full quote -->
```

- Inline
```html
<div class="pullquote inlineBlock">
	<blockquote>A strategy to attract the middle class back to Dallas will be complex, but it is not impossible. After all, many believed that downtown couldn&rsquo;t be restored.</blockquote>
	<p class="attribution">Quote Attribution</p>
</div>
<!-- end inline quote -->
```

- Left
```html
<div class="pullquote sideBlock leftBlock">
	<blockquote>A strategy to attract the middle class back to Dallas will be complex, but it is not impossible. After all, many believed that downtown couldn&rsquo;t be restored.</blockquote>
	<p class="attribution">Quote Attribution</p>
</div>
<!-- end left quote -->
```

- Right
```html
<div class="pullquote sideBlock rightBlock">
	<blockquote>A strategy to attract the middle class back to Dallas will be complex, but it is not impossible. After all, many believed that downtown couldn&rsquo;t be restored.</blockquote>
	<p class="attribution">Quote Attribution</p>
</div>
<!-- end right quote -->
```

-Mugshot
```html
<div class="mugBlock imageBlock clearFix">
	<img src="images/defaultImage.jpg" alt="ALT TEXT GOES HERE. DO NOT LEAVE UNEDITED">
	<p class="cutline">Cutline goes here. You can remove this tag if you don't feel the lead image needs a cutline</p>
</div>
<!--end inline image -->
```

---

### Slideshows

There's two ways to use slideshows: Via the easyslide.js plugin, or the old, manual way. The plugin allows for multiple slideshows on the same page and is a little faster. The old way is old.

#### THE NEW WAY

First, go [here](https://github.com/DallasMorningNews/easyslide), and grab the easyslide.js file, and place it in your js file. You won't need the buttons, css, or index.html file from this repo if you are using the template. 

Then, fill out the [easyslide form](http://interactives.dallasnews.com/tools/easyslide/) to get your custom html slideshow block.

#####HTML (in your custom footer block)
```html
<script type="text/javascript" src="http://interactives.templates.statics.s3.amazonaws.com/v1.0/js/jquery.swipe.min.js"></script>
<script type="text/javascript" src="js/easyslide.js"></script>
```

#####Javascript
```javascript 
$("#yourSlideshowId").easyslide();
```

<br />
#### THE OLD WAY

##### HTML (Somewhere in the head section)

```html
 	<script src="http://interactives.templates.statics.s3.amazonaws.com/v1.0/js/jquery.swipe.min.js"></script> 
```

##### HTML
```html
<!-- SLIDESHOW INSTRUCTIONS -->

<!-- 
	— To add a new slide, copy the last 'slide' div 
	— Only the first and second slide should have their srcset and src attributes filled in on the img tag
	— Each additional slide should have srcset and src information contained within the data-srcset and data-default attributes for that particular slide div. The script will use this to load the images later.
	- Fill in the subject in the h4 tag in the slideshow
	ALSO, THIS IS IMPORTANT: 
	- open the customJS.js file and make sure to uncomment the javascript for the slideshow. There are two lines of code you need to delete there that are marked for deletion
	- If you want to be able to swipe through the slideshow on mobile, you must un-comment out the call for jquery swipe controls in the head section of the index file. This is found around line 56 of index.html  
-->

<div class="slideshow clearFix" id="slideshowA">
	<h5>Slideshow: Header goes here</h5>
	<div class="slideContainer">
		<div class="slide current" data-srcset="" data-default="images/defaultImage.jpg">
			<img srcset="" sizes="(min-width: 1500px) 1400px, 90vw" src="images/defaultImage.jpg" alt="Alt text goes here" />
			<p class="cutline">This is my cutline and it goes in this spot here</p>
		</div>

		<div class="slide preSlide" data-srcset="" data-default="images/defaultImage.jpg">
			<img srcset="" sizes="(min-width: 1500px) 1400px, 90vw" src="images/defaultImage.jpg" alt="Alt text goes here" />
			<p class="cutline">This is my cutline and it goes in this spot here</p>
		</div>

		<div class="slide preSlide" data-srcset="" data-default="images/defaultImage.jpg">
			<img srcset="" sizes="(min-width: 1500px) 1400px, 90vw" src="" alt="Alt text goes here" />
			<p class="cutline">This is my cutline and it goes in this spot here</p>
		</div>

		<div class="slide preSlide" data-srcset="" data-default="images/defaultImage.jpg">
			<img srcset="" sizes="(min-width: 1500px) 1400px, 90vw" src="" alt="Alt text goes here" />
			<p class="cutline">This is my cutline and it goes in this spot here</p>
		</div>

		<div class="slide preSlide" data-srcset="" data-default="images/defaultImage.jpg">
			<img srcset="" sizes="(min-width: 1500px) 1400px, 90vw" src="" alt="Alt text goes here" />
			<p class="cutline">This is my cutline and it goes in this spot here</p>
		</div>

		<div class="slide preSlide" data-srcset="" data-default="images/defaultImage.jpg">
			<img srcset="" sizes="(min-width: 1500px) 1400px, 90vw" src="" alt="Alt text goes here" />
			<p class="cutline">This is my cutline and it goes in this spot here</p>
		</div>

		<img class="nextButton slideButton" src="images/buttonRight.svg" alt="Click to advance slideshow" />
		<img class="previousButton slideButton" src="images/buttonLeft.svg" alt="Click to rewind slideshow" />
		
	</div>
	<!-- end slideContainer -->
</div>
<!-- end slideshow -->
```
##### Javscript
```javascript
//setting up variables for the slideshow

	var slideCounter = 0,
		$nextButton = $('.nextButton'),
		$previousButton = $('.previousButton'),
		$slideButton = $('.slideButton');
		$slideCutline = $('.slide .cutline'),
		totalSlides = $('.slide').length,
		$slideshow = $('.slideshow'),
		slideHeight = $('.current img').height();

	// checks which image we're on in the slideshow
	// if it's the first, hide the previous button
	// if it's the last, hide the next button
	// else show the previous and last buttons 

	function slidePosition() {

		slideHeight = $('.current img').height();
		$slideButton.css('top', ( (slideHeight / 2) - ($slideButton.height() / 2) ) )

		if (slideCounter === 0) {
			$previousButton.hide();
		} else if ( slideCounter === (totalSlides - 1) ) {
			$nextButton.hide();
		} else {
			$previousButton.show();
			$nextButton.show();
		}
	}

	// advancing the slideshow by moving the current slide to the right
	// then moving the next slide in from the left
	// afterward, grab the file path and assign it to the next image's src attribute
	// then check where we are in the slideshow

	function advanceSlide() {
		slideCounter ++;
		$(this).siblings('.current').addClass('postSlide').removeClass('current');
		$(this).siblings('.slide').eq(slideCounter).addClass('current').removeClass('preSlide');
		var defaultImage = $(this).siblings('.slide').eq(slideCounter + 1).data('default');
		var srcset = $(this).siblings('.slide').eq(slideCounter + 1).data('srcset');
		$(this).siblings('.slide').eq(slideCounter + 1).children('img').attr('src', defaultImage).attr('srcset', srcset);;
		slidePosition();
	}

	function swipeAdvance() {

		if (slideCounter < totalSlides -1 ) {
			slideCounter ++;
			$(this).children('.current').addClass('postSlide').removeClass('current');
			$(this).children('.slide').eq(slideCounter).addClass('current').removeClass('preSlide');
			var defaultImage = $(this).children('.slide').eq(slideCounter + 1).data('default');
			var srcset = $(this).children('.slide').eq(slideCounter + 1).data('srcset');
			$(this).children('.slide').eq(slideCounter + 1).children('img').attr('src', defaultImage).attr('srcset', srcset);;
			slidePosition();
		}

	}

	// rewind the slideshow by moving the current slide to the left
	// then move the previous slide back into view from the left
	// then check where we are in the slideshow 

	function rewindSlide() {
		slideCounter --;
		$(this).siblings('.current').addClass('preSlide').removeClass('current');
		$(this).siblings('.slide').eq(slideCounter).addClass('current').removeClass('postSlide');
		slidePosition();
	}

	function swipeRewind() {
		if (slideCounter > 0 ) {
			slideCounter --;
			$(this).children('.current').addClass('preSlide').removeClass('current');
			$(this).children('.slide').eq(slideCounter).addClass('current').removeClass('postSlide');
			slidePosition();
		}
	}

	// append a number and total length of slideshow to each cutline 

	$slideCutline.each(function(k,v) {
		var cutlinePrefix = "<strong> Slideshow — " + (k + 1) + " of " + totalSlides + ":</strong> ";
		$(this).prepend(cutlinePrefix);
	})

	//running the slidePosition initially to hide previous button
	slidePosition();

	//setting the slideshow button position to be halfway down the slideshow
	// $slideButton.css('top', ( (slideHeight / 2) - ($slideButton.height() / 2) ) )

	//binding click and swipe events to the next and previous button

	$nextButton.on('click', advanceSlide);
	$previousButton.on('click', rewindSlide);

	// if you want to be able to swipe the slideshow on touch devices, un-note the following two lines
	// and make sure you call jquery.swipe.min.js in the index file

	$slideshow.on("swipeleft", swipeAdvance);
	$slideshow.on("swiperight", swipeRewind);


	$(window).resize(function() {
		setTimeout(function() {
			slidePosition() 
		}, 250)
	});
```


---

### Synopsis boxes

#####HTML
```html
<!-- TIPS FOR USING A SYNOPSIS BLOCK -->

<!-- 
	* Un-comment the call to the font-awesome css file in the head section of index.html for twitter icons to show up
	* Make sure you un-comment the necessary code for synopsis block in the customJS.js file. Look for the section labels in all caps
	* When using a list, you don't need to include these commented instructions in the index.html file.  
-->

<div class="inlineBlock synopsis">
	<h6>The Rundown</h6>
	<p><i class="fa fa-twitter"></i> Quisque laoreet elit vitae turpis aliquet tincidunt. Nulla molestie vitae purus eget dignissim. Quisque blandit nibh lorem, non mollis velit rutrum ac. </p>
	<p><i class="fa fa-twitter"></i> Vestibulum commodo consectetur enim, sit amet tincidunt nibh. Donec pharetra ex tortor, id posuere nisi pharetra sit amet. </p>
	<p><i class="fa fa-twitter"></i> Duis congue tristique nulla id sagittis. Praesent ac libero ligula. </p>
</div>
```

#####JS
```javascript
$(".synopsis p").on("click", function() {
		var shareURL = "&url=" + encodeURIComponent(window.location.href),
			shareText = $(this).text(),
			twitterTag = "dallasnews";
			
		var maxLength = 97 // maximum number of characters to extract

		var trimmedText = shareText.substr(0, maxLength);

		trimmedText = trimmedText.substr(0, Math.min(trimmedText.length, trimmedText.lastIndexOf(" ")))

		trimmedText = trimmedText.slice(1);

		trimmedText += " ... "

		trimmedText = encodeURIComponent(trimmedText); 
		
		var shareLink = "http://twitter.com/intent/tweet?text=" + trimmedText + shareURL + "&via=" + twitterTag;
		window.open(shareLink, "_blank");
	})
```
---

### Videos

- YouTube
```html
<div class="videoBlock">
  <div class="videoWrapper">
		<iframe width="1280" height="720" src="http://www.youtube.com/embed/D2S7HID7rEc" frameborder="0" allowfullscreen></iframe>  
		<!-- change out iframe code with your youtube video -->
  </div>
</div>
<!-- end you tube video -->
```

- NDN

#####HTML
```html
<div class="ndn_embed" data-config-widget-id="2" data-config-type="VideoPlayer/Single" 	data-config-tracking-group="90850" 	data-config-video-id="26283854" data-config-site-section="dallasnews"></div>
<!-- make sure to change the data-config-video-id number for your video -->
```

#####JS
```javascript
var $videoWrapper = ''

	if ($('.ndn_embed')) {
		$videoWrapper = $('.ndn_embed');
		scaleVideo();
	}

		function scaleVideo() {

			videoWidth = $videoWrapper.width(); //grabs the width of the video player
			videoHeight = videoWidth * .5625; //sets a variable equal to 56.25% of the width (the correct aspect ratio for the videos)

			$videoWrapper.css('height', videoHeight); //assings that height variable as the player's height in the css
		}


	$(window).resize(function() {
		scaleVideo(); //runs the video aspect resizer when the width of the browser is changed
	})
```