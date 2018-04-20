# Notes about Vilo3D ideas

## April 20, 2018

The following drawing presents ideas of modules/functionalities that we wish to have implemented in Vilo3D. 

![](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Design/images/20180414_Sandcastle.jpg)

### Presentation of the ideas
Each number stands for one functionality we plan to design.

 - 1 : User interface to allow a city knowledgeable person to upload an extended documents.
We propose two ways of uploading extended documents:
   -  1.1 bulk load : the user can import multiple files at once while uploading a csv file containing the links to the documents and the associated metadatas.
   -  1.2 single file upload: the user can upload hes file and enter its metadatas by filling up a html form 
The extended documents are stored on the RICT server.
The choice for the design has been made and approved and the implementation has started.

 - 2 : process to store extended documents on RICT server
The implementation is finished. The process runs on a python script server side.

 - 4 : tool to allow a city knowledgeable person to orient and place a picture in the scene
 - 5 : functionality that allows a city knowledgeable person to update / remove a previously imported document
 - 6 : "improved temporal slider" to travel in time and multiple scenarizations
 - 7 : a way of visualise images (billboard, 2D overlay ?)
