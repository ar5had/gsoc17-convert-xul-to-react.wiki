# Welcome!

## Introduction
This project is supposed to start the modernisation of Thunderbird. Thunderbird has been using XUL(pronounced ZOOL commonly) for it UI, which is an old technology that was able to make UI rapidly. But now modern libraries and frameworks like React, Vue, Web Components etc. can be used to make such UI even faster. Firefox which is internally used by Thunderbird was also using XUL but it has started to migrate to HTML. Since Firefox and Thunderbird team are separate, Thunderbird has been lagging on technology modernization. 

The goal of this project is to convert [lightning(calendar add-on for TB)](https://www.mozilla.org/en-US/projects/calendar/) dialogs into **equivalent React Components**. For more project info, check my [proposal](https://github.com/arshdkhn1/mozilla-lightning-gsoc-notes/blob/master/LightningProjectProposal-ConvertXULtoHTML.pdf).

## Why Lightning?
Lightning is a pretty small project in comparison to whole Thunderbird. If we are able to convert it then it can be used as a guide path for converting the rest of Thunderbird.

## Why React?
Project mentor [Philipp Kewisch](https://wiki.mozilla.org/Philipp_Kewisch) first choice was Web Components but due to its unavailability in Mozilla Platform, we decided to go for React. React.js is very good for making reusable web components and it is quite efficient as well.

## Project Restrictions
TB has not been using Babel or other modern build tools for providing modern features to project so we can only use JS features that are supported by Firefox Browser. JSX, file imports, and bundling are not supported at the moment, although one can compile code using JSX and other features into vanilla js files and then use it in Thunderbird. **We are planning to add some modern build process very soon to support all these features.** 

## Getting Started with project
Please check out [README.md](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/blob/master/README.md) and feel free to open an issue if you get stuck. 

## React dialogs
Most of the documentation is in form of inline comments in code files. Below are some pages which give an abstract overview of dialogs converted so far.
1. [Calendar Properties Dialog](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/wiki/Calendar-Properties-Dialog)
2. [Print Dialog](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/wiki/Print-Dialog)
3. [Calendar Alarm Dialog](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/wiki/Calendar-Alarm-Dialog)
4. [Event Dialog](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/wiki/Event-Dialog)
5. [Task Dialog](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/wiki/Task-Dialog)

## CSS Themes
For CSS, we have divided the css difference into respective [OS/Platform folder](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/tree/master/src/themes). Most of the CSS code might be same as CSS files that are already present in Thunderbird project but due to differences between HTML and XUL, it was necessary to create a separate theme structure. 

Some XUL tags aren't supported in html5 and html5 also supports attribute minimization which sometimes results in some drastic style changes with older styles. [Firefox Toolkit themes](https://dxr.mozilla.org/comm-central/source/mozilla/toolkit/themes) is the source dir for all the toolkit browser styles and [Calendar CSS](https://dxr.mozilla.org/comm-central/source/calendar/lightning/themes) is specifically related to lightning skins. 

## React Components
Components that lie in this [global](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/tree/master/src/global) folder are the components that can be used in any dialogs. They are globally reusable. But the components that lie in respective dialog folder in [pages](https://github.com/arshdkhn1/gsoc17-convert-xul-to-html/tree/master/src/pages) are only dialog specific component. The difference between component in **container** and **component** folder is that former uses redux state while later are just presentational components.

## Contact me
**Arshad Khan**

![Arshad](http://iamarshad.com/images/asd_small.gif)

[Site](http://iamarshad.com) | [Github](https://github.com/arshdkhn1) | [Facebook](https://facebook.com/arshdkhn1) | [Twitter](https://twitter.com/arshdkhn1) | [LinkedIn](https://www.linkedin.com/in/arshdkhn1/) | [Medium](https://medium.com/@arshdkhn1) | [E-Mail](mailto:arshdkhn1@gmail.com)

 
