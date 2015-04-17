This lesson focuses on designing with grid systems. We will cover terminology, types of grids, best practices for designing grid systems, the mathematical underpinnings of grids, and some practical tools to help you implement them in your work.

> **Contents**  
> [Why design with grids?](#why-design-with-grids)  
> [Grid terminology](#grid-terminology)  
> [Types of grids](#types-of-grids)  
> [Column grid basics](#column-grid-basics)  
> [The Golden Ratio](#the-golden-ratio)  
> [Baseline grids and structured typography](#baseline-grids-and-structured-typography)  
> [Tools](#tools)  
> [Going further](#going-further) 

# Why design with grids?
Grid systems are extremely useful tools for creating design with aligned typography, rhythmic spacing, pixel-perfect integrity, and underlying structure. Grid systems are applied to all sorted of designed matter, from books and magazines to websites and user interfaces. An effective grid system is not a rigid formula, but a flexible structure that provides a strong skeleton for a layout.

# Grid terminology

![Grid Terminology](https://github.com/sosolimited/Design-Handbook/blob/master/images/grid_terminology.gif)

**Baseline:** The imaginary line upon which the letters in a font appear to rest. Baseline grids anchor all (or nearly all) layout elements to a common rhythm.  
**Column:** Vertical zones of a layout.  
**Gutter:** The space between two columns.  
**Hangline/flowline:** A horizontal reference line.  
**Margin:** The area from the edge of the paper to the boundary of the layout area of the page.

# Types of grids

![Grid types 1](https://github.com/sosolimited/Design-Handbook/blob/master/images/gridtypes1.gif)
A **manuscript grid,** also called a single-column or block grid, has one main zone for content. This is the type of grid traditionally used in books. It can have a secondary structure that stabilizes the placement of folios (page numbers), chapter titles or other additional pieces of content.  
A **column grid** organizes content into a series of columns. Content can span multiple columns or stay confined to a single column within the layout. This flexible structure is well-suited to creating complex hierarchies and integrating images and text. This grid style is often used for magazines and websites. 

![Grid types 2](https://github.com/sosolimited/Design-Handbook/blob/master/images/gridtypes2.gif)
A **modular grid** has consistent horizontal and vertical divisions. They can be good for providing complex layout solutions that can handle lots of chunks of content.  
**Hierarchical grids** are created by organically placing content. They provide a rational structure that is not necessarily mathematically based. Many interfaces and websites use this grid style.

# Column grid basics
Column grids are particularly useful in design for screen-based media. They allow for infinite vertical scrolling, and can be coded to adjust to the proportions of a screen. The flexible structure lends itself to flowing content from a database or content-management system. Here is a basic tutorial that takes you through the steps of establishing an appropriate column grid for screen-based media. 

_How to design with a column grid:_

**1. Sketch the general layout**
A grid system is designed in response to both the content (text, image, graphics) and the frame or outer edge (screen, page). You may want to begin by making some small, quick sketches of the general placement of content within the page. Consider establishing zones for certain types of information to make your design easy to navigate. For example, common blog layouts use prominent, wide column as a zone for blog entries, flanked by a narrower column that holds navigation, ads, and other related content. 

**2. Establish type size/leading**
Next, think about the intended use and media of the project. Will someone be viewing a giant monitor from a distance or interacting close-up with a mobile device? Consider the intended use of the piece to establish a type size/leading of the primary text content that is legible and sized appropriately. This is a great time to do tests at full resolution; prototype, project or mock up a paragraph of the actual content to evaluate your typographic choices.

**3. Determine text column widths**
Knowing your type size will help you determine the optimal width for your grid columns. If a line of text is set too wide, the reader’s eye has trouble focusing and continuing on to the correct line in blocks of text. If a line is too narrow, the reader’s eye has to travel back and forth too often, breaking the reader’s rhythm and leading to skipping lines. The generally-accepted optimal line length for body text is 50-75 characters per line (50-60 characters if you are Swiss typographer Emil Ruder). Use this range as a guideline in determining how wide your text columns will be.

**4. Determine the number of grid columns**
When choosing the number of columns to work with, it’s a good idea to use an integer that can divide cleanly, either in half or in thirds, though certain content may warrant a more unusual grid. Your text column could span 1 column in your grid, or you could subdivide the text column width to create a grid with more columns. Generally, the more columns, the greater the flexibility you will have. This is not to say more is always better; too many columns and the structure behind your gridded alignment will disintegrate. 

> _Extra Credit:_ <a href="http://alistapart.com/article/the-infinite-grid" target="_blank">The Infinite Grid</a>    
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)   
> In today’s technological environment, we are often designing for a medium with no fixed dimensions. Designers are working towards creating layouts that can seamlessly shift and resize between multiple screen sizes. This article advocates for a fluid approach to responsive design and discusses some best practices that go beyond designing distinct layouts for different screen sizes.

# The Golden Ratio
Evenly sized and spaced columns are not the only way to go when designing a grid. Many designers use the Golden Ratio in determining the relationship between the frame of the layout and the positioning of elements within the layout. The Golden Ratio (aka the Divine Proportion / Golden Section / Phi) is a mathematical ratio based on the relationship between the numbers in the Fibonacci Sequence. 

![Golden Section](https://github.com/sosolimited/Design-Handbook/blob/master/images/golden-rectangle.gif)

This 1:1.61 ratio appears throughout nature, establishing pleasing visual relationships between elements. In grid design, the Golden Ratio can be used to set proportional relationships between column sizes or content modules. 

> <a href="http://alistapart.com/article/content-out-layout" target="_blank">Content-Out Layout</a>  
> ![ARTICLE](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_article.png)    
> Nathan Ford’s article on A List Apart demonstrates the implementation of golden-ratio-based grid systems on screen. 

#Baseline grids and structured typography
Designers use a baseline grid to create a mathematically-sound structure for a composition, establish spatial relationships between the elements in a design, and enhance typographic rhythm. The following tutorial walks through the process of establishing a baseline grid for screen-based media.
 
_How to design with a baseline grid:_

**1. Establish type size/leading**  
Again, consider the intended use of the project when choosing type size for text. Try to choose leading amounts that will divide and multiple cleanly instead of using the default auto-leading. For example, Sosolimited uses 10-pt National with 12 pts leading (10/12) when laying out proposal documents. 

**2. Use leading to set baseline grid**  
Set this linespace/leading increment as the baseline grid in your layout. Alternatively, you can set the baseline grid at a factor of your leading, to provide more flexibility (i.e. create a 6-pt baseline grid for a layout that uses 10/12 body copy). You can create the guidelines for the baseline grid in professional design/layout software like Photoshop, Illustrator, or Indesign.  
Adjust the margins to account for any extra space left over by the baseline grid. If you want to define horizontal zones for content, place horizontal hanglines or modular dividers on baselines. Try to align all elements to the baseline grid when possible, though sometimes a layout works better when you override the grid. 

**3. Determine leading for other text content**  
When styling headlines, captions, and other text elements, try to choose leading that works with the baseline grid, such as 18/24 for headlines, 14/18 for subheads, and 8/12 for captions. It’s okay if every second or third line of text realigns with the baseline grid, as long as there is some numerical relationship.

**4. Implement in code**  
When implementing a baseline grid in code, it can be helpful to tile a png of the grid on a layer that can be enabled and disabled to make sure that things are matching up correctly. Be sure to use the leading increments that you determined in the design when styling the text. Use padding or margins to adjust the spaces between blocks of content to ensure that everything aligns as stipulated in the designs.

# Software-Specific Grid Workflows   
The workflows for creating and implementing grids are specific to the software platforms you are using to design and code. InDesign has great built-in grid and layout controls, but is not often the best choice when designing for screens. Here are some tips, tricks, and workflows for designing with grids in various applications:

> <a href="http://www.smashingmagazine.com/2011/11/09/establishing-your-grid-in-photoshop/" target="_blank">Establishing Your Grid in Photoshop</a>  
> ![TUTORIAL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tutorial.png)  
> This post from Smashing Magazine teaches you methods for creating grids in Photoshop, especially handy for web and UI design.

> <a href="http://blog.rockymountaintraining.com/adobe-indesign-baseline-alignment-across-columns/" target="_blank">Adobe InDesign: Baseline Alignment Across Columns</a>   
> ![TUTORIAL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tutorial.png)    
> Set up your margins, columns, and baseline grid to work together in harmony in InDesign. 

> <a href="http://font.is/grid-systems-making-grids-in-illustrator/" target="_blank">Making Grids in Illustrator</a>  
> ![TUTORIAL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tutorial.png)    
> Making grids in Illustrator is more involved, but not impossible. 


# Tools  
There are a bunch of resources online that make it much easier to implement a grid in screen-based media, both for designers and developers. Here are a few favorites:

> <a href="http://gridpak.com/" target="_blank">Gridpak</a>  
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)    
> Gridpak’s GUI allows you to quickly design and generate responsive grids with breakpoints for web design. Play with setting your columns for multiple breakpoints and download the bundle of custom files.

> <a href="http://www.gridlover.net/app/" target="_blank">Gridlover</a>    
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)    
> The Gridlover tool lets you play around with the parameters of a screen typography on a baseline grid and see your changes in realtime. After you adjust the font sizes, line height, and scale ratio of text elements to your liking, it provides you with the markdown and CSS.

> <a href="http://guideguide.me/" target="_blank">GuideGuide</a>   
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)    
> This Photoshop extension provides an interface for creating grids and guidleines by setting your columns, margins, and gutters.

> <a href="http://goldengridsystem.com/" target="_blank">Golden Grid System</a>   
> ![TOOL](https://github.com/sosolimited/Design-Handbook/blob/master/images/tag_tool.png)    
> A folding grid for responsive web design. Resize the page and click on the hamburger stack icon in the upper right corner to see it in action.

# Going further
<a href="http://www.amazon.com/Grid-Systems-Graphic-Design-Communication/dp/3721201450/ref=pd_sim_b_1?ie=UTF8&refRID=06J3A9N2C69RVJETSNG6" target="_blank">Grid Systems in Graphic Design</a> by Josef Muller-Brockman  
<a href="http://www.amazon.com/Making-Breaking-Grid-Graphic-Workshop/dp/1592531253/ref=pd_bxgy_b_img_z" target="_blank">Making and Breaking the Grid</a> by Timothy Samara  
<a href="http://www.vignelli.com/canon.pdf" target="_blank">The Vignelli Canon</a> pdf by Massimo Vignelli  
<a href="http://www.thinkingwithtype.com/misc/Experimental_Typography.pdf" target="_blank">Grids & Experimental Typography</a> pdf presentation by Ellen Lupton  