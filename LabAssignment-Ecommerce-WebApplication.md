# CSEE5590/CS5590 APS
#Programing for Web/Cloud/Mobile Applications Lab

# Lab Assignment-I

# E-COMMERCE WEB APPLICATION


# SAICHARAN KOTTAPALLI
# Class ID:12            













# Introduction
	 E-commerce web application is an online platform to buy and sell goods or services by various sellers through an online platform. The customers of the website can browse through the ecommerce web application and buy the required services by paying online.
Amazon is a well-known ecommerce application in a large scale.
Objective
	Create a Web application with a home page, login and guest user, products and product details page, with orders that have been made recently. All these webpages are static pages with a little use of dynamic functionality.
Description of Work
	I have started the application with index.html page where a carousel is used to show the various insights of the app. Since the navigation header should be appeared in every other html page of the html, I have separately taken the navigation header and included a jquery script to call it in a <div> element. The login details of a specified user is taken and validation is done accordingly. The product details are shown in a row wise pattern with three columns of the product details and the responsiveness of the application is attained using the bootstrap framework.
I have used these below technologies for the design.
•	HTML5
•	JavaScript
•	CSS
•	Bootstrap
•	Jquery
# Application Contents
The multilevel responsive webpage contains the home page, individual pages for categories in men’s &women’s apparel and accessories, the previous orders are represented in orders section found in the navigation header.



The index.html of the shopZone application below:
 
		
The Guest user, Login, drop down for men’s and women’s wear and accessories, My Orders are visible in above picture.



The corresponding code for above is mentioned below:
 

	The consumer can sign-in the by clicking the login button, which is at right top.

 

The above login page is designed using the following code:
 


	The E-commerce starts the session after giving the credentials:


 





The code which implemented the initiation of session is designed in JavaScript, which is at below: 

 















The Men’s dresses can be viewed in separate page, is navigated by clicking one of the options in Men’s drop down.

 















The Men’s wear webpage is designed using the following code:

 










The previously made orders are seen in My Orders page.

 






My Orders page is developed as follows:

 

The E-commerce multi webpage application designed is Responsive web application. Responsive web page aligns its contents to the device width as the screen size is varied.
    







# Conclusion
	
The E-commerce web application developed is having multiple pages for login user, Men’s & Women’s apparel and accessories pages. As the project is meant to understand the basic concepts of HTML, CSS, Bootstrap, Javascript, only static web pages are created. There is a lot of room for development when there is concept of database. The login data can be stored and retrieved from the databases of the logged in and sign up users in the real time. Further improvement can be done to make a full fledge dynamic application that can render product details, placing orders.
