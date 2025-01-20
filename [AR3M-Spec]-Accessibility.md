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

Our content is Hoverable and Persistent but some of it is not Dismissible without moving the cursor as it is in the form of an alert.

## Principle 2 – Operable

### Guideline 2.1 – Keyboard Accessible

> 2.1.1  
> Keyboard  
> All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes, except where the underlying function requires input that depends on the path of the user's movement and not just the endpoints.

All the functionality of our app can be triggered with the enter key as we uses only buttons and input fields

### Guideline 2.3 – Seizures and Physical Reactions

> 2.3.2  
> Three Flashes  
> Web pages do not contain anything that flashes more than three times in any one second period.

the only thing that would cause that if is the user change themes really fast

> 2.3.3  
> Animation from Interactions  
> Motion animation triggered by interaction can be disabled, unless the animation is essential to the functionality or the information being conveyed.

we did not dive into this specific point, but our ui library may permit it.

### Guideline 2.4 – Navigable

> 2.4.1  
> Bypass Blocks  
> A mechanism is available to bypass blocks of content that are repeated on multiple Web pages.

see answer to 1.3.6 (tldr: no mechanism but designed to not be necessary)

> 2.4.2  
> Page Titled  
> Web pages have titles that describe topic or purpose.

They do

> 2.4.3  
> Focus Order  
> If a Web page can be navigated sequentially and the navigation sequences affect meaning or operation, focusable components receive focus in an order that preserves meaning and operability.

Each intractable element will redirect to a new page with only the purpose of that element thus making the navigation smooth.

> 2.4.5  
> Multiple Ways  
> More than one way is available to locate a Web page within a set of Web pages except where the Web Page is the result of, or a step in, a process.

Every page is always accessible through a sidebar that is always visible

> 2.4.6  
> Headings and Labels  
> Headings and labels describe topic or purpose.

We don't use the label component outside of it's purpose

> 2.4.7  
> Focus Visible  
> Any keyboard operable user interface has a mode of operation where the keyboard focus indicator is visible.

Except for sometimes low contrast focus, it is never hindered

> 2.4.8  
> Location  
> Information about the user's location within a set of Web pages is available.

the position of the user is always visible in a sidebar.

> 2.4.10  
> Section Headings  
> Section headings are used to organize the content.

We don't use heading inside of text, but we should have in some part of the app.

> 2.4.11 / 12 / 13  
> Focus Appearance  

doesn't meet the contrast requirements as said before.

### Guideline 2.5 – Input Modalities

> 2.5.1  
> Pointer Gestures  
> All functionality that uses multipoint or path-based gestures for operation can be operated with a single pointer without a path-based gesture, unless a multipoint or path-based gesture is essential.

all gestures in our app can be done via a simple path, like our slider where we provide single point activation.

> 2.5.2  
> Pointer Cancellation

pointer cancellation can be achieved by moving the mouse before the up event. 

> 2.5.3  
> Label in Name  
> For user interface components with labels that include text or images of text, the name contains the text that is presented visually.

We generate Label using names thanks to our UI library, so a mismatch can't happen.

> 2.5.4  
> Motion Actuation  
> Functionality that can be operated by device motion or user motion can also be operated by user interface components and responding to the motion can be disabled to prevent accidental actuation

did not delve too deep into that one, but we shouldn't block any default browser functionality.

> 2.5.5 / 8
> Target Size (Enhanced)  
> The size of the target for pointer inputs is at least 44 by 44 CSS pixels

all our buttons have a minimum of 50 x 50 css pixels

> 2.5.6  
> Concurrent Input Mechanisms  
> Web content does not restrict use of input modalities available on a platform except where the restriction is essential, required to ensure the security of the content, or required to respect user settings.

we do not limit interaction with our app.

> 2.5.7  
> Dragging Movements  
> All functionality that uses a dragging movement for operation can be achieved by a single pointer without dragging, unless dragging is essential or the functionality is determined by the user agent and not modified by the author.

Except for the Pointer Cancellation mechanic (see 2.5.2) we do not use any dragging movements.

## Principle 3 – Understandable

### Guideline 3.1 – Readable

> 3.1.1 / 2
> Language of Page / Parts  
> The default human language of each Web page can be programmatically determined.

our site is only available in English but most of the text content can be changed programmatically so we are just missing the translation and not the means to implement it.

> 3.1.3  
> Unusual Words  
> A mechanism is available for identifying specific definitions of words or phrases used in an unusual or restricted way, including idioms and jargon.

We believe that no such unusual words can be found in our application.

> 3.1.4  
> Abbreviations  
> A mechanism for identifying the expanded form or meaning of abbreviations is available.

All the abbreviation used in our app are preceded or succeeded by it's explanation.

> 3.1.5  
> Reading Level  
> When text requires reading ability more advanced than the lower secondary education level after removal of proper names and titles, supplemental content, or a version that does not require reading ability more advanced than the lower secondary education level, is available.

Did not researched if our text is readable enough, we do not provide alternative such as sign languages or audio description.

> 3.1.6  
> Pronunciation  
> A mechanism is available for identifying specific pronunciation of words where meaning of the words, in context, is ambiguous without knowing the pronunciation.

While we do not provide aid to pronunciation we believe that we don't have content that really needs it.

### Guideline 3.2 – Predictable

> 3.2.1  
> On Focus  
> When any user interface component receives focus, it does not initiate a change of context.

the app doesn't use change of focus except when navigating between pages

> 3.2.2  
> On Input  
> Changing the setting of any user interface component does not automatically cause a change of context unless the user has been advised of the behavior before using the component.

outside of buttons with explicit names no other interface component automatically cause a change of context, the only thing that may lack context is the dark mode slider where we don't give any visual of what the button can do.

> 3.2.3  
> Consistent Navigation  
> Navigational mechanisms that are repeated on multiple Web pages within a set of Web pages occur in the same relative order each time they are repeated, unless a change is initiated by the user.

navigation link always appear in the same order in every page.

> 3.2.4  
> Consistent Identification  
> Components that have the same functionality within a set of Web pages are identified consistently.

components with the same function are the only ones to share a common label.

> 3.2.5  
> Change on Request  
> Changes of context are initiated only by user request or a mechanism is available to turn off such changes.

The only time where the context is modified automatically is when the user data has been updated. In that specific scenario it avoid a lot of otherwise confusing behavior of the application.

> 3.2.6  
> Consistent Help  
> If a Web page contains any of the following help mechanisms, and those mechanisms are repeated on multiple Web pages within a set of Web pages, they occur in the same order relative to other page content, unless a change is initiated by the user

the page where we provide help has a consistent page order, but we don't provide any other options than self help.

### Guideline 3.3 – Input Assistance

> 3.3.1 / 3  
> Error Identification / Suggestion  
> If an input error is automatically detected, the item that is in error is identified and the error is described to the user in text.

We are missing details in some of our error identifications, and we do not provide a way to skip to errors or any other system to detect them.

> 3.3.2  
> Labels or Instructions  
> Labels or instructions are provided when content requires user input.

All input fields have labels

> 3.3.5  
> Help  
> Context-sensitive help is available.

Most input fields have help attached

> 3.3.7
> Redundant Entry
> Information previously entered by or provided to the user that is required to be entered again in the same process is either:  
> auto-populated, or  
> available for the user to select.  

we believe that re-entering the information is essential in most of the cases, we could provide select options through.

> 3.3.8 / 9
> Accessible Authentication (Minimum)  
> A cognitive function test (such as remembering a password or solving a puzzle) is not required for any step in an authentication process

robots can swarm our app, it's open bar

## Principle 4 – Robust

### Guideline 4.1 – Compatible

> 4.1.2  
> Name, Role, Value  
> For all user interface components (including but not limited to: form elements, links and components generated by scripts), the name and role can be programmatically determined; states, properties, and values that can be set by the user can be programmatically set; and notification of changes to these items is available to user agents, including assistive technologies.

while we did not use any techniques to make sure our app is robust enough, we were careful to not use html elements for anything other than their original purpose (such as using a div with bold css as a header).

4.1.3
Status Messages
In content implemented using markup languages, status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus.

Did not delve into that specific topic.


## list of non applicable guidelines to our app:

1. all media related guidelines: we don't have any media in our app (images, videos and audio).
2. all timing related guidelines: our app doesn't limit time in any of it's functionality.
3. keyboard shortcut related guidelines: our app doesn't have any kind of shortcut
4. link related guidelines: we don't redirect to anything other than our app or authentication services
5. 3.3.4 > we do not handle legal/financial data




