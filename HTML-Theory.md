# **What is HTML?**
HTML stands for Hyper Text Markup Languag. It is a language made up of tags and attributes, used to create web pages and make them functional. 

## **Use of languages:**
1. HTML: structure
2. CSS: presentation
3. JavaScript: behavior
4. PHP or Similar: backend
5. CMS: content management

The code is written in some text editor (like sublime text editor, visual studio code, or simply notepad, etc.)
The file extension of html file is (.html), of css file is (.css) and of javascript file is (.js)

## _In HTML, elements typically belonged in either the block level or inline content model. HTML5 introduces seven main content models._

- Metadata
- Embedded
- Interactive
- Heading
- Phrasing
- Flow
- Sectioning

* Metadata: Content that sets up the presentation or behavior of the rest of the content. These elements are found in the head of the document.
> Elements: base, link, meta, nocsript, script, style, title
* Embedded: Content that imports other resources into the document.
> Elements: audio, video, canvas, iframe, img, math, object, svg
* Interactive: Content specifically intended for user interaction.
> Elements: a, audio, video, button, details, embed, iframe, img, input, label, object, select, textarea
* Heading: Defines a section header.
> Elements: h1, h2, h3, h4, h5, h6, hgroup
* Phrasing: This model has a number of inline level elements in common with HTML4.
> Elements: img, span, strong, label, br /, small, sub 
* Flow content: Contains the majority of HTML5 elements that would be included in the normal flow of the document.
* Sectioning content: Defines the scope of headings, content, navigation, and footers.
> Elements: article, aside, nav, section

## _**HTML Comments:**_
`<!-- THIS IS A COMMENT -->`

## **HTML Tags:**

* `<!DOCTYPE html> it tells the document type is HTML.`
* `<title></title> it contains the title of the page.`
* `<body></body> it contains the main view content of the HTML document.`
* `heading tags are defined with <h1> to <h6> tags from most important to least important order.`
* `<p></p> it contains the paragraph or the main content.`
* `<html></html> HTML document starts and ends with HTML tags.`
* `<head></head> it contains data about (metadata) it typically define the document title, character set, styles, scripts, and other meta information.`
* `<a></a> these tags defines the HTML links and uses attribute (href).`
* `<img> tag is used to define images and uses attributes (srs, alt, width and height). It has no closing tag.`
* `<br> tage is used in a paragraph to give a single line break and is an empty tag with no closing tag.`
* `<input> tag is used for taking information from the users.`
* `<b></b> tags are used for bold text.`
* `<strong></strong> tags are used to show the important text.`
* `<big></big> tags are used for big text.`
* `<small></small> tags are used for small text.`
* `<i></i> is used for making text italic.`
* `<em></em> is used to emphasize the text.` 
* `<ins></ins> inserted text.`
* `<sup></sup> superscripted text.`
* `<sub></sub> subscripted text.`
* `<del></del> deleted text.`
* `<hr></hr> used to represent horizontal line.`
* `<pre></pre> used to define preformated text.`
* `<mark></mark> used for marked text (highlight background of text).`
* `<strike></strike> is used for strikeing out the text (to place horizontal line across the text).`
* `<u></u> used for underlining the text.`
* `<header></header> element is appropriate for use inside the body tag.`
* `<footer></footer> element is used to refer to a section located at the very bottom of the web page as the footer. The following information is usually provided between these tags (contact information, privacy policy, social media icons, terms of service, copyright information, sitemap and related documents).`
* `<article></article> element can be used and distributed separately from the rest of the page or site.This could be a forum post, a magazine or newspaper article, a blog entry, a comment, an interactive widget or gadget, or any other independent piece of content. (<div> tag was used in HTML4 instead of <article> tag).`
* `<section></section> is a logical container of the page or article. Sections can be used to divide up content within an article. Each <section> should be identified, typically by including a heading (h1-h6 element) as a child of the <section> element.`
* `<aside></aside> is secondary or tangential content which could be considered separate from but indirectly related to the main content. This type of content is often represented in sidebars. When an <aside> tag is used within an <article> tag, the content of the <aside> should be specifically related to that article. When an <aside> tag is used outside of an <article> tag, its content should be related to the surrounding content.`
* `<font></font> tags are used to define type of fonts.`
* `<nav></nav> element represents a section of a page that links to other pages or to certain sections within the page. This would be a section with navigation links.`
* `<progress></progress> element provides the ability to create progress bars on the web. The progress element can be used within headings, paragraphs, or anywhere else in the body. It uses max and value attributes.`
* `<div></div> element is a block level element and is often used as a container for the HTML elements (style blocks of the text).`
* `<span></span> element is an inline element often used as a container for some text (style parts of text).`
* `<blockquote></blockquote> element defines a section that is quoted from another source.`
* `<q></q> is used for short questions.`
* `<abbr></abbr> is used for abbreviations or an acronym.`
* `<address></address> element defines the contact information for the author/owner of a document or an article.`
* `<cite></cite> element defines title of a creative work.`
* `<bdo></bdo> element is used to override the current text direction.`
* `<svg></svg> used to draw svg shapes using height and width attributes.`


NOTE: we can insert inline elements inside block elements but inline elements cannot contain any block level element.

### _HTML Lists:_
         • Ordered list: (<ol></ol>) numeric list.
         • Ubordered list: (<ul></ul>) bullet point list.
         • Definition list: (<dl></dl>) 
`We put each item of list in (<li></li>) tags.`

### _HTML Tables:_
*        <table>
*        <tr>                                   (tr = table row)
*        <td>Row1-Coulmn1</td>                  (td = table data)
*        <td>Row1-Coulmn2</td>
*        </tr>
*        <tr>
*        <td>Row2-Coulmn1</td>
*        <td>Row2-Coulmn2</td>
*        </tr>
*        </table>
* `<thead> top of table`
* `<tbody> body/content of table`
* `<tfoot> bottom of table`
* `<colgroup> within table (column grpups)`
* `<th> table header data cell`

### _HTML Audio:_
`<audio></audio> element specifies a standard for embedding audio in a web page.`
source, control, autoplay and loop are some of the attributes used.

### _HTML Video:_
`<video></video> element specifies a standard for embedding video in a web page.`
source, control, autoplay and loop are some of the sttributes used.

## **Web Storage:**

With HTML5 web storage, websites can store data on a user's local computer. Before HTML5, we had to use JavaScript cookies to achieve this functionality. Local storage is per domain. All pages from one domain can store and access the same data. The Advantages of Web Storage:

- More secure
- Faster
- Stores a larger amount of data
- Stored data is not sent with every server request

There are two types of web storage objects:
- sessionStorage()
- localStorage()

Local vs. Session
- Session Storage is destroyed once the user closes the browser
- Local Storage stores data with no expiration date

The data is stored as key/value pairs.

• Storing value:
localStorage.setItem("key1", "value1");

• Getting a Value:
//this will print the value
alert(localStorage.getItem("key1")); 

• Removing a Value:
localStorage.removeItem("key1");

• Removing All Values:
localStorage.clear();

# _**What is the Geolocation API?**_

The Geolocation API is used to obtain the user's geographical location. Since this can compromise user privacy, the option is not available unless the user approves it. The Geolocation API’s main method is getCurrentPosition, which retrieves the current geographic location of the user's device.
navigator.geolocation.getCurrentPosition();
The getCurrentPosition() method returns an object if it is successful. The latitude, longitude, and accuracy properties are always returned.

Parameters:
showLocation (mandatory): Defines the callback method that retrieves location information.
ErrorHandler(optional): Defines the callback method that is invoked when an error occurs in processing the asynchronous call.
Options (optional): Defines a set of options for retrieving the location information.

User location can be presented in two ways: Geodetic and Civic.
1. The geodetic way to describe position refers directly to latitude and longitude.
2. The civic representation of location data is presented in a format that is more easily read and understood by the average person.

## **HTML Attributes:**

* `href` attribute specifies the link in <a> tag.
* `src` attribute specifies the location or link of the image in `<img>` tag.
* `height` attribute is used to adjust the height.
* `width` attribute is used to adjust the width.
* `alt` attribute is known as alternate text and is used in `<img>` tag when due to some error or low network connection the actual image is not able to load then the content in alt attribute is shown.
* `style` attribute is used to add style to an element such as color, font, size, etc.
* `lang` attribute declares the language(first 2 characters)-country(next 2 characters) of the web page.
* `title` attribute defines some extra information about the element.
* `placeholder` attribute lets us add default text to our input so users know what to type.
* `target` attribute specifies the browsing context used to display the link (where to open the linked document) and giving a (_blank) value to it will open it in new tab/window.
* `align` attribute is used to align the content.
* `border` attribute is used to add the border to the image.
* `colspan` attribute is used to expand a cell for two or more cells. For row its called `_rowspan_`
* `bgcolor` attribute specify a background color of a table cell.
* `action` attribute is used to point to a webpage that will load after the user submits the form.
* `method` attribute specifies the HTTP method (GET or POST) to be used when forms are submitted. When you GET the form data will be visible in the page address. When you POST the form data submitted is not visible in page address so it is more safe. 
* `radio` attribute allows user to select only one of a number of choices.
* `checkbox` attribute allows user to select more than one option.
* `noresize` attribute specify that user cannot resize the frame.
* `control` attribute specifies that audio controls should be displayed (play/pause button, etc.)
* `autoplay` attribute is defined as audio starts playing as soon as it is ready without asking for visitors permission.
* `loop` attribute is used to have audio replay every time it is finished.
* `source` attribute is used for getting the link.
* `draggable` attribute is used to make an element draggable. 
* `cx` pushes the center of the circle further to the right of the screen.
* `cy` pushes the center of the circle further down from the top of the screen.
* `r` defines the radius.
* `fill` determines the color of our circle.
* `stroke` adds an outline to the circle.

## HTML Colors:

0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F
There are 16 values (0-9)(A-F) (0 is lowest and F is highest) colors are expressed as hexadecimal values.  
(#) hex values are written using hashtag symbol followed by either three or six characters.

_RGB (Red Green Blue)_
Each parameter (red, green, and blue) defines the intensity of the color with a value between 0 and 255.
This means that there are 256 x 256 x 256 = 16777216 possible colors!

_RGBA (Red Green Blue Alpha)_
The alpha parameter is a number between 0.0 (fully transparent) and 1.0 (not transparent at all).

_HSL (Hue Saturation Lightness)_
Hue is a degree on the color wheel from 0 to 360. 0 is red, 120 is green, and 240 is blue.
Saturation is a percentage value, 0% means a shade of gray, and 100% is the full color.
Lightness is also a percentage value, 0% is black, and 100% is white.

_HSLA (Hue Saturation Lightness Alpha)_
The alpha parameter is a number between 0.0 (fully transparent) and 1.0 (not transparent at all).

## *Drag and Drop*

_What to Drag?_
When the element is dragged, the ondragstart attribute calls a function, drag(event), which specifies what data is to be dragged.
The dataTransfer.setData() method sets the data type and the value of the dragged data:
> `function drag(ev) {`
>     `ev.dataTransfer.setData("text", ev.target.id);`
> `}`

_Where to Drop?_
The ondragover event specifies where the dragged data can be dropped. By default, data and elements cannot be dropped in other elements. To allow a drop, we must prevent the default handling of the element.
This is done by calling the event.preventDefault() method for the ondragover event.

_Do the Drop_
When the dragged data is dropped, a drop event occurs.
In the example above, the ondrop attribute calls a function, drop(event):
 `function drop(ev) {`
     `ev.preventDefault();`
     `var data = ev.dataTransfer.getData("text");`
     `ev.target.appendChild(document.getElementById(data));`
 `}`

The preventDefault() method prevents the browser's default handling of the data (default is open as link on drop).
The dragged data can be accessed with the dataTransfer.getData() method. This method will return any data that was set to the same type in the setData() method.
The dragged data is the ID of the dragged element ("image").
At the end, the dragged element is appended into the drop element, using the appendChild() function.

## _Drawing Shapes:_

SVG (Scalable Vector Graphics) is used to draw shapes with HTML-style markup. It offers several methods for drawing paths, boxes, circles, text, and graphic images. SVG is not pixel-based, so it can be magnified infinitely with no loss of quality. SVG defines vector-based graphics in XML format.








