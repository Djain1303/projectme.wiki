parseSubTaskListJSONToRequiredFormat: function(response) {
            var data = [];
            for (var key in response) {
                if (response.hasOwnProperty(key)) {
                    for (var j = 0; j < response[key]["Task Details"][i]["subTask"].length; j++) {
                        var responseObj = {
                            "name": response[key]["Task Details"][i]["subTask"][j]["name"],
                            "Level": response[key]["Task Details"][i]["subTask"][j]["Step"],
                            "Status": response[key]["Task Details"][i]["subTask"][j]["Status"],
                            "%Completion": response[key]["Task Details"][i]["subTask"][j]["attribute[Percent Complete]"],
                            "Reference": response[key]["Task Details"][i]["subTask"][j]["Reference"],
                            "%Weight": response[key]["Task Details"][i]["subTask"][j]["Weight"],
                            "Wins": response[key]["Task Details"][i]["subTask"][j]["Wins"],
                            "Attention": response[key]["Task Details"][i]["subTask"][j]["Attention"],
                            "Escalation": response[key]["Task Details"][i]["subTask"][j]["Escalation"],
                            "Comments": response[key]["Task Details"][i]["subTask"][j]["Comments"],
                            "NextSteps": response[key]["Task Details"][i]["subTask"][j]["NextSteps"],
                        };
                        data.push(responseObj);
                    }
                }
            }
           return data;
        },