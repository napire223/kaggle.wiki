Welcome to the kaggle wiki!# KEYWORD RESISTRATION VIEW                                                                                                                       
## Resister Keyword                                                                                                                               
Posts json data of a keyword for search engine to backend server.                                                                                 
* URL                                                                                                                                             
  /users/:id/keyword/resister                                                                                                                     
* Method:                                                                                                                                         
  POST                                                                                                                                            
* Params                                                                                                                                          
  Required:                                                                                                                                       
  id=[integer]                                                                                                                                    
  keyword=[string]                                                                                                                                
  Optional:                                                                                                                                       
  related_word=[string]                                                                                                                           
* Success Response:                                                                                                                               
  * Code:200                                                                                                                                      
    Content: {success: "Your resistration apply is performed."}                                                                                   
* Error Response:                                                                                                                                 
  * Code: 404  NOT FOUND                                                                                                                          
    Content: {error: "User doesn't exist"}                                                                                                        
  OR                                                                                                                                              
  * Code: 401 NOT ENOUGH INFO                                                                                                                     
    Content: {error: "Your application doesn't have enough information required to use this API"}