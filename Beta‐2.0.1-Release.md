# AdonAI Insights- API Release  `Beta-2.0.1`  

# What's New ? :star: 
This Release is all about fixes (sad but yes). We are bringing in quality checks and `Invariants` to ensure robust workflows. 


<img src="https://user-images.githubusercontent.com/74038190/221352995-5ac18bdf-1a19-4f99-bbb6-77559b220470.gif" width="400">


# Changes 
1. `POST` `/variableservice/variables`  - The body now takes in a default value for the variable as well. Sample Body : 
```
    {
        "variable_name" : "merchant_id",
        "variable_description" : "this id is used to assign a merchant_id",
        "default_value" : "*"
    },
    {
        "variable_name" : "staff_id",
        "variable_description" : "this id is used to assign a staff_id",
        "default_value" : "*"
    }
```
2. `GET` `/variableservice/variables`  - The API returns the default value of the variable. Sample Response: 
```
{
    "results": [
        {
            "id": "647417a0-82f2-4897-a0c2-d77e97ee8786",
            "variable_name": "staff_id",
            "variable_description": "this id is used to assign a staff_id",
            "variable_type": "Custom",
            "default_value": "*"
        },
        {
            "id": "80d18424-2ccd-428c-aee6-3bc6bcb933fb",
            "variable_name": "merchant_id",
            "variable_description": "this id is used to assign a merchant_id",
            "variable_type": "Custom",
            "default_value": "*"
        },
        {
            "id": "d65c3c5f-fc19-45ee-b0bb-80612c8b683c",
            "variable_name": "sys_terminal_id",
            "variable_description": "this id is used to assign a sys_terminal_id",
            "variable_type": "Custom",
            "default_value": "*"
        }
    ],
    "message": "Variable list fetched successfully",
    "page": 1,
    "size": 10,
    "total_pages": 1,
    "total_items": 3
}
```

# Fixes: 
1. Variables/Tags Feature is enabled!  

# Invariants
1. Company Variables should be part of user variables -> When you create a company variable it will be added as a tag at user 
2. When user is created, it will automatically pull in all company variables  
3. Company Variables can't be deleted if that variable is assigned to any vds or any user. So to delete a company variable, it should not be assigned to any entity
4. '*' is a wildcard value. If this value is assigned to a RAG file variable, then it ignores the check condition, else it checks for the value with the user metadata! 

# Note 
1. For debugging purposes, we have allowed analytics to ignore the variable value checks if the user has the same variable with value as "*". We would be removing this powerful wild card soon!  

Usage example for wildcard:

1. Assume there is a VDS and a datasource. You add a variable to the datasource for condition say `staff_id` and gave the value to it as `staffID` (here the value represents the column name) . Now ideally the user who uses analytics chat, it will create the filter conditions according to the user metadata. Eg. if user has metadata `staff_id=SA-1771` then the query created by the AI will have the additional filter condition `WHERE  staffID=SA-1771`, however if the user has metadata `*` then this filter condition itself won't be added to the query. This wildcard at **user level** is applicable only at `Analytics` and not for `RAG`. 

2. At RAG, wildcards can be used in File Metadata but not at the User level. Let's consider the variable `staff_id`. In File Metadata, you might set `staff_id=SA-177`1 and trigger the embeddings (remember to always trigger embeddings after changing variables). When a user makes a query in the RAG chatbot, the system will check if the user has the metadata variable `staff_id=SA-1771`. If the user does not have this metadata, the system will not return the data, even if it exists. Instead, the chatbot will provide an explanation for why the data is not accessible to the user. If you set the value in File Metadata as `staff_id=*`, the system will not check the user's staff_id value, allowing access to the data regardless of the user's specific `staff_id`. However, if there are additional variables, such as `department_id`, and it is set in the file as `department_id=sales`, the wildcard will only ignore the `staff_id` condition. The `department_id` condition will still be enforced. 



For detailed usage refer our release notes for  [Beta 2.0.0 Release](https://github.com/Datawhispercouk/AdonAi-insights-pub/wiki/Beta%E2%80%902.0.0-Release/_edit#variables)

Reach out to us for any queries and feedback! We are constantly building better features for you! 






