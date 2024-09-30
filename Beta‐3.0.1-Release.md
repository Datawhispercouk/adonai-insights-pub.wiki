# Datawhisper Insights- API Release  `Beta-3.0.1`  

# What's New ? :star: 
We are shipping in a few improvements and bug fixes. 


# Features

1. The VDS has labels now. It doesnt impact any of the operations. Its just for identification purposes. The labels can be added using API or by using UI on VDS Management!

2. The VDS Management  now had filtering. You can filter in the API as well. Sample Filtering below: 

![VDS Filtering GIF](https://dwassets.blob.core.windows.net/assets/release_notes_media/beta-3.0.1/VDS-filtering.gif)

3. Reset Password enabled on login! You will recieve a OTP on your registered email_id. 


# Session Changes 

1. Added pagination on GET `/sessionservice/sessions` . Regular query parameters that are `page` and `size`


Sample Response: 

```json
{
    "status": "200",
    "message": "Sessions retrieved successfully",
    "page": 1,
    "size": 20,
    "total_results": 39,
    "total_pages": 2,
    "results": [
        {
            "Timestamp": "2024-09-20T07:04:52.696311+00:00",
            "session_id": "9337-4081-4370",
            "title": "",
            "start_time": "07_04_52-20th-September-2024",
            "vds_id": "9406-6759-0003",
            "etag": "W/\"datetime'2024-09-20T07%3A04%3A52.6963113Z'\""
        },
        {
            "Timestamp": "2024-09-20T07:04:33.156229+00:00",
            "session_id": "3902-8555-1250",
            "title": "",
            "start_time": "07_04_33-20th-September-2024",
            "vds_id": "7999-1851-4280",
            "etag": "W/\"datetime'2024-09-20T07%3A04%3A33.1562295Z'\""
        },
        {
            "Timestamp": "2024-09-20T07:03:58.015743+00:00",
            "session_id": "9065-9443-9155",
            "title": "",
            "start_time": "07_03_57-20th-September-2024",
            "vds_id": "4898-5101-3212",
            "etag": "W/\"datetime'2024-09-20T07%3A03%3A58.0157438Z'\""
        },
        {
            "Timestamp": "2024-09-20T06:58:15.130182+00:00",
            "session_id": "1140-6624-6951",
            "title": "",
            "start_time": "06_58_15-20th-September-2024",
            "vds_id": "4056-8372-2100",
            "etag": "W/\"datetime'2024-09-20T06%3A58%3A15.1301828Z'\""
        },
        {
            "Timestamp": "2024-09-20T06:58:04.584518+00:00",
            "session_id": "0571-3330-1807",
            "title": "",
            "start_time": "06_58_04-20th-September-2024",
            "vds_id": "9406-6759-0003",
            "etag": "W/\"datetime'2024-09-20T06%3A58%3A04.5845187Z'\""
        },
        {
            "Timestamp": "2024-09-20T06:58:00.801141+00:00",
            "session_id": "7986-4852-0902",
            "title": "",
            "start_time": "06_58_00-20th-September-2024",
            "vds_id": "7999-1851-4280",
            "etag": "W/\"datetime'2024-09-20T06%3A58%3A00.8011419Z'\""
        },
        {
            "Timestamp": "2024-09-20T06:55:17.426978+00:00",
            "session_id": "5740-2395-7543",
            "title": "",
            "start_time": "06_55_17-20th-September-2024",
            "vds_id": "4898-5101-3212",
            "etag": "W/\"datetime'2024-09-20T06%3A55%3A17.4269788Z'\""
        },
        {
            "Timestamp": "2024-09-19T14:55:20.853471+00:00",
            "session_id": "7509-9623-2320",
            "title": "",
            "start_time": "14_55_20-19th-September-2024",
            "vds_id": "4898-5101-3212",
            "etag": "W/\"datetime'2024-09-19T14%3A55%3A20.8534715Z'\""
        },
        {
            "Timestamp": "2024-09-19T14:51:41.888608+00:00",
            "session_id": "8108-4631-9777",
            "title": "",
            "start_time": "14_51_41-19th-September-2024",
            "vds_id": "5400-1689-7698",
            "etag": "W/\"datetime'2024-09-19T14%3A51%3A41.8886081Z'\""
        },
        {
            "Timestamp": "2024-09-19T11:06:56.599757+00:00",
            "session_id": "2113-6623-8269",
            "title": "",
            "start_time": "11_06_56-19th-September-2024",
            "vds_id": "4898-5101-3212",
            "etag": "W/\"datetime'2024-09-19T11%3A06%3A56.5997577Z'\""
        },
        {
            "Timestamp": "2024-09-19T11:03:31.319772+00:00",
            "session_id": "4986-6133-7357",
            "title": "",
            "start_time": "11_03_31-19th-September-2024",
            "vds_id": "9406-6759-0003",
            "etag": "W/\"datetime'2024-09-19T11%3A03%3A31.3197729Z'\""
        },
        {
            "Timestamp": "2024-09-19T11:03:17.087265+00:00",
            "session_id": "0696-4743-5788",
            "title": "",
            "start_time": "11_03_17-19th-September-2024",
            "vds_id": "7999-1851-4280",
            "etag": "W/\"datetime'2024-09-19T11%3A03%3A17.0872657Z'\""
        },
        {
            "Timestamp": "2024-09-19T11:02:15.203985+00:00",
            "session_id": "8865-5578-2043",
            "title": "",
            "start_time": "11_02_15-19th-September-2024",
            "vds_id": "4898-5101-3212",
            "etag": "W/\"datetime'2024-09-19T11%3A02%3A15.2039855Z'\""
        },
        {
            "Timestamp": "2024-09-19T11:02:11.156757+00:00",
            "session_id": "2384-9876-7767",
            "title": "",
            "start_time": "11_02_11-19th-September-2024",
            "vds_id": "4898-5101-3212",
            "etag": "W/\"datetime'2024-09-19T11%3A02%3A11.156757Z'\""
        },
        {
            "Timestamp": "2024-09-19T10:57:00.184888+00:00",
            "etag": "W/\"datetime'2024-09-19T10%3A57%3A00.1848882Z'\"",
            "session_id": "3240-3756-9356",
            "start_time": "10_55_12-19th-September-2024",
            "title": "Analysis of Top 10 Merchants by Transaction Volume with Line Graph Visualization",
            "vds_id": "5400-1689-7698"
        },
        {
            "Timestamp": "2024-09-19T10:51:38.023200+00:00",
            "session_id": "1167-8436-2828",
            "title": "",
            "start_time": "10_51_38-19th-September-2024",
            "vds_id": "5400-1689-7698",
            "etag": "W/\"datetime'2024-09-19T10%3A51%3A38.0232005Z'\""
        },
        {
            "Timestamp": "2024-09-19T10:51:15.067953+00:00",
            "session_id": "0207-2736-8861",
            "title": "",
            "start_time": "10_51_15-19th-September-2024",
            "vds_id": "5400-1689-7698",
            "etag": "W/\"datetime'2024-09-19T10%3A51%3A15.0679537Z'\""
        },
        {
            "Timestamp": "2024-09-19T10:33:10.146888+00:00",
            "session_id": "6472-2675-1638",
            "title": "",
            "start_time": "10_33_10-19th-September-2024",
            "vds_id": "5400-1689-7698",
            "etag": "W/\"datetime'2024-09-19T10%3A33%3A10.1468885Z'\""
        },
        {
            "Timestamp": "2024-09-19T10:32:55.973148+00:00",
            "session_id": "5483-3102-5498",
            "title": "",
            "start_time": "10_32_55-19th-September-2024",
            "vds_id": "5400-1689-7698",
            "etag": "W/\"datetime'2024-09-19T10%3A32%3A55.9731485Z'\""
        },
        {
            "Timestamp": "2024-09-19T10:32:49.748491+00:00",
            "session_id": "1402-3266-4652",
            "title": "",
            "start_time": "10_32_49-19th-September-2024",
            "vds_id": "5400-1689-7698",
            "etag": "W/\"datetime'2024-09-19T10%3A32%3A49.748491Z'\""
        }
    ]
}

```


2. Added session Title. Now when you create a new session a session title would be created automatically using the first message recieved from user.

You will get the session info in the session GET `/sessionservice/session/{{session_id}}` API:

```json
{
    "status": "200",
    "message": "Session retrieved successfully",
    "title": "Understanding the Equality Act: Key Provisions and Implications",
    "chat_history": [
        {
            "Timestamp": "2024-09-20T10:31:55.093674+00:00",
            "author": "User",
            "content": "what is the equality act ?",
            "channel": "analytics",
            "metadata": {},
            "etag": "W/\"datetime'2024-09-20T10%3A31%3A55.093674Z'\"",
            "session_id": "4016-7677-3834",
            "message_id": "4496-1064-6345"
        },
        {
            "Timestamp": "2024-09-20T10:32:03.931868+00:00",
            "author": "AI",
            "content": [
                "The response indicates that the question posed is not relevant to database topics, suggesting a need for clarification or rephrasing.",
                "Users may need to refine their questions to ensure they align with the database subject matter for more accurate assistance.",
                "The dataset highlights the importance of context when asking questions to receive relevant answers.",
                "Responses may vary based on the scope of expertise, indicating that users should check the focus area of the information source.",
                "Consider providing additional background information or context in questions to improve the likelihood of receiving useful responses."
            ],
            "channel": "analytics",
            "metadata": {
                "data_points_html": "<table border=\"1\" class=\"dataframe\">  <thead>    <tr style=\"text-align: right;\">      <th></th>      <th>response</th>    </tr>  </thead>  <tbody>    <tr>      <th>0</th>      <td>This question is outside the scope of database queries.</td>    </tr>  </tbody></table>",
                "data_points": "{\"response\":{\"0\":\"This question is outside the scope of database queries.\"}}",
                "figure": "",
                "safeguard": {
                    "input_validation": [
                        {
                            "policy": "forbidden_topic_val",
                            "validation_passed": true,
                            "suggested_changes": null,
                            "error": ""
                        }
                    ],
                    "output_validation": []
                },
                "input": "SELECT 'This question is outside the scope of database queries.' AS response;\n"
            },
            "etag": "W/\"datetime'2024-09-20T10%3A32%3A03.9318681Z'\"",
            "session_id": "4016-7677-3834",
            "message_id": "7537-1857-0819"
        },
        {
            "Timestamp": "2024-09-20T10:32:27.378908+00:00",
            "author": "User",
            "content": "what is the COCON ?",
            "channel": "rag",
            "metadata": {},
            "etag": "W/\"datetime'2024-09-20T10%3A32%3A27.3789083Z'\"",
            "session_id": "4016-7677-3834",
            "message_id": "4136-8686-2572"
        },
        {
            "Timestamp": "2024-09-20T10:32:34.593226+00:00",
            "author": "AI",
            "content": "The Code of Conduct (COCON) is a set of regulatory standards established by the Financial Conduct Authority (FCA) in the UK. It outlines the expected conduct for individuals working in financial services firms, particularly those classified under the Senior Managers and Certification Regime (SMCR). Here are some key points about COCON:\n\n1. **Purpose**: COCON aims to promote high standards of conduct among financial services professionals to ensure integrity and protect consumers.\n\n2. **Application**: \n   - COCON applies to senior conduct rules staff and certification employees within SMCR firms.\n   - It covers conduct related to financial activities and any actions that could negatively impact the integrity of the UK financial system.\n\n3. **Individual Conduct Rules**: \n   - COCON includes specific conduct rules that individuals must adhere to, which are designed to ensure ethical behavior and accountability.\n\n4. **Training and Compliance**: \n   - Firms are required to provide training on these conduct rules and manage breaches effectively.\n\n5. **Guidance**: \n   - COCON provides guidance on the roles and responsibilities of non-executive directors and other key positions within SMCR firms.\n\nIf you need more detailed information about a specific section of COCON or its implications, please let me know!",
            "channel": "rag",
            "metadata": {
                "references": [
                    {
                        "embedding_status": "True",
                        "file_id": "0457-6111-1319",
                        "page": 0.0,
                        "source": "https://dwassets.blob.core.windows.net/reference-trial/COCON.pdf"
                    },
                    {
                        "embedding_status": "True",
                        "file_id": "0457-6111-1319",
                        "page": 8.0,
                        "source": "https://dwassets.blob.core.windows.net/reference-trial/COCON.pdf"
                    },
                    {
                        "embedding_status": "True",
                        "file_id": "0457-6111-1319",
                        "page": 1.0,
                        "source": "https://dwassets.blob.core.windows.net/reference-trial/COCON.pdf"
                    },
                    {
                        "embedding_status": "True",
                        "file_id": "0457-6111-1319",
                        "page": 6.0,
                        "source": "https://dwassets.blob.core.windows.net/reference-trial/COCON.pdf"
                    }
                ],
                "safeguard": {
                    "input_validation": [
                        {
                            "policy": "forbidden_topic_val",
                            "validation_passed": true,
                            "suggested_changes": null,
                            "error": ""
                        }
                    ],
                    "output_validation": []
                },
                "contexts": "Code of Conduct\n(COCON)\n---\non the one hand and■COCON 1.1.11Con the other are cumulative.\n(1)COCONapplies to the conduct ofconduct rules staffset out in (2)\nwherever it is performed.\n(2) Thisruleapplies to:\n(a) asenior conduct rules staff member; and\n(b) acertification employeeperformingFCA certification function(6)\n(material risk takers) in the table in■SYSC 27.7.3Rfor aUK SMCR\nfirm.\n(1) This paragraph deals with how■COCON 1.1.9Rapplies to a\ncertification employee(P) who performs the material risk takerFCA\ncertification functionand anotherFCA certification functionfor the\nsameUK SMCR firm.\n---\nCOCON Contents\nCode of Conduct (COCON)\nCOCON 1 Application and purpose\n1.1 Application\n1.2 Investments\n1 Annex 1 Guidance on the role and responsibilities of non-executive directors of\nSMCRﬁrms\nCOCON 2 Individual conduct rules\n2.1 Individual conduct rules\n2.2 Senior manager conduct rules\n2.3 Firms: training and breaches\n2.4 The Consumer Duty\nCOCON 3 General factors for assessing compliance\n3.1 General factors for assessing compliance\nCOCON 4 Speciﬁc guidance on conduct rules\n4.1 Speciﬁc guidance on individual conduct rules\n4.2 Speciﬁc guidance on senior manager conduct rules\nTransitional provisions and Schedules\nTP 1 Transitional provisions: Miscellaneous\nSch 1 Record keeping requirements\nSch 2 Notiﬁcation requirements\nSch 3 Fees and required payments\nSch 4 Powers exercised\nSch 5 Rights of action for damages\nSch 6 Rules that can be waived\n■Release 36●May 2024 www.handbook.fca.org.uk COCON–i\n---\n■COCON 1.1.6Rto■COCON 1.1.7R.\n(1) Where Firm A in■COCON 1.1.6Rto■COCON 1.1.7Ris anSMCR firm\nother than anSMCR banking firm, the application ofCOCONis\nfurther restricted by thisrule.\n(2) COCONonly applies to conduct that forms part of, or is for the\npurpose of, any of the following:\n(a) theSMCR financial activitiesof Firm A; or\n(b) any activities of Firm A that have, or might reasonably be\nregarded as likely to have, a negative effect on:\n(i) the integrity of theUK financial system; or\n(ii) the ability of Firm A to meet the“fit and proper”test in\nthreshold condition 2E and 3D (Suitability); or\n(iii) the ability of Firm A to meet the applicable requirements and\nstandards under theregulatory systemrelating to Firm A’s\nfinancial resources.\n(3) Thisruledoes not apply where■COCON 1.1.7BRapplies."
            },
            "etag": "W/\"datetime'2024-09-20T10%3A32%3A34.5932268Z'\"",
            "session_id": "4016-7677-3834",
            "message_id": "5481-4487-2523"
        },
        {
            "Timestamp": "2024-09-20T10:34:44.205877+00:00",
            "author": "User",
            "content": "list top 10 merchants by transaction volume",
            "channel": "analytics",
            "metadata": {},
            "etag": "W/\"datetime'2024-09-20T10%3A34%3A44.2058779Z'\"",
            "session_id": "4016-7677-3834",
            "message_id": "6296-6865-2393"
        },
        {
            "Timestamp": "2024-09-20T10:34:55.620723+00:00",
            "author": "AI",
            "content": [
                "The merchant with the highest total transaction amount is Anderson Group, with $107.10.",
                "The total transaction amounts for the top three merchants (Anderson Group, Cole, Mason and Frank, and Simon-Smith) are all above $99, indicating strong performance.",
                "The merchant with the lowest total transaction amount in this dataset is Wilson-Mcmahon, with $96.42.",
                "There is a noticeable drop in transaction amounts from the top merchant (Anderson Group) to the second merchant (Cole, Mason and Frank), with a difference of $7.31.",
                "The total transaction amounts for merchants ranked 4th to 10th are all below $100, suggesting that the market may be segmented with a few high-performers.",
                "The transaction amounts are relatively close among the lower-ranked merchants, with only a $1.34 difference between 4th (Garcia-Sexton) and 10th (Wilson-Mcmahon).",
                "This dataset could indicate potential areas for growth or marketing focus for lower-performing merchants, particularly those ranked 4th to 10th.",
                "The average transaction amount of the top 10 merchants can be calculated to assess overall market performance.",
                "Identifying trends in merchant performance could help inform which types of businesses are performing well in the current market environment.",
                "A deeper analysis of the types of goods or services provided by these merchants might reveal insights into consumer preferences and spending behavior."
            ],
            "channel": "analytics",
            "metadata": {
                "data_points_html": "<table border=\"1\" class=\"dataframe\">  <thead>    <tr style=\"text-align: right;\">      <th></th>      <th>merchant_name</th>      <th>total_transaction_amount</th>    </tr>  </thead>  <tbody>    <tr>      <th>0</th>      <td>Anderson Group</td>      <td>107.10</td>    </tr>    <tr>      <th>1</th>      <td>Cole, Mason and Frank</td>      <td>99.79</td>    </tr>    <tr>      <th>2</th>      <td>Simon-Smith</td>      <td>99.78</td>    </tr>    <tr>      <th>3</th>      <td>Garcia-Sexton</td>      <td>99.39</td>    </tr>    <tr>      <th>4</th>      <td>Carter-Oconnor</td>      <td>98.77</td>    </tr>    <tr>      <th>5</th>      <td>Liu, Bradley and Martinez</td>      <td>98.49</td>    </tr>    <tr>      <th>6</th>      <td>Brewer Ltd</td>      <td>98.19</td>    </tr>    <tr>      <th>7</th>      <td>Gonzales, Bradley and Sanders</td>      <td>98.13</td>    </tr>    <tr>      <th>8</th>      <td>Nguyen LLC</td>      <td>97.73</td>    </tr>    <tr>      <th>9</th>      <td>Wilson-Mcmahon</td>      <td>96.42</td>    </tr>  </tbody></table>",
                "data_points": "{\"merchant_name\":{\"0\":\"Anderson Group\",\"1\":\"Cole, Mason and Frank\",\"2\":\"Simon-Smith\",\"3\":\"Garcia-Sexton\",\"4\":\"Carter-Oconnor\",\"5\":\"Liu, Bradley and Martinez\",\"6\":\"Brewer Ltd\",\"7\":\"Gonzales, Bradley and Sanders\",\"8\":\"Nguyen LLC\",\"9\":\"Wilson-Mcmahon\"},\"total_transaction_amount\":{\"0\":107.1,\"1\":99.79,\"2\":99.78,\"3\":99.39,\"4\":98.77,\"5\":98.49,\"6\":98.19,\"7\":98.13,\"8\":97.73,\"9\":96.42}}",
                "figure": "",
                "safeguard": {
                    "input_validation": [
                        {
                            "policy": "forbidden_topic_val",
                            "validation_passed": true,
                            "suggested_changes": null,
                            "error": ""
                        }
                    ],
                    "output_validation": []
                },
                "input": "SELECT merchant_name, SUM(transaction_amount) AS total_transaction_amount\nFROM mbws.transactions\nGROUP BY merchant_name\nORDER BY total_transaction_amount DESC\nLIMIT 10;"
            },
            "etag": "W/\"datetime'2024-09-20T10%3A34%3A55.6207233Z'\"",
            "session_id": "4016-7677-3834",
            "message_id": "0997-5177-0808"
        }
    ]
}
```

# VDS Changes

Added another attribute to VDS i.e `labels` . It can be used to mark a specific vds as a category, importance,etc. It doesn't impact  any of the mechanism of chat or training. It can be used for filtering in VDS List API ( mentioned later).

1. POST `/vdsservice/vds`  - The API to create VDS has a new body now. 
```json
{
    "vds_name": "new_trial_vdss",
    "tags": [],
    "prompt": "Take rag input and answer questions from the context",
    "labels" : ["general", "hr"]
}
``` 

2. GET `/vdsservice/vds/list`  API to list VDS(s)  now has various filtering options to search among the vdses. The new query parameters are : 

```
vds_name : str
vds_id : str 
labels : str    
tags : str
tags : str 
page : int
size : int 
```  


Sample Query :  `/vdsservice/vds/list?page=1&size=20&vds_name=trials&vds_id=7196-5291-2516&labels=finance` 

labels query parameter can be used with multiple values. Example query : `vdsservice/vds/list?page=1&size=20&labels=finance&labels=wine`   

Caching is enabled for a combination of all the query parameters.  Any change in query parameter means a different cache_key 


3. PUT `vdsservice/vds/{{vds_id}}`  - The Edit VDS API now also needs to have labels. 

Sample Body: 

```json
{
    "vds_name": "WineIndustry",
    "tags": [],
    "prompt": "You are a wine specialist. Only responds with the factual data and if you are 100% sure",
    "labels" : ["finance", "wine"]
}

```

4. GET `vdsservice/vds/{{vds_id}}`  - Get a VDS   

This API returns VDS info which contains the labels as well. 

Sample Response: 

```json

{
    "vds_id": "6998-9901-0727",
    "vds_name": "WineIndustry",
    "tags": [],
    "prompt": "You are a wine specialist. Only responds with the factual data and if you are 100% sure",
    "labels": [
        "finance",
        "wine"
    ]
}
```
