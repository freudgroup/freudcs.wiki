# Browsers
Below is a list of what a project typically requires for browser compliance. ** Please note, though, that the exact requirements are set on a project-by-project basis, so the project's requirements supersede the list below in all cases. ** We advocate a Graded Browser approach where appropriate.

	IE 8-10
	Firefox (latest version)
	Chrome (latest version)
	Safari (latest version)

# Indentation
Code indentation should be done with a single, hard tab. Please configure your IDE to convert tabs to spaces (4 spaces), this way it doesn't cause conflict between Unix/Win systems when using a versioning system like svn or git.

# Accessibility

## WCAG 2.0
Each project should conform with the WCAG 2.0 Level AA success criteria that are under Schematic's control to enforce and which the budget supports.

**References:**

W3C WCAG Docs
WCAG 2.0 - http://www.w3.org/TR/WCAG20/
How to Meet WCAG 2.0 - http://www.w3.org/WAI/WCAG20/quickref/
Techniques for WCAG 2.0 - http://www.w3.org/TR/WCAG20-TECHS/

### Comparison of WCAG 1.0 to WCAG 2.0
For those more familiar with WCAG 1.0, this comparison of 1.0 and 2.0 checkpoints may be helpful to get an understanding of WCAG 2.0. http://www.w3.org/WAI/WCAG20/from10/comparison/

### WebAIM's WCAG 2.0 Checklist for HTML documents
WebAIM's Checklist provides their "interpretation of WCAG guidelines and success criteria and their own recommended techniques for satisfying those success criteria." In short, it's a little easier to digest than the WCAG descriptions, but it's not part of W3C's recommendations. So, use it as a guide only – the checklist is not an official means to meet conformance with WCAG. http://webaim.org/standards/wcag/checklist

### Baseline Accessibility Requirements for Projects
Most WCAG 2.0 success criteria are met through best practices such as rich, consistent semantics, consistent heading hierarchy, and progressive enhancement. The following are requirements that are often overlooked accidentally:

## Skip Menu
Include a "Skip main navigation" link at the top that is hidden off-screen, but which displays when it gains focus. Use the skip class below to achieve this. Include other "skip" links as appropriate, such as for skipping secondary navigation, too. When appropriate, include language in the link that conveys where the user is skipping to within the page.

	.skip a {
	    position: absolute;
	    left: -9999px;
	    top: auto;
	    width: 1px;
	    height: 1px;
	    overflow: hidden;
	} 
	 
	.skip a:focus {
	    position: static;
	    width: auto;
	    height: auto;
	}

Make sure you define an outline for 'a:focus' so keyboard users can see where they have tabbed to.

## Heading Hierarchy
Screen reader users often navigate by page headings (h1 - h6), so make sure a heading is present at each logical spot. However, don't use them for more granular pieces of content, such as product titles with a list of products. Of course, a heading is appropriate for the product title on a product detail page.

* Be mindful of source order in regards to screen readers and keyboard users.
* Test the tabbing sequence of your pages (or a representative set if developing a lot of pages).
* Test a representative set of your pages in WAVE (http://wave.webaim.org/) for guidance on where accessibility improvements may be necessary.

## Project Budget Permitting
As a project's budget permits, set focus to the beginning of a content area that changes upon a user's request. For instance, if the user selects a tab in a tabbed module, set the focus to the beginning of the content for that tab with 'document.getElementById(elementId).focus();'. (NOTE: If you set 'tabindex="- 1"'' on an element, it won't become part of the page's tabbing order, but you can set focus to it.) Also allow the user to back- and forward-Tab out of a tabbed module's content and jump to the next logical spot in the page, such as the previous or next tab link.

As a project's budget permits, allow users to both Tab past and Enter into informational overlays.
