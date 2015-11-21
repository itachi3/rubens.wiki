Welcome to the rubens Api ! 
Rubens is a standalone image processing service. Which uploads, process and retrieves images. 

#Upload
Currently rubens provides upload service for images and converts it into dimensions as per config (ref config.json). 

###Request 
Method : POST

URI : 1/{imageKey}/image

Request body : image 

###Response

**400** (Invalid header passed), **411**, **415** 

**201** 
```json
{
"fileURL":"https://s3.amazonaws.com/url_path_to_image"
}
```

#Download
Takes in imageKey (mandatory) returns all the image location uploaded for it

###Request 
Method : GET

URI : 1/imageUrls?key={imageKey}

###Response

**400** (Invalid header passed)

**200** 
```json
{
"fileURL":[
   "https://s3.amazonaws.com/url_path_to_image1",
   "https://s3.amazonaws.com/url_path_to_image2",
   "etc"
   ]
}
```

#Delete
Given a imageKey deletes all the corresponding objects in s3.

###Request 
Method : DELETE

URI : 1/image?key={imageKey}

###Response

**400** (Invalid header passed), **404**

**200** Deleted