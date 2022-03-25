Technologies used:

considering security demands of the consumer it was decided to develop 
the application with NodeJS.

Benefits of sing NodeJS:
- generate dynamic page content
- create, open, read, write, delete, and close files on the server
- collect form data
- add, delete, modify data in your database
- files contain tasks that will be executed on certain events
Also, typical event is someone trying to access a port on the server
Node.js files must be initiated on the server before having any effect
Node.js files have extension ".js"

The front-end has been done using EJS.
There are three EJS files - form, header and nav.

Header - is the file, where located all code, that is usually done for Head and Header HTML parts.
The "main" file is similar to the body and footer chapters of the html code, except header.
Header and nav are linked to main using code below at the top of main file:
<%- include('header'); -%>
<%- include('nav'); -%>

So, main file is a mix of HTML and EJS codes, the example of connection to index.js file to output message:
<%
if (typeof(errors) != 'undefined')
{
  for (let error of errors)
  {
%>
<p class='errors'> <%= error.msg %> </p> 

Nav - the same as it is used to html.

The programming language is NodeJS, it is in the page index.js, and the code is different from JavaScript.
It can be seen even on the beginning of the file, as Node frameworks must be connected by the special code.
The same for the Express framework. This is code of the links:

const express = require ('express');
const path = require ('path');

const {check, validationResult} = require('express-validator');
const { RSA_PSS_SALTLEN_DIGEST } = require('constants');

var MySite=express();
MySite.use(express.urlencoded({extended:true}));

MySite.set('views', path.join(__dirname, 'views'));
MySite.use(express.static(__dirname + '/public'));
MySite.set('view engine','ejs');
