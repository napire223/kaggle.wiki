Welcome to the kaggle wiki!  
# Keyword Registration View                                                                                                                       
## Resister Keyword                                                                                                                               
Posts json data of a keyword for search engine to backend server.                                                                                 
* **URL**                                                                                                                                             
  /users/:id/keyword/resister                                                                                                                     
* **Method:**                                                                                                                                         
  "POST"                                                                                                                                            
* **Params**                                                                                                                                          
  **Required:**                                                                                                                                       
  "id=[integer]"                                                                                                                                    
  "keyword=[string]"                                                                                                                                
  **Optional:**                                                                                                                                       
  "related_word=[string]    "                                                                                                                       
* **Success Response:**                                                                                                                               
  * **Code:200** <br />                                                                                                                                    
    **Content:** "{success: "Your registration apply is performed."}"                                                                                   
* **Error Response:**                                                                                                                                 
  * **Code:** 404  NOT FOUND <br />                                                                                                                         
    **Content:** "{error: "User doesn't exist"}"                                                                                                        
  OR                                                                                                                                              
  * Code: 401 NOT ENOUGH INFO                                                                                                                     
    Content: {error: "Your application doesn't have enough params"}
