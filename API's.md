Welcome to the rubens Api ! 
Rubens is a standalone image processing service. Which uploads, process and retrieves images. 

##Request Headers
X-User-Agent : "agent-php" //Indicator of who is requesting for service

#Upload
Currently rubens provides upload service for images and converts it into dimensions as per config bucket choosen 

###Request 
Method : POST

URI : v1.0/image

Request body :  

```json
{
  "filePath": "<path to file> eg: <agentId>/property",
  "config": {
    "bucket": "HD", 
    "convertTo": "jpeg"
  }
}
```
###Response

**400** (Invalid header passed), **411**, **415** 

**201** 
```json
{
  "imageURL": "https://s3.amazonaws.com/image.agentdesks.com/user/val/1449214747.jpeg",
  "dynamicImageURL": "https://s3.amazonaws.com/image.agentdesks.com/user/val/1449214747_{width}x{height}.jpeg"
}
```

#Download
Takes in userId (mandatory) and propertyId(optional) params and returns all the image location uploaded for it

###Request 
Method : GET

URI : v1.0/imageUrls?key={file-path}

###Response

**400** (Invalid header passed)

**200** 
```json
{
"dynamicImageUrl":[
   "https://s3.amazonaws.com/url_path_to_image1",
   "https://s3.amazonaws.com/url_path_to_image2",
   "etc"
   ]
}
```

#Delete
Given an object link or prefix deletes the all the corresponding objects in s3.

###Request 
Method : DELETE

URI : v1.0/image?key={filename} or v1.0/image?pathKey={prefix_path}

###Response

**400** (Invalid header passed), **404**

**200** Deleted