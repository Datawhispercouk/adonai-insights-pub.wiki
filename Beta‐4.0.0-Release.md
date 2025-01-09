# Beta‐4.0.0 Release

This release brings violation tracking for guardianshields. Also feedback system for users and some sweet bug fixes. 

# Guardianshields Dashboard

Guardianshield now has the notion of `projects`. Each project is a logical partition to track violation and other metrics. All policies within your organization are available across all projects! As part of initial release, we assign a single project, we would be adding the functionality to have multiple projects pretty soon! 

Below is a short demo where you can find the dashboards. We will be adding many more dashboards soon based on your feedback! 

![guardian_shield_gif](https://storage.googleapis.com/datawhisper-public-media/Guardianshield%20dashboards%20gif.gif)


Now whenever the users use chat channels/assistants with `vds` that are linked to a guardianshield policy, the metrics would be visible on the dashboards. As of this release, you dont need to assign project since there is only one project so its automatically linked to that specific project. 

We will also add the ability to list all the violations for a policy or a project! 


# Feedback System 
It is a feature that has been requested and we delivered! This feature will allow you to collect feedback from users on the go for each message. The users can rate a particular message and also provide feedback in words as well. This will allow you and us to serve the customers better! Below are the APIs to implement this feedback system. 

### Session Service

1. Add a feedback - **POST** `/sessionservice/session/{{session_id}}/feedback/{{message_id}}`

Request Body:
```json
{
    "rating": 1,
    "user_comment": "Not satisfied with the result"
}
```

Response Body:
```json
{
    "status": "200",
    "message": "Feedback added successfully"
}
```

2. Get a feedback - **POST** `/sessionservice/session/{{session_id}}/feedback/{{message_id}}`

Response Body:
```json
{
    "status": "200",
    "message": "Feedback retrieved successfully",
    "author": "AI",
    "content": "The merchant with the highest total transaction amount is Anderson Group, with $107.10. # The total transaction amounts for the top three merchants are all very close to each other, indicating a competitive market. # Cole, Mason and Frank is the second highest merchant with a total transaction amount of $99.79, just slightly below Anderson Group. # Simon-Smith and Garcia-Sexton have total transaction amounts of $99.78 and $99.39 respectively, showing they are also strong competitors in the market. # Carter-Oconnor has the lowest total transaction amount among the top five merchants at $98.77, but is still close to the others. # All five merchants have total transaction amounts above $98, indicating a relatively high level of performance across the board. # The dataset suggests that the differences in transaction amounts among the top merchants are minimal, which could indicate opportunities for customer loyalty or retention strategies. # Analyzing the transaction trends over time for these merchants could provide insights into seasonal patterns or shifts in consumer behavior. # Understanding customer demographics and preferences for each merchant could help tailor marketing strategies to improve transaction amounts. # The close range of transaction amounts may suggest potential for collaboration or partnerships between these merchants to enhance their market presence.",
    "channel": "analytics",
    "feedback": {
        "rating": 1,
        "user_comment": "Not satisfied with the result"
    }
}
```

3. Get all feedbacks for session - **POST** `/sessionservice/session/{{session_id}}/feedback/{{message_id}}`

Query Params:
```
page: 1
size: 10
```

Response Body:
```json
{
    "results": [
        {
            "author": "AI",
            "content": "The merchant with the highest total transaction amount is Anderson Group, with $107.10. # The total transaction amounts for the top three merchants are all very close to each other, indicating a competitive market. # Cole, Mason and Frank is the second highest merchant with a total transaction amount of $99.79, just slightly below Anderson Group. # Simon-Smith and Garcia-Sexton have total transaction amounts of $99.78 and $99.39 respectively, showing they are also strong competitors in the market. # Carter-Oconnor has the lowest total transaction amount among the top five merchants at $98.77, but is still close to the others. # All five merchants have total transaction amounts above $98, indicating a relatively high level of performance across the board. # The dataset suggests that the differences in transaction amounts among the top merchants are minimal, which could indicate opportunities for customer loyalty or retention strategies. # Analyzing the transaction trends over time for these merchants could provide insights into seasonal patterns or shifts in consumer behavior. # Understanding customer demographics and preferences for each merchant could help tailor marketing strategies to improve transaction amounts. # The close range of transaction amounts may suggest potential for collaboration or partnerships between these merchants to enhance their market presence.",
            "channel": "analytics",
            "metadata": {
                "data_points_html": "<table border=\"1\" class=\"dataframe\">  <thead>    <tr style=\"text-align: right;\">      <th></th>      <th>merchant_name</th>      <th>total_transaction_amount</th>    </tr>  </thead>  <tbody>    <tr>      <th>0</th>      <td>Anderson Group</td>      <td>107.10</td>    </tr>    <tr>      <th>1</th>      <td>Cole, Mason and Frank</td>      <td>99.79</td>    </tr>    <tr>      <th>2</th>      <td>Simon-Smith</td>      <td>99.78</td>    </tr>    <tr>      <th>3</th>      <td>Garcia-Sexton</td>      <td>99.39</td>    </tr>    <tr>      <th>4</th>      <td>Carter-Oconnor</td>      <td>98.77</td>    </tr>  </tbody></table>",
                "data_points": "{\"merchant_name\":{\"0\":\"Anderson Group\",\"1\":\"Cole, Mason and Frank\",\"2\":\"Simon-Smith\",\"3\":\"Garcia-Sexton\",\"4\":\"Carter-Oconnor\"},\"total_transaction_amount\":{\"0\":107.1,\"1\":99.79,\"2\":99.78,\"3\":99.39,\"4\":98.77}}",
                "figure":"{\"data\":[{\"hovertemplate\":\"merchant_name=%{x}\<br\>total_transaction_amount=%{y}\<extra\>\<\/extra\>\",\"legendgroup\":\"\",\"line\":{\"color\":\"#636efa\",\"dash\":\"solid\"},\"marker\":{\"symbol\":\"circle\"},\"mode\":\"lines\",\"name\":\"\",\"orientation\":\"v\",\"showlegend\":false,\"x\":[\"Anderson Group\",\"Cole, Mason and Frank\",\"Simon-Smith\",\"Garcia-Sexton\",\"Carter-Oconnor\"],\"xaxis\":\"x\",\"y\":[107.1,99.79,99.78,99.39,98.77],\"yaxis\":\"y\",\"type\":\"scatter\"}],\"layout\":{\"template\":{\"data\":{\"histogram2dcontour\":[{\"type\":\"histogram2dcontour\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"},\"colorscale\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]]}],\"choropleth\":[{\"type\":\"choropleth\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}],\"histogram2d\":[{\"type\":\"histogram2d\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"},\"colorscale\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]]}],\"heatmap\":[{\"type\":\"heatmap\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"},\"colorscale\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]]}],\"heatmapgl\":[{\"type\":\"heatmapgl\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"},\"colorscale\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]]}],\"contourcarpet\":[{\"type\":\"contourcarpet\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}],\"contour\":[{\"type\":\"contour\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"},\"colorscale\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]]}],\"surface\":[{\"type\":\"surface\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"},\"colorscale\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]]}],\"mesh3d\":[{\"type\":\"mesh3d\",\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}],\"scatter\":[{\"fillpattern\":{\"fillmode\":\"overlay\",\"size\":10,\"solidity\":0.2},\"type\":\"scatter\"}],\"parcoords\":[{\"type\":\"parcoords\",\"line\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"scatterpolargl\":[{\"type\":\"scatterpolargl\",\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"bar\":[{\"error_x\":{\"color\":\"#2a3f5f\"},\"error_y\":{\"color\":\"#2a3f5f\"},\"marker\":{\"line\":{\"color\":\"#E5ECF6\",\"width\":0.5},\"pattern\":{\"fillmode\":\"overlay\",\"size\":10,\"solidity\":0.2}},\"type\":\"bar\"}],\"scattergeo\":[{\"type\":\"scattergeo\",\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"scatterpolar\":[{\"type\":\"scatterpolar\",\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"histogram\":[{\"marker\":{\"pattern\":{\"fillmode\":\"overlay\",\"size\":10,\"solidity\":0.2}},\"type\":\"histogram\"}],\"scattergl\":[{\"type\":\"scattergl\",\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"scatter3d\":[{\"type\":\"scatter3d\",\"line\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}},\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"scattermapbox\":[{\"type\":\"scattermapbox\",\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"scatterternary\":[{\"type\":\"scatterternary\",\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"scattercarpet\":[{\"type\":\"scattercarpet\",\"marker\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}}}],\"carpet\":[{\"aaxis\":{\"endlinecolor\":\"#2a3f5f\",\"gridcolor\":\"white\",\"linecolor\":\"white\",\"minorgridcolor\":\"white\",\"startlinecolor\":\"#2a3f5f\"},\"baxis\":{\"endlinecolor\":\"#2a3f5f\",\"gridcolor\":\"white\",\"linecolor\":\"white\",\"minorgridcolor\":\"white\",\"startlinecolor\":\"#2a3f5f\"},\"type\":\"carpet\"}],\"table\":[{\"cells\":{\"fill\":{\"color\":\"#EBF0F8\"},\"line\":{\"color\":\"white\"}},\"header\":{\"fill\":{\"color\":\"#C8D4E3\"},\"line\":{\"color\":\"white\"}},\"type\":\"table\"}],\"barpolar\":[{\"marker\":{\"line\":{\"color\":\"#E5ECF6\",\"width\":0.5},\"pattern\":{\"fillmode\":\"overlay\",\"size\":10,\"solidity\":0.2}},\"type\":\"barpolar\"}],\"pie\":[{\"automargin\":true,\"type\":\"pie\"}]},\"layout\":{\"autotypenumbers\":\"strict\",\"colorway\":[\"#636efa\",\"#EF553B\",\"#00cc96\",\"#ab63fa\",\"#FFA15A\",\"#19d3f3\",\"#FF6692\",\"#B6E880\",\"#FF97FF\",\"#FECB52\"],\"font\":{\"color\":\"#2a3f5f\"},\"hovermode\":\"closest\",\"hoverlabel\":{\"align\":\"left\"},\"paper_bgcolor\":\"white\",\"plot_bgcolor\":\"#E5ECF6\",\"polar\":{\"bgcolor\":\"#E5ECF6\",\"angularaxis\":{\"gridcolor\":\"white\",\"linecolor\":\"white\",\"ticks\":\"\"},\"radialaxis\":{\"gridcolor\":\"white\",\"linecolor\":\"white\",\"ticks\":\"\"}},\"ternary\":{\"bgcolor\":\"#E5ECF6\",\"aaxis\":{\"gridcolor\":\"white\",\"linecolor\":\"white\",\"ticks\":\"\"},\"baxis\":{\"gridcolor\":\"white\",\"linecolor\":\"white\",\"ticks\":\"\"},\"caxis\":{\"gridcolor\":\"white\",\"linecolor\":\"white\",\"ticks\":\"\"}},\"coloraxis\":{\"colorbar\":{\"outlinewidth\":0,\"ticks\":\"\"}},\"colorscale\":{\"sequential\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]],\"sequentialminus\":[[0.0,\"#0d0887\"],[0.1111111111111111,\"#46039f\"],[0.2222222222222222,\"#7201a8\"],[0.3333333333333333,\"#9c179e\"],[0.4444444444444444,\"#bd3786\"],[0.5555555555555556,\"#d8576b\"],[0.6666666666666666,\"#ed7953\"],[0.7777777777777778,\"#fb9f3a\"],[0.8888888888888888,\"#fdca26\"],[1.0,\"#f0f921\"]],\"diverging\":[[0,\"#8e0152\"],[0.1,\"#c51b7d\"],[0.2,\"#de77ae\"],[0.3,\"#f1b6da\"],[0.4,\"#fde0ef\"],[0.5,\"#f7f7f7\"],[0.6,\"#e6f5d0\"],[0.7,\"#b8e186\"],[0.8,\"#7fbc41\"],[0.9,\"#4d9221\"],[1,\"#276419\"]]},\"xaxis\":{\"gridcolor\":\"white\",\"linecolor\":\"white\",\"ticks\":\"\",\"title\":{\"standoff\":15},\"zerolinecolor\":\"white\",\"automargin\":true,\"zerolinewidth\":2},\"yaxis\":{\"gridcolor\":\"white\",\"linecolor\":\"white\",\"ticks\":\"\",\"title\":{\"standoff\":15},\"zerolinecolor\":\"white\",\"automargin\":true,\"zerolinewidth\":2},\"scene\":{\"xaxis\":{\"backgroundcolor\":\"#E5ECF6\",\"gridcolor\":\"white\",\"linecolor\":\"white\",\"showbackground\":true,\"ticks\":\"\",\"zerolinecolor\":\"white\",\"gridwidth\":2},\"yaxis\":{\"backgroundcolor\":\"#E5ECF6\",\"gridcolor\":\"white\",\"linecolor\":\"white\",\"showbackground\":true,\"ticks\":\"\",\"zerolinecolor\":\"white\",\"gridwidth\":2},\"zaxis\":{\"backgroundcolor\":\"#E5ECF6\",\"gridcolor\":\"white\",\"linecolor\":\"white\",\"showbackground\":true,\"ticks\":\"\",\"zerolinecolor\":\"white\",\"gridwidth\":2}},\"shapedefaults\":{\"line\":{\"color\":\"#2a3f5f\"}},\"annotationdefaults\":{\"arrowcolor\":\"#2a3f5f\",\"arrowhead\":0,\"arrowwidth\":1},\"geo\":{\"bgcolor\":\"white\",\"landcolor\":\"#E5ECF6\",\"subunitcolor\":\"white\",\"showland\":true,\"showlakes\":true,\"lakecolor\":\"white\"},\"title\":{\"x\":0.05},\"mapbox\":{\"style\":\"light\"}}},\"xaxis\":{\"anchor\":\"y\",\"domain\":[0.0,1.0],\"title\":{\"text\":\"merchant_name\"}},\"yaxis\":{\"anchor\":\"x\",\"domain\":[0.0,1.0],\"title\":{\"text\":\"total_transaction_amount\"}},\"legend\":{\"tracegroupgap\":0},\"title\":{\"text\":\"Top 5 Merchants by Transaction Volume\"}}}",
                "safeguard": {
                    "input_validation": [],
                    "output_validation": []
                },
                "input": "SELECT merchant_name, SUM(transaction_amount) AS total_transaction_amount\nFROM mbws.transactions\nGROUP BY merchant_name\nORDER BY total_transaction_amount DESC\nLIMIT 5;"
            },
            "feedback": {
                "rating": 1,
                "user_comment": "Not satisfied with the result"
            }
        }
    ],
    "message": "Feedback retrieved successfully",
    "page": 1,
    "size": 10,
    "total_pages": 1,
    "total_items": 1
}
```

# Guardianshield Custom Policies 

Now you are not restricted by Pre configured Guardianshield Policies. You can create own policies under custom policies with custom system prompts. The Rest of the process is same as using other policies. You can see a short demo below! 


![custom policies](https://storage.googleapis.com/datawhisper-public-media/Guardian%20shield%20custom%20prompt.gif)





# Fixes

1. Deleting files from VDS runs into error sometimes. 
2. Extra spacing in the RAG response


