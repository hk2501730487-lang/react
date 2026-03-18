Q. What is React?
ANS. React is a declarative, efficient, and flexible JavaScript library for building user interfaces. It lets you compose complex UIs from small and isolated pieces of code called “components”.

Q. Who made React?#
ANS. React was created by Jordan Walke, a software engineer at Facebook

Q. What is Babel?#
ANS. Babel is a JavaScript compiler that converts modern JavaScript code into older, browser-compatible JavaScript.

Q.How does Babel convert HTML code in React into valid code?#
ANS. 1.Babel reads the file and builds an Abstract Syntax Tree (AST)
2.Using a React plugin, Babel replaces JSX with function calls.

Q. What is ReactDOM used for? Write an example.#
ANS. ReactDOM is the library that lets React interact with the real browser DOM.for ex:-

     import React from 'react';
     import ReactDOM from 'react-dom';
     import './index.css';
Q. What packages do you need to import to work with React?
ANS. REACT AND REACTDOM

Q. How do you add React to a web application?
ANS. Install latest node.js version
     use this command to intall t in browser "npx create-react-app my-app"

Q. What is React.createElement?
ANS. Most React developers use a special syntax called “JSX” which makes these structures easier to write. The <div /> syntax is transformed at build time to React.createElement('div').

Q. What are the three properties that createElement accepts?#
ANS. type prop and children

Q. What is the meaning of render and root?#
ANS. Root is the main container where the entire React application is displayed.
