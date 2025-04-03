# Coding contract

## Our GitHub strategy
**How do we handle branches?**\
We create seperate branches per feature, once we start to work on one of these features we deploy a new seperate branch for this feature with a specification for back-end or front-end.

**How de we handle pull-requests?**\
Be specific (always use a title and give a description) and ask questions if something is not clear, do not just do something.
Language does not matter do what feels good for you (if you do have a preference notify your team).

**How do we handle pull-review?**\
Front-enders review eachothers requests vice versa for the back-enders. For big features/commits to the main every teammember reviews the work. 

**When, how, how often do we merge, and solve merge conflicts?**\
When conflicts appear message your co-coder to make an appointment to review the code together (mostly after classes, if it is urgent call). <ins>Never solve a merge conflict on your own! Always do this with two or more teammembers.</ins> 

**Pushing to main/dev main?**\
Once a week we check this. But push to "dev main" once you finish a feature (without errors) so your teammates are always up to date. As soon as possible test this feature with a teammate to push it to the main branch asap.

**How will we use issues and project board?**\
We will use it to keep everything organized and straight to the point. If you assign something relativly important/big send a message in our Whatsapp chat and @the teammember. Once you discover a bug or something that needs fixing, mark it as an issue, if you are able to fix it within 5 minutes do this straight away to avoid a super duper big to-do list. If you will not assign yourself to the bug notify the person before just assigning the task to them without any context.

## Coding Standards

### General

**Viewwidth**\
Phone: 1546 x 423 pixels

Big components get a title. (block of three "slash-lines")
Use smaller titles within these components (one "slash-line")
Always describe what the code segment does <ins>above</ins> the codelines. (Do this often!)
If necessary give an explanation of one line of code <ins>after</ins> the line of code.

**Names**\
Use <ins>camelCase</ins> do not use - (kebab-case).

**Quotationmarks**
Use double qoutations ".

### HTML/EJS

**Script**\
Below the footer with a defer.

**Semantic elements**\
Use non-semantic elements as few as possible.

**Partials**\
Use partials for the set-up.
- Header
- Footer
- Navigation bar

### CSS

**Root**\
Work with root as much as possible.
- colors
- fonts
- 

**Selectors**\
Use classes and id's (no nth-of-type as this is impractical when you change elements in the HTML).

**Nesting**\
Nest within the selector using && .
Example: see provided document.

**Units for sizing**\
Use rem (Absolutely do not use px!).
Use view-width, vw (no percentage %).

         

### JavaScript

**Use:**\
- semicolons
- double quotation marks (") at all times, (exceptions possible if necessary)

**Order of server**\
- Setup
- Session
- Routes
- Basic functions
- Bigger functions