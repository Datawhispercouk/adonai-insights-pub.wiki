# AdonAI Insights- API Release  `Beta-2.0.4`  

# What's New ? :star: 
We bring a few fixes in this  release  (Good if you haven't noticed the bugs :) )

# Fixes 
1. If no variables are assigned to the RAG files, it will return an error as an edge case 
2. If no variables are assigned to the analytics data source, it could return an error 
3. On creation of a data source for a VDS, the `condition & variables` section of the UI in the VDS section would appear blank, it was fixed. The API that was initiated for this screen was `GET /vdsservice/vds/{vds_id}/structured_data_sources/{data_source_id}/variables`. it was returning `None` instead of `{}` if no variables are present. Now, it returns `{}` if no variables are present for that data source. 


# Note 
No changes in integration from your end are needed. You will just have a lot more consistent experience! 

Reach out to us for any queries and feedback! We are constantly building better features for you! 