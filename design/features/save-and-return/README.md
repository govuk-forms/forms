# Save and return 

## Status 

Current version: 1  
Date updated: *2026-12-27*  

## Contents

- [Status](#status)
- [Contents](#contents)
- [What](#what)
  - [As-is](#as-is)
  - [To-be](#to-be)
- [Key decisions](#key-decisions)
- [Admin designs and implementation: Form creator journey](#admin-designs-and-implementation-form-creator-journey)
- [Runner designs and implementation: Form filler journeys](#runner-designs-and-implementation-form-filler-journeys)
  - [Form filler saves their form: happy path](#form-filler-saves-their-form-happy-path)
  - [Form filler saves their form: signed in path](#form-filler-saves-their-form-signed-in-path)
  - [Form filler tries to save their form: signed in unhappy paths](#form-filler-tries-to-save-their-form-signed-in-unhappy-paths)
  - [Form filler continue a saved form: happy path](#form-filler-continue-a-saved-form-happy-path)
  - [Form filler continue a saved form: unhappy path](#form-filler-continue-a-saved-form-unhappy-path)  
- [Research](#research)

___

## What

### As-is 

Currently form fillers have 20 hours to complete a form with all relevant information. This 20 hours time limit is due to how long the service stores their inputs in session data. 

### To-be  

Form creators should have the option to allow their form fillers to be able to complete a form over a longer period of time. This might be due to: 
- asking for complex information
- requiring different pieces of documentation identification codes, or copies
- a form being a part of a longer process that happens over a longer period of time, such as applications that require different licences or certain gates to be passed

Form fillers should be able to complete a form in a timely manner that works for them. A form filler might have started a form and then been asked for a piece of information or supporting evidence that they don’t currently have to hand. They should therefore be able to save and return to the form at a later date on a different device, if required.  

___   

## Key decisions 

There were several decisions made by the team that were either to allow earlier release or based on departmental goals. These include but are not limited to: 
- we prioritised using GOV.UK One Login as our authentication solution for form fillers returning to a form, this associates a single form save with a persons One Login
- we will only allow one in progress form submission to be ‘saved’ per individual form. A form filler can only save a form they are filling in once, meaning agent form fillers won’t be able to use the functionality to start multiple forms and return to them later for each client or application.
- emails sent to form fillers will contain a link to return to the form, but they will still need to sign in to GOV.UK One Login to continue their form. We are not sending unique links
- saved forms will only be saved for 30 days, unless the form filler re-saves their form where the count is reset. This means a form could be in progress for an indeterminate amount of time, unless that form is archived or deleted. 
- form creators have control to turn the feature on when creating a new form or editing a draft form. They will not be able to turn the feature off at a later date. This is due to technical complexity of trying to rollback the feature where users might have already saved a form in progress and how we should handle this.
- there is no easy way for form creators to test the save and return journey without creating a real GOV.UK One Login and using that to test the form fillers journey. We do not currently know of a workaround or solution to help make this easier
- form creators will not be shown the number of ‘saved’ in progress forms as part of the metrics in our first release
- form creators will not be shown where form fillers are most likely to use the ‘saved and exit’ button in their form to help them better understand how their form is working 

### Decisions revisited and revised by the team  

- a form filler can no longer have a saved form if that form has since been archived. This was seen as likely to cause issues for both form fillers who might be wasting their time and form processors who have to deal with unexpected submissions or contacts 
- we will implement an ‘in progress’ check your answers page where a form filler returns to their form they can see what questions they have answered so far before continuing through the form

___   

## Admin designs and implementation: Form creator journey  

### ‘Create a form’ task list page - showing the new optional task 

<img alt="Admin: create a form new optional task. Screenshot" src="screenshots-v1/2026-11-30-admin-create-form-task-list.png" width="500">

**Description of the create a form task list screenshot:**  

The screenshot shows the ‘Create a form’ screen with the list of tasks that can be completed when making a form. 

A new ‘optional’ task has been added to the ‘Optional tasks’ section under section ‘1. Create your form’. The new task link reads: 

> Give people the option to save their progress and return later

This link is followed by the grey background ‘Optional’ tag. 


#### Success banner - save and return option has been turned on   

<img alt="Admin banner: people will have the option to save their progress and return later. Screenshot" src="screenshots-v1/2026-11-30-admin-create-form-success-activated-save-and-return.png" width="500">

This green success banner appears when the form creator has turned on save and return and pressed the save and continue button. It appears on the task list: 

> **Success**
> 
> People will have the option to save their progress and return later  



### ‘Create a form’ task list page - showing additional content where save and return task is marked complete 

<img alt="Admin: create a form new optional task with completed content. Screenshot" src="screenshots-v1/2026-11-30-admin-create-form-task-list-options.png" width="500">

**Description of the task content change:**  

This screenshot shows the ‘Optional tasks’ section with the new save and return task marked as ‘Completed’. The task link now has content below reading: 

> You cannot turn this off after you’ve made the form live

We wanted this content to show only when save and return has been turned on for a form, as it conveys some important information about the limitation of what can be done with this feature after it is turned on for the form. The content is also shown on the screen to turn the feature on, but we wanted to highlight it on the task list too to draw attention to it without form creators editing later needing to go into the page before realising it cannot be turned off.  

### ‘Give people the option to save their progress and return later’ page 

<img alt="Admin: give people the option to save their progress activation page. Screenshot" src="screenshots-v1/2026-11-30-admin-give-option-save-and-return.png" width="500">

**Description of the new task page screenshot:**  

This page has guidance for form creators to help them decide if they should use ‘save and return’ for their form. It includes detail about what the feature does, how it will work for form fillers and what the current limitations are and why they might not want to use it.  

The guidance says:  

> You can add a ‘Save and exit’ link to each question page, except pages at the start and end of the form.
> 
> **How it works for people filling in your form**
> 
> People need to sign in with GOV.UK One Login to save their progress. This makes sure that only the person who saved the answers can get back to them. If they do not have a GOV.UK One Login, they’ll be asked to create one when they select ‘Save and exit’. 
> 
> We then email them a link so they can continue filling in the form later. When they return, they can either continue where they left off or start again.
> 
> If they do not return, we will delete their saved progress after 30 days. 
> 
> See what signing in with GOV.UK One Login looks like (opens in a new tab)

This link will take form creators to the GOV.UK One Login documentation site so they can read and see the high level journey their form fillers will take when saving or returning to a saved form.  

The page continues: 

> **If you change or archive your form**
> 
> If you make changes to your form, people will go back to the start of the form when they return. They’ll need to answer any new questions, and any where you’ve changed the question type.
> 
> If you archive your form, people will lose any answers they've saved. 
> 
> **When you might not want to use this**
> 
> It might not work well if people fill in your form on behalf of someone else, for example as a representative or as part of their job. This is because:
> 
> - people can only save one set of answers for each form at a time, so they could mix up different people's answers
> - saved answers are linked to their own GOV.UK One Login, which may use a personal email address, so they could keep access to someone else's information for up to 30 days

Below the guidance content is a question for the form creator to turn the feature on. 

> Do you want to give people the option to save their progress?

It has some hint text adding additional limitations. 

> You cannot turn this off after you’ve made the form live

To keep in line with other optional features similar within the platforms form creation journey we have used a checkbox component to turn the feature on or off. The checkbox says: 

> Give people the option to save their progress and return later



#### ‘Give people the option to save their progress and return later’ question - option selected and disabled   

<img alt="Admin: give people the option to save their progress activated and disabled. Screenshot" src="screenshots-v1/2026-11-30-admin-give-option-save-and-return-disabled.png" width="500">

**Description of the task option screenshot:**  

The pages action question, “Do you want to give people the option to save their progress?”, is still visible but since the feature has been turned on and the form made live the checkbox, “Give people the option to save their progress and return later”, is now disabled. Making the box outline, checkmark and text grey to indicate that it is disabled and no longer interactive. 

The team chose to remove the ability to turn the save and return feature off for MVP to simplify the development and allow the feature to be released quicker. It especially made sense to do this first as there were still a few outstanding questions around how implementation and journeys would work.  


___  

## Runner designs and implementation: Form filler journeys  

### Form filler saves their form: happy path Form  

#### ‘Do you want to start a new form?’

<img alt="Runner: do you want to start a new form. Screenshot" src="screenshots-v1/2026-11-30-runner-start-a-new-form.png" width="500">

**Description of the new first form question screenshot:**  

When ‘save and return’ has been activated on a form any form filler who comes to start it will now be presented with this new question screen. It reads:  

> **Do you want to start a new form?**
>
> Option 1: Yes, start a new form
> Option 2: No, continue filling in a saved form
> Option 2 radio hint: You’ll need to sign in to your GOV.UK One Login

This is followed by the green ‘continue’ button.  

If the form filler is returning to a previously saved form via the link in the email they will not be shown this question screen, as we can make the assumption that they are trying to continue an existing save.  


#### Example of a question page in a form with ‘save and return’ enabled  

<img alt="Runner: example form question with save and exit button. Screenshot" src="screenshots-v1/2026-11-30-runner-question-page-example.png" width="500">

**Description of a question page screenshot:**  

This is an example of what the question screens within the form will look like to form fillers. This example is a ‘What is your name?’ question with single line of text input above the usual green ‘continue’ button. To the right of the green button is a new ‘save and exit’ button that would only appear if ‘save and ’ is activated on this form.  



#### ‘Use GOV.UK One Login to save your progress’  

<img alt="Runner: use GOV.UK One Login to save your progress. Screenshot" src="screenshots-v1/2026-11-30-runner-signin-to-OL-we-use-OL.png" width="500">

**Description of use One Login to save your progress page screenshot:**  

This screen helps explain to form fillers what will happen if they continue to save their form, and how we use GOV.UK One Login in order to make this function work. It reads: 

> **Use GOV.UK One Login to save your progress**
>
> We’ll email you a link so you can continue filling in the form when you’re ready.
> 
> We’ll send it to the email address you use to sign in with GOV.UK One Login.
> 
> We’ll delete your saved form after 30 days.

It ends with a green ‘continue to GOV.UK One Login’ button. Once the form filler continues they are taken through the GOV.UK One Login creation or sign in journey, depending on their choice. This part of the journey sits outside of GOV.UK Forms, handing them form filler out and back between the two platforms.  


#### ‘Your progress has been saved’  

<img alt="Runner: your progress has been saved. Screenshot" src="screenshots-v1/2026-11-30-runner-form-has-been-saved.png" width="500">

**Description of your progress has been saved page screenshot:**  

After a form filler has signed in to their GOV.UK One Login they are returned to this screen where we are able to confirm that the save was successful. It provides some additional information about how long we will keep their saved form data and gives them the opportunity to continue their form again from here or sign out of their One Login.  

The pages header now shows the ‘GOV.UK One Login’ link and ‘sign out’ option in the blue GOV.UK header noting that the form filler is signed in and can use this to sign out if required. The screen reads: 

> **Your progress has been saved**
>
> We’ve sent a link to [email@domain.com] so you can continue filling in the form when you are ready. This is the email address you use to sign in with GOV.UK One Login.
> 
> We’ll delete your saved form on [deletion date].

It has a green button, ‘Continue filling the form’, to allow the form filler to continue their form from the next unanswered question. 

Beneath is a grey button, ‘Sign out of GOV.UK One Login’, that lets them sign out of GOV.UK One Login if they still want to exit their current session of the form knowing that they can return to complete it later via the email link.  


#### ‘Your progress has been saved’ email   

<img alt="Runner: your progress has been saved email. Screenshot" src="screenshots-v1/2026-11-30-email.png" width="500">

**Description of your progress has been saved email screenshot:**  

This is the email that form fillers receive once they have saved a form. The subject line reads: 

> [Form name]: your progress has been saved

The body contains similar information to the ‘your progress has been saved’ screen. 

> You saved your progress for the form: [form name] 
> 
> Use this link to continue filling in the form: 
> [spell out url in full]
> 
> You’ll need to sign in with GOV.UK One Login.
> 
> We’ll delete your saved form on [deletion date].
> 
> > You cannot reply to this email. Use the contact details below if you need help with your form.
>
> **Contact details**  
> [forms contact details] 

The link in the body will take the form filler back to the form they saved and take them directly to the GOV.UK One Login journey to sign them back in before being able to continue.  


### Form filler saves their form: signed in path  

#### ‘Use GOV.UK One Login to save your progress’ - already signed in to One Login

<img alt="Runner: use current GOV.UK One Login to save your progress. Screenshot" src="screenshots-v1/2026-11-30-runner-use-current-OL-to-save.png" width="500">

**Description of using current signed in to GOV.UK One Login to save progress screenshot:**  

This screen is the alternative version of where we tell form fillers what will happen if they continue to save their form, and how we use GOV.UK One Login in order to make this function work. This version shows that the form filler is already signed in to GOV.UK One Login, playing back the email associated and asks them if they want to use it to save their form. It reads: 

> **Use GOV.UK One Login to save your progress**
>
> We’ll email you a link so you can continue filling in the form when you’re ready.
> 
> We’ll send it to the email address you use to sign in with GOV.UK One Login: example.name@gmail.com.
> 
> We’ll delete your saved form after 30 days.

Next is the pages question: 

> **Do you want to continue with this GOV.UK One Login?**
>
> Option 1: Yes
> Option 2: No, sign out and use a different GOV.UK One Login
> Option 2 radio hint: You can sign in again without losing your answers

It ends with a green ‘continue to GOV.UK One Login’ button. The options either continue to saving the form or sign the user out before taking them to the next ‘sign in to a different GOV.UK One Login’.  


#### ‘Sign in to a different GOV.UK One Login’ - you have been signed out

<img alt="Runner: sign in to a different GOV.UK One Login. Screenshot" src="screenshots-v1/2026-11-30-runner-signin-to-different-OL-signed-out.png" width="500">

**Description of sign in to a different GOV.UK One Login screenshot:**  

This screen shows that the form filler has chosen to sign in to a different GOV.UK One Login and has signed them out of the previous One Login in between screens. There is a green success banner at the top of the page: 

> **Success**
>
> You have been signed out

This is followed by a similar sign in screen informing form fillers of how we use their One Login to send the email and how long we store their data. The page reads: 

> **Sign in to a different GOV.UK One Login**
>
> We’ll email you a link so you can continue filling in the form when you're ready.
> 
> We’ll send it to the email address you use to sign in with GOV.UK One Login.
> 
> We’ll delete your saved form after 30 days.

It ends with a green ‘continue’ button that takes the form filler into the GOV.UK One Login flow before returning them to GOV.UK Forms.  


### Form filler tries to save their form: signed in unhappy paths

#### ‘You already have a saved version of this form’  

<img alt="Runner: you already have a saved version of this form. Screenshot" src="screenshots-v1/2026-11-30-runner-existing-saved-form.png" width="500">

**Description of you already have a saved version of this form screenshot:**  

This screen is what form fillers will see if they try to save a form that they already have an existing version of. This is required as in the first release we will only be able to support one form save per form per GOV.UK One Login. It acts as a check to make sure the form filler is aware and has the option to decide what they want to do. It reads: 

> **You already have a saved version of this form**
>
> You last saved this form at 12:32pm on 6 May 2026.

And has the confirmation question with two radio options: 

> Do you want to replace the saved version?
>
> Option 1: Yes, replace the saved version
> Option 2: No, return to the form without saving

It ends with a green ‘continue’ button. If the form filler chooses to replace the saved version they are taken to the successful saved screen and will receive a new email. If they choose to not replace it they will be taken back into the form to the next unanswered question.  


#### ‘You have made changes since you last saved this form’ - sign out via One Login header link

<img alt="Runner: you have made changes since you last saved this form. Screenshot" src="screenshots-v1/2026-11-30-runner-changes-since-last-save.png" width="500">

**Description of you have made changes since you last saved this form screenshot:**  

This screen appears when a form filler tries to sign out of GOV.UK One Login using the ‘sign out’ link in the GOV.UK header and they have answered more questions since the last time the form was saved. We want to make sure that form fillers are aware of what the action of signing out means in terms of the form itself, and that they will lose the newly answered questions if they choose not to save it. 

The page plays back the last time the form was saved with a question to confirm the intended outcome. It reads: 

> **You have made changes since you last saved this form**
>
> You last saved this form at 12:32pm on 6 May 2026.

The confirmation question has three options for the form filler to choose from, it reads: 

> **Do you want to replace the saved version?**
>
> Option 1: Yes, replace the saved version
> Option 2: No, sign out without saving
> separator: or
> Option 3: Continue filling in the form

It ends with a green ‘continue’ button. 

If they select to replace the saved version they are taken to the form saved confirmation screen with the option to sign out of GOV.UK One Login from there.  
If the choose to continue signing out without saving they are then taken to the GOV.UK One Login sign out journey, and end screen.  
If they choose to continue filling the form they are taken back to the next unanswered question.  


### Form filler continue a saved form: happy path  

#### ‘Sign in to your GOV.UK One Login’  

<img alt="Runner: sign in to your GOV.UK One Login. Screenshot" src="screenshots-v1/2026-11-30-runner-signin-to-OL-return.png" width="500">

**Description of sign in to your GOV.UK One Login screenshot:**  

This screen is the initial sign in page when a form filler either chooses to continue a saved form from the first page or uses the link from the email sent to them. It is used to help set the scene and trigger events for GOV.UK One Login to start a session within the GOV.UK Forms platform. It reads: 

> **Sign in to your GOV.UK One Login**
>
> We use GOV.UK One Login to keep your information secure.
>
> Sign in to your GOV.UK One Login to continue filling in your saved form.

It ends with a green ‘continue to GOV.UK One Login’ button. Once pressed they are then taken to the GOV.UK One Login flow before being returned to their saved GOV.UK Forms form.  


#### ‘Your form has been submitted’ - saved from completed and submitted   

<img alt="Runner: your form has been submitted. Screenshot" src="screenshots-v1/2026-11-30-runner-confirmation-example.png" width="500">

**Description of your form has been submitted screenshot:**  

This is an example of a confirmation screen after the form filler has gone on to complete their previously saved form. They are currently signed in to GOV.UK One Login here, as can be seen by the GOV.UK One Login link and sign out in the GOV.UK header.  

The page shows a standard confirmation screen with the green box and h1 content, “Your form has been submitted”, and reference number content, “Your form reference number is: HF74KGTH”. 

The page then shows the forms ‘what happens next’ content added before finishing with a new grey ‘sign out of GOV.UK One Login’ button that triggers a hand over to One Login to sign the user out before showing them the One Login standard signed out screen.  


### Form filler continue a saved form: unhappy path  

#### ‘We could not find your saved form’  

<img alt="Runner: we could not find your saved form. Screenshot" src="screenshots-v1/2026-11-30-runner-could-not-find-saved-form.png" width="500">

**Description of we could not find your saved form screenshot:**  

This screen shows what form fillers will see if GOV.UK Forms was unable to find a saved version of the current form saved against the current GOV.UK One Login signed in. It explains a few reasons that they might be seeing this screen, playing back the currently signed in email with a question to choose how they want to proceed. The page reads: 

> **We could not find your saved form**
>
> This could be because: 
> 
> - you saved your progress using a different GOV.UK One Login
> - it has been more than 30 days since you saved the form
> - you did not save your progress for this form
> 
> You’re signed into GOV.UK One Login with the email address example.name@gmail.com.

The question ends the page with two options for the form filler to select from. 

> **Do you want to start a new form?**
>
> Option 1: Yes, start a new form
> Option 2: No, sign in with a different GOV.UK One Login

With the first option returning them to the start of the form, keeping them signed in.   
The second option will redirect them to the ‘sign in to your GOV.UK One Login’ screen, signing them out in the background, in order to sign in to another GOV.UK One Login. 

This question is followed by a green ‘continue’ button.   


#### ‘Sign in to your GOV.UK One Login’ - you have been signed out    

<img alt="Runner: sign in to your GOV.UK One Login. Screenshot" src="screenshots-v1/2026-11-30-runner-signin-to-OL-signed-out.png" width="500">

**Description of sign in to your GOV.UK One Login screenshot:**  

This is an alternative version of the ‘sign in to your GOV.UK One Login’ screen. With the same content over all, but because they have been signed out in the background the pagee now shows a green success banner at the top of the screen. It reads: 

> **Success**
>
> You have been signed out 

___   

## Research      

[Research findings and testing](../../../research/2026-09-08-save-and0return-interviews.md)

___  

[Back to the top](#save-and-return)
