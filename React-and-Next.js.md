
# This is the personal experience of learning React and Next.JS

I’M LEARNING REACT AND NEXT.JS FOR THE FIRST TIME. MY WORDS WILL BE IN ALL CAPS. I’M SCREAMING IN ENTHUSIASM AND ENERGY FOR LEARNING THIS NEW PLATFORM.

Next.js is an open-source web development framework created by the private company Vercel providing React-based web applications with server-side rendering and static rendering. 

SO FAR, IT’S CATCHY.

https://github.com/vercel/next.js/tree/canary

I’M GETTING CONNECTED WITH EXTRA SUPPORT AND RESOURCES FROM THE GET GO, LIKE THE GITHUB AND THE DISCORD CHAT


LET’S KEEP MOVING FORWARD, AND THEN I CAME ACROSS THIS PAGE

STARTING CHAPTER 1

[Building blocks of a web application](https://nextjs.org/#building-blocks-of-a-web-application)
There are a few things you need to consider when building modern applications. Such as:
User Interface - how users will consume and interact with your application.
Routing - how users navigate between different parts of your application.
Data Fetching - where your data lives and how to get it.
Rendering - when and where you render static or dynamic content.
Integrations - what third-party services you use (for CMS, auth, payments, etc.) and how you connect to them.
Infrastructure - where you deploy, store, and run your application code (serverless, CDN, edge, etc.).
Performance - how to optimize your application for end-users.
Scalability - how your application adapts as your team, data, and traffic grow.
Developer Experience - your team's experience building and maintaining your application.

For each part of your application, you will need to decide whether you will build a solution yourself or use other tools, such as packages, libraries, and frameworks.

OMG THIS IS AMAZING. THIS IS LIKE THE BEST CYOA STORY. WORDPRESS WOULD NEVER.

[React](https://react.dev/) is a JavaScript library for building interactive user interfaces.

OK THIS IS GOOD. IT’S TELLING ME IT WILL TAKE TIME. IT’S ALWAYS BUGGED ME HOW WORDPRESS ENTHUSIASTS WILL SAY THAT WORDPRESS IS A ONE-CLICK INSTALL AND IT IS CLEARLY NOT. I LIKE THE HONESTY SO FAR. I KNOW IT WILL TAKE TIME. I’M IN IT. LET’S GO.

Next.js is a React framework that gives you building blocks to create web applications.

ALRIGHT, LET’S GO.

Chapter 2 Rendering User Interfaces (UI)

Diagram of Document Object Model (DOM).

BEEN DOING THIS IN MY SLEEP SINCE 2005-ERA MYSPACE, NOT TO SHOW MY AGE, BUT JUST SAYING I’M STILL WITH YA.

The DOM is an object representation of the HTML elements. It acts as a bridge between your code and the user interface, and has a tree-like structure with parent and child relationships.

THE HTML, THE BODY, THE DIV - IT’S [ALL COMING BACK TO ME NOW](https://www.youtube.com/watch?v=j8fHNdrZTSI#ddg-play)

You can use DOM methods and JavaScript, to listen to user events and [manipulate the DOM](https://developer.mozilla.org/docs/Learn/JavaScript/Client-side_web_APIs/Manipulating_documents) by selecting, adding, updating, and deleting specific elements in the user interface. DOM manipulation allows you to not only target specific elements, but also change their style and content.
In the next section you'll learn how to use JavaScript and DOM methods.

OK OK, LET’S SEE, LET’S SEE. WELL, I PASSED THE FIRST QUIZ. LET’S KEEP GOING.

You've Completed Chapter 2
You should now understand the fundamentals of how UI is rendered on the browser.

HECK YEAH I DO.

Chapter 3
Updating UI with Javascript

WOOHOO

Open your code editor and create a new index.html file. Inside the HTML file, add the following code:

WAIT WHAT’S MY CODE EDITOR?? ATOM IS NO LONGER A THING. WHAT DO I DO?

_A code editor is a specialized text editor designed for writing and editing source code in programming languages. It typically includes features like syntax highlighting, auto-completion, and error detection to make coding easier and more efficient. (AI-assisted definition sourced from Wikipedia and Mozilla Founation)_

I MEAN, I CAN KEEP USING THE “TEXT EDITS” DOCUMENT. I CURRENTLY HAVE 3 TEXT EDITS DOCUMENTS OPEN THAT I HAVEN’T SAVED YET BECAUSE I DON’T KNOW IF THE CODE/TEXT IN THEM IS WORTH SOMETHING OR NOT. SO, OK, USE TEXTEDIT, GOT IT.

[follows steps]

OK, SO I DO NEED A NEW “CODE EDITOR.” LOOKING UP CODE EDITORS FOR NEXT NOW. THIS WILL BE A SLIGHT TANGENT. THAT’S OK. IT’S ALL ABOUT TROUBLESHOOTING.

https://medium.com/@Krishna_Rati/building-a-real-time-editor-in-next-js-with-mdxeditor-a-step-by-step-guide-32d3df9ec722

THIS IS A NICE EXPLAINER. THE USER HAS ONLY 3 FOLLOWERS WHICH TELLS ME THAT THEY KNOW WHAT THEY ARE TALKING ABOUT AND THIS IS A PASSION. THE LESS FOLLOWERS THE BETTER. 

https://mdxeditor.dev/

TRYING IT LIVE. THIS LOOKS GREAT. OPEN-SOURCED. GITHUB-CONNECTED. PERFECT.

To use MDXEditor in your project, install the @mdxeditor/editor NPM package in your React project:

JESUS FUCKING CHRIST WHAT. IT’S LIKE WHICH CAME FIRST, THE CHICKEN OR THE EGG? GOING BACK TO GOOGLE.

https://www.soubhagyajit.com/blogs/Top-6-Rich-Text-Editors-for-Next.js:-A-Comprehensive-Review

[Best Text Editors:](https://www.soubhagyajit.com/blogs/Top-6-Rich-Text-Editors-for-Next.js:-A-Comprehensive-Review/#best-text-editors)

[1. Jodit Rich Text Editor](https://www.soubhagyajit.com/blogs/Top-6-Rich-Text-Editors-for-Next.js:-A-Comprehensive-Review/#1-jodit-rich-text-editor)

[Jodit Editor](https://www.npmjs.com/package/jodit-react)
is a versatile and lightweight WYSIWYG (What You See Is What You Get) editor designed to simplify the process of content creation on the web. It provides users with an intuitive interface akin to a word processor, allowing them to generate rich text content without needing to write HTML or CSS code manually. Unlike other editor you don't have to install any custom plugin for additional features. Just write the custom configuration settings and you are good to go. It supports embedding, making tables , source code editing and a lot more.

PERFECT. LET’S GO.

Installation: npm install jodit-react --save

IN WHAT??? OK GOING TO THE DISCORD:

Hi there! Super basic question alert…. I'm learning Next.js for the first time. What "code editor" do you use?  I used to use Atom, but it's no longer available.

A USER IS ALREADY TYPING. YAY!

Hi [REDACTED].. I'm kapa.ai, your friendly support bot. I will try to answer your question by searching through the knowledge base. :wave:
----------------------
Great question! The most commonly recommended code editor for working with Next.js is Visual Studio Code (VS Code). Several official Next.js templates and guides specifically mention VS Code as a preferred editor, and it offers excellent support for JavaScript, TypeScript, and React out of the box. Additionally, there are useful extensions for formatting, MDX, and TypeScript that enhance the Next.js development experience [AgentGPT - AI Agents with Langchain & OpenAI](https://vercel.com/templates/next.js/agent-gpt) [Stablo Blog Installation](https://vercel.com/templates/next.js/stablo-blog).

If you’re just getting started, you can download VS Code here: [<https://code.visualstudio.com/download](https://code.visualstudio.com/download>).

Happy coding!
----------------------
Note: you can ask me a follow up question by @ mentioning me again

AH, WELL, IT WAS THE AI BOT. GOOD RESPONSE SO FAR. I’M GLAD I DON’T HAVE TO BUG THE SERIOUS WEB DEVELOPERS WITH A NOOB QUESTION. 

Downloading:  [<https://code.visualstudio.com/download](https://code.visualstudio.com/download>)

OK, WE ARE IN. IT LOOKS LIKE ATOM, WHICH IS GOOD.

“Use AI features with Copilot for free.” with a button to set up Copilot

NAH.

[goes through set-up steps]

IT LOOKS LIKE I NEED TO CREATE A SERVER. WHY NOT SAY THAT FROM THE BEGINNING, HELLO???