<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# Accessibility standard

This page describes how our app handles each guideline in the WCAG 2.2 ( web content accessibility guidelines ).
You will find at the end of the document all guidelines that we found to be not pertinent for our app.

## Principle 1 – Perceivable

### Guideline 1.1 – Text Alternatives  
> 1.1.1  
> Non-text Content  
> All non-text content that is presented to the user has a text alternative that serves the equivalent purpose.  

Thanks to our UI library tamagui, all buttons that we use have an auto generated aria-label or equivalent as long as there is text inside the button component. And for the buttons without text or small icons _aria-label_ have been added to provide screen reading compatibility.

### Guideline 1.3 – Adaptable
> 1.3.1  
> Info and Relationships  
> Information, structure, and relationships conveyed through presentation can be programmatically determined or are available in text.

All the necessary information in our app is programmatically divided into blocks, most of the bold text is encapsulated into headings and we don't really have any other form of distinction needed because our text is mostly composed of wiki and how to (no citation, italic or other special text that would need additional tagging)


> 1.3.2   
> Meaningful Sequence  
> When the sequence in which content is presented affects its meaning, a correct reading sequence can be programmatically determined.  

While we didn't do anything special to meet this criteria, I believe that we don't fail it because all of our text is plain raw text that doesn't use any sort of tricks to make it looks good (no weird white spaces or css positioning) 


> 1.3.3  
> Sensory Characteristics  
> Instructions provided for understanding and operating content do not rely solely on sensory characteristics of components such as shape, color, size, visual location, orientation, or sound.  

all of our sensory content is accompanied with text, the exception would be back buttons in our mobile interface because we didn't want it to get cluttered and reduce visibility. But those buttons serve a purpose that is not essential to the app because they are compatible with the native device back button, in that sense a person who is familiar with the device he uses wouldn't miss out on anything.

> 1.3.4  
> Orientation  
> Content does not restrict its view and operation to a single display orientation, such as portrait or landscape, unless a specific display orientation is essential.  

As our app uses the same code base for both mobile and web version, it is fully responsive and do not suffer of an orientation restriction.

> 1.3.5  
> Identify Input Purpose  
> The purpose of each input field collecting information about the user can be programmatically determined

Our input fields are mostly marked correctly with tag such as _secureTextEntry_ for passwords, but some of them would be hard to mark with a specific autocomplete option such as an input for a user-id or a server address. We didn't put all our focus on that one.

> 1.3.6  
> Identify Purpose  
> In content implemented using markup languages, the purpose of user interface components, icons, and regions can be programmatically determined.

While we tried our best to make sure every tag we used stay coherent we did not specifically add landmarks or other detail that could help recognize a section of our app. What we did do through, is separating every step of any process so that a page remains as simple as possible.
In conclusion while we didn't use any of the recommended techniques to meet this guideline we used design to minimize the impact of the problem.

### Guideline 1.4 – Distinguishable

> 1.4.1 
> Use of Color 
> Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.

All color in our app is purely visual sugar

> 1.4.3  
> Contrast (Minimum)  
> The visual presentation of text and images of text has a contrast ratio of at least 4.5:1

Our application does not have a _high contrast mode_ because it is high contrast by default both in light and dark mode

> 1.4.4  
> Resize Text  
> Except for captions and images of text, text can be resized without assistive technology up to 200 percent without loss of content or functionality.

All our pages are accessible up to and beyond 200% zoom except for the account and login page.

> 1.4.8  
> Visual Presentation  
> For the visual presentation of blocks of text, a mechanism is available

Because our app is responsive we pass some of the criteria on this one such as _Width is no more than 80 characters or glyphs_ or _Text is not justified_, but we fail to meet requirements when it comes to adding customization options. Even so we didn't modify the style much so it may be customizable by 3rd party software.

> 1.4.10  
> Reflow  
> Content can be presented without loss of information or functionality, and without requiring scrolling in two dimensions

As we made our app responsive, you should never have to scroll horizontally.

> 1.4.11  
> Non-text Contrast  
> The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s)

Our app uses some style and colors that breaks the visual appreciation of the focus element in some context.

> 1.4.12  
> Text Spacing  
> In content implemented using markup languages that support the following text style properties, no loss of content or functionality occurs by setting all of the following and by changing no other style property

In our app each block of text is inside a separate flex element itself in a flex view, so even if the text spacing is tinkered with it should not lose any functionality.

> 1.4.13  
> Content on Hover or Focus  
> Where receiving and then removing pointer hover or keyboard focus triggers additional content to become visible and then hidden, the following are true:  
>  
> Dismissible: A mechanism is available to dismiss the additional content without moving pointer hover or keyboard focus, unless the additional content communicates an input error or does not obscure or replace other content;  
>  
> Hoverable: If pointer hover can trigger the additional content, then the pointer can be moved over the additional content without the additional content disappearing;  
>  
> Persistent: The additional content remains visible until the hover or focus trigger is removed, the user dismisses it, or its information is no longer valid.  






## list of non applicable guidelines to our app:

1. all media related guidelines: we don't have any media in our app (images, videos and audio)





