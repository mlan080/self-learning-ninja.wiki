Has no DB. Data lives in respository so must choose which pages to access to make a change. 

Upload to google stoarge with output as static files
Compared to columbus which generates an image, push to docker hub then output is is docker images

## How to loop through to produce 3 tables with different content? 
1. Create an array (category) and put elements inside with - 
eg. 'top-sales' with element 'sale'
2. Go to the specified layout page and create a for loop iterating through each element and returning the componenets with the parameters (props) inside each element. 
3. Parameters (props) are assigned in the layouts-component page so you can add properties there. These properties must be the consistent with the md file as the md file needs the right template to render pages into HTML format. 