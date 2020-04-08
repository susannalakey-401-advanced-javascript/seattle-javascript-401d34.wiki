#### What are the differences between Create-React-App, Gatsby, and Next.js?
##### Create-React-App
* Very simple
* Generates HTML code that is needed to render on the client side
* Pros
  - Very simple to create
* Cons
  - Lacks SEO.  This is because to view the stie the JavaScript files must be executed

##### Next.js
* Similar to CRA, but it supports server-side rendering
* The necessary HTML is generated from the server, based on the URL
* Pros:
  - Good for SEO because everything is generate from the server

##### Gatsby
* Static site generator
* It builds the HTML code during the build by fetching data from APIs, markdown files, or anything else
* Pros
  - Good for static content
* Cons
  - Not good if you have a lot of content.  It will take too much time to build the site if there's too much content

Source: https://coffeencoding.com/cra-vs-next-js-vs-gatsby/
https://blog.jakoblind.no/gatsby-vs-next/