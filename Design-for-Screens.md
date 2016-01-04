This lesson introduces concepts and methods for applying design principles to a variety of screen-based media, beginning with a practical understanding of how text and graphics are rendered on screen. It’s full of great tools and references for creating pixel-perfect, typographically-excellent designs while improving your process and efficiency. 

The lesson is divided into 3 main sections: Type, Image, and Workflow. The "Type" section explains text encoding and type rasterization, offering best practices for achieving stellar, nuanced typography on screen. The "Image" portion discusses file formats and resolution considerations to help you make the most effective use of digital imagery in your work. And finally, "Workflow" tale a practical approach to understanding design software and workflows, with lots of tools, tutorials, and advice on how to best realize, collaborate, and prototype your work.

> **Contents**  
> [Type](#type)  
> [Image] (#image)  
> [Workflow] (#workflow)     

# Type  

### Text Encoding      

In order for anything to appear on your screen, your computer has to encode and decode the file. When working with text, we use standardized character sets and encoding methods to that the original characters are displayed properly, whether they be letters, numbers, punctuation, or symbols. For example the Unicode encoding method assigns each character a unique code point that the computer can understand. When a browser, editor, or OS opens a file, it needs to know the encoding system used in order to decode the binary stream and map the font to the correct character.   
<br>
![Unicode Symbols](https://github.com/sosolimited/Design-Handbook/blob/master/images/unicode-symbols.png)

> <a href="http://betterexplained.com/articles/unicode/" target="_blank"> Unicode and You </a>   
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)    
> This article describes the evolution of text encoding for screens, from ASCII and code pages to Unicode. Dig deep into the differences between UTF-8 and UTF-7. Get ready to get real technical real fast.  

### Evaluating type for different screen resolutions  
The same typeface can look wildly different on different computers, different web browsers—even at different sizes in a single window. Much of this inconsistency can be attributed to the way the system rasterizes a font for display.  
<br>
![Font rasterization strategies](https://github.com/sosolimited/Design-Handbook/blob/master/images/rasterization-strategies.png)  
Vector outlines, black and white bitmap, and anti-aliased (Image from <a href="http://www.smashingmagazine.com/2012/04/24/a-closer-look-at-font-rendering/" target="_blank">A Closer Look At Font Rendering</a> By Tim Ahrens).  

Font files are designed as vector outlines of letters. When a system displays a font, that precise, ideal vector shape has to be expressed in a coarser grid of pixels, slave to the resolution of the display. If we lived in a world of only super-high-res screens, all fonts would render consistently. But we don’t.

So, what can you do to ensure your typography looks great on many screens/browsers? In this section we take a look at why type renders the way it does, and we’ll explore the ways you can take control over the way your type renders.

> <a href="http://smad.jmu.edu/shen/webtype/antialiasing.html" target="_blank">About Anti-aliasing</a>  
> ![REFERENCE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_reference.png)   
> Your screen is composed of square, gridded pixels. When rendering fonts, your computer fits the outlines of the font to the nearest pixels. This would result in jagged, stair-stepped edges if not for anti-aliasing. Anti-aliasing smooths the appearance of type on screen by adding semi-transparent pixels along the edges of letterforms.  Follow the link to a short and simple explanation of anti-aliasing.

> <a href="http://www.smashingmagazine.com/2012/04/24/a-closer-look-at-font-rendering/" target="_blank">A Closer Look At Font Rendering</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> This article describes the evolution of rendering strategies for type on screen. Learn the difference between black & white, grayscale, and subpixel rendering and how they are implemented in different operating systems. 

> <a href="https://www.typotheque.com/articles/hinting" target="_blank">Font hinting</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> Type designer Peter Bil’ak compares hinted and non-hinted fonts as they render in different operating systems. Hinted fonts include specific adjustments that the typographer has encoded to help them display more consistently at small sizes. Just because you can convert any font into a web-font doesn’t mean that you should; if the font isn’t hinted and optimized for screen display, the rendering will suffer at smaller sizes or on low resolution screens. Even if a font is hinted, it doesn’t mean it will display the same way on different screens; some operating systems try to fit the outlines of a font to a whole pixel grid (often losing the details), while others try to preserve the original design (but sacrificing clarity).

> Extra Credit: <a href="http://www.smashingmagazine.com/2009/11/02/the-ails-of-typographic-anti-aliasing/" target="_blank">The Ails of Typographic Anti-aliasing</a>    
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> This article on Smashing Magazine offers an even deeper look at the control you have over the way a font renders, whether it be in a Firefox browser running on a PC or in your Photoshop documents on your Mac. Learn about the differences in anti-aliasing technologies for HTML, images and sIFR. 

<br>
The options for good typography become much more limited when designing content for very low resolution screens. Anti-aliasing often produced poor results when setting text at small sizes or on very-low res screens, as the addition of semi-transparent “smoothing” pixels makes the type look fuzzy at that scale. Bitmap fonts, originally designed for early screen technologies in the 80s, consist of a matrix of pixels that is redrawn for each weight and size variation of each glyph to lock to the screen’s pixel grid. 
 
<br>
![Innovation Clock](https://github.com/sosolimited/Design-Handbook/blob/master/images/biomed.JPG)  
Sosolimited's Innovation Clock at 650 Kendall Sq uses both a bitmapped, pixel map typeface for the body copy and an anti-aliased font for the large display face.   
<br>
> <a href="http://www.emigre.com/EFfeature.php?di=101" target="_blank">Lo-res font</a>   
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)    
> The Lo-res font from Emigre’s Zuzana Licko is a coarse bitmap font with many weights and sizes. From the Emigre website: “In order to achieve perfect pixel control at small sizes, bitmap designs incorporate the pixels in their structure. The result is that the pixels remain apparent when the fonts are scaled to other sizes. (Their apparent resolution does not increase as the resolution of the output device is increased, for example, from video display to a printed page.) Therefore, each bitmap design is tied to a resolution.”   

### Setting beautiful type on screen  
Setting beautiful type on screen is a challenge. Typography is all about the details, but a lot of those details are out of your control when negotiating resizable windows and browsers that all render type differently. Get acquainted with the possibilities and limitations of typography on the web in this introduction to the world of digital typographic nuance.  

> <a href="http://www.smashingmagazine.com/2014/09/29/balancing-line-length-font-size-responsive-web-design/" target="_blank">Size Matters: Balancing Line Length And Font Size In Responsive Web Design</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> Both line length and font size affect the readability of text. Learn the basic rules for adjusting font size and line length on screens of different sizes, whether they be tiny smartphones or giant high-res monitors. This article mainly focuses on responsive web design, but the typography guidelines it discusses can easily be applied to other screen-based media.

> <a href="http://alistapart.com/article/settingtypeontheweb" target="_blank">Setting Type on the Web to a Baseline Grid</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> After establishing appropriate column widths and type sizes, consider the vertical rhythm of the lines of text in your composition. This article gets real technical as it describes how to implement a baseline grid in HTML and CSS.

> <a href="http://webtypography.net/toc/" target="_blank">The Elements of Typographic Style Applied to the Web</a>   
> ![REFERENCE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_reference.png)   
> It is absolutely possible to achieve nuanced and typography on the web. This resource takes the typographic rules and principles outlined in Robert Bringhurst’s typography bible The Elements of Typographic Style and explains how to accomplish each using techniques available in HTML and CSS.

### Going Further
<a href="http://www.amazon.com/Type-Screen-Critical-Designers-Developers/dp/161689170X/ref=pd_sim_b_1?ie=UTF8&refRID=1BZD8RF8594RNHKEB6Q6" target="_blank">Type on Screen</a> by Ellen Lupton

# Image

### Image file types

Gaining an understanding of the differences between image file types will help you choose the best format to export your graphics. Each file type is a bit different; PNGs allow complex transparency with semi-transparent pixels, JPGs are good for photographs and complex color, GIFs produce highly optimized simple graphics, and SVGs are scalable vector files. Learn more about the settings for each image type and check out examples at these links.

> <a href="http://www.sitepoint.com/gif-jpg-png-whats-difference/" target="_blank">GIF, JPG and PNG: What’s the Difference?</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> This article by designer James George explains and illustrates the difference between the commonly used image formats GIF, JPG, and PNG.  

> <a href="http://webdesign.tutsplus.com/articles/getting-started-with-scalable-vector-graphics-svg--webdesign-7515" target="_blank">Getting Started With Scalable Vector Graphics (SVG)</a>  
> ![TUTORIAL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tutorial.png)   
> The SVG image format is an XML-based vector image format for 2D graphics with support for interactivity and animation. SVG images can be drawn and edited either in a text editor or in a vector graphics editor like Illustrator. Because SVG files store vector outline, fill, and effect data programmatically, these files are lightweight, resolution-independent, scaleable, and animatable. SVGs can be used in HTML, C++, Processing, and other code languages.

### Image Resolution

With a vast sea of screens and devices that each have unique resolutions, ratios, and display capabilities, navigating the options of image file types, sizes, and settings can be tricky. Luckily, a lot of people have come up against these issues before and offer a huge knowledge base.

![resolution](http://sebastien-gabriel.com/designers-guide-to-dpi/images/retina-02.png)  
Even though two phone screens are the same physical size when held in your hand, they can have different screen resolutions, or PPI (pixels per inch). You must save different image files for devices that have different PPI in order for your graphics to render properly. The above diagram, created by <a href="http://sebastien-gabriel.com/designers-guide-to-dpi/" target="_blank">Sebastien Gabriel</a>, shows how assets created for older iPhones need to be saved at twice the resolution for retina screens, which have twice the PPI.  

Both Apple and Android offer a range of devices, and each company has its own workflows and conventions for asset creation. The links below describe best practices for to creating and saving graphic assets so that your designs look great across devices.  
   
> <a href="http://sebastien-gabriel.com/designers-guide-to-dpi/" target="_blank">Designer’s Guide to DPI</a>     
> ![REFERENCE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_reference.png)   
> In this resource, Sebastien Gabriel provides a thorough introduction to DPI, or dots per inch, the measure of pixel density for screens. He goes into detail about preparing graphics for cross-platform experiences, including specifics about iOS, Android, and Mac. Seriously, this is a fantastic resource for preparing graphic assets for development. Read it.

> <a href="http://www.smashingmagazine.com/2014/10/15/create-assets-for-multiple-scale-factors/" target="_blank">Ready For Retina HD: Create Pixel-Perfect Assets For Multiple Scale Factors</a>   
> ![TUTORIAL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tutorial.png)  
This tutorial from Smashing Magazine takes you step-by-step through the process of creating pixel-perfect assets in Photoshop that scale up and down gracefully for different screen resolutions.  

# Workflow


### Document Setup

Setting up a digital design document in any software program starts with knowing the correct dimensions to use. Establish the complete range of anticipated outputs and devices before you begin to avoid duplicating work for both the designer and the developer. 

Sometimes figuring out the dimensions of your design canvas is not so simple. Dealing with the multitude of device resolutions and ratios can require some careful planning. We refer to <a href="http://sebastien-gabriel.com/designers-guide-to-dpi/" target="_blank">Designer’s Guide to DPI</a>, listed above, for solid advice in navigating the many Android-capable device sizes.

Even Apple devices are becoming more varied and complicated. In our first experience designing a web app interface for the iPad Pro at Soso, we referred to <a href="http://mydevice.io/devices/" target="_blank">mydevice.io</a> to determine the correct dimensions in which to design. Although the device's pixel resolution is 2732 x 2048, the device's CSS dimensions are 1024 x 1366. We set up our design canvas with the smaller CSS dimensions in order to provide the correct typography specs for web development (and exported images at 200% resolution so that they'd look clean and crisp on the retina screen).
 
> <a href="http://mydevice.io/devices/" target="_blank">mydevice.io</a>  
> ![REFERENCE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_reference.png)  
> This resource lists the CSS Device Independent Pixel values for common devices, like specific models of phones, and tablets. This value is independent of the resolution of the device. Use mydevice.io to determine the height and width when setting up a design document for easy transfer of the design specs for development.


###Software

Most professional designers currently use Adobe creative software. The Creative Cloud, Adobe's monthly-rate subscription service, gives you access to over 30 desktop and mobile apps for creative work, from layout to video editing to sound engineering and more. Of the entire suite of software, the three core applications that are essential to modern design workflows are Photoshop, Illustrator, and InDesign. Here is a quick breakdown of their major uses:

* **Photoshop:** image editing and compositing, basic illustration, user interface designs, web pages, animated gifs
* **Illustrator:** vector graphics and illustration, diagramming information architecture or wireframes, creating scalable assets and layouts
* **InDesign:** page design and layout for print and digital publishing, multi-page projects, nuanced typography, linking images from other programs without turning them into pixels 

> <a href="http://www.companyfolders.com/blog/adobe-illustrator-vs-photoshop-vs-indesign-print-design-guide" target="_blank">Photoshop vs. Illustrator vs. InDesign</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> This blog post compares the "big three" of the Adobe Creative Suite: Photoshop, Illustrator, and Indesign. Learn the strengths and weaknesses of each to better determine which program to use to accomplish certain design tasks.  

###Software Tutorials

The following are links to a few hand-selected software-specific tutorials and tools. Whether you are a seasoned Adobe pro or a dabbling novice, you are sure to pick up a few tips that have the potential to greatly increase your efficiency.  

> Photoshop: <a href="http://www.smashingmagazine.com/2011/11/23/exporting-from-photoshop/" target="_blank">Exporting From Photoshop</a>  
> ![TUTORIAL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tutorial.png)  
> Marc Edwards walks you through some excellent workflows for efficiently exporting assets from Photoshop. Learn how to use the “copy merged,” “export layers to files,” and “sliced sprite sheet” methods.  

> Photoshop: <a href="https://helpx.adobe.com/photoshop/using/layer-comps.html" target="_blank">Layer Comps</a>  
> ![TUTORIAL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tutorial.png)  
> Layer comps allow you to save snapshots of the state of layers in the layer panel, including visibility, positioning, and effects. They are great for managing multiple design iterations in one document. Layer comps are also useful for saving and organizing interactive or hover states that can be easily accessed by collaborators.  

> Illustrator: <a href="https://helpx.adobe.com/illustrator/how-to/work-with-artboards.html" target="_blank">How to Work with Artboards</a>  
> ![VIDEO](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_video.png)  
> This basic 4-minute tutorial from Adobe teaches you how to create, labels, and manage artboards in Illustrator.  

> Illustrator: <a href="https://helpx.adobe.com/illustrator/how-to/save-export-for-output.html?set=illustrator--get-started--essential-beginners" target="_blank">How to Save a File for Output</a>  
> ![VIDEO](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_video.png)  
> This 3 minute video walks through exporting Illustrator documents to different file formats.  

> Illustrator: <a href="https://gist.github.com/TomByrne/7816376" target="_blank">MultiExporter.jsx</a>  
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)  
> This useful little script from Tom Byrne lets you export multiple artboards or layers to separate files (PNG8 / PNG24 / EPS / PDF / SVG / JPG / FXG). with the names you have assigned them. When you export artboards with Illustrator’s default export option, Illustrator prepends the filename of the Illustrator doc in all of the files you have exported. The multi-exporter script allows you to export artboards as just artboardname.jpg instead of filename_artboardname.jpg.  


### Collaboration

Designers and developers often have very different knowledge bases and terminology. Here are some resources to help bridge the gap:  

> <a href="http://mattgemmell.com/how-designers-can-help-developers/" target="_blank">How Designers Can Help Developers</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)  
> Matt Gemmell provides excellent tips to designers for collaborating smoothly and effectively with developers. If you are a developer, this article can help you figure out how to request what you need from a designer to make the transition from design to code go seamlessly.  

> <a href="https://www.specctr.com/" target="_blank">Specctr</a>  
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)  
> Generates specs and blueprints from your design files (walkthrough of features here).  

### Prototyping

A prototype is an early sample, model, or release of a design built to test a concept. Prototyping is a valuable part of the design process, providing a fast and often low-cost way to you communicate your concepts to clients and collaborators. They help you test your thinking early as you rapidly turn an idea into a tangible model, identifying flaws and strengths of your approach before you've invested time and resources on full-on production. Prototyping also becomes a way to focus on user experience and gain valuable insights by having others interact with and critique your work.

Depending on the type of project and the tools at your disposal, a prototype can have varying stages of polish. An interface can be prototyped through scanned paper sketches, linked pdfs, slideshows, clickable wireframes, video — really anything that simulates the intended processes or concepts and gets the point across. Here are some helpful tools and ideas for jumpstarting the prototyping process.

> <a href http://www.cooper.com/prototyping-tools" target="_blank">Prototyping Tools</a>  
> ![COLLECTION](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_collection.png)  
> This resource from the San Francisco design and strategy firm Cooper rates, reviews, and compares digital prototyping tools, mainly for web, desktop, and mobile design. A control panel of filters allows you to quickly find the best tool to suit the needs of a specific project, and selecting any of the products takes you to a list of pros and cons.

> <a href="https://balsamiq.com/" target="_blank">Balsamiq Mockups</a>  
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)   
> Balsamiq Mockups is a rapid wireframing tool with a drag-and-drop interface and lots of preloaded UI elements. It produces barebones wireframes with simple interactivity to help you focus on the content and organization of the design instead of the aesthetics.

> <a href="http://www.invisionapp.com/" target="_blank">Invision</a>  
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)  
> Invision is a collaborative click-through prototyping tool for web and mobile interaction design. It’s a great way to walk through design flats with a client or collaborator and quickly mock up interactivity for user testing. 

> <a href="https://github.com/koenbok/Framer" target="_blank">Framer.js</a> and <a href="http://framerjs.com/" target="_blank">Framer Studio</a>  
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)   
> Framer.js is a very robust open source JavaScript framework for interaction and animation prototypes, complete with filters, spring physics, 3D effects and more. Framer Studio is the prototyping app from the same creators, which includes instant visual feedback within the interface. Both versions allow you to import Photoshop and Sketch files. These tools allow you to create high-fidelity mockups that look, feels, and behave like the real thing, at least on the front end.  
